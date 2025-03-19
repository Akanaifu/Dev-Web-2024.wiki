# Résumé coaching 2b

```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas.
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant.
+ Les User stories des EPIC sont listées (pas encore le détail).
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

- Administrateur/modérateur : s'occupe du bon fonctionnement des parties et du site.

- Joueur : un utilisateur devient joueur quand il rejoint une _room_ pour jouer à un jeu.

- Utilisateur : personne ayant créé un compte et qui navique sur le site web.

- Anonyme : personne naviguant sur le site web sans être connecté à un compte.

# 2. EPICs

- EPIC-1 - Menteur : Faire une partie de menteur à 2 ou plus

- EPIC-2 - Machine à sous : Lancer une partie et récupér sa mise \* un multiplicateur dépendant de la combinaison obtenue

- EPIC-3 - Gestion de compte : Permet la gestion de compte utilisateur:

  - création d'un compte
  - modification d'un compte
  - ajouter/modifier une photo de profil

- EPIC-4 - Salon/Matchmaking : rejoindre un salon (privé) pour jouer avec d'autres jouers et s'entrainer contre des bots

- EPIC-5 - Statistiques de compte: Pouvoir voir combien de partie ont été jouées, l'argent gagné ou perdu

- EPIC-6 - Solde : Ajouter/retirer de l'argent ainsi qu'ajouter une limite pour se restreindre

# 3. User Stories

## EPIC-1 - Menteur

### Description

Avant que la partie commence, chaque joueur mise une somme. Le gagnant récupère sa mise en fonction des niveaux des joueurs du salon. Par exemple, un joueur un bas niveau gagnera plus dans un lobby avec des joueurs de haut niveau qu'inversement.
Chaque joueur récupère un nombre de carte égal. Le premier joueur pose une carte face visible en déclarant la couleur de cette dernière. Ensuite, chacun à son tour, les joueurs posent une ou deux cartes face cachée en déclarant la couleur de la carte face visible. Si un joueur pense que celui qui le précède ment sur la carte placée, il peut dire "MENTEUR". Le joueur qui s'est trompé doit jouer à une roulette russe afin de savoir s'il est exclu de la partie ou non. Le jeu reprend avec le joueur suivant qui déclare une couleur. Le jeu continue jusqu'à ce qu'un joueur ne possède plus de carte ou s'il n'y en a plus qu'un "_en vie_"

### Objectifs

- Créer des intéractions entre les joueurs
- Générer un multiplicateur qui s'adapte au gagnant et du niveau du salon

### Critères d'acceptation

- Il faut que la mise soit strictement positive
- Chaque joueur doit s'être créer un compte

### Maquette

## EPIC-2 - Machine à sous

### Description

Il s'agit d'un jeu solo. Le joueur indique la somme qu'il mise via un joystick puis lance la génération aléatoires des combinaisons via un bouton. Les combinaisons sont les suivantes:

| titre        | combinaison | multiplicateur |
| ------------ | ----------- | -------------- |
| Méga jackpot | 777         | 100            |
| Jackpot      | xxx         | 10             |
| Suite        | xyz/zyx     | 5              |
| Sandwich     | xyx         | 2              |
| (Im)pair     | ace/bdf     | 2              |

Il y a un bonus si parmi ces combinaisons, sauf pour (méga) jackpot, un 7 est affiché. Pour chaque 7, c'est + 0.5 au multiplicateur. Cependant, s'il n'y aucune combinaison mais qu'il y a UN 7, le joueur récupère 50% de sa mise et s'il y a DEUX 7, il récupère sa mise.

### Objectifs

- pouvoir gagner de l'argent sans sociabiliser

### Critères d'acceptation

- Il faut que la mise soit strictement positive et inférieur à son solde maximum
- Avoir un compte

### Maquette

## EPIC-3 - Gestion de compte

### Description

Cet EPIC regroupe toutes les fonctionnalités liées à la gestion des comptes sur la plateforme. Il permet aux utilisateurs de créer, modifier, personnaliser et supprimer leur compte. Il inclut également l'ajout/modification d'une photo de profil.

### Problèmes à résoudre

Les utilisateurs doivent pouvoir :

- Créer et gérer leur compte de manière autonome et sécurisée.
- Se connecter et se déconnecter rapidement.
- Mettre à jour leurs informations personnelles et leurs préférences.

L'enjeu est d'offrir une expérience utilisateur fluide et sécurisée qui encourage l'engagement et la fidélisation.

### Objectifs

- Création et suppression de compte : Permettre aux utilisateurs de s'inscrire rapidement et de supprimer leur compte si nécessaire.
- Gestion de compte : Offrir une interface intuitive pour modifier et personnaliser les informations personnelles.
- Photo de profil : permettre à l'utilisateur d'un peu personnalisé son compte et la manière dont les autres joueurs le voient

### Critères d'acceptation

- L'utilisateur peut créer son compte en fournissant les informations obligatoires.
- La suppression du compte demande une confirmation explicite et supprime toutes les données associées.
- L'utilisateur peut modifier ses informations personnelles et voir les changements en temps réel.

### Maquette

## EPIC-4 - Salon/Matchmaking

### Description

### Objectifs

### Critères d'acceptation

### Maquette
