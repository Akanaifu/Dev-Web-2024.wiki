# Évolution du Git Workflow dans Notre Projet

## Problématique initiale

Au début de notre projet, nous avons adopté une approche de branches basée sur les composants techniques de l'application:

- Une branche pour l'API
- Une branche pour le frontend
- Une branche pour le backend

Cette organisation a rapidement montré ses limites. En effet, plusieurs développeurs se retrouvaient à travailler simultanément sur les mêmes branches, ce qui a engendré:

- De nombreux conflits lors des merges
- Des difficultés à identifier clairement qui travaillait sur quoi
- Une perte de temps considérable pour résoudre ces conflits

## Solution adoptée

Face à ces problèmes, nous avons décidé de modifier notre stratégie de branching. Notre nouvelle approche est basée sur les fonctionnalités (features) ou "epics/US":

- Chaque développeur se voit attribuer une fonctionnalité spécifique (epic/US)
- Pour chaque fonctionnalité, une branche dédiée est créée
- Le développeur travaille exclusivement sur sa branche de fonctionnalité
- Une fois la fonctionnalité terminée et testée, elle est fusionnée dans la branche principale et supprimée. Certaines branches ne sont pas supprimées dû à leur taille conséquente dans le projet. Dans ce cas-ci, elles sont régulièrement mises à jour en fusionnant la branche main dans la branche concernée.

## Avantages constatés

Cette nouvelle approche a permis:

- D'éliminer presque totalement les conflits entre développeurs
- De clarifier les responsabilités de chacun
- D'améliorer la traçabilité des modifications
- De faciliter la gestion des revues de code
- D'augmenter la productivité de l'équipe

## Conclusion

L'adoption d'un workflow Git basé sur les fonctionnalités plutôt que sur les composants techniques s'est avérée être une décision judicieuse pour notre équipe. Cette organisation nous permet de travailler de manière plus efficace et collaborative, en réduisant considérablement les frictions techniques liées à la gestion des versions.
