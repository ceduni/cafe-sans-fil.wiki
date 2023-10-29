# Exigences

Ce document présente la liste des exigences du projet.

## Glossaires

### Général:

- **UdeM**: Acronyme pour l'Université de Montréal.
- **Membre**: Tout individu ayant accès à l'application, pouvant être un étudiant, employé, professeur, chercheur, etc.

### Rôles:

- 🟠 **Public**: Tous les utilisateurs, y compris ceux qui ne sont pas connectés ou enregistrés.
- 🔵 **Membre (ou Client)**: Rôle de base dans l'application qui permet à un utilisateur d'accéder au menu et de passer des commandes.
- 🟢 **Staff (ou Bénévole)**: Personnes travaillant au café. Ils peuvent traiter des commandes, modifier le menu, et gérer l'inventaire.
- 🔴 **Admin**: Superviseur ou manager du café. Il est en charge de la gestion globale du café, y compris la supervision des bénévoles, la gestion du menu et l'inventaire, et assurant le bon déroulement des opérations quotidiennes.

### Application:

- **Backend**: Partie de l'application qui fonctionne en arrière-plan. Gère la logique métier, les bases de données, et la sécurité de l'application.
- **Frontend**: Interface utilisateur de l'application. C'est ce que l'utilisateur voit et avec quoi il interagit directement.
- **SPA (Single Page Application)**: Une application ou un site web qui interagit avec l'utilisateur en réécrivant dynamiquement la page actuelle, au lieu de charger entièrement de nouvelles pages à partir du serveur.

### Base de données:

- **MongoDB**: Une base de données NoSQL orientée documents, classée parmi les bases de données dites "NoSQL". Elle s'écarte du modèle traditionnel de stockage de données relationnelles en lignes et colonnes.

### API:

- **API (Interface de Programmation d'Applications)**: Un ensemble de fonctions et de procédures permettant la création d'applications qui accèdent aux fonctionnalités ou aux données d'une application ou d'un autre service.
- **FastAPI**: Un framework moderne, rapide (haute performance), de construction d'API avec Python 3.6+ basé sur les types standard.

### Exigences:

- **Exigences fonctionnelles**: Définitions précises des fonctionnalités que le système doit fournir.
- **Exigences non fonctionnelles**: Exigences concernant les performances, la sécurité, la disponibilité, etc., du système.

### Autres:

- **Flux**: Flux de données ou processus dans le système.
- **Token**: Chaîne représentant une session utilisateur.
- **Présentation des cafés**: Affichage des différents cafés.
- **Recherche**: Fonctionnalité permettant aux utilisateurs de rechercher des cafés.
- **Menu des cafés**: Articles proposés par les cafés.
- **Passation de commandes**: Processus par lequel les commandes sont passées dans le système.
- **Traitement des commandes (Staff)**: Comment le personnel traite ou gère les commandes.
- **Rapports (Admins and Staff)**: Rapports fournissant des informations et des statistiques sur les ventes, les commandes, et d'autres données pertinentes.


## Exigences fonctionnelles

Ci-dessous nous dressons la liste des fonctionnalités de l'application regroupées par niveau d'accès.

### Niveau d'accès

- 🟠 [_Public_](#fonctionnalités-publiques-🟠-public): Fonctionnalités accessibles à tout utilisateur de l'application, c.-à-d., toute personne pouvant s'y rendre
- 🔵 [_Client_](#fonctionnalités-client-🔵-client): Fonctionnalités accessibles aux clients des cafés, c.-à-d., toute personne possédant un compte à l'Université de Montréal
- 🟢 [_Bénévole_](#fonctionnalités-administratives-🟢-bénévole): Fonctionnalités accessibles à tout étudiant agissant comme bénévole d'un café
- 🔴 [_Admin_](#fonctionnalités-administratives-🔴-admin): Fonctionnalités accessibles à tout étudiant agissant comme administrateur d'un café

### Fonctionnalités globales 🟠

#### Connexion

- Créer un compte
  - Nécessite un matricule et une adresse courriel de l'UdeM
- Se connecter
  - Avec son matricule ou son adresse courriel
- Se déconnecter

#### Recherche

- Chercher un café par nom ou par item
- Afficher la liste des cafés
  - Nom du café
  - Ouvert/Fermé
  - Proximité
- Filtrer la liste des cafés
  - Ouvert/Fermé (horaires)
  - Mode de paiement
  - Type d'items du menu disponibles

#### Café et menu

- Afficher les informations d'un café
  - Nom du café
  - Description détaillée
  - Photo du café
  - Horaires d'ouverture et de fermeture
  - Moyens de paiement acceptés (avec minimum si applicable)
- Accéder au menu d'un café
  - Lister les items du menu
  - Filtrer le menu par type d'item
  - Filtrer le menu par item disponible
- Afficher le détail d'un item du menu:
  - nom
  - description
  - prix
  - photo
  - vegan
  - ...

### Fonctionnalités client 🔵 _Client_

#### Passer une commande

- Réserver un item pour ramassage dans un café (délai de 1 heure max)
  - Ajout d'articles à un panier.
  - Visualisation du total de la commande.
  - Finalisation et passation de la commande.
- Voir l'historique des commandes pour chaque membre

### Fonctionnalités administratives 🟢 _Bénévole_

#### Traitement des commandes

- Afficher les commandes à traiter.
- Modifier le statut d'une commande
  - Commande complétée
  - Commande annulée

### Fonctionnalités administratives 🔴 _Admin_

#### Café et Menu

- Ajouter, modifier ou supprimer un élément du menu
- Ajouter, modifier ou supprimer un bénévole
- Modifier le rôle d'un utilisateur

#### Rapports

- Générer des rapports sur les ventes journalières, hebdomadaires, et mensuelles.
- Afficher les items les plus vendus et les moins vendus

## Exigences non fonctionnelles

### Performance

L'application web doit être réactive et l'API doit répondre rapidement.

### Sécurité

Les données des utilisateurs doivent être stockées en toute sécurité.
L'application doit également empêcher tout accès non autorisé et protéger
contre d'éventuelles vulnérabilités.

### Scalabilité

Bien que l'application soit initialement destinée à l'UdeM, elle doit être conçue de manière à pouvoir gérer une augmentation du nombre
d'utilisateurs.

### Disponibilité

L'application doit être disponible aussi souvent que possible, avec un
minimum de temps d'arrêt.

### Accessibilité

L'application doit être utilisable par le plus grand nombre, y compris les personnes ayant des handicaps. Cela pourrait impliquer des ajustements pour les lecteurs d'écran ou des options pour augmenter la taille du texte, par exemple.

### Utilisabilité

L'interface doit être intuitive, facile à utiliser, esthétiquement plaisante, et adaptée aux différents formats d'écrans, notamment les tablettes et les smartphones.

### Compatibilité

L'application web doit être compatible avec différents navigateurs. Elle doit également être prête à supporter du multilingue à l'avenir.

### Extensibilité

Il doit être facile d'ajouter de nouvelles fonctionnalités ou d'améliorer les fonctionnalités existantes à l'avenir.

### Maintenabilité

Le code de l'application doit être bien documenté, structuré, et facile à
maintenir. Il doit être conçu en utilisant des technologies
largement reconnues, afin que d'autres développeurs puissent facilement reprendre le projet dans le futur.

### Résilience

L'application doit être capable de gérer et de récupérer des erreurs
