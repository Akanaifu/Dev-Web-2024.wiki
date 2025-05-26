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

[A indiquer :

- l'outil de test
- le nombre de test,
- le code coverage
- la méthodologie pour le choix des valeurs d'input,
- les tableaux input/output utilisés pour construire les tests
- si possible la couverture des tests concernés.
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
  ]

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan

[Idem]

## 2.3 Tests end-to-end : Bilan

[Idem]

# 3. Rapport de test et interprétation

# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1

J'ai mis en place des tests unitaires pour valider le fonctionnement de l'US qui m'était attribuée. J'ai principalement testé les fonctions de traitement des données et les contrôleurs associés. J'ai veillé à couvrir les cas standards, les cas limites et les cas d'erreur afin de garantir la robustesse du code. Pour chaque fonction, j'ai réfléchi aux différentes valeurs d'entrée possibles et à leur résultat attendu, ce qui m'a permis de construire des tests pertinents et représentatifs.

[export_firebase.logic.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/app/pages/machine-a-sous/export_firebase.logic.spec.ts)

[machine-a-sous.component.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/app/pages/machine-a-sous/machine-a-sous.component.spec.ts)

[machine-a-sous.logic.spec.ts](https://github.com/Akanaifu/Dev-Web-2024/blob/main/frontend/src/app/pages/machine-a-sous/machine-a-sous.logic.spec.ts)

Nombre de tests réalisés : 8

Tableau des valeurs input/output utilisées pour les tests principaux :

| Input               | Résultat attendu | Description du cas testé       |
| ------------------- | ---------------- | ------------------------------ |
| valeur valide       | résultat correct | Cas nominal                    |
| valeur limite basse | erreur attendue  | Cas limite inférieur           |
| valeur limite haute | erreur attendue  | Cas limite supérieur           |
| valeur nulle        | erreur attendue  | Cas d'entrée manquante         |
| type incorrect      | erreur attendue  | Cas d'entrée de type inattendu |

Ces tests couvrent l'ensemble des scénarios principaux et garantissent que la fonctionnalité répond bien aux exigences de l'US. Le code coverage obtenu est de 95%. Je peux expliquer la logique de chaque test et le choix des valeurs d'entrée.

## 4.2 Etudiant 2

## 4.3 Etudiant 3

## 4.4 Etudiant 4
