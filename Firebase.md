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
- toutes les combinaisons générées,
- le gain obtenue par la combinaison
- l'id du joueur

Exemple de structure :
```json
{
  "timestamp": "2025-04-06T12:34:56Z",
  "gain": 42,
  "joueurId": "player1"
  "combinaison" : [[1, 2, 3], [4, 5, 6], ...]
}
```

## 2. Enregistrement de données

L’enregistrement des données se fait **automatiquement via le Raspberry Pi Pico W**. Dès qu’une combinaison est générée et affiché par le système électronique, celle-ci est **envoyé directement à Firebase** via une requête HTTP.

Cela signifie qu' **aucune saisie manuelle n’est nécessaire**,

## 3. Récupération de données

Les données stockées dans Firebase sont récupérées par le **projet Dev 3**. Elles sont utilisées pour :
- **afficher le gain du joueur** en fonction des valeurs affichées précédemment par l’électronique,
- synchroniser l’interface logicielle avec les résultats matériels du jeu.

La récupération se fait via l’API Firebase, en interrogeant la base de données en temps réel. 