# Architecture du Reseau

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

## Architecture Logique du Réseau (LAN 192.168.10.0/24)

### Architecture Logique du Réseau (LAN 192.168.10.0/24)

Le projet est construit sur un environnement virtualisé via l'hyperviseur VMware Workstation. Toutes les machines communiquent sur le même réseau (VMnet8).

![Capture d'écran](images/image1.png)

### Détails des Composants et Flux de l'Infrastructure

L'architecture repose sur quatre piliers interconnectés :[1](https://docs.google.com/document/d/1Bwk-3GdiqEdi8YJLOhshawE5YPqF9C-eYWAHz5G7TTw/edit?usp=drive_web)

- Gestion des Identités (SRV-AD) :

- Rôle : contrôleur de domaine principal (JCorp.local).
- Services : Gère les Unités Organisationnelles (Direction, Compta, IT, RH) et les comptes des 10 collaborateurs.
- Flux : Authentifie les utilisateurs du poste CLIENT01 et du serveur TrueNAS via Kerberos.

- Gestion de Parc et Support (GLPI) :

- Hébergement : Installé sur le serveur SRV-AD via l'environnement XAMPP.
- Liaison LDAP : Synchronisé avec l'Active Directory sur le port TCP 389 pour l'importation des utilisateurs.
- Accès : Accessible en HTTP (port 80) depuis le poste client via l'adresse http://192.168.10.10/glpi.

- Stockage Réseau Centralisé (TrueNAS) :

- Rôle : Serveur de fichiers joint au domaine.[1](https://docs.google.com/document/d/1Bwk-3GdiqEdi8YJLOhshawE5YPqF9C-eYWAHz5G7TTw/edit?usp=drive_web)
- Partage SMB : Un volume réseau est créé et partagé sous le nom de "Partage".
- Mappage : Le lecteur réseau (Z:) est automatiquement monté sur les sessions utilisateurs grâce à une GPO configurée sur l'AD.

- Sécurisation et Environnement (GPO) :

- Les stratégies de groupe appliquées par l'AD contrôlent les postes clients (CLIENT01) : interdiction de la CMD, du panneau de configuration, et application d'une politique de mots de passe stricte.

- Deuxième contrôleur de domaine :

- Deuxième contrôleur de domaine qui prend la relève si le premier domaine tombe.

### Plan d'Adressage IP

| Machine | Système | Adresse IP | Rôle |
| --- | --- | --- | --- |
| SRV-AD | Windows Server 2022 | 192.168.10.10/24 | AD DS, DNS et GLPI |
| CLIENT01 | Windows 10 | 192.168.10.11/24 | Poste Utilisateur |
| TrueNAS | TrueNAS SCALE | 192.168.10.12/24 | Stockage Centralisé (SMB) |
| SRV-AD02 | Windows Server 2022 | 192.168.10.13/24 | 2nd Domaine Contrôler |
