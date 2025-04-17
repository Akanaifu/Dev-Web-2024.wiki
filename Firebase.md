# Résumé coaching 5.a

```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données
```

## 1. Les données dans Firebase

Les données enregistrées dans Firebase proviennent du **Raspberry Pi Pico W** connecté à notre projet électronique. Ces données correspondent aux **chiffres aléatoires affichés sur les afficheurs 7 segments** utilisés dans le cadre du projet électronique.

Le format des données dans Firebase est structuré en **objets JSON**, chaque enregistrement comportant :

- un timestamp,
- le gain obtenue par la combinaison
- l'id du joueur
- toutes les combinaisons générées,

Exemple de structure :

```json
{
  "partie1": {
    "partieJouee": true,
    "solde": 850, 
    "combinaison": [
      [1,2,3],
      [4,5,6]
    ],
    "gain": 50,
    "joueurId": "player1",
    "timestamp": "2025-04-06T12:34:56Z"
  },
  "partie2": {
    "partieJouee": true, 
    "solde": 900, 
    "combinaison": [
      [0,1,2],
      [3,9,3]
    ],
    "gain": 100,
    "joueurId": "player1",
    "timestamp": "2025-04-14T08:29:16Z"
  }
}
```

## 2. Enregistrement de données

L’enregistrement des données se fait **automatiquement via le Raspberry Pi Pico W**. Le projet électronique génère les chiffres aléatoires et quand ils sont tous générés, les envoie sur firebase.

Cela signifie qu' **aucune saisie manuelle n’est nécessaire**,

## 3. Récupération de données

Les données stockées dans Firebase sont récupérées par le **projet Dev 3**. Elles sont utilisées pour :

- **afficher le gain du joueur** en fonction des valeurs affichées précédemment par l’électronique,
- synchroniser l’interface logicielle avec les résultats matériels du jeu.

La récupération se fait via l’API Firebase, en interrogeant la base de données en temps réel. Le site web est a l'écoute constante de la DB pour détecter un changement dans les données. Tant qu'il n'y a pas de changement, le site web affiche la dernière combinaison enregistrée dans Firebase.

## 4. Potentielles améliorations

Le site web pourrait aussi injecter des données à la DB pour indiquer qu'il est prêt à récupérer des données du projet électronique via un bouton qui au début sera désactiver pour éviter de lancer plusieurs parties en parallèle. Les données injectées seraient le solde du joueur, l'id de ce dernier et un flag pour indiquer si le dernier élément de la db est une partie jouée ou une partie en attente
```ts
const partieData = {
  solde: solde,
  joueurId: joueurId,
  partieJouee: false,
  combinaisons: [],
  gain: 0,
};
```
Par la suite, il pourra être possible d'appuyer plusieurs fois sur le bouton. Les parties seront mises dans une file d'attente et se joueront `First In - First out`. La gestion de parties simultanées n'est pas possible due au fait que le projet d'électronique ne simule qu'une machine à sous.
