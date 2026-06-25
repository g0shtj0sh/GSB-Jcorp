# Active Directory

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

## Installation et Configuration d'Active Directory

INFORMATION : Suite à un TP sur l’active directory avec l’entreprise Technolab, nous avons décider de le réutiliser pour l’ap GSB, donc tout “Technolab” à été renommé en “JCorp”

## Architecture attendue

| Machine | Rôle | Système |
| --- | --- | --- |
| SRV-AD | Contrôleur de domaine | Windows Server 2022 |
| CLIENT01 | Poste utilisateur | Windows 10/11 |

Nom de domaine conseillé :

JCorp.local

## Logiciels nécessaires

### Hyperviseur

Utilisation de VMware

## Images ISO nécessaires

### Windows Server 2022

Évaluation Microsoft : [http://www.microsoft.com/fr-fr/evalcenter/](http://www.microsoft.com/fr-fr/evalcenter/)

### Windows 10 ou Windows 11

[http://www.microsoft.com/software-download/](http://www.microsoft.com/software-download/)

## Partie 1 – Installation de VMware

## Étape 1 – Installer l’hyperviseur

Télécharger puis installer VMware Workstation.

![Capture d'écran](images/image18.png)

## Partie 2 – Création de la machine virtuelle Windows Server

## Étape 2 – Créer une nouvelle machine virtuelle

### Paramètres recommandés

Paramètre Valeur Nom SRV-AD

RAM 4 Go minimum

Paramètre Valeur CPU 2 vCPU

Disque 20 Go

Réseau NAT ou Host-Only

## Étape 3 – Installer Windows Server

Installer Windows Server 2022 Standard Desktop Experience.

- Fenêtre d’installation de Windows Server.

![Capture d'écran](images/image20.png)

- Bureau Windows Server après installation.

![Capture d'écran](images/image19.png)

## Partie 3 – Configuration réseau du serveur

## Étape 4 – Renommer le serveur

Nom du serveur :

SRV-AD

### Procédure

1. Ouvrir le Gestionnaire de serveur.
1. Cliquer sur « Nom de l’ordinateur ».
1. Modifier le nom.
1. Redémarrer.

### Capture d’écran

- Nouveau nom du serveur.

![Capture d'écran](images/image21.png)

## Étape 5 – Configurer le réseau du serveur

IP : 192.168.10.10

Masque : 255.255.255.0

Passerelle : 192.168.10.2

DNS : 192.168.10.10

DNS Aux : 8.8.8.

## Vérification

Dans l’invite de commandes :

ipconfig /all

![Capture d'écran](images/image8.png)

## Partie 4 – Installation du rôle Active Directory

## Étape 6 – Ajouter le rôle AD DS

### Procédure

1. Ouvrir le Gestionnaire de serveur.
1. Cliquer sur « Ajouter des rôles et fonctionnalités ».
1. Sélectionner :

Services AD DS

1. Installer les fonctionnalités associées.
1. Lancer l’installation.

![Capture d'écran](images/image24.png)

- Fin d’installation.

![Capture d'écran](images/image23.png)

## Partie 5 – Promotion en contrôleur de domaine

## Étape 7 – Créer un nouveau domaine

### Paramètres

Paramètre Valeur

Domaine technolab.local Niveau fonctionnel Windows Server 2016+ Mot de passe DSRM À définir

## Étape 8 – Installer le contrôleur de domaine

Le serveur redémarre automatiquement.

## Vérification

Connexion avec :

TECHNOLAB\Administrateur

### Capture d’écran

- Assistant de promotion.
- Console Active Directory.
- Connexion au domaine.

![Capture d'écran](images/image27.png)

![Capture d'écran](images/image26.png)

## Partie 6 – Organisation de l’Active Directory

## Étape 6 – Créer des Unités Organisationnelles (OU)

Créer les OU suivantes :

Direction

Comptabilité

Informatique

RH

![Capture d'écran](images/image2.png)

## Étape 10, 11 et 12 – Créer des utilisateurs, créer des groupes et affecter les utilisateurs aux groupes

| Nom | Login | Mot de passe |
| --- | --- | --- |
| Pierre Dupont | pdupont | xQ#m9!K2v$B5*zP |
| Marie Durand | mdurand | xQ#m9!K2v$B5*zP |
| Jean Martin | jmartin | xQ#m9!K2v$B5*zP |

| Sophie Leblanc | sleblanc | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

| Chloé Blanc | cblanc | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

| Louis Mercier | lmercier | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

| Gabriel Dubois | gdubois | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

| Léa Fournier | lfournier | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

| Lucas Morel | lmorel | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

| Emma Rousseau | erousseau | xQ#m9!K2v$B5*zP |
| --- | --- | --- |

Groupe Type G_DIRECTION G_COMPTA

G_IT

G_RH

Utilisateur Groupe

G_DIRECTION : Pierre Dupont

G_COMPTA :

Chloé Blanc

Louis Mercier

Marie Durand

G_IT :

Jean Martin

Gabriel Dubois

Léa Fournier

G_RH :

Sophie Leblanc

Lucas Morel

Emma Rousseau

![Capture d'écran](images/image6.png)

![Capture d'écran](images/image9.png)

![Capture d'écran](images/image25.png)

![Capture d'écran](images/image10.png)

## Partie 7 – Installation du poste client

## Étape 13 – Créer une seconde machine virtuelle

Paramètres Paramètre Valeur Nom CLIENT01

OS Windows 10/11

RAM 2 à 4 Go

Réseau Identique au serveur

## Étape 14 – Configurer le réseau du client

IP : 192.168.10.11

Masque : 255.255.255.0

Passerelle : 192.168.10.2

DNS : 192.168.10.10

DNS Aux : 8.8.8.8

## Vérification réseau

Tester la connectivité :

ping 192.168.10.10

### Capture d’écran

- Ping réussi.

![Capture d'écran](images/image28.png)

## Partie 8 – Intégration du poste au domaine

## Étape 15 – Joindre le poste au domaine

### Procédure

1. Ouvrir les propriétés système.
1. Modifier le nom du PC.
1. Cliquer sur « Domaine ».
1. Saisir :

JCorp.local

1. Entrer les identifiants administrateur.
1. Redémarrer le poste.

## Vérification

Connexion avec un utilisateur du domaine :

JCORP\pdupont

### Capture d’écran

- Ajout au domaine réussi.
- Écran de connexion.
- Session ouverte avec un compte domaine.

(J’ai oublier les deux premier screen, mais je les ai bien fait et voici un screen de mon utilisateur connecté)

![Capture d'écran](images/image29.png)

## Partie 6 – Vérifications et tests

## Étape 16 – Vérifier les objets AD

Depuis le serveur :

- Vérifier l’apparition du poste CLIENT01.
- Vérifier les utilisateurs.
- Vérifier les groupes.

## Étape 17 – Tests d’authentification

Tester :

- Connexion utilisateur.
- Changement de mot de passe.
- Déconnexion/reconnexion.

## Étape 18 – Commandes utiles

### Tester le domaine

whoami

### Vérifier le DNS

nslookup technolab.local

### Vérifier les machines du domaine

net view

### Capture d’écran

- Résultat de whoami
- Résultat de nslookup
- Console AD avec le poste client visible

![Capture d'écran](images/image30.png)
