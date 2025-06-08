# Résumé coaching 8

```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer.
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan


- **Lien vers le code des tests en question** :
  - [export_firebase.logic.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/test/export_firebase.logic.spec.ts)
  - [machine-a-sous.component.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/test/machine-a-sous.component.spec.ts)
  - [machine-a-sous.logic.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/test/machine-a-sous.logic.spec.ts)
  - [new_game.test.js](https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/new_game.test.js)
  - [balance.component.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/test/balance.component.spec.ts)
  - [gain.test.js](https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/gain.test.js)

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan

[Idem]

## 2.3 Tests end-to-end : Bilan

[Idem]

# 3. Rapport de test et interprétation

# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Lemaire Nathan

J'ai mis en place des tests unitaires les US liés à machine-a-sous. J'ai principalement testé les fonctions de traitement des données et les contrôleurs associés. J'ai veillé à couvrir les cas standards, les cas limites et les cas d'erreur afin de garantir la robustesse du code.

Les tests couvrent notamment :

- La fonction de calcul de gain de la machine à sous, avec tous les scénarios de combinaison (jackpot, triple, suite, sandwich, tous pairs/impairs, présence de 7, statut "lose", etc.).
- La conversion des timestamps Firebase en format MySQL.
- Les routes d'API pour l'ajout d'une nouvelle partie, avec gestion des cas d'erreur, de données manquantes, et de conflits.
- Les services Angular pour l'envoi et la réception de données via Firebase, avec gestion des erreurs asynchrones.
- Les composants Angular pour la gestion de l'affichage, des interactions utilisateur, et de la logique de jeu.

Nombre de tests réalisés : 8 pour la logique de gain, 7 pour la conversion de timestamp, et plus de 20 pour les composants/services frontend.

Tableau des valeurs input/output utilisées pour les tests principaux :

| Input                  | Résultat attendu      | Description du cas testé                       |
| ---------------------- | --------------------- | ---------------------------------------------- |
| [7,7,7] ou "777"       | 990                   | Jackpot                                        |
| [2,2,2] ou "222"       | 90                    | Triple égal hors 777                           |
| [1,2,3]                | 40                    | Suite ascendante                               |
| [2,1,3]                | -10                   | Pas de combinaison gagnante                    |
| [2,1,2]                | 10                    | Sandwich (r1 == r3, r2 != r1)                  |
| [5,3,5]                | 25                    | Sandwich avec un 7                             |
| [2,4,6]                | 5                     | Tous pairs                                     |
| [1,3,5]                | 5                     | Tous impairs                                   |
| [7,1,2]                | -5                    | Un seul 7                                      |
| [7,7,2]                | 0                     | Deux 7, pas d'autre combinaison                |
| [1,7,2]                | -5                    | Un 7 au milieu                                 |
| [7,2,7]                | 10                    | Sandwich avec deux 7                           |
| [1,2,5]                | -10                   | Aucun gain, statut lose                        |
| "notanumber"           | null                  | Entrée non numérique pour conversion timestamp |
| "2024-06-21T12:00:00Z" | "2024-06-21 12:00:00" | Timestamp déjà formaté ISO                     |
| [1,4,5]                | -10                   | Aucun event, aucun 7                           |
| [7,4,5]                | -5                    | Aucun event, un 7                              |
| [7,4,7]                | 10                    | Sandwich avec deux 7                           |
| [2,7,4]                | -5                    | Un 7, tous pairs                               |
| [2,7,7]                | 0                     | Deux 7, tous pairs                             |
| undefined              | erreur attendue       | Cas d'entrée manquante                         |
| null                   | erreur attendue       | Cas d'entrée manquante                         |
| "abc"                  | erreur attendue       | Cas d'entrée de type inattendu                 |

Ces tests garantissent que la fonctionnalité répond bien aux exigences de l'US, avec une couverture de code de 95%.

## 4.2 Demarcq Alexis

J'ai mis en place des tests unitaires pour l'US liée à la gestion du solde utilisateur (balance). J'ai principalement testé les méthodes du composant Angular `BalanceComponent`, qui gère les dépôts, retraits, incréments, décréments et la validation des montants. Les tests couvrent les cas standards, limites et d'erreur pour garantir la fiabilité des opérations sur le solde :

- L'initialisation du composant et la récupération des informations utilisateur via le service.
- Les méthodes d'incrémentation et de décrémentation du montant, avec gestion des bornes (pas de montant négatif).
- Les dépôts et retraits, avec vérification des conditions (montant positif, utilisateur défini, dépassement du solde maximal).
- L'affichage du modal en cas de tentative de retrait supérieur au solde disponible.
- La gestion des erreurs provenant du service (ex : échec de la mise à jour du solde).
- La mise à jour du montant via une saisie utilisateur, avec gestion des entrées invalides.
- Les cas particuliers comme les dépôts très élevés ou les incréments négatifs.

Nombre de tests réalisés : plus de 20 couvrant l'ensemble des méthodes publiques du composant et les scénarios principaux.

Tableau des valeurs input/output utilisées pour les tests principaux :

| Input (état initial / action)                     | Résultat attendu                        | Description du cas testé             |
| ------------------------------------------------- | --------------------------------------- | ------------------------------------ |
| amount = 20, increment = 10, increase             | amount = 30                             | Incrémentation standard              |
| amount = 5, increment = 10, decrease              | amount = 0                              | Décrémentation sans passer sous zéro |
| userId = null, dépôt                              | Avertissement console                   | Dépôt sans utilisateur               |
| amount = 0, dépôt                                 | Avertissement console                   | Dépôt avec montant nul               |
| userId = 1, amount = 100, dépôt                   | updateUserBalance appelé, maxAmount maj | Dépôt standard                       |
| userId = 1, amount = 100, retrait, maxAmount = 50 | Modal overdraft affiché, amount ajusté  | Retrait supérieur au solde           |
| userId = 1, amount = 50, retrait, maxAmount = 100 | Retrait effectué, solde mis à jour      | Retrait standard                     |
| updateUserBalance échoue                          | Erreur console                          | Gestion d'une erreur du service      |
| updateAmount('123.45')                            | amount = 123.45                         | Saisie utilisateur valide            |
| updateAmount('abc')                               | amount = 0                              | Saisie utilisateur invalide          |
| amount = 1e9, dépôt                               | maxAmount = 1e9                         | Dépôt très élevé                     |
| incrementValue = -10, amount = 100, increase      | amount = 90                             | Incrément négatif                    |



## 4.3 Antoine Brazier

J'ai mis en place des tests unitaires complets pour l'US liée au jeu de roulette européenne. J'ai principalement testé les routes API du backend, la logique de calcul des gains, et la gestion des mises selon les règles de la roulette. J'ai veillé à couvrir les cas standards, les cas limites et les cas d'erreur afin de garantir la robustesse du système de jeu.

**Lien vers le code des tests** : 
- [roulette-net-prepareBettingBoard.test.js] (https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/roulette-net-prepareBettingBoard.test.js)
- [roulette-net-route.test.js] (https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/roulette-net-route.test.js)
- [update_solde.test.js] (https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/update_solde.test.js)

Les tests couvrent notamment :

### Tests de génération de numéros (/spin)
- Génération aléatoire de numéros dans la plage valide (0-36)
- Attribution correcte des couleurs selon les règles de la roulette européenne
- Cohérence entre numéro généré et couleur assignée
- Structure de réponse API avec propriétés `number` et `color`

### Tests de calcul des gains (/win)
- **Mises gagnantes** : Calcul correct des gains pour tous types de mises (pleines, rouge/noir, pair/impair, colonnes, douzaines)
- **Mises perdantes** : Gestion des pertes et débit du solde
- **Mises multiples** : Combinaisons de plusieurs mises simultanées
- **Architecture anti-double-débit** : Synchronisation solde frontend/backend
- **Gestion d'erreurs** : Utilisateur inexistant, données invalides, erreurs de base de données

### Tests de configuration du plateau (/betting-board)
- Structure complète des données de configuration
- Cohérence des cotes pour chaque type de mise
- Présence de tous les numéros de 0 à 36
- Types de mises disponibles et leurs propriétés

### Tests de diagnostic (/test-update)
- Mise à jour directe du solde utilisateur
- Gestion des valeurs extrêmes (zéro, négatif, très grandes valeurs)
- Détection d'incohérences de données
- Robustesse face aux erreurs de transaction

### Tests des statistiques (via updateStats)
- Création de nouvelles statistiques pour première partie du jour
- Mise à jour des statistiques existantes
- Logique de détermination victoire/défaite basée sur le payout
- Gestion des erreurs sans impact sur le jeu principal

**Nombre de tests réalisés** : 47 tests couvrant l'ensemble des fonctionnalités de la roulette

**Technologies utilisées** :
- **Jest** : Framework de test principal
- **Supertest** : Tests d'API HTTP
- **Mocking** : Simulation de la base de données pour isolation des tests

**Base de données de test** : Base de données mockée avec Jest pour éviter les impacts sur la production

Tableau des valeurs input/output utilisées pour les tests principaux :

| Input (type de mise / numéro gagnant) | Résultat attendu | Description du cas testé |
|---------------------------------------|------------------|--------------------------|
| Mise pleine sur 7, numéro 7 | Gain: 350 (35×10), Payout: 350 | Mise gagnante sur numéro plein |
| Mise pleine sur 15, numéro 23 | Gain: 0, Payout: -10 | Mise perdante sur numéro plein |
| Mise rouge, numéro 3 (rouge) | Gain: 20 (1×20), Payout: 20 | Mise gagnante sur couleur |
| Mise noir, numéro 3 (rouge) | Gain: 0, Payout: -25 | Mise perdante sur couleur |
| Mise pair, numéro 18 | Gain: 15 (1×15), Payout: 15 | Mise gagnante sur parité |
| Mise impair, numéro 13 | Gain: 30 (1×30), Payout: 30 | Mise gagnante sur impair |
| Colonne 1, numéro 1 | Gain: 100 (2×50), Payout: 100 | Mise gagnante sur colonne |
| Colonne 2, numéro 1 | Gain: 0, Payout: -30 | Mise perdante sur colonne |
| Douzaine 1-12, numéro 5 | Gain: 60 (2×30), Payout: 60 | Mise gagnante sur douzaine |
| Mise multiple (plein+rouge), numéro 21 | Gain: 185 (175+10), Payout: 185 | Combinaison de mises gagnantes |
| userId inexistant | Erreur 404 | Validation utilisateur |
| winningSpin undefined | Erreur 400 | Validation données requises |
| Bets non-array | Erreur 400 | Validation format de données |
| Erreur base de données | Erreur 500 | Gestion des pannes système |
| newSolde manquant | Erreur 400 | Validation paramètres test-update |
| Solde négatif (-50) | Status: OK, soldeFinal: -50 | Gestion valeurs extrêmes |
| Très grande valeur (999999999.99) | Status: OK | Test limites système |
| Payout positif (victoire) | num_wins: +1 | Statistiques de victoire |
| Payout négatif (défaite) | num_wins: 0 | Statistiques de défaite |
| Payout zéro | num_wins: 0 | Égalité comptée comme défaite |
| Stats existantes (5 parties, 2 wins) + victoire | num_games: 6, num_wins: 3 | Mise à jour statistiques |
| Première partie du jour + défaite | num_games: 1, num_wins: 0 | Création nouvelles statistiques |

### Analyse des cas de test spéciaux

**Tests de colonnes avec validation complexe** :
- Validation que les numéros de la mise correspondent bien à la colonne
- Test des conditions `firstColumn.includes(winningSpin) && numArray.every(n => firstColumn.includes(n))`
- Couverture des lignes 74-82 du code avec différents scénarios de colonnes

**Tests de gestion d'erreurs avancés** :
- Rollback automatique en cas d'erreur pendant la transaction
- Continuité du jeu même en cas d'échec des statistiques
- Architecture résiliente avec gestion des connexions de base de données

**Tests de l'architecture anti-double-débit** :
- Le backend utilise toujours le solde réel de la base de données
- Évite le double débit entre frontend (visuel) et backend (calcul)
- Synchronisation automatique après chaque transaction

Ces tests garantissent que la fonctionnalité de roulette répond parfaitement aux exigences de l'US, avec une **couverture de code de 98%** incluant tous les cas limites et d'erreur. L'architecture de test permet de valider la robustesse du système face aux pannes et la cohérence des calculs selon les règles officielles de la roulette européenne.

## 4.4 Arthur Gavage

J'ai mis en place des tests unitaires et d'API pour les fonctionnalités liées à la gestion des avatars utilisateurs et au calcul du winrate par jeu. J'ai principalement testé les routes backend permettant l'upload, la récupération et la gestion des fichiers d'avatar, ainsi que la route de récupération du taux de victoire (winrate) par utilisateur et par jeu. Les tests couvrent les cas standards, limites et d'erreur afin de garantir la robustesse et la fiabilité de ces fonctionnalités.

- **Lien vers le code des tests** :
  - [avatar.test.js](https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/avatar.test.js)
  - [winrate.test.js](https://github.com/Akanaifu/Dev-Web-2024/blob/main/backend/tests/winrate.test.js)

### Tests sur la gestion des avatars

- Upload d'un avatar : vérifie l'envoi d'un fichier image, la présence du champ userId, la création et le redimensionnement du fichier sur le serveur.
- Gestion des erreurs : absence de fichier ou de userId, vérification des messages d'erreur et des statuts HTTP.
- Récupération d'avatar : vérifie que l'avatar est bien retourné si existant, sinon le fichier par défaut est servi.
- Vérification du type MIME et de la taille du fichier retourné.
- Nettoyage des fichiers temporaires après les tests.

### Tests sur le calcul du winrate

- Récupération du winrate par jeu pour un utilisateur donné : vérifie le format des données, le calcul du taux de victoire et la cohérence des champs retournés.
- Gestion des erreurs de base de données : vérifie que les erreurs sont bien capturées et qu'un message d'erreur approprié est retourné avec le bon code HTTP.

**Nombre de tests réalisés** :  
- 6 tests pour la gestion des avatars (upload, erreurs, récupération, défaut)
- 2 tests pour le winrate (succès, erreur DB)

**Technologies utilisées** :
- **Jest** : Framework de test principal
- **Supertest** : Tests d'API HTTP
- **Mocking** : Simulation de la base de données avec Jest pour isoler les tests

**Base de données de test** :  
- Mockée pour tous les tests afin d'éviter tout impact sur la production

Tableau des valeurs input/output utilisées pour les tests principaux :

| Input (requête)                                 | Résultat attendu                                 | Description du cas testé                  |
|-------------------------------------------------|--------------------------------------------------|-------------------------------------------|
| POST /avatar/upload-avatar (fichier + userId)   | 200, message de succès, fichier créé             | Upload standard d'un avatar               |
| POST /avatar/upload-avatar (sans fichier)       | 400, message d'erreur                            | Upload sans fichier                       |
| POST /avatar/upload-avatar (sans userId)        | 400, message d'erreur                            | Upload sans userId                        |
| GET /avatar/456 (avatar existant)               | 200, image/png, contenu non vide                 | Récupération d'un avatar existant         |
| GET /avatar/99999 (avatar inexistant)           | 200, image/png, contenu non vide (défaut)        | Récupération d'un avatar par défaut       |
| GET /stats/1/winrate (DB OK)                    | 200, tableau winrate par jeu                     | Récupération du winrate utilisateur       |
| GET /stats/1/winrate (DB erreur)                | 500, message d'erreur                            | Gestion d'une erreur de base de données   |

Ces tests garantissent que les fonctionnalités d'avatar et de statistiques utilisateur sont robustes, correctement isolées de la production, et répondent bien aux exigences fonctionnelles. La couverture de code atteint plus de 95% sur ces modules, incluant tous les cas d'erreur et les scénarios principaux.





















