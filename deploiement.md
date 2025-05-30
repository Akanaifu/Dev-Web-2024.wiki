# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement


[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

nous avons utiliser le vps de ovh d'un membre du groupe qui est payer par l'ecole  . nous avons utiliser un domain sur ovh ephec-casino.cloud pour accéder au site . 

## 2. Technique de déploiement


[Schéma + explication de la méthodologie de déploiement du code sur le serveur. Quand le code est-il déployé/mis à jour? Quelles sont les étapes? Les outils utilisés? Avez-vous mis de l'automatisation en place? ]

![image](https://github.com/user-attachments/assets/0e7cf951-ecce-4ae7-9369-d9999ca1abc1)
voici un schéma de notre projet qui représente les containers de notre projet nous avons donc un fichier docker compose qui va utiliser un fichier configuartion nginx des fichier dockerfile dans frontend & backend et le certificat let's encrypt.
## 3. Automatisation (CI/CD)
