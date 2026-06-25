# Mission 3

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

Création du compte de liaison glpi-service dans l'AD

![Capture d'écran](images/image3.png)

Ouverture du port LDAPS (636) dans le Pare-feu de l'AD

![Capture d'écran](images/image2.png)

## Renforcement de la sécurité des comptes (FGPP)

Puisque les GPO classiques de mot de passe s'appliquent à tout le domaine et risquent de bloquer les comptes de service (comme ton nouveau compte glpi-service), la solution professionnelle demandée par le RSSI est de créer une FGPP (Stratégie de mot de passe affinée). Elle s'applique uniquement aux humains.

### 💻 Étape 1 : Ouvrir le Centre d'administration Active Directory (ADAC)

1. Sur ton serveur SRV-AD, clique sur Outils (en haut à droite du Gestionnaire de serveur).
1. Sélectionne Centre d'administration Active Directory (ADAC).

### 🔍 Étape 2 : Naviguer jusqu'au conteneur de stockage des stratégies

1. Dans la colonne de gauche, clique sur ton domaine JCorp (local).
1. Dans la colonne centrale, double-clique sur le dossier système nommé System.
1. Déscends pour trouver et double-cliquer sur le dossier Password Settings Container (c'est le coffre-fort qui stocke les politiques de mots de passe personnalisées).

![Capture d'écran](images/image4.png)

### ⚙️ Étape 3 : Créer et configurer la stratégie humaine (12 caractères)

1. Dans la colonne de droite (Actions), clique sur Nouveau ──> Paramètres de mot de passe.
1. Remplis la boîte de dialogue avec ces valeurs strictes :

- Nom : MDP
- Prendre le pas (Priorité) : 1 (plus le chiffre est bas, plus la règle est prioritaire sur la politique par défaut).
- Longueur minimale du mot de passe : 12.
- Activer l'historique des mots de passe : 24 (empêche de réutiliser le même mot de passe).
- Complexité : Laisse coché « Le mot de passe doit respecter les exigences de complexité ».

### 👥 Étape 4 : Cibler les utilisateurs humains (et exclure les comptes de service)

Tout en bas de cette même fenêtre, tu as une section intitulée « S'applique directement à ».

1. Clique sur le bouton Ajouter.
1. Ajoute tes groupes de collaborateurs un par un : G_COMPTA, G_DIRECTION, G_IT, G_RH.
1. Cliquez sur OK pour valider.

![Capture d'écran](images/image1.png)
