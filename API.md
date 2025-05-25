# Résumé coaching 5.a

```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée.
"Pour chaque ressource, une section détaille au moins :
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```

## 1. Introduction

L'API du projet a été conçue en respectant les principes REST pour garantir une structure claire et cohérente. Elle permet d'interagir avec les différentes fonctionnalités du site de casino en ligne, telles que la gestion des utilisateurs, des jeux, des transactions.

- **Technologie utilisée** : Node.js avec Express.js
- **Base de données** : MariaDB
- **Format des données** : JSON

---

## 2. Endpoints de l'API

### **1. Authentification et gestion de session (`/auth` et `/auth/register`)**

#### **Inscription d’un utilisateur**

- **Méthode** : `POST`
- **Endpoint** : `/auth/register`
- **Description** : Inscrit un nouvel utilisateur.
- **Paramètres requis** :
  - `username` : Nom d'utilisateur
  - `firstName` : Prénom
  - `lastName` : Nom
  - `email` : Adresse e-mail
  - `password` : Mot de passe

#### **Connexion et obtention d’un token JWT**

- **Méthode** : `POST`
- **Endpoint** : `/auth/login`
- **Description** : Authentifie un utilisateur et renvoie un token JWT.
- **Paramètres requis** :
  - `username` : Nom d'utilisateur ou adresse e-mail
  - `password` : Mot de passe

#### **Déconnexion**

- **Méthode** : `GET`
- **Endpoint** : `/auth/logout`
- **Description** : Déconnecte un utilisateur en invalidant son token.
- **Exemple de réponse** : cookie supprimé

#### **Récupérer les informations de l'utilisateur connecté**

- **Méthode** : `GET`
- **Endpoint** : `/auth/me`
- **Description** : Renvoie les informations de l'utilisateur connecté.
- **Exemple de réponse** :
  ```json
  {
    "username": "user1",
    "id": 1
  }
  ```

#### **Récupérer les informations détaillées de l'utilisateur connecté**

- **Méthode** : `GET`
- **Endpoint** : `/users/info`
- **Description** : Renvoie les informations détaillées de l'utilisateur connecté (nécessite un token).
- **Exemple de réponse** :
  ```json
  {
    "user_id": 1,
    "username": "user1",
    "email": "user1@email.com",
    "solde": 100
  }
  ```

---

### **2. Gestion des Utilisateurs (`/users`)**

#### **Récupérer la liste des utilisateurs**

- **Méthode** : `GET`
- **Endpoint** : `/users`
- **Description** : Renvoie la liste de tous les utilisateurs.
- **Exemple de réponse** :
  ```json
  [
    {
      "user_id": 1,
      "username": "user1",
      "email": "user1@email.com"
    }
    // ...
  ]
  ```

#### **Récupérer les infos d’un utilisateur**

- **Méthode** : `GET`
- **Endpoint** : `/users/:id`
- **Description** : Renvoie les informations d’un utilisateur spécifique.
- **Exemple de réponse** :
  ```json
  {
    "user_id": 1,
    "username": "user1",
    "email": "user1@email.com"
  }
  ```

#### **Mettre à jour le profil utilisateur**

- **Méthode** : `PUT`
- **Endpoint** : `/edit-compte`
- **Description** : Met à jour les informations d’un utilisateur.
- **Paramètres requis** :
  - `userId` : ID utilisateur
  - `username` : Nom d'utilisateur
  - `email` : Adresse e-mail
  - `password` (optionnel) : Nouveau mot de passe

#### **Supprimer un compte utilisateur**

- **Méthode** : `DELETE`
- **Endpoint** : `/users/:id`
- **Description** : Supprime un compte utilisateur.

---

### **3. Statistiques (`/stats`)**

#### **Récupérer toutes les statistiques**

- **Méthode** : `GET`
- **Endpoint** : `/stats`
- **Description** : Renvoie toutes les statistiques.
- **Exemple de réponse** :
  ```json
  [
    {
      "stat_id": 1,
      "user_id": 1,
      "num_games": 10,
      "num_wins": 3,
      "total_bet": 100,
      "total_win": 50
    },
    {
      "stat_id": 2,
      "user_id": 2,
      "num_games": 5,
      "num_wins": 2,
      "total_bet": 40,
      "total_win": 20
    }
  ]
  ```

#### **Récupérer les statistiques d'un utilisateur**

- **Méthode** : `GET`
- **Endpoint** : `/stats/:id`
- **Description** : Renvoie les statistiques d'un utilisateur.
- **Exemple de réponse** :
  ```json
  [
    {
      "stat_id": 1,
      "user_id": 1,
      "num_games": 10,
      "num_wins": 3,
      "total_bet": 100,
      "total_win": 50
    }
  ]
  ```

#### **Récupérer le winrate par jeu pour un utilisateur**

- **Méthode** : `GET`
- **Endpoint** : `/stats/:id/winrate`
- **Description** : Renvoie le winrate par jeu pour un utilisateur.
- **Exemple de réponse** :
  ```json
  [
    {
      "game_name": "Slot Machine",
      "total_wins": 3,
      "total_games": 10,
      "win_rate": "30.00"
    },
    {
      "game_name": "Roulette",
      "total_wins": 2,
      "total_games": 5,
      "win_rate": "40.00"
    }
  ]
  ```

---

### **4. Machine à sous et parties (`/new_game`)**

#### **Ajouter une nouvelle partie (slot)**

- **Méthode** : `POST`
- **Endpoint** : `/new_game/add`
- **Description** : Ajoute une nouvelle partie de machine à sous.
- **Paramètres requis** :
  - `partieId` : ID de la partie
  - `partieJouee` : Booléen indiquant si la partie a été jouée
  - `solde` : Montant misé
  - `combinaison` : Tableau des valeurs des rouleaux (ex: `[1,7,3]`)
  - `joueurId` : ID de l'utilisateur
  - `timestamp` : Date/heure de la partie
  - `partieAffichee` : Booléen indiquant si la partie est affichée

---

### **5. Gestion des mises (`/users/add`)**

#### **Ajouter une mise**

- **Méthode** : `POST`
- **Endpoint** : `/users/add`
- **Description** : Ajoute une mise pour un utilisateur.
- **Paramètres requis** :
  - `joueurId` : ID utilisateur
  - `solde` : Montant misé
  - `gain` : Gain
