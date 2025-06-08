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

- **EPIC-1 - Menteur** : Faire une partie de menteur à 2 ou plus

- **EPIC-2 - Machine à sous** : Lancer une partie et récupérer sa mise \* un multiplicateur dépendant de la combinaison obtenue

- **EPIC-3 - Gestion de compte** : Permet la gestion de compte utilisateur:

  - création d'un compte
  - modification d'un compte
  - ajouter/modifier une photo de profil

- **EPIC-4 - Salon/Matchmaking** : rejoindre un salon (privé) pour jouer avec d'autres jouers et s'entrainer contre des bots

- **EPIC-5 - Statistiques de compte** : Pouvoir voir combien de partie ont été jouées, l'argent gagné ou perdu

- **EPIC-6 - Solde** : Ajouter/retirer de l'argent ainsi qu'ajouter une limite pour se restreindre

- **EPIC-7 - Frontend** : Naviguer au dans le site web

- **EPIC-8 - Chat** : systeme de communication en temps réel

- **EPIC-9 - Roulette** : Lancer une partie et récupérer sa mise selon le résultat

# 3. User Stories

## EPIC-1 - Menteur

### Description

Avant que la partie commence, chaque joueur mise une somme. Le gagnant récupère sa mise en fonction des niveaux des joueurs du salon. Par exemple, un joueur un bas niveau gagnera plus dans un lobby avec des joueurs de haut niveau qu'inversement.
Chaque joueur récupère un nombre de carte égal. Le premier joueur pose une carte face visible en déclarant la couleur de cette dernière. Ensuite, chacun à son tour, les joueurs posent une ou deux cartes face cachée en déclarant la couleur de la carte face visible. Si un joueur pense que celui qui le précède ment sur la carte placée, il peut dire "MENTEUR". Le joueur qui s'est trompé doit jouer à une roulette russe afin de savoir s'il est exclu de la partie ou non. Le jeu reprend avec le joueur suivant qui déclare une couleur. Le jeu continue jusqu'à ce qu'un joueur ne possède plus de carte ou s'il n'y en a plus qu'un "_en vie_"

### Objectifs

- Créer des intéractions entre les joueurs
- Générer un multiplicateur qui s'adapte au gagnant et du niveau du salon
- augementer de niveau en fonction de son classement

### Critères d'acceptation

- Il faut que la mise soit strictement positive
- Chaque joueur doit s'être créer un compte

### Maquette

## EPIC-2 - Machine à sous

### Description

Il s'agit d'un jeu solo. Le joueur indique la somme qu'il mise via un joystick puis lance la génération aléatoires des combinaisons via un bouton. Les combinaisons sont les suivantes:

| titre        | combinaison | multiplicateur | exemple   |
| ------------ | ----------- | -------------- | --------- |
| Méga jackpot | 777         | 100            | 777       |
| Jackpot      | xxx         | 10             | 222       |
| Suite        | xyz/zyx     | 5              | 123 / 321 |
| Sandwich     | xyx         | 2              | 121       |
| (Im)pair     | ace/bdf     | 2              | 111 / 222 |

Il y a un bonus si parmi ces combinaisons, sauf pour (méga) jackpot, un 7 est affiché. Pour chaque 7, c'est + 0.5 au multiplicateur. Cependant, s'il n'y aucune combinaison mais qu'il y a UN 7, le joueur récupère 50% de sa mise et s'il y a DEUX 7, il récupère sa mise.

### Objectifs

- pouvoir gagner de l'argent en générant une suite de 3 chiffres (combinaison) => en jouant une partie

### Critères d'acceptation

- Il faut que la mise soit strictement positive et inférieur à son solde maximum
- Avoir un compte

### Maquette

#### maquette electronique

![maquette electronique](IMG/maquette_electro.png)

#### maquette des afficheurs

![maquette afficheur](IMG/affichge_combi.png)

## EPIC-3 - Gestion de compte

### Description

Cet EPIC regroupe toutes les fonctionnalités liées à la gestion des comptes sur la plateforme. Il permet aux utilisateurs de créer, modifier, personnaliser et supprimer leur compte. Il inclut également l'ajout/modification d'une photo de profil. Chaque utilisiteur possède aussi un niveau reflétant son expérience sur l'application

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

**Page d'inscription**
![alt text](IMG/maquette_inscription_v1-1.png)

**Page de login**
![alt text](IMG/page%20login.png)

## EPIC-4 - Salon/Matchmaking

### Description

Cet EPIC vise à permettre aux utilisateurs de rejoindre des salons pour jouer avec d'autres joueurs ou s'entraîner contre des bots. Les salons peuvent être publics ou privés, offrant ainsi une expérience personnalisée et adaptée aux préférences des joueurs. Cette fonctionnalité est essentielle pour favoriser l'interaction sociale et offrir des options de jeu variées.

### Objectifs

- **Faciliter les interactions sociales :** Permettre aux joueurs de se regrouper dans des salons pour jouer ensemble et discuter.
- **Offrir des options de jeu variées :** Les joueurs peuvent choisir de jouer contre d'autres joueurs ou contre des bots pour s'entraîner.
- **Créer des salons privés :** Les utilisateurs peuvent créer des salons protégés par un mot de passe pour jouer uniquement avec des amis.
- **Améliorer l'expérience utilisateur :** Offrir une interface intuitive pour rejoindre ou créer des salons rapidement.

### Critères d'acceptation

- Les utilisateurs doivent être connectés pour rejoindre ou créer un salon.
- Les salons privés doivent être protégés par un mot de passe défini par le créateur.
- Les joueurs doivent pouvoir voir la liste des salons disponibles, avec des informations telles que le nombre de joueurs présents et le type de salon (public/privé).
- Les bots doivent être configurables (niveau de difficulté, nombre, etc.) pour les salons d'entraînement.
- Les salons doivent permettre une communication en temps réel entre les joueurs.
- Un salon doit se fermer automatiquement si tous les joueurs le quittent.

### Maquette

## EPIC-5 - Statistiques de compte

### Description

Cet EPIC vise à fournir aux utilisateurs un aperçu détaillé de leurs performances et de leurs activités sur la plateforme. Les statistiques incluent des informations telles que le nombre de parties jouées, les gains ou pertes d'argent, et d'autres données pertinentes pour suivre leur progression. Cette fonctionnalité permet aux utilisateurs de mieux comprendre leur expérience de jeu et de s'améliorer.

### Objectifs

- **Suivi des performances :** Permettre aux utilisateurs de consulter leurs statistiques personnelles, comme le nombre de parties jouées et les résultats obtenus.
- **Analyse des gains et pertes :** Fournir un résumé des gains ou pertes financiers pour aider les utilisateurs à gérer leur solde.
- **Encourager l'engagement :** Motiver les utilisateurs à jouer davantage en leur montrant leur progression et leurs réalisations.
- **Personnalisation :** Offrir des statistiques adaptées aux différents types de jeux disponibles sur la plateforme.

### Critères d'acceptation

- Les utilisateurs doivent être connectés pour accéder à leurs statistiques.
- Les statistiques doivent inclure :
  - Nombre total de parties jouées.
  - Nombre de victoires et de défaites.
  - Gains et pertes financiers.
  - Temps total passé à jouer.
- Les données doivent être mises à jour en temps réel après chaque partie.
- Une interface claire et intuitive doit permettre aux utilisateurs de consulter leurs statistiques facilement.

### maquette

![alt text](IMG/maquette_page_de_statistique_v1.png)

## EPIC-6 - Solde

### Description

Cet EPIC vise à permettre aux utilisateurs de gérer leur solde financier sur la plateforme. Les utilisateurs pourront ajouter ou retirer de l'argent de leur compte, ainsi que définir une limite pour se restreindre dans leurs dépenses. Cette fonctionnalité est essentielle pour offrir une gestion financière responsable et transparente, tout en garantissant une expérience utilisateur fluide.

### Objectifs

- **Gestion des fonds :** Permettre aux utilisateurs d'ajouter ou de retirer de l'argent de leur compte en toute simplicité.
- **Contrôle des dépenses :** Offrir la possibilité de définir une limite de solde pour éviter les excès.
- **Sécurité :** Assurer que toutes les transactions financières soient sécurisées et traçables.
- **Transparence :** Fournir un historique clair des transactions effectuées par l'utilisateur.

### Critères d'acceptation

- Les utilisateurs doivent être connectés pour accéder à la gestion de leur solde.
- Les utilisateurs doivent pouvoir :
  - Ajouter de l'argent à leur solde via des moyens de paiement sécurisés.
  - Retirer de l'argent de leur solde, dans la limite des fonds disponibles.
  - Définir une limite de solde pour restreindre leurs dépenses.
- Un message d'erreur doit apparaître si :
  - L'utilisateur tente de retirer plus que son solde disponible.
  - L'utilisateur tente d'ajouter ou de retirer un montant invalide (par exemple, un montant négatif).
- Un historique des transactions doit être accessible, incluant :
  - La date et l'heure de chaque transaction.
  - Le type de transaction (ajout/retrait).
  - Le montant de la transaction.
- Les transactions doivent être confirmées par l'utilisateur avant d'être finalisées.

### Maquette

## EPIC-7 - Frontend de l'application

### Description

Cet EPIC regroupe toutes les fonctionnalités liées à l'interface utilisateur (frontend) de l'application. Il vise à offrir une expérience utilisateur fluide, intuitive et esthétique pour naviguer entre les différentes fonctionnalités. Cela inclut la conception des pages, la navigation, les interactions dynamiques et la compatibilité avec différents appareils (desktop, tablette, mobile).

### Objectifs

- **Interface intuitive :** Concevoir une interface claire et facile à utiliser pour tous les utilisateurs.
- **Navigation fluide :** Permettre une navigation rapide et cohérente entre les différentes sections de l'application.
- **Design attractif :** Offrir un design moderne et attrayant pour améliorer l'expérience utilisateur.
- **Interactivité :** Intégrer des animations et des interactions dynamiques pour rendre l'application plus engageante.

### Critères d'acceptation

- Les utilisateurs doivent pouvoir naviguer facilement entre les différentes sections (salons, statistiques, gestion de compte, etc.).
- Les boutons, formulaires et autres éléments interactifs doivent être fonctionnels et accessibles.
- Les pages doivent se charger rapidement pour offrir une expérience fluide.
- Les erreurs (par exemple, formulaire incomplet) doivent être affichées de manière claire et compréhensible.
- Les éléments visuels doivent respecter une charte graphique cohérente.

### Maquette

## ![alt text](IMG/maquette_accueil_v3.png)

## EPIC-8 - chat

### Description

Cet EPIC regroupe toutes les fonctionnalités liées au système de communication en temps réel entre les joueurs. Il vise à créer une expérience sociale engageante sur la plateforme de casino en permettant aux utilisateurs d'interagir dans des salons dédiés à chaque jeu. Cette composante sociale transforme l'expérience de jeu individuelle en une activité communautaire, favorisant la rétention et l'engagement des utilisateurs.

### Objectifs

* **Communication en temps réel** : Permettre aux joueurs d'échanger instantanément via un système de messagerie fluide.
* **Salons spécialisés** : Offrir des espaces de discussion dédiés à chaque jeu (machine à sous, poker, roulette) ainsi qu'un salon général.
* **Intégration avec les jeux** : Assurer une transition fluide entre l'expérience de jeu et la communication sociale.
* **Notifications intelligentes** : Informer les utilisateurs des activités pertinentes sans surcharger leur expérience.
* **Engagement communautaire** : Favoriser les interactions entre joueurs pour créer un sentiment d'appartenance.

### Critères d'acceptation

* Les messages doivent être transmis instantanément entre les utilisateurs connectés au même salon.
* Le système doit afficher clairement le nombre d'utilisateurs présents dans chaque salon.
* L'interface de chat doit s'intégrer harmonieusement avec le design global de l'application.

# User Stories

# 4 User Stories

## EPIC-1 - Menteur

- **Me01 En tant que joueur**, je veux pouvoir miser une somme avant le début de la partie, afin de participer au jeu.
- **Me02 En tant que joueur**, je veux pouvoir accuser un autre joueur de mentir sur sa carte, afin de rendre le jeu interactif et stratégique.
- **Me03 En tant que joueur**, je veux que le gagnant récupère les mises en fonction des niveaux des joueurs, afin de récompenser les parties équilibrées.
- **Me04 En tant que joueur**, je veux pouvoir jouer à une roulette russe si je suis accusé à tort, afin d'ajouter un élément de suspense au jeu.

---

## EPIC-2 - Machine à sous

- **Ma01 En tant que joueur**, je veux pouvoir miser une somme via une interface simple, afin de lancer une partie de machine à sous.
- **Ma02 En tant que joueur**, je veux que les combinaisons gagnantes soient affichées clairement, afin de comprendre mes gains.
- **Ma03 En tant que joueur**, je veux recevoir un bonus si un 7 apparaît dans une combinaison, afin d'augmenter mes chances de gagner.
- **Ma04 En tant que joueur**, je veux récupérer une partie de ma mise si aucune combinaison n'est gagnante mais qu'un 7 est présent, afin de limiter mes pertes.
- **Ma05 En tant que développeur**, je veux envoyer les données des parties jouées vers Firebase, afin de les stocker pour une analyse future.
- **Ma06 En tant que développeur**, je veux récupérer les données des parties depuis Firebase, afin de les afficher dans l'application.
- **Ma07 En tant que développeur**, je veux envoyer les données des parties jouées vers MariaDB, afin de les sauvegarder dans une base de données relationnelle.

---

## EPIC-3 - Gestion de compte

- **G01 En tant qu'utilisateur**, je veux pouvoir créer un compte en fournissant mes informations personnelles, afin d'accéder aux fonctionnalités de la plateforme.
- **G02 En tant qu'utilisateur**, je veux pouvoir modifier mes informations personnelles, afin de garder mon compte à jour.
- **G03 En tant qu'utilisateur**, je veux pouvoir ajouter ou modifier une photo de profil, afin de personnaliser mon compte.
- **G04 En tant qu'utilisateur**, je veux pouvoir supprimer mon compte avec une confirmation explicite, afin de garantir la sécurité de mes données.

---

## EPIC-4 - Salon/Matchmaking

- **S01 En tant que joueur**, je veux pouvoir rejoindre un salon public, afin de jouer avec d'autres joueurs.
- **S02 En tant que joueur**, je veux pouvoir créer un salon privé avec un mot de passe, afin de jouer uniquement avec mes amis.
- **S03 En tant que joueur**, je veux voir la liste des salons disponibles avec des informations comme le nombre de joueurs présents, afin de choisir un salon adapté.
- **S04 En tant que joueur**, je veux pouvoir configurer des bots dans un salon, afin de m'entraîner ou compléter une partie.
- **S05 En tant que joueur**, je veux pouvoir discuter en temps réel avec les autres joueurs dans un salon, afin de rendre l'expérience plus interactive.

---

## EPIC-5 - Statistiques de compte

- **SC01 En tant qu'utilisateur**, je veux pouvoir consulter le nombre total de parties que j'ai jouées, afin de suivre mon activité sur la plateforme.
- **SC02 En tant qu'utilisateur**, je veux pouvoir voir mes gains et pertes financiers, afin de mieux gérer mon solde.
- **SC03 En tant qu'utilisateur**, je veux pouvoir consulter mes victoires et défaites, afin de suivre ma progression.
- **SC04 En tant qu'utilisateur**, je veux voir un graphique de mes performances au fil du temps, afin de visualiser ma progression.

---

## EPIC-6 - Solde

- **SO01 En tant qu'utilisateur**, je veux pouvoir ajouter de l'argent à mon solde via un moyen de paiement sécurisé, afin de participer aux jeux.
- **SO02 En tant qu'utilisateur**, je veux pouvoir retirer de l'argent de mon solde, afin de récupérer mes gains.
- **SO03 En tant qu'utilisateur**, je veux pouvoir définir une limite de solde, afin de contrôler mes dépenses.
- **SO04 En tant qu'utilisateur**, je veux pouvoir consulter un historique de mes transactions, afin de garder une trace de mes opérations financières.
- **SO05 En tant qu'utilisateur**, je veux recevoir un message d'erreur si je tente une transaction invalide, afin d'éviter les erreurs.

## EPIC-7 - Frontend de l'application

- **F01 En tant qu'utilisateur**, je veux que l'interface soit claire et intuitive, afin de naviguer facilement dans l'application.
- **F03 En tant qu'utilisateur**, je veux que les pages se chargent rapidement, afin de ne pas perdre de temps.
- **F04 En tant qu'utilisateur**, je veux que les erreurs soient affichées clairement, afin de comprendre ce qui ne fonctionne pas.
- **F05 En tant qu'utilisateur**, je veux que les boutons et formulaires soient fonctionnels et accessibles, afin de pouvoir interagir facilement avec l'application.
- **F06 En tant qu'utilisateur**, je veux que l'application ait un design moderne et attrayant, afin de rendre mon expérience agréable.
- **F07 En tant qu'utilisateur**, je veux pouvoir accéder rapidement aux fonctionnalités principales depuis un tableau de bord, afin de gagner du temps.

## EPIC-8 - Chat

- **CHAT-1 En tant qu'utilisateur**, je veux pouvoir envoyer et recevoir des messages dans un salon général.
- **CHAT-2: En tant qu'utilisateur**, je veux pouvoir accéder à un salon de jeux.
- **CHAT-3: En tant qu'utilisateur**, je veux voir le nombre de personnes présentes dans chaque salon.
- **CHAT-4: En tant qu'utilisateur**, je veux pouvoir facilement naviguer entre les différents salons de discussion.

## EPIC-9 - Roulette


- **RO-01 En tant que** joueur, **il faut** que la balle tourne sur la roulette **afin de** connaître le numéro gagnant.
- **RO-02 En tant que** joueur, **il faut** miser de l'argent **afin de** connaître le résultat.
- **RO-03 En tant que** joueur, **il faut** le résultat soit mis à jour **afin de** connaitre son profit ou sa perte.
- **RO-04 En tant que** joueur, **il faut** que la roulette et les différents emplacement soit disponible **afin de** miser.
