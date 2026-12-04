# Homelab — Résidences Horizon (entreprise fictive)

Ce dépôt documente la construction et la sécurisation du système d'information d'une entreprise fictive, projet après projet : réseau, Active Directory, services, sauvegarde, puis gouvernance, gestion des risques et conformité (GRC).

## L'entreprise

**Résidences Horizon** est un petit bailleur social fictif de 30 salariés, qui gère environ 1 200 logements en Île-de-France.

- **Organisation** : un siège (direction, gestion locative, comptabilité, ressources humaines, service informatique de deux personnes) et deux agences de proximité qui accueillent les locataires.
- **Activité** : attribution des logements, signature et suivi des baux, encaissement des loyers, traitement des réclamations et des demandes d'intervention, suivi des prestataires de maintenance.
- **Données traitées** : identité et coordonnées des locataires, revenus et pièces justificatives, situation familiale, historique des impayés, images de vidéoprotection des halls d'immeuble, données RH et paie des salariés.

Ces données sont personnelles, et pour certaines sensibles : le RGPD s'applique pleinement. Du fait de sa taille, Résidences Horizon n'est pas directement soumise à NIS2, mais elle s'appuie sur le guide d'hygiène informatique de l'ANSSI comme référentiel de sécurité.

**Pourquoi ce contexte** : je connais le métier de bailleur social pour y avoir travaillé, en alternance puis en stage. Les risques, les processus et les données de ce dépôt s'inspirent de situations réelles de ce secteur.

## Architecture (construite au fil des projets)

- **Réseau du siège** (Packet Tracer) : 3 VLAN — Administration, Utilisateurs, Wifi invités isolé —, routage, DHCP, DNS.
- **Environnement virtualisé** :
  - pare-feu OPNsense (zones LAN, serveurs, DMZ, VPN) ;
  - Windows Server : Active Directory, DNS, DHCP, partages de fichiers ;
  - postes clients Windows joints au domaine ;
  - serveur web Debian durci ;
  - GLPI : helpdesk et inventaire ;
  - solution de sauvegarde ;
  - outil de mesure de conformité (référentiels CIS).

*Schéma global à venir.*

## Projets

| Code | Projet | Type | Statut |
|---|---|---|---|
| R1 | Réseau du siège | Réseau | 🔄 en cours |
| G1 | Cartographie et registre des actifs | GRC | ⏳ à venir |
| W1 | Domaine Active Directory | Systèmes | ⏳ à venir |
| G2 | Analyse de risques EBIOS RM | GRC | ⏳ à venir |
| G3 | PSSI et politiques de sécurité | GRC | ⏳ à venir |
| P1 | Scripts PowerShell d'exploitation | Systèmes | ⏳ à venir |
| G5 | Revue des habilitations | GRC | ⏳ à venir |
| G9 | Sensibilisation des utilisateurs | GRC | ⏳ à venir |
| E1 | Helpdesk GLPI | Support | ⏳ à venir |
| G6 | PCA / PRA | GRC | ⏳ à venir |
| E2 | Sauvegarde et restauration du contrôleur de domaine | Support | ⏳ à venir |
| G7 | Conformité RGPD | GRC | ⏳ à venir |
| R2 | Sécurisation du réseau | Réseau | ⏳ à venir |
| L1 | Serveur web Linux durci | Systèmes | ⏳ à venir |
| S1 | Pare-feu OPNsense et VPN | Réseau | ⏳ à venir |
| G4 | Audit de conformité | GRC | ⏳ à venir |
| G8 | Tableau de bord GRC | GRC | ⏳ à venir |

## Méthode

- Chaque projet technique a un « jumeau » GRC appliqué à la même infrastructure : on construit, puis on évalue les risques, on rédige les règles et on vérifie leur application.
- Les labs et les livrables sont réalisés sans IA. Chaque README de projet documente les erreurs rencontrées et leurs corrections.
- Aucune donnée réelle : toutes les personnes, données et organisations de ce dépôt sont fictives.

---
*Ahmadou Diallo — [LinkedIn](https://www.linkedin.com/in/ahmadou-diallo13)*
