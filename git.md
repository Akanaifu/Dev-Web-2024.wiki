# Résumé coaching 4

```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupe utilisent déjà git pour le projet.
```

## 1. Explication et justification du Git workflow utilisé

Pour notre projet, nous avons choisi d’organiser notre travail avec un **Git workflow structuré autour des EPICs**, c’est-à-dire des grandes fonctionnalités ou modules du projet. Concrètement, cela signifie que **chaque branche représente un jeu ou une fonctionnalité majeure** (EPIC). En complément, nous avons également une branche **`dev`** qui centralise l’ensemble du code validé avant son passage en production.

### Pourquoi ce choix ?

1. **Clarté et organisation par fonctionnalités**  
   En créant une branche par EPIC (par exemple une branche `jeu-mémoire`, `jeu-quiz`, etc.), nous gardons une **structure claire** du projet. Chaque branche est dédiée à un objectif fonctionnel, ce qui permet de mieux suivre l’avancement du projet et de savoir rapidement où se trouve le développement de chaque partie.

2. **Travail collaboratif simplifié**  
   Plutôt que de créer une branche par membre du groupe, nous avons préféré que **plusieurs personnes puissent collaborer sur une même branche EPIC**. Cela permet un meilleur partage des responsabilités et facilite les échanges et les relectures de code. Par exemple, deux membres peuvent se répartir les tâches sur un même jeu, en se coordonnant via les commits et les pull requests.

3. **Branche `dev` comme environnement de test**  
   La branche `dev` joue un rôle crucial : **elle sert à centraliser tout le code testé et validé**, avant de le fusionner dans une branche de production (par exemple `main`). Elle agit donc comme un **environnement d’intégration continue**, où l’on peut vérifier que l’ensemble du projet fonctionne correctement et qu’il n’y a pas de conflits ou de bugs critiques.

4. **Réduction des conflits et meilleure traçabilité**  
   Ce système permet également de **réduire les conflits lors des fusions**, car les modifications sont regroupées par EPIC plutôt que dispersées entre branches personnelles. De plus, l’historique Git reste clair et lisible, ce qui facilite le suivi de l’évolution du projet.

5. **Bonne pratique de développement professionnel**  
   Ce type d’organisation est **recommandé dans les projets d’équipe professionnels**, car il favorise la **collaboration**, la **revue de code** via des pull requests, et une **meilleure qualité de production** grâce à la validation en amont dans la branche `dev`.

### Conclusion

Ce workflow Git nous permet donc de **travailler efficacement en équipe**, tout en maintenant une **structure cohérente et fiable** pour le développement du projet. Il facilite également la **gestion des versions**, la **revue du code**, et la **mise en production** en limitant les risques d’erreur.