> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

# Projet GSB - Infrastructure Système et Réseau


## Table des matières

| Section | Document |
| --- | --- |
| Architecture réseau | [Architecture du Réseau](Architecture%20du%20R%C3%A9seau/Architecture-du-Reseau.md) |
| Synthèse & livrables | [Synthèse d'intervention](Synth%C3%A8se%20D'Intervention%20et%20Bilan%20d'int%C3%A9gration,%20livrables%20et%20tra%C3%A7abilit%C3%A9/Synthese-Intervention.md) |
| Active Directory | [Active Directory](Docs/Active%20Directory/Active-Directory.md) |
| GPO | [GPO](Docs/GPO/GPO.md) |
| TrueNAS | [TrueNAS](Docs/TrueNAS/TrueNAS.md) |
| GLPI | [GLPI](Docs/GLPI/GLPI.md) |
| 2nd contrôleur de domaine | [Seconde contrôleur](Docs/Seconde%20Contr%C3%B4leur%20de%20Domaine/Seconde-Controleur-Domaine.md) |
| Veeam | [Veeam](Docs/Veeam/Veeam.md) |
| Mission 1 | [Mission 1](Docs/Mission%201/Mission-1.md) |
| Mission 2 | [Mission 2](Docs/Mission%202/Mission-2.md) |
| Mission 3 | [Mission 3](Docs/Mission%203/Mission-3.md) |

---
## 1. Contexte du Projet

Cette documentation présente la mise en place d'une infrastructure complète pour l'entreprise GSB (JCorp étant utilisée au lieu de GSB), intégrant la gestion des identités, la sécurisation par stratégies de groupe, le stockage réseau centralisé et la gestion de parc informatique.

L'objectif de ce projet est de concevoir et déployer une infrastructure réseau virtualisée capable de répondre aux besoins opérationnels de GSB. Nous avons bâti une architecture robuste permettant une gestion centralisée des utilisateurs et des ressources.

### Environnement Technique

- Hyperviseur : VMware Workstation a été utilisé pour virtualiser l'ensemble des serveurs et postes clients.
- Systèmes d'exploitation :

- Windows Server 2022 (contrôleur de domaine).
- Windows 10/11 (Postes clients).
- TrueNAS SCALE (Serveur de stockage).

---

## 2. Architecture et Composants de l'Infrastructure

Le projet s'articule autour de quatre piliers techniques majeurs :

### Gestion des Identités (Active Directory)

Le domaine JCorp.local a été configuré sur un serveur nommé SRV-AD (192.168.10.10).

- Organisation : Création d'Unités Organisationnelles (OU) pour la Direction, la Comptabilité, l'Informatique et les RH.
- Utilisateurs : Intégration de 10 collaborateurs avec des accès spécifiques par groupes.
- Lien : [Consulter la documentation Active Directory](Docs/Active%20Directory/Active-Directory.md)

### Sécurisation et Environnement (GPO)

L'administration du parc est renforcée par des Objets de Stratégie de Groupe (GPO) pour uniformiser et sécuriser les postes de travail.

- Restrictions : Désactivation de l'invite de commande (CMD) et du panneau de configuration.
- Sécurité : Application d'une politique de mots de passe stricte.
- Lien : [Consulter la documentation GPO](Docs/GPO/GPO.md)

### Stockage Centralisé (TrueNAS)

Mise en place d'un serveur NAS (192.168.10.12) joint au domaine pour offrir un espace de stockage partagé.

- Partage SMB : Création d'un volume réseau automatiquement mappé (Lecteur Z:) sur les sessions utilisateurs via GPO.
- Lien : [Consulter la documentation TrueNAS](Docs/TrueNAS/TrueNAS.md)

### Gestion de Parc (GLPI)

Déploiement de GLPI via un environnement XAMPP pour le suivi du matériel et le support utilisateur.

- Liaison LDAP : Synchronisation avec l'Active Directory pour permettre aux utilisateurs de se connecter avec leurs identifiants de session habituels.
- Lien : [Consulter la documentation GLPI](Docs/GLPI/GLPI.md)

### 2nd Domaine Contrôler

Mise en place d'un deuxième contrôleur de domaine (192.168.10.13) qui prend la relève si le premier domaine tombe.

- 2nd Domaine Contrôler : 2nd Domaine prenant le relais si le premier domaine tombe.
- Lien : [Consulter la documentation Deuxième Contrôleur de Domaine](Docs/Seconde%20Contr%C3%B4leur%20de%20Domaine/Seconde-Controleur-Domaine.md)

---

## 3. Plan d'Adressage IP

| Machine | Système | Adresse IP | Rôle |
| --- | --- | --- | --- |
| SRV-AD | Windows Server 2022 | 192.168.10.10 | AD DS, DNS et GLPI |
| CLIENT01 | Windows 10 | 192.168.10.11 | Poste Utilisateur |
| TrueNAS | TrueNAS SCALE | 192.168.10.12 | Stockage Centralisé (SMB) |
| SRV-AD02 | Windows Server 2022 | 192.168.10.13 | 2nd Domaine Contrôler |
