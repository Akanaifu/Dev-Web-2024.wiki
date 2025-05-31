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

### **Récupérer les paris d’un utilisateur avec les gains calculés**
- **Méthode** : GET
- **Endpoint** : /stats/bets/:userId
- **Description** : Renvoie la liste des paris effectués par un utilisateur, avec calcul des gains pour chaque pari. La date de création du compte utilisateur est incluse séparément.

**Exemple de réponse** :

```json
[
  {
    "bets": [
      {
        "amount": 10,
        "bet_status": "win",
        "combinaison": "[7,7,7]",
        "timestamp": "2025-05-30T10:00:00.000Z",
        "gain": 990
      },
      {
        "amount": 5,
        "bet_status": "lose",
        "combinaison": "[2,3,4]",
        "timestamp": "2025-05-30T10:05:00.000Z",
        "gain": -5
      }
    ],
    "created_at": "2025-05-25T14:22:16.000Z"
  }
]
```
### **Mettre à jour les statistiques roulette d’un utilisateur**
- **Méthode** : POST
- **Endpoint** : /stats/update-roulette-stats
- **Description** : Met à jour les statistiques de roulette pour l’utilisateur du jour en cours (si une ligne existe, elle est mise à jour ; sinon, elle est créée). Le résultat dépend du payout.

**Exemple de requête** :

```json

{
  "userId": 1,
  "payout": 100,
  "betTotal": 20
}
```
**Exemple de réponse** :

```json

{
  "success": true,
  "message": "Statistiques mises à jour avec succès",
  "game_played": 1,
  "game_won": 1,
  "payout": 100
}
```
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
---

### **6. Jeu de Roulette (`/roulette-net`)**

#### **Récupérer la configuration du plateau de roulette**

- **Méthode** : `GET`
- **Endpoint** : `/roulette-net-prepareBettingBoard/betting-board`
- **Description** : Retourne la configuration complète du plateau de roulette avec tous les types de mises possibles et leurs cotes respectives.
- **Paramètres requis** : Aucun
- **Exemple de requête** :
  ```bash
  curl -X GET http://localhost:3000/roulette-net-prepareBettingBoard/betting-board \
    -H "Content-Type: application/json"
  ```
- **Exemple de réponse** :
  ```json
  {
    "outsideBets": [
      {
        "label": "1 à 18",
        "numbers": [1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18],
        "type": "outside_low",
        "odds": 2
      },
      {
        "label": "19 à 36",
        "numbers": [19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36],
        "type": "outside_high",
        "odds": 2
      }
    ],
    "numberBoardRows": [
      [
        {"label": "1", "numbers": [1], "type": "inside_whole", "odds": 36},
        {"label": "2", "numbers": [2], "type": "inside_whole", "odds": 36},
        {"label": "3", "numbers": [3], "type": "inside_whole", "odds": 36}
      ]
      // ... autres lignes
    ],
    "zeroCell": {"label": "0", "numbers": [0], "type": "zero", "odds": 36},
    "columnBets": [
      {
        "label": "2 à 1",
        "numbers": [3,6,9,12,15,18,21,24,27,30,33,36],
        "type": "outside_column",
        "odds": 3
      }
      // ... autres colonnes
    ],
    "dozenBets": [
      {
        "label": "1 à 12",
        "numbers": [1,2,3,4,5,6,7,8,9,10,11,12],
        "type": "outside_dozen",
        "odds": 3
      }
      // ... autres douzaines
    ],
    "evenOddRedBlack": [
      {
        "label": "EVEN",
        "numbers": [2,4,6,8,10,12,14,16,18,20,22,24,26,28,30,32,34,36],
        "type": "outside_oerb",
        "odds": 2
      },
      {
        "label": "RED",
        "numbers": [1,3,5,7,9,12,14,16,18,19,21,23,25,27,30,32,34,36],
        "type": "outside_oerb",
        "odds": 2
      }
      // ... autres chances simples
    ],
    "splitBets": [
      {
        "label": "1-2",
        "numbers": [1,2],
        "type": "split",
        "odds": 18
      }
      // ... autres splits
    ],
    "cornerBets": [
      {
        "label": "1,2,4,5",
        "numbers": [1,2,4,5],
        "type": "corner",
        "odds": 9
      }
      // ... autres carrés
    ],
    "streetBets": [
      {
        "label": "1,2,3",
        "numbers": [1,2,3],
        "type": "street",
        "odds": 12
      }
      // ... autres transversales
    ],
    "doubleStreetBets": [
      {
        "label": "1,2,3,4,5,6",
        "numbers": [1,2,3,4,5,6],
        "type": "double_street",
        "odds": 6
      }
      // ... autres sixains
    ]
  }
  ```

#### **Lancer la roulette**

- **Méthode** : `POST`
- **Endpoint** : `/roulette-net/spin`
- **Description** : Génère un numéro aléatoire de roulette (0-36) et détermine sa couleur selon les règles de la roulette européenne.
- **Paramètres requis** : Aucun
- **Exemple de requête** :
  ```bash
  curl -X POST http://localhost:3000/roulette-net/spin \
    -H "Content-Type: application/json"
  ```
- **Exemple de réponse** :
  ```json
  {
    "number": 17,
    "color": "black"
  }
  ```

#### **Calculer les gains d'un spin**

- **Méthode** : `POST`
- **Endpoint** : `/roulette-net/win`
- **Description** : Calcule les gains ou pertes basés sur le numéro gagnant et les mises placées. Met à jour automatiquement le solde en base de données et les statistiques.
- **Paramètres requis** :
  - `winningSpin` : Numéro gagnant (0-36)
  - `bets` : Tableau des mises placées
  - `solde` : Solde actuel du frontend (utilisé pour vérification)
  - `userId` : ID de l'utilisateur

#### **Structure d'une mise (bet object)** :
```json
{
  "numbers": "17,18,20,21", // Numéros couverts par la mise
  "amt": 10,                // Montant misé
  "odds": 8.5,             // Cote de la mise
  "label": "Carré",        // Label optionnel pour les mises spéciales
  "type": "inside_corner"  // Type de mise
}
```

#### **Types de mises supportées** :
- **Mises intérieures** : Plein (36:1), Cheval (17:1), Transversale (11:1), Carré (8:1), Sizain (5:1)
- **Mises extérieures** : Rouge/Noir (1:1), Pair/Impair (1:1), 1-18/19-36 (1:1), Douzaines (2:1), Colonnes (2:1)

- **Exemple de requête** :
  ```bash
  curl -X POST http://localhost:3000/roulette-net/win \
    -H "Content-Type: application/json" \
    -d '{
      "winningSpin": 17,
      "userId": 1,
      "solde": 100,
      "bets": [
        {
          "numbers": "17",
          "amt": 10,
          "odds": 36,
          "label": "Plein 17",
          "type": "inside_straight"
        },
        {
          "numbers": "1,3,5,7,9,12,14,16,18,19,21,23,25,27,30,32,34,36",
          "amt": 5,
          "odds": 2,
          "label": "RED",
          "type": "outside_color"
        }
      ]
    }'
  ```

- **Exemple de réponse** :
  ```json
  {
    "winValue": 355,     // Total des gains bruts
    "payout": 340,       // Gain net (gains - pertes)
    "newsolde": 440,     // Nouveau solde après application
    "betTotal": 15       // Total des mises placées
  }
  ```

#### **Test de mise à jour du solde**

- **Méthode** : `POST`
- **Endpoint** : `/roulette-net/test-update`
- **Description** : Endpoint de diagnostic pour tester directement les mises à jour de solde sans la complexité du jeu de roulette.
- **Paramètres requis** :
  - `userId` : ID de l'utilisateur
  - `newSolde` : Nouveau montant du solde

- **Exemple de requête** :
  ```bash
  curl -X POST http://localhost:3000/roulette-net/test-update \
    -H "Content-Type: application/json" \
    -d '{
      "userId": 1,
      "newSolde": 200
    }'
  ```

- **Exemple de réponse** :
  ```json
  {
    "success": true,
    "soldeBefore": 150,
    "soldeExpected": 200,
    "soldeFinal": 200,
    "status": "OK"
  }
  ```

---

### **7. Mise à jour du solde (`/update_solde`)**

#### **Mettre à jour le solde utilisateur**

- **Méthode** : `POST`
- **Endpoint** : `/update_solde/update`
- **Description** : Met à jour le solde d'un utilisateur de manière sécurisée avec authentification par token.
- **Authentification** : Token JWT requis
- **Paramètres requis** :
  - `newSolde` : Nouveau montant du solde

- **Exemple de requête** :
  ```bash
  curl -X POST http://localhost:3000/update_solde/update \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer YOUR_JWT_TOKEN" \
    -d '{
      "newSolde": 150.50
    }'
  ```

- **Exemple de réponse** :
  ```json
  {
    "success": true,
    "message": "Solde mis à jour avec succès"
  }
  ```

### 8. Gestion des avatars (`/avatar`)

#### Uploader ou mettre à jour l’avatar d’un utilisateur

- **Méthode** : `POST`
- **Endpoint** : `/avatar/upload-avatar`
- **Description** : Permet à un utilisateur d’uploader ou de mettre à jour son avatar. L’image est redimensionnée (128x128), scannée (antivirus) et enregistrée côté serveur.
- **Paramètres requis (form-data)** :
  - `avatar` : Fichier image (PNG/JPG)
  - `userId` : ID de l’utilisateur

- **Exemple de requête (avec curl)** :
  ```bash
  curl -X POST http://localhost:3000/avatar/upload-avatar \
    -F "avatar=@/chemin/vers/mon-avatar.png" \
    -F "userId=1"


- **Exemple de réponse** : 

  ```json
  {
    "message": "Avatar uploaded and updated successfully"
  }
  ```

#### Récupérer l’avatar d’un utilisateur

- **Méthode** : `GET`
- **Endpoint** : `/avatar/:id`
- **Description** : Récupère l’avatar de l’utilisateur correspondant à l’ID. Si aucun avatar n’existe, retourne un avatar par défaut.

- **Exemple de requête** :
  ```bash
  curl -X GET http://localhost:3000/avatar/1 --output avatar.png

- **Exemple de réponse** : 
  
  image par défaut :   
  ![default](https://github.com/user-attachments/assets/b95ccab7-d1f9-4121-af1f-595d8436b338)
