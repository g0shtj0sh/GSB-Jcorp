# Seconde Controleur Domaine

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

## Installation et Configuration d’un seconde Contrôleur de Domaine

## Partie 1 – Installation seconde VM Windows server 2022

## Étape 1 – Installation Windows Server 2022

## ![Capture d'écran](images/image2.png)

## Étape 2 – Configuration du réseau

IP : 192.168.10.13

Masque : 255.255.255.0

Passerelle : 192.168.10.2

DNS : 192.168.10.10

DNS Aux : 8.8.8.8

![Capture d'écran](images/image9.png)

## Partie 2 – Installation du AD DS

## Étape 3 – Installation du AD DS

![Capture d'écran](images/image8.png)

## Partie 3 – Promotionen temps que Second Contrôleur de Domaine

## Étape 4 – Promotion en Second Contrôleur de Domaine

![Capture d'écran](images/image13.png)

![Capture d'écran](images/image6.png)

![Capture d'écran](images/image3.png)

![Capture d'écran](images/image7.png)

![Capture d'écran](images/image10.png)

Il va redémarrer.

![Capture d'écran](images/image5.png)

Config terminer !

## Étape 5 – Changer les DNS des serveurs

Pour SRV-AD :

DNS préféré : 192.168.10.10

DNS auxiliaire : 192.168.10.13

![Capture d'écran](images/image1.png)

Pour SRV-AD02 :

DNS préféré : 192.168.10.13

DNS auxiliaire : 192.168.10.10

## ![Capture d'écran](images/image4.png)

## Partie 4 – Croisement des DNS

## Étape 6 – Croiser les DNS pour assurer la continuité

![Capture d'écran](images/image11.png)

## Partie 5 – Test de Panne

## Étape 7 – Test de bascule

Dans VMware, sur la VM SRV-AD : clic droit → Power → Power Off.
Puis sur le poste CLIENT01 faire : nltest /dsgetdc:JCorp.local

![Capture d'écran](images/image12.png)
