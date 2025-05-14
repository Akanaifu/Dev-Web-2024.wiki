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

### **1. Gestion des Jeux (`/games`)**

#### **Récupérer la liste des jeux**

- **Méthode** : `GET`
- **Endpoint** : `/games`
- **Description** : Renvoie la liste des sessions de jeux disponibles.
- **Exemple de réponse** :
  ```json
  [
    {
      "id": 1,
      "name": "Game for User1",
      "bet_min": 0.5,
      "bet_max": 100
    },
    {
      "id": 2,
      "name": "Game for User2",
      "bet_min": 1,
      "bet_max": 500
    }
  ]
  ```

#### **Récupérer un jeu spécifique**

- **Méthode** : `GET`
- **Endpoint** : `/games/:id`
- **Description** : Renvoie les détails d’une session de jeu spécifique en fonction de son `id`.
- **Exemple de réponse** :
  ```json
  {
    "id": 1,
    "name": "Game for User1",
    "bet_min": 0.5,
    "bet_max": 100
  }
  ```
- **Erreurs possibles** :
  ```json
  {
    "error": "Jeu non trouvé"
  }
  ```

---

### **2. Authentification (`/auth`)**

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

#### **Récupérer les informations de l'utilisateur connecté**

- **Méthode** : `GET`
- **Endpoint** : `/auth/me`
- **Description** : Renvoie les informations de l'utilisateur connecté.

---

### **3. Gestion des Utilisateurs (`/users`)**

#### **Récupérer la liste des utilisateurs**

- **Méthode** : `GET`
- **Endpoint** : `/users`
- **Description** : Renvoie la liste de tous les utilisateurs.

#### **Récupérer les infos d’un utilisateur**

- **Méthode** : `GET`
- **Endpoint** : `/users/:id`
- **Description** : Renvoie les informations d’un utilisateur spécifique.

#### **Mettre à jour le profil utilisateur**

- **Méthode** : `PUT`
- **Endpoint** : `/users/:id`
- **Description** : Met à jour les informations d’un utilisateur.
- **Paramètres requis** :
  - `username` : Nom d'utilisateur
  - `email` : Adresse e-mail
  - `password` (optionnel) : Nouveau mot de passe

#### **Supprimer un compte utilisateur**

- **Méthode** : `DELETE`
- **Endpoint** : `/users/:id`
- **Description** : Supprime un compte utilisateur.

---

### **4. Machine à sous (`/slots`)**

#### **Lancer un spin et obtenir le résultat**

- **Méthode** : `POST`
- **Endpoint** : `/slots/play`
- **Description** : Lance une partie de machine à sous et renvoie le résultat.

#### **Historique des parties d’un utilisateur**

- **Méthode** : `GET`
- **Endpoint** : `/slots/history/:userId`
- **Description** : Renvoie l’historique des parties d’un utilisateur.

---

### **5. Transactions (`/transactions`)**

#### **Dépôt d’argent sur le compte**

- **Méthode** : `POST`
- **Endpoint** : `/transactions/deposit`
- **Description** : Permet à un utilisateur de déposer de l’argent sur son compte.

#### **Retrait d’argent du compte**

- **Méthode** : `POST`
- **Endpoint** : `/transactions/withdraw`
- **Description** : Permet à un utilisateur de retirer de l’argent de son compte.

#### **Historique des transactions d’un utilisateur**

- **Méthode** : `GET`
- **Endpoint** : `/transactions/:userId`
- **Description** : Renvoie l’historique des transactions d’un utilisateur.

---

## 3. Outils pour le développement et les tests

- **Postman** : Interface graphique pour tester les requêtes HTTP.
- **cURL** : Outil en ligne de commande pour tester les endpoints.
- **Thunder Client** : Extension légère pour Visual Studio Code.
