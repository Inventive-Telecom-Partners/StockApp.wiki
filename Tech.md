# Choix des technologies & Méthodologie

Lorsque l'on pense à réaliser un projet, quelque qu'il soit, il est important de se renseigner sur les outils que l'on va utiliser pour le réaliser. Plusieurs choix s'offraient à moi afin de réaliser le projet 'Inventive Inventory', chacun avec leurs avantages et inconvénients. Je me suis renseigner sur les outils disponibles et ai donc choisi de travailler avec les différents outils suivants :

## Méthodologie

Pour ce qui est de la méthodologie utilisée pour la création de ma solution web de gestion d'inventaire, j'ai décidé de m'inspirer de la méthode SCRUM ou agile vu en cours, tout en l'adaptant à mes besoins, habitudes et contraintes.
Mon temps de réalisation étant restreint dû à mon changement de sujet de TFE, j'ai du adapter certains délais standard de la méthode SCRUM.
Ma méthode SCRUM consistait en :

- Des User Stories basées sur les fonctionnalités du projet à implémenter (sans rentrer dans les détails de chaque)
- Des Sprints de 2 à 3 jours max pour lesquels je devais faire une User Story.
- Un retour client régulier (environ 1 fois toutes les semaines, semaines et demi).

Du au temps restreint m'étant accordé, je n'ai pas mis en place de Trello (gestionnaire de tâches) ni de clockify (gestionnaire de temps). Ces deux outils ont été envisagé mais n'ont pas été utilisé pour ce projet. Ce sont deux outils très pratique pour manager l'avancement d'un projet depuis son début jusqu'à sa fin.

## Front-End

### Langage de programmation

Choix possibles : Javascript, Python, PHP, ...

- Choix final: <b><u>PHP</u></b>

J'ai décidé d'utiliser <b>PHP</b> comme langage de programmation car ce dernier regroupait, à mon sens, plus de points positifs que négatifs (CF tableau ci-dessous).

|Pour|Contre|
|:--:|:--:|
|<ul><li> C'est le langage de programmation le plus utilisé pour la création d'application web encore aujourd'hui! </li><li> C'est le langage de développement web à partir duquel sont construit la plupart des CMS (Wordpress, Joomla, Prestashop, ...). </li><li> Ce langage est présent depuis longtemps et a eu le temps de murir et de perfectionner mais aussi d'acquérir une grande communauté (facilité de trouver des tutoriels). </li><li> Il y a la possibilité d'utiliser PHPmyAdmin pour administrer sa propre base de données depuis l'interface web, ce qui permet de centraliser les implémentations dans le browser. </li><li> PHP dispose de plusieurs frameworks faciles à prendre en main (dont celui choisi ici : Laravel). </li><li> Open source et gratuit. </li><li> Facile à prendre en main. </li><li> Il y a beaucoup de ressources disponibles en PHP (librairies, templates, ...) </li></ul>|<ul><li> Il ne convient pas aux applications web de grande envergure basées sur le contenu. </li><li> Il existe d'autres langage de programmation web plus récent et qui commence à devenir populaire. </li><li> Certains sites font état d'une sécurité moins accrues en PHP. </li><li> Il n'est pas le langage le plus performant. </li></ul>|

Au vu de ce tableau, les inconvénients trouvés ne justifient pas un autre choix de langage de programmation si ce n'est l'aspect sécurité (dans un premier temps et peut-être tout au long de la vie de l'application, celle-ci ne sera accessible qu'en interne).
Outre les aspects plus techniques et après réflexion et analyse, j'ai été convaincu par l'idée d'apprendre un nouveau langage de programmation web afin d'étoffer mes connaissances et ai été surpris par la quantité de ressources disponibles à cet effet.

### Framework

Choix possibles : Laravel, Symphony, CodeIgniter, ...

- Choix final: <b><u>Laravel</u></b>

J'ai décidé d'utilisé <b>Laravel</b> comme framework PHP car ce dernier regroupait, à mon sens, plus de points positifs que négatifs (CF tableau ci-dessous).

|Pour|Contre|
|:--:|:--:|
|<ul><li> Architecture MVC permettant une lisibilité accrue et une structure homogène au code. Bonne répartition des rôles de chaque parties du code. </li><li> Utilise les dernières fonctionnalités de PHP. </li><li> Plusieurs services déjà intégrés et prêt à être configuré (mail, authentification, phpmyadmin, migrations, ...) </li><li> Outil intégré pour la ligne de commande : artisan. </li><li> Documentation très bien fichues et pléthore de tutoriels en tout genre. </li><li> Routage intelligent. </li><li> Facile à prendre en main. </li></ul>|<ul><li> Ne prends pas en charge built-in des fonctions de paiement. </li><li> N'est pas optimal pour les applications mobiles. </li><li> Certaines mises à niveau peuvent poser souci. </li></ul>|

Au vu de ce tableau, les inconvénients trouvés ne justifient pas un autre choix de framework si ce n'est l'aspect des mise-à-jour (malheureusement il semblerait que ce soit un problème inhérent aux frameworks PHP).
Outre les aspects plus techniques et après réflexion et analyse, j'ai été séduit aussi par l'architecture MVC que j'affectionne tout particulièrement.

## Back-End

### Hébergement
Pour ce qui est de l'hébergement, deux possibilités s'offrent à moi : 
- (1) L'application est en ligne et est disponible en dehors du réseau interne.
- (2) L'application est en interne et n'est disponible que depuis l'intérieur du réseau.

(1) Pour la première possibilité, je choisi d'utiliser Hostinger tout bonnement et simplement car je possède un compte chez cet hébergeur et qu'aucun frais supplémentaire ne me sera demandé afin d'héberger cet application web. J'avais au préalable choisi HerokuApp mais j'ai été récemment déçus de l'hébergement, le déploiement automatique via github ne se passant plus du tout bien.

(2) Pour la deuxième possibilité, je choisi d'héberger mon serveur avec les instructions interne à la boite et me plis donc aux exigences du client en terme d'hébergement.

### Base de donnée
Choix possibles : MySQL, PostgreSQL, MariaDB, ...

- Choix final: <b><u>MySQL</u></b>

## Gestionnaire de version
Pour le gestionnaire de version, je me suis tourner vers github car c'est un des plus connus du marchés mais aussi que j'y suis plutôt habitué. Je ne dois donc relativement rien apprendre sur sa gestion ce qui me fait gagner un précieux temps.