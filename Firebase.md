# Résumé coaching 5.a

```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données 
```

## 1. Les données dans Firebase

Les données enregistrées dans Firebase proviennent du **Raspberry Pi Pico W** connecté à notre projet électronique. Ces données correspondent aux **chiffres aléatoires affichés sur les afficheurs 7 segments** utilisés dans le cadre du jeu développé en électronique.

Le format des données dans Firebase est structuré en **objets JSON**, chaque enregistrement comportant :
- un identifiant ou timestamp,
- la valeur numérique affichée,
- éventuellement d'autres métadonnées comme l'heure, l'identifiant du joueur ou le résultat associé.

Exemple de structure :
```json
{
  "timestamp": "2025-04-06T12:34:56Z",
  "valeur_affichée": 42,
  "joueur": "player1"
}
```

## 2. Enregistrement de données

L’enregistrement des données se fait **automatiquement via le Raspberry Pi Pico W**. Dès qu’un chiffre est généré et affiché par le système électronique, celui-ci est **envoyé directement à Firebase** via une requête HTTP (ou via un SDK si utilisé dans le firmware).

Cela signifie que :
- **aucune saisie manuelle n’est nécessaire**,
- le flux de données est **automatisé et en temps réel**.

## 3. Récupération de données

Les données stockées dans Firebase sont récupérées par le **projet Dev 3**. Elles sont utilisées pour :
- **afficher le gain du joueur** en fonction des valeurs affichées précédemment par l’électronique,
- synchroniser l’interface logicielle avec les résultats matériels du jeu.

La récupération se fait via l’API Firebase, en interrogeant la base de données en temps réel ou de façon ponctuelle selon le besoin (par exemple au moment de l’affichage du score).

## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet

- L’utilisation de **Firebase permet une communication fluide entre le projet électronique (hardware) et le projet logiciel (frontend)**
- Le choix de Firebase s’explique par sa **simplicité d’intégration avec des objets connectés** comme le Raspberry Pi Pico W, sa **prise en charge des mises à jour en temps réel** et la **facilité de lecture/écriture de données structurées**
- Cette architecture permet une **expérience utilisateur cohérente** : ce qui est vu sur le matériel est directement exploité dans l’interface du jeu