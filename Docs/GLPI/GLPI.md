# GLPI

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

## Installation et Configuration de GLPI

## Partie 1 – Installation de XAMPP

## Étape 1 – Installer XAMPP

## Installer XAMPP : [https://www.apachefriends.org/fr/index.html](https://www.apachefriends.org/fr/index.html)

## Étape 2 – Lancer XAMPP et ses services

## Lancer les services Apache et MySQL de XAMPP.

## ![Capture d'écran](images/image3.png)

Partie 2 – Installation de GLPI

## Étape 3 – Installer GLPI

## Installer GLPI 10.0.16 : [https://github.com/glpi-project/glpi/releases/download/10.0.16/glpi-10.0.16.tgz](https://github.com/glpi-project/glpi/releases/download/10.0.16/glpi-10.0.16.tgz)

## Étape 4 – Le mettre dans le bon dossier

## Déplacer le dossier installer GLPI dans : C:\xampp\htdocs

## Étape 5 – Lancer GLPI

## Lancer GLPI en allant sur cette adresse [http://localhost/glpi](http://localhost/glpi), installer là et connecter vous au compte admin :

## ![Capture d'écran](images/image2.png)

## Partie 3 – Liaison entre LDAP et Active Directory

## Étape 6 – Ouverture du port LDAP sur le Server AD

## 1 Panneau de configuration → Pare-feu Windows Defender → Paramètres avancés

## 2 Règles de trafic entrant → Nouvelle règle → Port → TCP → 389

## 3 Autoriser la connexion → cocher Domaine, Privé, Public → Nom : "LDAP" → Terminer

## Étape 7 – Configuration dans GLPI

## Dans GLPI → Configuration → Authentification → Annuaires LDAP → Ajouter :

| Champ | Valeur |
| --- | --- |
| Préconfiguration | Cliquer sur "Active Directory" |
| Nom | JCorp.local |
| Serveur par défaut | Oui |
| Actif | Oui |
| Serveur | 192.168.10.10 (IP de la VM AD) |
| Port | 389 |
| BaseDN | DC=JCorp,DC=local |
| DN du compte | CN=Administrateur,CN=Users,DC=JCorp,DC=local |
| Mot de passe | xQ#m9!K2v$B5*zP |
| Champ identifiant | samaccountname |

Cliquez sur "Tester" en bas de page pour vérifier la connexion LDAP

Si le test réussit → cliquez "Ajouter" pour sauvegarder la configuration

- Si la connexion LDAP échoue avec "Connection timed out", vérifie que le port 389 est bien ouvert dans le pare-feu de la VM AD et que les deux VMs sont sur le même réseau VMnet8.

## Étape 8 – Import des utilisateurs AD

1 - Administration → Utilisateurs → Liaison annuaire LDAP

2 - Cliquer sur "Importer de nouveaux utilisateurs"

3 - Sélectionner tous les utilisateurs et cliquer Importer

## Partie 4 – Accès depuis les autres VMs

## Étape 9 – Vérification du par-feu sur la VM serveur

On créer une règle de trafic entrant sur le pare-feu du serveur windows en ouvrant un port TCP à 80.

![Capture d'écran](images/image1.png)

## Étape 10 – Tester depuis un autre poste client

Depuis une VM client, aller sur [http://192.168.10.10/glpi](http://192.168.10.10/glpi), se connecter avec le compte AD.
