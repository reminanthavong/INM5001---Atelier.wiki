# Consigne
1. La durée de la présentation est de 25 minutes maximum (c’est court) et vous êtes pénalisés si vous dépassez
1. Pas plus de 12-14 diapos + démo du logiciel
1. Vous pouvez confier la présentation devant le groupe à un seul membre ou à plusieurs, c’est votre décision
1. Si vous voulez que plusieurs personnes présentent le projet, assurez-vous d’harmoniser votre présentation (acétates) et de respecter la limite de temps
1. L’ordre des présentations se fera sur une base de “premier arrivé-premier servi” ou tirage au sort si pas de volontaire. Arrivez à l’heure!
1. Assurez-vous d’avoir testé votre présentation au cours précédant. Si vous perdez du temps avec des problèmes techniques, vous perdez du temps de présentation.


# Contenu
* Introduction + Présentation de l’équipe, rôles et responsabilités
* Les technologies utilisées (langages, BD, etc)
* L’architecture et la conception de l’application
* Retour obligatoire sur votre expérience avec
1. * L’analyse, la planification et le gestionnaire de tâches
1. * Le processus de travail avec Git
1. * Les tests automatisés
* Les problèmes rencontrés et les leçons apprises
* Démo des fonctions du logiciel, et des tests

## Présentation de l’équipe, rôles et responsabilités

L’équipe est formé de quatre membres.

| Membres  | Rôles |
| ------------- | ------------- |
| Rémi Nanthavong  | Propriétaire, coordonateur, développeur |
| Mourad  Latoui | Développeur |
| Kayla Louis  | Développeur, rédaction de la documentation |
| Alexandre Lauzon | Développeur  |

## Les technologies utilisées (langages, BD, etc)

![](https://github.com/reminanthavong/INM5001---Atelier/blob/master/Les%20technologies%20utilis%C3%A9es.png?raw=true)

## L’architecture et la conception de l’application

![](https://github.com/reminanthavong/INM5001---Atelier/blob/master/Vision%20Globale.png?raw=true)
![](https://github.com/reminanthavong/INM5001---Atelier/blob/master/Graph.png)

## Retour obligatoire sur votre expérience avec
### L’analyse, la planification et le gestionnaire de tâches
**Analyse:** Comment générer automatiquement un horaire hebdomadaire? On avait une idée globales du produit final. En équipe on n'a découpé la solution partie par partie (BD à Web). En commencant par le schéma de la BD, une fois c'était fait, comment on allait faire (à partir du WEB) les requêtes vers la BD. 

Pour la partie WEB, on a décidé d'utiliser du JavaScript (TypeScript). On a organisé nos fonctions par page (Login, Afficher Horaire, Gestion Horaire, Gestion Employés, Page Employés).

Vue qu'on n`était tous nouveau dans la programmation WEB, donc est aller avec du NodeJS avec Express parce que le learning curve était plus facile et pour avoir un livrable. Par la suite, on a choisi VUEJS.

**Planification:** Le travail d'équipe et la communication étaient nos élément clés. Un groupe Facebook pour les mis-à-jour et un SCRUM hebdomadaire. On n'a pas eu de besoin pour faire un daily SCRUM. Chaque lundi on se rencontrait. On passe à travers le board ASANA pour avoir un statue de nos priorité (Block, Besoin d`aide).

On s`est fixer un objectif (SPRINT) au deux semaine (parfois 3) pour s`assurer qu`on est à la bonne voie. Le projet était divisé en MVP.

**MVP 1:** Avoir un site web dans le cloud avec les fonctions de base

**MVP 2:** Frontend VUEJS, les tests et la fonction pour générer l`horaire
			   
**ASANA:** Simple pas beaucoup features mais assez pour nous

### Le processus de travail avec Git

On n'a mis en place un repertoire GITHUB avec deux branches (Master et test). La branche test servait au dévoloppement de notre application, donc c'était la branche qui bougait le plus. 
Une fois qu'on que tout le monde a fini leur partie. On révisait le tout en équipe et si tout le monde est satisfait, on le push vers la branche master.
Durant la session, on n'a pas eu de problème. On avait nos propre heure de travail donc notre GIT n`a jamais 'brisé'.

### Les tests automatisés
Learn from scratch

## Les problèmes rencontrés et les leçons apprises

**Au niveau technique**

Dans l’ensemble, ce qui a été difficile, c’est de se familiariser avec un nouvel environnement de travail., de nouvelles librairies et de nouveaux outils. Aucun de nous n’avions travaillés avec nodejs. Cela a été tout un apprentissage. Nous manquons tous d’expérience.

Nous avons également perdu beaucoup de temps à tenter d’utiliser typescript pour ce projet, langage qu’aucun de nous ne connaissions. Pour nous faciliter le travail, nous avons finalement décider d’utiliser javascript.

Lier Frontend et Backend

Apprendre VUEJS

Limition API

Tradruire NODEJS en VUEJS

Refactor

Librairy test

**Au niveau organisationnel**

Nous avons une bonne communication. Nous n’avons pas rencontré de problème organisationnel.

**Solution trouvées aux difficultés**

Chacun de nous avions une partie spécifique à travailler. Ce qui nous aide est travailler en équipe et de demander de l’aide aux autres membres lorsque nous sommes bloqués. 

Nous avons également chacun mis beaucoup de temps et d’effort. Chacun de nous à dû faire de la recherche, lire des exemples et écouter des tutoriels sur youtube pour apprendre.

**Leçons apprises**

Chacun de nous a appris des leçons différentes. Un des membres aurait commencé tout de suite à utiliser javascript pour ne pas perdre de temps avec typescript. Un autre a manqué de temps et aurait dû commencer à travailler plus tôt au lieu d’essayer de tout comprendre avant de s’y mettre. 

Programmer en full stack
Commencer avec un technologie moderne

## Démo des fonctions du logiciel, et des tests

https://dashboard.heroku.com/pipelines/a66e71a2-0cd4-4d6f-9566-01931c6525b5
https://prodcalendrier.herokuapp.com/