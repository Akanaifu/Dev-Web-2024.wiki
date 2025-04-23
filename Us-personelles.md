# Résumé coaching 5.b

```diff
+ Chaque étudiant a bien décrit entièrement et soigneusement sa User story personnelle, comme attendu. 
+ Chaque étudiant indique ici quelle est sa US personnelle et indique le lien pour pouvoir accéder à sa description.
```

Pour rappel, les **US individuelles**, à valider avec un coach, sont :
* spécifiques à votre projet (pas générique comme une page de login ou de changement de mot de passe par exemple)
* "intéressantes", c'est-à-dire qui fait intervenir des compétences pertinentes, avec backend et frontend
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences
* relativement prioritaires, pour qu'elle soit réalisées tôt dans le projet
* pour lesquelles l'analyse et le testing seront particulièrement soignés
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)
(voir : https://github.com/EphecLLN/Dev-Web-2024/wiki/US-personelles-videos)

Pour rappel, une **US analysée** comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code ou numéro ou nom unique permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un (et un seul) ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également (probablement dans le gestionnaire de tâches) avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, ...
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté


## 1. Liste des US personnelles par étudiant avec les liens pour y accéder

### US personnelle d'Alexis : [SC02](https://github.com/Akanaifu/Dev-Web-2024/issues/16)

US SC02 - Consultation des bénéfices et pertes

#### Titre :  
**En tant que joueur, Je veux pouvoir consulter un récapitulatif de mes gains et pertes, Afin de suivre mon historique financier et gérer mon budget de jeu.**


### US personnelle de Nathan : [Ma02](https://github.com/users/Akanaifu/projects/4/views/2?pane=issue&itemId=101818444)

#### Titre :  
**En tant que joueur, je souhaite voir mon gain s’afficher à la fin de la partie afin de savoir combien j’ai gagné.**

### US personnelle de Benjamin: [S05](https://github.com/Akanaifu/Dev-Web-2024/wiki/Epic-Us-Backlog#epic-4---salonmatchmaking-1)

#### Titre :  
**En tant que joueur, je veux pouvoir discuter en temps réel avec les autres joueurs dans un salon, afin de rendre l'expérience plus interactive.**

#### Description : pour se faire je vais utiliser un logiciel déjà pré crée: [lien vers le github comet-server](https://github.com/CppComet/comet-server)

### US personnelle d'Arthur : [SC03](https://github.com/users/Akanaifu/projects/4/views/1?pane=issue&itemId=103181643&issue=Akanaifu%7CDev-Web-2024%7C10)

En tant qu'utilisateur, je veux pouvoir consulter mes victoires et défaites, afin de suivre ma progression.

### US personnelle d'Antoine : [Me05](https://github.com/Akanaifu/Dev-Web-2024/issues/20)
#### Titre : 
**En tant que utilisateur il faut jouer afin de pouvoir s'amuser/gagner de l'argent.**

# User Story : SC03 - taux de victoires/défaites

## Titre
**Taux de victoires/défaites**  

## Description  
En tant que **joueur**,  
Je veux **pouvoir voir les statistiques de mon compte**,  
Afin de **perdre plus d'argent**.  

---

## Description
Le joueur dois pouvoir voir c'est statistiques, le taux de victoire. Le rapport entre le nombre de tentative et le le nombre victoire.
Le nombre de victoire/le nombre de partie réalisé.

## Critères d'acceptation  

### 1. Afficher le ratio victoire/défaite
- Montrer la moyenne victoire/défaite
- Obtenir l'information depuis la DB
- un slider permettant de modifier les informations montrée

### 2. Afficher le ratio victoire/défaite en fonction du temps
- Montrer le ratio victoire/défaite en fonction de période sélectionné.

![Image](https://github.com/user-attachments/assets/eff0df57-c318-4d98-a970-9c4573bbe101)

# User Story : SC02 - gains/pertes financiers

## Titre
**Taux de victoires/défaites**  

## Description  
En tant que joueur,
Je veux pouvoir consulter un récapitulatif de mes gains et pertes,
Afin de suivre mon historique financier et gérer mon budget de jeu.

---

## Description
Le joueur doit avoir accès à une interface qui affiche un résumé clair de ses bénéfices et pertes sur une période donnée (jour, semaine, mois). Ce bilan doit inclure le total des mises, des gains, et le solde final.

Si le joueur n’est pas connecté, cette fonctionnalité ne doit pas être accessible.

## Critères de validation 

* Le joueur connecté peut voir son historique de gains et pertes.
* Les données sont affichées sous forme de tableau et/ou de graphique.
* Le joueur peut filtrer les résultats par période (jour, semaine, mois, année).
* Les montants affichés sont précis et correspondent aux transactions réelles.
* Si aucun historique n’est disponible, un message explicatif est affiché.
* Un joueur non connecté ne peut pas accéder à cette fonctionnalité.

![Image](https://github.com/user-attachments/assets/eff0df57-c318-4d98-a970-9c4573bbe101)