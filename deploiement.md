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

Pour l'hébergement de notre projet, nous avons opté pour un serveur VPS (Virtual Private Server) OVH mis à disposition par un membre du groupe. Cette solution présente plusieurs avantages :

**Infrastructure technique :** Le VPS OVH offre une configuration adaptée à nos besoins avec des ressources dédiées garantissant de bonnes performances pour notre application web. La virtualisation permet une gestion flexible des ressources système.

**Aspects financiers :** L'hébergement est pris en charge financièrement par l'école, ce qui représente un avantage économique non négligeable pour le projet étudiant.

**Nom de domaine :** Nous avons configuré le domaine `ephec-casino.cloud` via OVH pour permettre un accès simplifié et professionnel à notre site web. Ce nom de domaine reflète à la fois l'institution (EPHEC) et la thématique du projet (casino).

**Garanties et fiabilité :** OVH étant un fournisseur reconnu en Europe, nous bénéficions de garanties de disponibilité et d'un support technique, ainsi que d'une infrastructure sécurisée avec des sauvegardes régulières.

Cette solution d'hébergement nous permet de déployer notre application dans des conditions proches d'un environnement de production réel.

## 2. Technique de déploiement

Notre stratégie de déploiement repose sur une architecture conteneurisée utilisant Docker et Docker Compose, garantissant la portabilité et la cohérence entre les environnements de développement et de production.

![Capture d'écran 2025-05-31 001345](https://github.com/user-attachments/assets/0b3452a1-8be8-42bd-a6c6-743f4f936775)

**Architecture conteneurisée :** Comme illustré dans le schéma ci-dessus, notre application est déployée sur un VPS et décomposée en plusieurs conteneurs :

- **Frontend (Nginx)** : Conteneur servant l'application Angular compilée, exposé sur les ports 80 et 443 pour HTTP/HTTPS
- **Backend (Node.js)** : API serveur Node.js accessible via le port 3000 dans la zone DMZ
- **Base de données** : Conteneur sécurisé sur le port 3306, isolé dans une zone protégée

**Gestion des fichiers de configuration :** Le déploiement s'appuie sur plusieurs fichiers essentiels stockés sur le VPS :

- **Configuration Nginx** : Paramétrage du reverse proxy et gestion SSL
- **Dockerfile backend** : Instructions de construction du conteneur Node.js
- **Dockerfile frontend** : Construction de l'application Angular via `ng build` et génération des fichiers HTML, CSS et JS
- **Certificat Let's Encrypt** : Sécurisation HTTPS automatisée

**Orchestration avec Docker Compose :** Le fichier `compose.yml` centralise la configuration de tous les services et gère :

- Les liens entre conteneurs et leur communication interne
- Les variables d'environnement spécifiques à chaque service
- Les volumes de données persistantes
- La configuration réseau avec isolation des zones (DMZ, Secure)

**Sécurisation et isolation :** L'architecture respecte une séparation en zones :

- **Zone publique** : Frontend accessible depuis Internet
- **DMZ** : Backend accessible uniquement depuis le frontend
- **Zone sécurisée** : Base de données isolée, accessible uniquement depuis le backend

**Processus de déploiement :**

1. Construction des images Docker pour le frontend (Angular) et le backend (Node.js)
2. Lancement des services via `docker compose up`
3. Configuration automatique du reverse proxy Nginx
4. Activation et renouvellement automatique des certificats Let's Encrypt

Cette approche conteneurisée facilite les mises à jour, garantit la sécurité par isolation des services et assure un environnement d'exécution reproductible.
## 3. Automatisation (CI/CD)

**État actuel :** Actuellement, notre projet ne dispose pas d'un pipeline CI/CD automatisé. Le déploiement s'effectue manuellement par connexion SSH au serveur VPS et exécution des commandes Docker Compose.

**piste pour améliorations :**

**Pipeline CI/CD avec GitHub Actions :** L'implémentation d'un workflow GitHub Actions permettrait d'automatiser le processus de déploiement à chaque push sur la branche principale. Le pipeline pourrait inclure :

- **Tests automatisés** : Exécution des tests unitaires et d'intégration
- **Build automatique** : Construction des images Docker pour le frontend Angular et le backend Node.js
- **Déploiement automatique** : Push des images vers un registry Docker et mise à jour sur le serveur
