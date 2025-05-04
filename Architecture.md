# Résumé coaching 3

```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

Le backend est organisé de manière modulaire pour faciliter la maintenance et l'évolution du projet. Voici la structure des fichiers et dossiers :

```
backend/
├── package.json          # Fichier de configuration des dépendances Node.js
├── server.js             # Point d'entrée principal du serveur
├── websocket.js          # Gestion des websockets pour les fonctionnalités en temps réel
├── config/               # Configuration du projet
│   └── dbConfig.js       # Configuration de la base de données
├── db/                   # Scripts liés à la base de données
│   └── config/           # Configuration spécifique à la base de données
├── middlewares/          # Middlewares pour la gestion des requêtes
│   └── auth.js           # Middleware pour l'authentification
├── routes/               # Définition des routes de l'API
│   ├── bets.js           # Routes pour la gestion des paris
│   ├── data.js           # Routes pour la gestion des données générales
│   ├── games.js          # Routes pour la gestion des jeux
│   ├── new_game.js       # Routes pour la création de nouveaux jeux
│   ├── sessions.js       # Routes pour la gestion des sessions
│   ├── stats.js          # Routes pour les statistiques
│   ├── transactions.js   # Routes pour la gestion des transactions
│   └── users.js          # Routes pour la gestion des utilisateurs
├── test_login/           # Tests pour la fonctionnalité de connexion
```

### Description des principaux fichiers et dossiers :

- **`server.js`** : Initialise le serveur Express et configure les middlewares, les routes et la connexion à la base de données.
- **`websocket.js`** : Implémente la logique des websockets pour gérer les communications en temps réel, comme les salons de discussion ou les mises à jour en direct.
- **`config/`** : Contient les fichiers de configuration, notamment pour la base de données (ex. `dbConfig.js`).
- **`middlewares/`** : Regroupe les middlewares, comme `auth.js`, qui gère l'authentification des utilisateurs.
- **`routes/`** : Chaque fichier correspond à un ensemble de routes spécifiques, par exemple :
  - `games.js` pour les endpoints liés aux jeux.
  - `transactions.js` pour les endpoints de gestion des dépôts et retraits.
- **`db/`** : Contient les scripts et configurations liés à la base de données.
- **`test_login/`** : Répertoire dédié aux tests de la fonctionnalité de connexion.

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

![image](https://github.com/user-attachments/assets/9d4520fc-4ddb-4c98-8ce4-71d359b37172)
09/04/2025

Pour la table User, un user peut faire 0 ou n paris comme 0 ou n transactions.

Les transactions peuvent être détenus par 1 et 1 seul user.

Un pari peut se trouver dans 1 et un seul jeu/partie.

Un jeu/partie peut avoir 0 ou n paris.

![image](https://github.com/user-attachments/assets/e7f03045-aad2-4575-96ad-37c9d6b1e905)

11/04/2025

![image](https://github.com/user-attachments/assets/1575cb06-68fb-43ff-9f9e-d442d420adc1)

17/04/2025

![alt text](image.png)
(schéma entité - association)
![alt text](image-1.png)
(schéma normalisé)

19/04/2025

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

Voici un résumé du fonctionnement général :

1. **Frontend (Angular)** :

   - Le frontend est responsable de l'interface utilisateur et de l'interaction avec les utilisateurs.
   - Il communique avec le backend via des appels API REST pour récupérer ou envoyer des données.
   - Les composants Angular gèrent les différentes pages et fonctionnalités, comme les jeux, les statistiques, et le chat en temps réel.

2. **Backend (Node.js)** :

   - Le backend gère les requêtes des utilisateurs, et la communication avec la base de données.
   - Il expose des endpoints API pour permettre au frontend d'interagir avec les données.
   - Les websockets sont utilisés pour les fonctionnalités en temps réel, comme les mises à jour du chat ou des jeux.

3. **Base de données** :

   - La base de données stocke toutes les informations nécessaires, comme les utilisateurs, les paris, les transactions, et les jeux.
   - Is s'agit d'une base de données relationnes afin de lier les différentes tables (ex. un utilisateur peut avoir plusieurs paris ou transactions).

4. **Communication en temps réel** :

   - Les websockets permettent une communication bidirectionnelle entre le frontend et le backend, assurant des mises à jour instantanées pour des fonctionnalités comme le chat ou les jeux interactifs.

Ce résumé donne une vue d'ensemble du fonctionnement de l'application, mettant en avant l'intégration des différentes couches

# 3. Frontend

## 3.1 Organisation du code

Le frontend est développé avec Angular et suit une structure modulaire pour garantir la maintenabilité et l'évolutivité du projet. Voici la hiérarchie des fichiers et dossiers principaux :

### Description des principaux fichiers et dossiers :

- **`angular.json`** : Contient la configuration principale du projet Angular, comme les chemins des fichiers et les options de compilation.
- **`src/app/`** : Regroupe les composants, services et modules Angular. Par exemple :
  - `app.component.ts` : Composant racine de l'application.
  - `app.config.ts` : Fichier de configuration pour les paramètres globaux de l'application.
- **`src/environments/`** : Contient les fichiers de configuration pour différents environnements (développement, production, etc.).
- **`public/`** : Dossier contenant les images et sons nécessaires au site web

```
frontend/
├── .editorconfig          # Configuration des règles de formatage du code
├── .gitignore             # Fichiers et dossiers à ignorer par Git
├── angular.json           # Configuration principale du projet Angular
├── package.json           # Fichier de configuration des dépendances Node.js
├── tsconfig.json          # Configuration TypeScript globale
├── tsconfig.app.json      # Configuration TypeScript spécifique à l'application
├── tsconfig.spec.json     # Configuration TypeScript pour les tests
├── public/                # Fichiers publics accessibles directement
│   ├── favicon.ico        # Icône du site
│   └── audio/             # Ressources audio
│       └── message-tone.mp3
│   └── images/            # Ressources d'images
├── src/                   # Code source principal
│   ├── index.html         # Fichier HTML principal
│   ├── main.ts            # Point d'entrée principal de l'application Angular
│   ├── styles.css         # Fichier CSS global
│   ├── app/               # Composants principaux de l'application
│   │   ├── app.component.ts       # Composant racine
│   │   ├── app.component.html     # Template HTML du composant racine
│   │   ├── app.component.css      # Styles CSS du composant racine
│   │   ├── app.config.ts          # Configuration de l'application
│   │   ├── app.config.server.ts   # Configuration spécifique au serveur
│   │   └── ...                    # Autres composants et services
│   └── environments/       # Fichiers de configuration pour différents environnements
│       └── environments.ts # Configuration de l'environnement de développement
├── .vscode/               # Configuration spécifique à Visual Studio Code
│   ├── extensions.json    # Extensions recommandées
│   ├── launch.json        # Configuration pour le débogage
│   └── tasks.json         # Tâches automatisées
```

### Description des principaux fichiers et dossiers :

- **`angular.json`** : Contient la configuration principale du projet Angular, comme les chemins des fichiers et les options de compilation.
- **`src/app/`** : Regroupe les composants, services et modules Angular. Par exemple :
  - `app.component.ts` : Composant racine de l'application.
  - `app.config.ts` : Fichier de configuration pour les paramètres globaux de l'application.
- **`src/environments/`** : Contient les fichiers de configuration pour différents environnements (développement, production, etc.).
- **`public/`** : Dossier contenant

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### 04/05/25

#### Page d'accueil

![alt text](image-2.png)

#### machine à sous

![alt text](image-3.png)

#### chat multi

![alt text](image-4.png)

#### pages de statistiques

![alt text](image-5.png)
