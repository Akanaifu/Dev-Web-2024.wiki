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

| Techno     | Avantages  | Inconvénients |
| ------- | -------------- | ---------------------- |
| NodeJS | Asynchrone, performant pour les applications en temps réel, riche écosystème | Moins adapté aux calculs lourds, peut être difficile à structurer proprement |
| Django | Facilité de développement rapide, sécurité renforcée, bon support SQL | Moins performant en temps réel, nécessite plus de ressources |
| Spring Boot | Hautes performances, robuste pour des applications complexes | Plus lourd à mettre en place, courbe d’apprentissage plus élevée |

# 2. Backend : base de données

**MariaDB**

Changement de SQLite3 vers MariaDB

## 2.1 Justification du choix

Nous avons initialement utilisé **SQLite3** pour démarrer rapidement le développement de notre projet. Cette solution légère convenait parfaitement pour les première phase du projet. Cependant, on a remarqué après réflexion que ce n'était pas la meilleure solution définitive. Notamment avec l’ajout de fonctionnalités multi-utilisateurs (chats ou jeux multi) ou encore l’intégration dans un environnement Docker, SQLite aurait fini par révéler ses limites.  
Nous avons donc migré vers **MariaDB**, une base de données relationnelle robuste, compatible avec MySQL, qui répond aux exigences d’un environnement de production.

### Avantages de MariaDB
* Bonne gestion des connexions concurrentes et des utilisateurs  
* Excellentes performances pour les applications multi-clients  
* Support des transactions, procédures stockées, vues, triggers  
* Open source, maintenue activement par la communauté  
* Intégration fluide avec Node.js via des modules comme `mysql2`  

### Inconvénients de MariaDB
* Nécessite une configuration et un serveur dédié  
* Moins pratique pour les très petits projets ou scripts rapides  
* Demande un peu plus de ressources que SQLite  

### Comparaison avec d’autres SGBD

| SGBD        | Avantages                                                                 | Inconvénients                                                              |
|-------------|---------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **SQLite3** | Simple à configurer, léger, parfait pour un prototype ou une application monoposte | Mauvaise gestion des écritures concurrentes, peu adapté à la production    |
| **MariaDB** | Performant, multi-utilisateurs, adapté aux environnements distribués       | Demande une configuration serveur, plus lourd pour les petits projets      |
| **PostgreSQL** | Très riche en fonctionnalités, performances élevées, excellent support des standards SQL | Plus complexe à administrer, un peu plus lourd que MariaDB pour les besoins basiques |

# 3. Frontend

**Angular**

## 3.1 Justification du choix

Nous avons choisi Angular pour sa sécurité intégrée, sa structuration claire et sa bonne gestion des composants. Malgré une courbe d’apprentissage plus élevée, son architecture modulaire nous permettra de structurer notre application de manière efficace, facilitant ainsi le développement en équipe.

###  Avantages d’Angular
*  Sécurité intégrée contre les attaques XSS et CSRF
*  Structure claire et organisée (facilite la collaboration)
*  Typage fort avec TypeScript (réduction des erreurs)
*  Écosystème riche avec Angular Material et autres bibliothèques

###  Inconvénients d’Angular
*  Courbe d’apprentissage plus difficile qu’un framework plus simple comme React
*  Peut être trop structurant pour de petits projets
*  Taille des fichiers plus importante comparée à des solutions plus légères

###  Comparaison avec d’autres frameworks frontend

| Techno     | Avantages  | Inconvénients |
| ------- | -------------- | ---------------------- |
| Angular | Sécurisé, structuré, idéal pour les gros projets | Courbe d’apprentissage élevée, fichiers volumineux |
| React | Simplicité, performances élevées, communauté active | Moins structuré, nécessite des bibliothèques tierces pour certaines fonctionnalités |
| Vue.js | Léger, facile à apprendre, prise en main rapide | Moins utilisé dans les grandes entreprises, support communautaire moins vaste qu’Angular ou React |

# 4. Autres choix

**Firebase :** Cette base de données sera utilisée pour la gestion des données liées à notre projet d’électronique digitale, notamment pour la communication entre la machine à sous physique et l’application web.
