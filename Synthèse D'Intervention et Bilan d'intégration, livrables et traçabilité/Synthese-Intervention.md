# Synthese Intervention

> **Projet GSB — JCorp** · Documentation infrastructure système et réseau

## Synthèse D'Intervention

## 1. Diagnostic global et Ordre d'importance des missions

À la demande de la direction, les quatre missions ont été analysées et classées par ordre de priorité stratégique et technique :

1. Priorité 🔴 (Critique) — Mission 2 : Réparation du lecteur réseau Z: Diagnostic : Panne bloquante sur un service existant utilisé par les ressources humaines (RH).
1. Priorité 🟠 (Élevée) — Mission 1 : Intégration de 3 nouveaux collaborateurs (Comptabilité) Diagnostic : Demande planifiée avec une échéance fixe (opérationnels dès lundi matin).
1. Priorité 🟡 (Moyenne) — Mission 3 : Renforcement de la sécurité (GPO Mots de passe & GLPI) Diagnostic : Alignement avec les exigences de sécurité du RSSI (pas de blocage immédiat de la production).
1. Priorité 🟢 (Basse) — Mission 4 : Bilan d'intégration et livrables Diagnostic : Phase finale de traçabilité et de documentation du projet.

## 2. Plan d'action détaillé (Actions et Justifications)

### 🔴 Mission 2 : Diagnostic et réparation du lecteur réseau Z: (Service RH)

- Actions à réaliser :

1. Sur le contrôleur de domaine SRV-AD (192.168.10.10), ouvrir la console de Gestion des stratégies de groupe (gpmc.msc).
1. Modifier la GPO Lecteur-TrueNAS.
1. Naviguer dans Configuration utilisateur -> Préférences -> Paramètres Windows -> Mappages de lecteurs.
1. Faire un clic droit sur le lecteur réseau configuré (\\192.168.10.12\Partage) et changer l'action de "Créer" à "Mettre à jour" (Update).
1. Depuis la console, forcer la mise à jour à distance sur l'OU concernée ou faire un gpupdate /force sur le poste client.

- Justification : L'action "Créer" cherche à concevoir le lecteur uniquement s'il n'existe pas. Si une session s'est mal déconnectée ou si le lecteur est déjà présent, la GPO plante et renvoie une erreur. Le mode "Mettre à jour" vérifie l'état, nettoie et recrée proprement la connexion vers le stockage TrueNAS à chaque ouverture de session, résolvant définitivement le bug sans aucune action manuelle sur les postes de travail.

### 🟠 Mission 1 : Intégration des 3 nouveaux collaborateurs de la Comptabilité

- Actions à réaliser :

1. Sur SRV-AD, ouvrir la console Utilisateurs et ordinateurs Active Directory.
1. Aller dans l'Unité d'Organisation (OU) Comptabilité, faire un clic droit -> Nouveau -> Utilisateur pour créer les 3 comptes.
1. Faire un clic droit sur les comptes créés -> Ajouter à un groupe et renseigner le groupe de sécurité G_COMPTA.

- Justification : En créant les comptes directement dans l'OU Comptabilité et en les liant au groupe G_COMPTA, les utilisateurs vont hériter automatiquement de l'arborescence technique existante. Dès lundi, lors de leur première connexion sur le poste client, leur lecteur réseau Z: (TrueNAS) sera mappé automatiquement par GPO, leur fond d'écran métier s'appliquera, et ils pourront se connecter à GLPI grâce à la liaison LDAP qui synchronise les comptes en tâche de fond.

### 🟡 Mission 3 : Renforcement de la sécurité des comptes et de GLPI

- Actions à réaliser (Volet Mots de passe) :

1. Sur SRV-AD, ouvrir le Centre d'administration Active Directory (ADAC).
1. Créer une Stratégie de mot de passe affinée (FGPP — Fine-Grained Password Policy).
1. Configurer la longueur minimale à 12 caractères et l'appliquer spécifiquement aux groupes d'utilisateurs humains, en excluant les comptes de service internes.

- Actions à réaliser (Volet GLPI / LDAP) :

1. Sur SRV-AD (Étape manquante) : Ouvrir la console Utilisateurs et ordinateurs Active Directory.
1. Dans le conteneur Users, créer un nouvel utilisateur nommé glpi-service.

- Note de sécurité : Laisse-le comme un simple utilisateur standard, il n'a pas besoin d'être administrateur du domaine pour lire l'annuaire. Cocher la case « Le mot de passe n'expire jamais ».

1. Sur le navigateur : Se connecter sur l'interface d'administration de GLPI via [http://192.168.10.10/glpi](http://192.168.10.10/glpi).
1. Aller dans Configuration ──> Authentification ──> Annuaires LDAP.
1. Modifier le champ DN du compte : remplacer le compte Administrateur global par ton nouveau compte de lecture dédiée : CN=glpi-service,CN=Users,DC=JCorp,DC=local
1. Saisir le mot de passe associé au compte glpi-service et cliquer sur Enregistrer puis Tester.

- Actions à réaliser (Passage au LDAPS) :

Le LDAPS (LDAP over SSL/TLS) permet de chiffrer de bout en bout le canal de communication entre ton serveur Web GLPI et tes contrôleurs de domaine (SRV-AD et SRV-AD02).

- Le changement de port : On abandonne le port public non sécurisé 389 pour basculer sur le port sécurisé TCP 636.
- Mise en place concrète :

1. Installer le rôle Services de certificats Active Directory (AD CS) sur SRV-AD pour générer un certificat SSL/TLS valide.
1. Modifier la règle de trafic entrant dans le pare-feu de SRV-AD pour autoriser le port TCP 636 (et fermer le port 389).
1. Dans l'interface de GLPI (Configuration -> Authentification -> Annuaires LDAP), modifier la configuration existante :

- Changer le port par : 636.
- Activer le chiffrement en ajoutant le préfixe ldaps:// devant l'IP du serveur (ldaps://192.168.10.10).

- Justification : Une GPO de mot de passe classique s'applique à toute la racine du domaine et impacte indistinctement les humains et les machines. Utiliser une stratégie FGPP permet de durcir la sécurité des utilisateurs selon les exigences du RSSI sans bloquer les comptes de service de l'infrastructure, qui tolèrent mal les changements de complexité. Côté GLPI, utiliser un compte de liaison LDAP aux droits limités (et non l'Administrateur du domaine) garantit qu'une éventuelle faille sur le serveur web ne permettra pas à un attaquant de prendre le contrôle total de l'Active Directory.

### 🟢 Mission 4 : Bilan d'intégration, livrables et traçabilité

- Actions à réaliser :

1. Générer et compiler les rapports de réussite de l'infrastructure (le statut au vert du rafraîchissement des GPO à distance, la réplication à 0 erreur du serveur secondaire SRV-AD02).
1. Mettre à jour le schéma de l'architecture réseau logique (LAN 192.168.10.0/24) intégrant les deux contrôleurs de domaine.
1. Rédiger la fiche de procédure finale pour la traçabilité des modifications apportées.

- Justification : Cette documentation constitue la preuve d'audit obligatoire exigée par la DSI. Elle garantit la continuité de l'administration du parc informatique, formalise la recette des services (AD, TrueNAS, GLPI) et assure qu'un autre technicien pourra intervenir sur le réseau de manière autonome.

## Bilan d'intégration, livrables et traçabilité

Ce document constitue le bilan final de l'intervention réalisée sur l'infrastructure GSB (JCorp.local). Il valide l'intégration des nouveaux services, formalise la documentation technique produite pour assurer la traçabilité des modifications, et fournit le récapitulatif des objets Active Directory et des GPO impactés.

## 1. Synthèse de l'Intégration des Missions

L'infrastructure a été mise en conformité avec les exigences de la direction et du RSSI :

Rétablissement du Service RH : Le dysfonctionnement du lecteur réseau Z: a été résolu de manière pérenne en modifiant la GPO Lecteur-TrueNAS et ajout de la synchronisation NTP.

Accueil des Nouveaux Collaborateurs : Trois nouveaux comptes pour le service Comptabilité ont été intégrés dans l'annuaire AD et sont immédiatement opérationnels, héritant automatiquement de toutes les ressources nécessaires via les GPO.

Sécurisation du Domaine et de GLPI : La politique de mots de passe a été renforcée pour les utilisateurs sans impact sur les services internes, et la liaison LDAPS de GLPI a été sécurisée en utilisant un compte aux privilèges restreints.

## 2. Tableau Récapitulatif des Objets AD et GPO Concernés et autres

En réponse à la demande de traçabilité, voici le bilan des objets Active Directory (Utilisateurs, Groupes, OUs) et des Objets de Stratégie de Groupe (GPO) créés, modifiés ou utilisés au cours de cette intervention, ou autres :

| Type d'Objet | Nom de l'Objet | Mission(s) | Action Réalisée | Impact / Usage Technique |
| --- | --- | --- | --- | --- |
| OU AD | Comptabilité | M1 | Utilisée | Unité d'Organisation d'accueil des 3 nouveaux collaborateurs pour héritage automatique des GPO métier[Mission 1](https://docs.google.com/document/d/1IUBBhZ4dzBb5YznrGa8JpnZy24XHtUpApPPtZnn2OPw/edit?usp=sharing). |
| Utilisateur AD | [lforissier] (Lucas Forissier) | M1 | Créé | Nouveau compte utilisateur opérationnel dès lundi matin[Mission 1](https://docs.google.com/document/d/1IUBBhZ4dzBb5YznrGa8JpnZy24XHtUpApPPtZnn2OPw/edit?usp=sharing). |
| Utilisateur AD | [lleger] (Lisa Leger) | M1 | Créé | Nouveau compte utilisateur opérationnel dès lundi matin[Mission 1](https://docs.google.com/document/d/1IUBBhZ4dzBb5YznrGa8JpnZy24XHtUpApPPtZnn2OPw/edit?usp=sharing). |
| Utilisateur AD | [iduchere] (Ivone Duchere) | M1 | Créé | Nouveau compte utilisateur opérationnel dès lundi matin[Mission 1](https://docs.google.com/document/d/1IUBBhZ4dzBb5YznrGa8JpnZy24XHtUpApPPtZnn2OPw/edit?usp=sharing). |
| Utilisateur AD | glpi-service | M3 | Créé | Compte de service dédié à la liaison LDAP sécurisée, utilisé dans [http://192.168.10.10/glpi](http://192.168.10.10/glpi)[Mission 3](https://docs.google.com/document/d/1uI0OWjtSDZ0zHIEaULf2zeYKlDRie7CdyooFrBdJhRI/edit?usp=sharing). |
| Groupe AD | G_COMPTA | M1 | Modifié | Ajout des 3 nouveaux collaborateurs comme membres pour droits d'accès:[Mission 1](https://docs.google.com/document/d/1IUBBhZ4dzBb5YznrGa8JpnZy24XHtUpApPPtZnn2OPw/edit?usp=sharing). |
| AD FGPP | [MDP] | M3 | Créée | Stratégie de mots de passe affinée (Fine-Grained Password Policy) de 12 caractères minimum, appliquée aux utilisateurs humains[Mission 3](https://docs.google.com/document/d/1uI0OWjtSDZ0zHIEaULf2zeYKlDRie7CdyooFrBdJhRI/edit?usp=sharing). |
| GPO | Lecteur-TrueNAS | M2 | Modifiée | Action changée de "Créer" à "Mettre à jour" pour corriger le bug de mappage du lecteur Z: RH[Mission 2](https://docs.google.com/document/d/1-WnXkIbl9dyoiYUi-0T5-5NMYPB1JNSC6z6jYY-9D1Y/edit?usp=sharing). |
| GPO | Default Domain Policy | M3 | Utilisée | Stratégie existante de mots de passe, concernée indirectement par la mise en place de la FGPP.[Mission 3](https://docs.google.com/document/d/1uI0OWjtSDZ0zHIEaULf2zeYKlDRie7CdyooFrBdJhRI/edit?usp=sharing) |

## 3. Livrables et Traçabilité (Documentation Technique)

Pour assurer la traçabilité complète de l'intervention, une documentation technique détaillée a été produite pour chaque mission. Ces documents valident les choix techniques, décrivent les procédures réalisées et incluent les cahiers de recette (captures d'écrans des tests réussis) pour l'audit.

### Liste des Documents de Référence :

- Documentation Mission 1 : Intégration des nouveaux collaborateurs de la Comptabilité.
👉 lien vers votre document : [Mission 1](https://docs.google.com/document/d/1IUBBhZ4dzBb5YznrGa8JpnZy24XHtUpApPPtZnn2OPw/edit?usp=sharing)
- Documentation Mission 2 : Diagnostic et réparation du lecteur réseau Z: (Service RH) avec ajout de la synchronisation NTP.
👉 lien vers votre document : [Mission 2](https://docs.google.com/document/d/1-WnXkIbl9dyoiYUi-0T5-5NMYPB1JNSC6z6jYY-9D1Y/edit?usp=sharing)
- Documentation Mission 3 : Renforcement de la politique de sécurité des comptes et du portail GLPI.
👉 lien vers votre document : [Mission 3](https://docs.google.com/document/d/1uI0OWjtSDZ0zHIEaULf2zeYKlDRie7CdyooFrBdJhRI/edit?usp=sharing)
- Documentation Mission 4 : Bilan final d'intégration et cahier de recette global.
👉 Ce document lui-même
