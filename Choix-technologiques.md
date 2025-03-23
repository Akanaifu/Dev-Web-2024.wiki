# Résumé coaching 2c

```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.
```

# 1. Backend

**NodeJs**

## 1.1 Justification du choix

Nous avons choisi Node.js principalement pour son fonctionnement asynchrone et événementiel, qui permet d'optimiser les performances en temps réel. Cette caractéristique est essentielle pour notre site de casino en ligne, où une interaction fluide et rapide entre les joueurs est indispensable. De plus, Node.js est basé sur JavaScript, un langage très populaire, ce qui facilite la maintenance et l’évolution du projet.

 ### Avantages de Node.js
*  Performances élevées grâce au modèle asynchrone et non bloquant
*  Écosystème riche avec de nombreux modules NPM
*  Facilité de montée en charge avec des solutions comme Cluster ou PM2
*  Flexibilité et intégration fluide avec le frontend basé sur JavaScript (Angular)

 ### Inconvénients de Node.js
*  Faible performance pour les calculs intensifs (comparé à des langages comme C++ ou Java)
*  Gestion des callbacks pouvant entraîner un code difficile à maintenir ("callback hell")
*  Moins adapté aux bases relationnelles complexes en raison de son approche orientée événements

 ### Comparaison avec d’autres technologies

| Nom     | Pseudo Github  | US personnelle décrite |
| ------- | -------------- | ---------------------- |
| Lemaire | Akanaifu       | MA02                   |
| Demarcq | Saint-Patic    | [Lien US]              |
| Gavage  | Arthur-citizen | [Lien US]              |
| Arens   | Toruke         | [Lien US]              |
| Brazier | FrB-Toinou     | [Lien US]              |

# 2. Backend : base de données

**SQLite**

Docs SQLite: https://www.sqlite.org/docs.html

## 2.1 Justification du choix

Nous avons choisi SQLite en raison de sa facilité d'utilisation et de sa prise en main rapide. Étant donné la nature de notre projet, nous avons opté pour une base de données simple et rapide à comprendre. De plus, les éventuels inconvénients de SQLite3 auront un impact limité sur notre application, car notre base de données restera peu complexe. Enfin, l'intégration avec le backend sera aisée grâce aux nombreuses bibliothèques disponibles, facilitant l'interaction entre la base de données et notre application.

# 3. Frontend

**Angular**

## 3.1 Justification du choix

Nous avons choisi Angular pour sa sécurité intégrée et sa structure bien organisée, qui facilitent la gestion du projet en équipe. Bien que l’architecture d’Angular génère un grand nombre de fichiers, cette organisation nous permettra de mieux structurer notre application. Nous avons également souhaité nous challenger sur la partie frontend, contrairement à la base de données où nous avons privilégié la simplicité. Enfin, Angular dispose d'une grande communauté, ce qui nous permettra de trouver facilement de l’aide via des forums et d'autres ressources en ligne.

# 4. Autres choix

FireBase: cette base de donnée sera utilisée pour la partie en lien avec le projet d'électronique digitale.
