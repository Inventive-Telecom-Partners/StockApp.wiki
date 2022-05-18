Dans le cadre de mon travail étudiant chez Inventive Telecom Partners, j'ai été amené à devoir gérer l'inventaire afin d'aider mes collègues techniciens/ingénieurs à trouver le matériel nécessaire lors d'intervention mais aussi pour aider mes collègues de l'administration à avoir un aperçu du stock de la manière la plus fidèle possible. Au départ la gestion de l'inventaire se faisait simplement par le rapide tour mensuel de chaque stock afin de noter les entrées et sorties par rapport au mois d'avant.</br>
Cette solution, bien que relativement facile à faire comprenait 2 problèmes majeurs :

<ul>
<li>La méthode était extrêmement chronophage.</li>
<li>Les informations du stock n'était à 100% fiable qu'au relevé de l'inventaire, donc une fois/mois.</li>
</ul>
C'est dans cette optique que j'ai décidé de mettre en place un petit logiciel web intranet de gestion des stocks permettant ainsi aux personnes de l'entreprise d'avoir une meilleur vue et en temps réel de l'état de l'inventaire. J'ai décidé de faire de ce sujet mon sujet de TFE afin de permettre à l'entreprise dans laquelle je travaille de profiter de cette application.

### Navigation dans le wiki

### Cahier des charges

Afin de mener à bien ce projet et afin de m'organiser dans mon travail, j'ai établi un cahier des charges dont voici les différents points :

- [x] Première discussion avec le <b>client</b> afin d'établir les fonctionnalités essentielles de l'application web ainsi qu'organiser des rencontres et retours (cf. méthodologie SCRUM).
- [x] Etablissement d'une base de données et des premières esquisses de pages web(1er jet).
- [ ] Page d'accueil = Page d'entrée de stock (In/Out) + bouton login
- [ ] Mise en place du système de login (admin = + de droit)
- [ ] Page User
  - [ ] Création d'une sidebar affichant chaque widget (sections disponible)
  - [ ] Widget de changement d'information de profil
  - [ ] Widgets pour les graphiques permettant de voir les infos de stock (personel)
  - [ ] Widget pour générer un tableau IN-OUT du mois, du jour ou de la semaine afin de pouvoir envoyer le canva par mail.
- [ ] Page admin (Même page que l'User mais avec des accès en plus)
  - [ ] Création d'une sidebar affichant chaque widget (sections disponible)
  - [ ] Widget de modification de stock, de logique de stock, etc
  - [ ] Widget de rapport (choix mensuel/hebdomadaire/journalier)
  - [ ] Widget de modification | ajout | suppression d'user
  - [ ] Affichage d'un élément en forme ebay afin de pouvoir le vendre au besoin sur ebay (possibilité d'ajout d'autres canvas de vente)
- [ ] Mise en place de l'application web sur un hébergeur Hostinger ou solution personnel.
- [ ] Ajout de la possibilité d'entrée le nom USER via tag
- [ ] Ajout d'un rapport excel mensuel / hebdomadaire/ journalier reprenant les informations in/out (par mail si possible sinon par téléchargement).

### Notes

Ne pas oublier :

- Ajout d'un diagramme des pages frontend et des liens quand on click sur une page (tu click sur une page ==> va vers tel page depuis la tu click et ==> va vers tel page) En gros, diagramme montrans les relations de chaques pages.
- Descriptif de chaque pages avec leurs utilités (d'abord gros schéma puis chaque page décrite)
- Mettre les esquisses de pages potentiellement aussi pour montrer ce qui a été fait en terme de design au départ.
- Ajout des informations concernant la législation sur les stocks (afin de voir ce qui pourrait être amélioré et la recherche préalable effectuer)
- Télécharger d'abord toutes les données et ensuite les traiter (pas faire au cas par cas => privilégie la performance à la sécurité car pas )
- Hébergement soit sur Hostinger (pro) soit sur notre propres serveur (soluce final si le temps)
- Se renseigner sur comment mettre en place la lecture d'un tag afin d'en récupérer juste les infos et savoir identifier le tag par rapport aux autres.
- Ajout d'une photo représentant la méthodologie scrum!
- Explication des différentes tables et leurs rôles (bdd)
- Potentiel ajout de la réinitialisation de mdp.
- Ajout d'une liste des outils utilisés pour entrer les informations (badge, lecteur, scanner, ...)
- Finir choix Tech BDD
- Créer les US
- Mettre en place le template AdminLTE sur Laravel, créer le nom des premières pages
