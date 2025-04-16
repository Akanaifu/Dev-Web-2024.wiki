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

## 1. Choix de conception pour l'API
L'API a été conçue en respectant les principes REST, avec des ressources bien définies et des conventions de nommage cohérentes. 

- **Technologie utilisée** : Node.js avec Express.js
- **Base de données** : MariaDB
- **Format des données** : JSON

La documentation complète est disponible sur le Wiki du projet.

---

## 2. Documentation de l'API

### **Gestion des Jeux (`/games`)**

#### **Description de la ressource**
Cette ressource représente les jeux disponibles dans le casino en ligne.

---

#### **Endpoints associés**

##### **Récupérer la liste des jeux**
```http
GET /games
```
**Description** : Renvoie la liste des jeux disponibles.

**Exemple de réponse :**
```json
[
  {
    "id": 1,
    "name": "Machine à sous",
    "type": "slots",
    "minBet": 0.5,
    "maxBet": 100
  },
  {
    "id": 2,
    "name": "Menteur",
    "type": "card",
    "minBet": 1,
    "maxBet": 500
  }
]
```

---

##### **Récupérer un jeu spécifique**
```http
GET /games/:id
```
**Description** : Renvoie les détails d’un jeu spécifique en fonction de son `id`.

**Exemple de réponse :**
```json
{
  "id": 1,
  "name": "Machine à sous",
  "type": "slots",
  "minBet": 0.5,
  "maxBet": 100
}
```

**Erreurs possibles :**
```json
{
  "error": "Jeu non trouvé"
}
```

---

### **Authentification (`/auth`)**

**Endpoints associés**

**Inscription d’un utilisateur**

```http
POST /auth/register
```

**Description :** Inscrit un nouvel utilisateur.

**Connexion et obtention d’un token JWT**

```http
POST /auth/login
```

**Description :** Authentifie un utilisateur et renvoie un token JWT.

**Déconnexion**

```http
POST /auth/logout
```

**Description :** Déconnecte un utilisateur (si gestion côté serveur).

---

### **Utilisateurs (`/users`)**

**Récupérer les infos d’un utilisateur**

```http
GET /users/:id
```

**Mettre à jour le profil utilisateur**

```http
PUT /users/:id
```

**Supprimer un compte utilisateur**

```http
DELETE /users/:id
```

---

### **Machine à sous (`/slots`)**

**Lancer un spin et obtenir le résultat**

```http
POST /slots/play
```

**Historique des parties d’un utilisateur**

```http
GET /slots/history/:userId
```

---

### **Transactions (`/transactions`)**

**Dépôt d’argent sur le compte**

```http
POST /transactions/deposit
```

**Retrait d’argent du compte**

```http
POST /transactions/withdraw
```

**Historique des transactions d’un utilisateur**

```http
GET /transactions/:userId
```

---

## 3. Outils utilisés pour développer et tester l'API

- **Développement** : Node.js avec Express.js
- **Base de données** : MariaDB
- **Tests API** :
  - **Postman** : Interface pour tester les requêtes HTTP
  - **cURL** : Test des endpoints en ligne de commande
  - **Thunder Client (VS Code)** : Alternative légère à Postman

