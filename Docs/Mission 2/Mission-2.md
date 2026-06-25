# Mission 2

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

Ouvrir GPO

![Capture d'écran](images/image5.png)

Modifier la règle pour aller dans le mappage de lecteur

![Capture d'écran](images/image4.png)

aller dans ses propriété

![Capture d'écran](images/image2.png)

mettre en action mettre a jour puis appliquer

![Capture d'écran](images/image10.png)

Vérifier sur un compte RH si le TrueNAS remonte

![Capture d'écran](images/image6.png)

Sur le compte de Louis Mercier qui fait partie du OU RH, le TrueNAS remonte bien.

## Automatisation par NTP :

Je tape la commande sur powershell suivante pour configurer l'AD avec un serveur de temps public de référence (pour qu'il soit à l'heure réelle via Internet) et se déclarer maître :w32tm /config /manualpeerlist:"0.fr.pool.ntp.org,0x1" /syncfromflags:manual /reliable:YES /update

puis restart le service de temps de windows

![Capture d'écran](images/image7.png)

aller sur TrueNAS et aller dans paramètre généraux

![Capture d'écran](images/image1.png)

mettre le bon fuseau horaire et enregistrer

![Capture d'écran](images/image11.png)

![Capture d'écran](images/image9.png)

dans les réglages avancé on supprimer les ntp par défaut

![Capture d'écran](images/image8.png)

ajouter notre ServerAD

![Capture d'écran](images/image3.png)
