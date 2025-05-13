# Résumé coaching 5.a

```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données
```

## 1. Les données dans Firebase

Les données enregistrées dans Firebase proviennent du **Raspberry Pi Pico W** connecté à notre projet électronique. Ces données correspondent aux **chiffres aléatoires affichés sur les afficheurs 7 segments** utilisés dans le cadre du projet électronique.

Le format des données dans Firebase est structuré en **objets JSON**, chaque enregistrement comporte :

- un timestamp,
- le gain obtenue par la combinaison
- l'id du joueur
- toutes les combinaisons générées,
- un flag qui indique si la partie doit être jouée en électronique
- un flag qui indique si la partie doit être affichée en dev3


Exemple de structure :

```json
{
  "partie1": {
    "partieJouee": true,
    "solde": 850,
    "combinaison": [
      [1, 2, 3],
      [4, 5, 6]
    ],
    "gain": 50,
    "joueurId": "1",
    "timestamp": "2025-04-06T12:34:56Z", 
    "partieJouee": True, 
    "partieAffichee": True,
  },
  "partie2": {
    "partieJouee": true,
    "solde": 900,
    "combinaison": [
      [0, 1, 2],
      [3, 9, 3]
    ],
    "gain": 100,
    "joueurId": "2",
    "timestamp": "2025-04-14T08:29:16Z", 
    "partieJouee": True, 
    "partieAffichee": False,
  }
}
```

## 2. Enregistrement de données

### Projet électronique

L’enregistrement des données se fait **automatiquement via le Raspberry Pi Pico W**. Le projet électronique génère une quinzaine de combinaisons de chiffres aléatoires et quand ils sont tous générés, les envoie sur firebase. Seul la dernière combinaison est prise en compte pour le calcul du gain. Les données sont envoyés dans la db firebase via une fonction micropython `update_first_unplayed_game` qui récupère toutes les données de la db, récupère la première partie non jouée et modifie/ajoute les infos de la partie.
Ci-dessous se trouve la ligne de code qui permet de récupérer les données:

```python
response = urequests.get(f"{URL_FIREBASE}/.json", headers=headers, timeout=5)
```

et pour envoyer les données:

```python
firebase_url = f"{URL_FIREBASE}/{key}.json"
# Envoyer les données mises à jour
response = urequests.patch(firebase_url, json=updated_data)
```

Cela signifie qu'**aucune saisie manuelle n’est nécessaire**.

### Projet dev3

Le site web envoie aussi des données dans la db Firebase via un bouton d'envoie qui indique qu'une nouvelle partie est prête à être jouée. Les données que le site web envoie ont le format suivant:

```ts
const partieData = {
  solde: solde,
  joueurId: joueurId,
  partieJouee: false,
  combinaisons: [],
  gain: 0,
};
```

Les données injectées sont le solde du joueur, l'id de ce dernier et un flag pour indiquer s'il faut jouer la partie ou si elle l'a déjà été. Il n'est pas possible d'appuyer plusieurs fois sur le bouton. Lorsque la page est chargée, le site web vérifie si une partie avec l'id du joueur connecté est en attente. S'il y en a une, le bouton est grisé empêchant l'envoie d'une partie.

## 3. Récupération de données

Les données stockées dans Firebase sont récupérées par le **projet Dev 3**. Elles sont utilisées pour :

- **afficher le gain du joueur** en fonction des valeurs affichées précédemment par l’électronique,
- synchroniser l’interface logicielle avec les résultats matériels du jeu.

Actuellement, l'affichage des combinaisons se fait via un refresh de la page mais par la suite, le changement de combinaison se fera lors de nouvelles injections de données dans la db. En d'autres termes, le site web interrogera périodiquement la db. Le site web lirera les données pour répérer si une partie jouée anciennemnent en file d'attente a été jouée. Si c'est le cas, il l'affichera. Dans le cas contraire, l'affichage ne change pas.

Dans le cas où plusieurs parties sont jouées et envoyés dans un bref délai dans la db Firebase, le site web les jouera à la suite mais en laissant le temps à l'utilisateur de voir les combinaisons et le gain obtenu. Unn bouton pour afficher une partie à la fois pourrait être mis en place.
