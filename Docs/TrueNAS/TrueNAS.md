# TrueNAS

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

## Installation et Configuration de TrueNAS

## Partie 1 – Installation de TrueNAS

## Étape 1 – Installer l’iso TrueNAS

## Installer TrueNAS : [https://www.truenas.com/download](https://www.truenas.com/download/)

## Étape 2 – Faire la VM

Faire une nouvelle VM sous Linux pour TrueNAS :

| Paramètre | Valeur |
| --- | --- |
| Hyperviseur | VMware |
| Nom | TrueNAS |
| RAM | 8 GB |
| CPU | 2 |
| Disque OS | 16 GB |
| Disque donner | 10 GB |
| Réseau | NAT |
| Active Directory | JCorp.local |

## Étape 3 – Installation de TrueNAS SCALE

1 et 2 - Démarrer la VM - le menu GRUB apparaît puis Sélectionnez : Start TrueNAS SCALE Installation → Entrée

![Capture d'écran](images/image12.png)

3 - Choose Destination Media ® sélectionner le disque 16 Go (sda) avec Espace ® OK

![Capture d'écran](images/image19.png)

4 - Confirmer l'effacement du disque : Yes

![Capture d'écran](images/image13.png)

5 - Méthode d'authentification : Administrative user (truenas_admin) ® OK

![Capture d'écran](images/image21.png)

6 - Définir un mot de passe pour truenas_admin (TrueNAS2026)

7 - Legacy Boot : Yes (EFI recommandé pour VMware récent)

![Capture d'écran](images/image11.png)

8 - L'installation se lance — attendre la fin

9 - Au menu Console Setup : choisir Reboot System (option 3)

10 - Avant le redémarrage : déconnecter l'ISO dans VMware Settings → CD/DVD

## Partie 2 – Configuration de TrueNAS SCALE

## Étape 4 – Configuration de TrueNAS SCALE

Depuis la console TrueNAS, configurer l'IP statique :

1 - Option 1 → Configure network interfaces → sélectionner ens33 → Entrée

![Capture d'écran](images/image15.png)

2 - ipv4_dhcp : passer à No | aliases : ajouter 192.168.10.12/24 → Save → appuyer sur A pour appliquer

![Capture d'écran](images/image7.png)

3 - Option 2 → Configure network settings

![Capture d'écran](images/image6.png)

4 - hostname : truenas | domain : JCorp.local | ipv4gateway : 192.168.10.2 | nameserver1 :

192.168.10.10

![Capture d'écran](images/image8.png)

5 - Save : vérifier que l'interface web est accessible : [http://192.168.10.12](http://192.168.10.12)

![Capture d'écran](images/image5.png)

## Partie 3 – Synchronisation NTP

## Étape 5 – Synchronisation NTP (pour Kerberos)

Dans la console TrueNAS, option 8 :

Forcer l'heure manuellement si chrony ne se synchronise pas :

![Capture d'écran](images/image3.png)

## Partie 4 – Pool de stockage ZFS

## Étape 6 – Création du pool de stockage ZFS

Dans l’interface web [http://192.168.10.12](http://192.168.10.12) (utilisateur : truenas_admin | mdp : TrueNQS2026 ) :

1 - Menu Storage → Create Pool

![Capture d'écran](images/image9.png)

2 - General Info : Nom du pool = datapool | cocher Allow pour les disques non-uniques (VMware)

3 - Data : Layout = Stripe (1 disque) | Disk Size = 50 GiB | Width = 1 | Number of VDEVs = 1

4 - Save And Go To Review → Create Pool

![Capture d'écran](images/image10.png)

![Capture d'écran](images/image1.png)

## Partie 5 – Enregistrement DNS sur le serveur AD

## Étape 7 – Enregistrement DNS sur le serveur AD

Sur le serveur AD, ouvrir le Gestionnaire DNS :

1 - Ouvrir : Gestionnaire DNS → Zones de recherche directes → JCorp.local

2 - Clic droit dans la zone → Nouvel hôte (A)

3 - Nom : truenas | Adresse IP : 192.168.10.12

4 - Cliquer sur Ajouter un hôte (ignorer l'avertissement PTR)

![Capture d'écran](images/image4.png)

## Partie 6 – Jonction au domaine Active Directory

## Étape 8 – Jonction au domaine AD

Dans l'interface web TrueNAS :

1 - Menu Identifiants → Services d'annuaire → Configurer les services d'annuaire

![Capture d'écran](images/image2.png)

2 - Type de configuration : Active Directory | Activer le service : cocher

3 - Realm Kerberos : laisser vide

4 - Type d'identifiant : Kerberos User | Nom d'utilisateur : Administrateur

5 - Mot de passe : mot de passe de l'Administrateur du domaine JCorp.local

6 - Nom d'hôte TrueNAS : truenas | Nom de domaine : JCorp.local

![Capture d'écran](images/image14.png)

7 - Sauvegarder : attendre la jonction au domaine

## Partie 7 – Création du partage SMB

## Étape 9 – Création du partage SMB

1 - Menu Partages → Partages Windows (SMB) → Ajouter

2 - Chemin : cliquer sur datapool → Créer dataset → Nom : partage

3 - Nom du partage : Partage | Description : Partage commun JCorp.local | Activé : cocher

![Capture d'écran](images/image16.png)

4 - Enregistrer → Configurer les ACL

5 - Dans l'éditeur ACL : cliquer sur + Ajouter une entrée

6 - Qui : Groupe | Groupe : JCORP\utilisateurs du domaine

7 - Type d'ACL : Autoriser | Autorisations : Modifier | Flags : Hériter

![Capture d'écran](images/image22.png)

8 - Sauvegarder ACL

## Partie 8 – Mappage automatique via GPO

## Étape 10 – Mappage automatique via GPO

Sur le serveur AD, ouvrir gpmc.msc :

1 - Win+R → gpmc.msc → Entrée

2 - Clic droit sur JCorp.local → Créer un objet GPO → Nom : Lecteur-TrueNAS → OK

3 - Clic droit sur Lecteur-TrueNAS → Modifier

4 -Naviguer : Configuration utilisateur → Préférences → Paramètres Windows → Mappages de lecteurs

5 - Clic droit dans la zone → Nouveau → Lecteur mappé

6 - Action : Créer | Emplacement : \\192.168.10.12\Partage | Reconnecter : cocher

7 - Lettre de lecteur : Z: | Libellé : Partage TrueNAS → OK

![Capture d'écran](images/image20.png)

![Capture d'écran](images/image17.png)

8 - Sur les PCs utilisateurs : gpupdate /force (ou attendre la prochaine ouverture de session)

![Capture d'écran](images/image18.png)
