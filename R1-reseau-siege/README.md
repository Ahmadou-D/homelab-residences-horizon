# R1 — Le réseau du siège de Résidences Horizon

## Contexte

Résidences Horizon est un bailleur social fictif d'une trentaine de salariés (voir le [README principal](../README.md)).
Le siège avait un réseau à plat : postes, serveurs et Wi-Fi des visiteurs sur le même réseau. Une machine compromise pouvait donc atteindre toutes les autres.

**Objectif de R1 :** segmenter le réseau du siège en trois zones, distribuer les adresses automatiquement, résoudre les noms en interne, isoler le Wi-Fi des invités et n'administrer les équipements qu'en SSH.

Outil : Cisco Packet Tracer.

## Ce que j'ai mis en place

- **3 VLAN** sur le switch SW1 : Admin (10), Utilisateurs (20), Wi-Fi invités (30).
- **Routage inter-VLAN** sur le routeur R1 avec une interface physique découpée en sous-interfaces, un lien trunk vers SW1.
- **DHCP** centralisé sur un serveur du VLAN Admin, avec **relais DHCP** sur les sous-interfaces des VLAN 20 et 30.
- **DNS** interne : zone `horizon.local` sur un serveur dédié.
- **Isolation du Wi-Fi invités** par une liste de contrôle d'accès étendue (`ISOLATION_WIFI`) : les invités n'obtiennent que le DHCP, le DNS et l'accès sortant ; ils ne peuvent joindre ni le VLAN Admin ni le VLAN Utilisateurs.
- **Administration sécurisée** : SSH version 2 uniquement, comptes locaux, mots de passe chiffrés sur R1 (oubli sur SW1, voir test 17b).

## Schéma

![Schéma du réseau R1](schema.png)

## Plan d'adressage

Rédigé **avant** la configuration.

| VLAN | Nom | Réseau | Passerelle (R1) | Plage DHCP | Adresses fixes |
|---|---|---|---|---|---|
| 10 | Admin | 192.168.10.0/24 | 192.168.10.254 | 192.168.10.50 – 192.168.10.150 | SW1 .1 · PC10 .10 · serveur DHCP .20 · serveur DNS .30 |
| 20 | Utilisateurs | 192.168.20.0/24 | 192.168.20.254 | 192.168.20.50 – 192.168.20.150 | — |
| 30 | Wi-Fi invités | 192.168.30.0/24 | 192.168.30.254 | 192.168.30.50 – 192.168.30.150 | Point d'accès |

Plage réservée aux adresses fixes dans chaque VLAN : .1 à .49.

| Équipement | Port | Mode | VLAN |
|---|---|---|---|
| R1 | G0/0 | trunk (sous-interfaces .10 / .20 / .30) | 10, 20, 30 |
| SW1 | G0/1 | trunk vers R1 | 10, 20, 30 |
| SW1 | Fa0/1 | access | 10 (PC10) |
| SW1 | Fa0/2 | access | 10 (serveur DHCP) |
| SW1 | Fa0/3 | access | 10 (serveur DNS) |
| SW1 | Fa0/4 | access | 20 (PC20) |
| SW1 | Fa0/5 | access | 30 (PC30) |
| SW1 | Fa0/6 | access | 30 (point d'accès Wi-Fi) |
| SW1 | Fa0/7 | access | 30 (libre) |

Administration de SW1 : interface VLAN 10, adresse 192.168.10.1, passerelle 192.168.10.254.

## Étapes principales

1. Création des VLAN et affectation des ports sur SW1, puis lien trunk vers R1.
2. Sous-interfaces sur R1 avec une passerelle par VLAN.
3. Serveur DHCP : une plage par VLAN (passerelle et DNS renseignés), puis relais DHCP (`ip helper-address 192.168.10.20`) sur les sous-interfaces des VLAN 20 et 30.
4. Serveur DNS : enregistrement `horizon.local` → 192.168.10.30.
5. ACL `ISOLATION_WIFI` appliquée en entrée de la sous-interface du VLAN 30 :

   | Règle | Action | Pourquoi |
   |---|---|---|
   | 10 | autorise UDP vers le port 67 (bootps) | le client Wi-Fi doit pouvoir demander une adresse |
   | 20 | autorise UDP vers le port 68 (bootpc) | inutile ici : les réponses du serveur DHCP reviennent par la sous-interface du VLAN 10, pas par celle du VLAN 30 (0 correspondance au test 18). À retirer dans R2. |
   | 30-40 | autorise le DNS (UDP et TCP 53) vers 192.168.10.30 uniquement | résolution des noms |
   | 50 | bloque le VLAN 30 vers 192.168.10.0/24 | protège l'administration et les serveurs |
   | 60 | bloque le VLAN 30 vers 192.168.20.0/24 | protège les postes des salariés |
   | 70 | autorise le reste | accès sortant (Internet) |

   L'ordre compte : une ACL s'arrête à la première règle qui correspond. Les autorisations DHCP et DNS doivent donc passer avant les blocages.

6. SSH sur SW1 et R1 : nom d'hôte, nom de domaine, clé RSA 1024 bits, `ip ssh version 2`, compte local, `transport input ssh`, `service password-encryption` (appliqué sur R1, oublié sur SW1).

## Tests et preuves

| # | Test | Attendu | Obtenu | Preuve |
|---|---|---|---|---|
| 1 | `show vlan brief` sur SW1 | chaque port dans le bon VLAN | ✅ VLAN 10 : Fa0/1-3 · VLAN 20 : Fa0/4 · VLAN 30 : Fa0/5-7 | [T01](captures/T01-sw1-vlan.png) |
| 2 | `show interfaces trunk` sur SW1 | G0/1 en trunk, VLAN 10, 20, 30 actifs | ✅ Gig0/1 en trunk 802.1Q ; VLAN 1, 10, 20, 30 actifs (VLAN natif : 1) | [T02](captures/T02-sw1-trunk.png) |
| 3 | `show ip interface brief` sur R1 | sous-interfaces .10 / .20 / .30 up/up | ✅ conforme | [T03](captures/T03-r1-interfaces.png) |
| 4 | `show ip interface g0/0.30` sur R1 | ACL en entrée + relais vers 192.168.10.20 | ✅ « Inbound access list is ISOLATION_WIFI » et « Helper address is 192.168.10.20 » | [T04](captures/T04-r1-acl-relais.png) |
| 5 | PC20 : `ipconfig /renew` | adresse en 192.168.20.x, passerelle .254, DNS .30 | ✅ 192.168.20.50, passerelle 192.168.20.254, DNS 192.168.10.30 | [T05](captures/T05-pc20-dhcp.png) |
| 6 | PC30 : `ipconfig /renew` | adresse en 192.168.30.x, passerelle .254, DNS .30 | ✅ 192.168.30.50, passerelle 192.168.30.254, DNS 192.168.10.30 | [T06](captures/T06-pc30-dhcp.png) |
| 7 | Tablette (Wi-Fi) : `ipconfig` | adresse en 192.168.30.x | ✅ 192.168.30.51, passerelle 192.168.30.254 | [T07](captures/T07-tablette-dhcp.png) |
| 8 | PC20 : `nslookup horizon.local` | 192.168.10.30 | ✅ conforme | [T08](captures/T08-pc20-dns.png) |
| 9 | PC30 : `nslookup horizon.local` | 192.168.10.30 (DNS autorisé par l'ACL) | ✅ conforme | [T09](captures/T09-pc30-dns.png) |
| 10 | PC20 → PC10 (ping) | réussi (routage inter-VLAN) | ✅ 4/4 réponses, TTL 127 (un routeur traversé) | [T10](captures/T10-pc20-ping-admin.png) |
| 11 | PC30 → PC10, PC20 et SW1 (ping) | bloqué par l'ACL | ✅ « Destination host unreachable » renvoyé par 192.168.30.254 pour les trois | [T11](captures/T11-pc30-isolation.png) |
| 12 | Tablette → PC20 (ping) | bloqué | ✅ « Destination host unreachable » renvoyé par 192.168.30.254 | [T12](captures/T12-tablette-isolation.png) |
| 13 | PC30 : `ssh -l admin 192.168.30.254` | bloqué | ❌ **connexion ouverte (invite `R1#`) : un invité du Wi-Fi peut administrer le routeur** — voir « Limites » | [T13](captures/T13-pc30-ssh-routeur.png) |
| 14 | PC10 : SSH vers SW1, puis de SW1 vers R1 | connexion acceptée | ✅ invite `Sw1#`, puis `R1#` | [T14](captures/T14-pc10-ssh-admin.png) |
| 15 | PC10 : `telnet 192.168.10.1` | refusé (SSH seulement) | ✅ connexion fermée aussitôt par SW1 (« closed by foreign host ») : aucune session Telnet | [T15](captures/T15-pc10-telnet-refuse.png) |
| 16 | `show ip ssh` sur R1 et SW1 | SSH version 2.0 | ✅ version 2.0 sur les deux | [R1](captures/T16-r1-ssh.png) · [SW1](captures/T16-sw1-ssh.png) |
| 17a | `show running-config \| include service` sur R1 | `service password-encryption` | ✅ présent | [T17 R1](captures/T17-r1-chiffrement.png) |
| 17b | `show running-config \| include service` sur SW1 | `service password-encryption` | ❌ `no service password-encryption` : oubli sur SW1 — voir « Limites » | [T17 SW1](captures/T17-sw1-chiffrement.png) |
| 18 | `show access-lists` sur R1 après les tests | correspondances sur les règles 50 et 60 | ✅ règle 50 : 16 · règle 60 : 12 · DNS UDP : 3 · DHCP (règle 10) : 4 · règle 20 : 0 | [T18](captures/T18-r1-compteurs-acl.png) |

## Panne retrouvée

- **Symptôme :** Lors de l'activation du mode DHCP sur les postes clients, PC20, PC30 et Tablette ont tous reçu une adresse IP du réseau Admin (192.168.10.50 à 192.168.10.52) au lieu de leurs sous-réseaux respectifs (192.168.20.0/24 et 192.168.30.0/24).
- **Diagnostic :** L'exécution de show vlan brief sur le commutateur Sw1 a montré que tous les ports utilisés étaient encore dans le VLAN 1 (default). En l'absence de cloisonnement de niveau 2, les requêtes DHCP en broadcast atteignaient directement ServerDHCP (192.168.10.20), qui attribuait les adresses de son étendue locale.
- **Correction :** Affectation des ports d'accès dans les VLAN 10, 20 et 30 (switchport mode access / switchport access vlan) et configuration du lien montant Gig0/1 en mode trunk sur Sw1, suivies de la mise en place du routage inter-VLAN (encapsulation dot1Q sur Gig0/0.10, 0.20 et 0.30) et du relais DHCP (ip helper-address 192.168.10.20) sur le routeur R1. Le renouvellement DHCP sur les clients a confirmé l'obtention d'adresses conformes à chaque VLAN : 192.168.20.50 pour PC20, 192.168.30.50 pour PC30 et 192.168.30.51 pour Tablette, avec leurs passerelles dédiées et le DNS 192.168.10.30.

## Erreurs rencontrées et corrections

| Erreur | Cause | Correction |
|---|---|---|
| `crypto key generate rsa` refusé | aucun nom de domaine défini | `ip domain-name` avant de générer la clé |
| `show` refusé en mode configuration | commande du mode privilégié | préfixe `do` (ex. `do show ip ssh`) |
| Mauvaise passerelle sur ServerDNS (192.168.10.20) | confusion entre l'IP du serveur DHCP et celle du routeur | remplacer la passerelle par 192.168.10.254 dans la configuration IPv4 de ServerDNS |
| Création involontaire des SVI Vlan20 et Vlan30 | confusion entre la création du VLAN (vlan 20) et de l'interface virtuelle (interface vlan 20) | supprimer les interfaces virtuelles inutiles avec no interface vlan 20 et no interface vlan 30 |

## Limites et suites (R2)

- Les postes du VLAN Utilisateurs peuvent joindre tout le VLAN Admin, y compris l'interface d'administration de SW1. Seul le Wi-Fi est filtré.
- Les serveurs et le poste d'administration partagent le même VLAN ; le guide d'hygiène de l'ANSSI recommande de cloisonner l'administration (mesure 28).
- **Test 13 :** l'ACL protège les réseaux 10 et 20, mais pas l'adresse du routeur côté Wi-Fi (192.168.30.254). Un invité peut donc ouvrir une session SSH sur R1. À corriger en limitant les lignes VTY au seul VLAN Admin.
- Les ports inutilisés de SW1 (Fa0/8 à Fa0/24, Gig0/2) sont actifs dans le VLAN 1 : n'importe quel appareil branché dessus obtient un accès au réseau.
- Le trunk laisse passer tous les VLAN (1-1005) et utilise le VLAN 1 comme VLAN natif.
- **Test 17b :** `service password-encryption` n'est pas activé sur SW1 : les mots de passe de type `password` y restent en clair dans la configuration.

Ces points seront traités dans **R2 — Sécuriser le réseau** (ACL, restriction du SSH au VLAN Admin, sécurité des ports, désactivation des ports inutilisés, chiffrement des mots de passe sur SW1).

## Ce que j'ai appris

Ce projet m'a permis de mettre en pratique une segmentation réseau complète, en reliant le cloisonnement de niveau 2 au routage inter-VLAN. J'ai compris le rôle concret du relais DHCP pour faire passer les requêtes broadcast d'un VLAN à l'autre, ainsi que l'importance de l'ordre des règles dans une ACL étendue afin d'isoler le Wi-Fi invités sans couper le DHCP ni le DNS. Enfin, sécuriser l'accès distant en SSHv2 et corriger mes erreurs de syntaxe ou d'adressage à l'aide des commandes show m'a donné une méthode de diagnostic beaucoup plus rigoureuse.

## Fichiers

| Fichier | Contenu |
|---|---|
| `Projet R1.pkt` | le projet Packet Tracer (mots de passe de démonstration propres au lab) |
| `schema.png` | le schéma ci-dessus |
| `captures/` | les preuves des tests, numérotées comme dans le tableau |
