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

## 4.3 Etudiant 3

## 4.4 Etudiant 4
