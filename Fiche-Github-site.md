<h1 align="center"> Fiche Github (site web) </h1>

> [!IMPORTANT] Auteur de la fiche : BOICOS Bari-joris; Propriétaire du dépôt : NGO jonathan 

![Banner Illustration](public/images/github_illustration_banner.jpg)

## Sommaire
- [Références](#références)
- [Sommaire](#sommaire)
- [Introduction](#introduction)
  - [Git](#git)
  - [Github](#github)
- [Initialisation - Créer un *Repository*](#initialisation---créer-un-repository)
  - [Qui a les droits ?](#qui-a-les-droits-)
  - [Remplir les détails](#remplir-les-détails)
- [Remplir le *repository*](#remplir-le-repository)
  - [Comment github reconnait ces fichiers ?](#comment-github-reconnait-ces-fichiers-)
  - [Liste des fichiers reconnus par Github](#liste-des-fichiers-reconnus-par-github)
- [Contribuer au *repository*](#contribuer-au-repository)
  - [Les branches](#les-branches)
  - [Les pull requests](#les-pull-requests)
    - [Côté contributeur](#côté-contributeur)
      - [Créer la PR](#créer-la-pr)
      - [Après un retour](#après-un-retour)
    - [Côté reviewer](#côté-reviewer)
  - [Les *issues*](#les-issues)
  - [Les templates](#les-templates)
- [Annexe](#annexe)
  - [Créer un super readme](#créer-un-super-readme)


## Introduction

Vous avez surement lu (ou pas encore) la [fiche explicative de Git](FicheGit.pdf); Voici un résumé rapide de ce que vous devez savoir sur **Git** et **Github**

### Git
<img src="public/images/Git_icon.png" align="right"
     alt="Logo Git" width="120">

C'est un logiciel / un outil en ligne de commandes, un gestionnaire de version (*versionning*). C'est le moteur de votre versionning, il gère : les commits, les versions précédentes, les branches....

Vous pouvez vous en servir pour un versionning seulement local ou distant (guthub, Gitlab...)

### Github
<img src="public/images/github_logo.jpg" align="right"
     alt="Logo Github" width="120">

C'est le site web, l'hébergeur de votre travail. Sit Git est le moteur, Github est la vitrine : revue de codes, *issues*, *pull requests*.
[Github](www.github.com) est autant un standard que Git en entreprise, même si il existe des équivalents qui tournent sur le moteur Git (voir [GitLab](www.gitlab.com)).

> [!WARNING] Maitrisé Github et ses outils quand on est seul sur un projet n'est pas très utile, mais ça le devient quand vous avez un groupe de travail, des rendus et des méthodologies souvent en entreprises.

Donc faire des *pull requests* et ouvrir des *issues* et plus communs que ce que vous pouvez croire.

> Cette Fiche vise à couvrir les fonctionnalités de Github et les bonnes pratiques a adopté vis-à-vis du développement collaboratif.

## Initialisation - Créer un *Repository*

> [!NOTE] Tout ce que vous pouvez faire avec les commandes Git peut se faire directement sur Github. Mais ce n'est pas une raison pour oublier les commandes de bases ! (Y compris si votre IDE vous aide avec une jolie interface pour les commits)

Rendez-vous sur Guthub. Dans la bar du haut, trouvez le (+) et cliquez dessus, puis ````new repository```

![create repo](public/images/create_repo.png)

Vous arrivez sur cette page :

![Config repo](public/images/config_repo.png)

Explciations des différents champs : 
**General** 
- *Repository Name* : le nom de votre Repo en ````kebab-case```
- *Description* (Facultatif) : une courte description de votre projet

**Configuration**
- *Visibility* : Qui peut voir et intéragir avec votre Repo ? 
    - *Public* : Le projet est visible sur votre profil et dans la recherche Github, n'importe qui peut le consulté, cloné et ouvrir des pull requests
    - *private* : le projet est privé : seul vous et vos collaborateurs ajotués a la main peuvent le consulté et le modifier.

- *Add README* (facultatif): Ajoute un fichier README.md au repo. (Voir plus bas pour plus d'explications)
- *Add .gitignore* (faculttatif): Ajoute le fichier .gitignore : une liste de fichiers / dossiers reconnus par Git qui ne seront pas versionées. (Voir plus bas pour plus d'explication)
- *Add License* (Facultative) : Ajoute le fichier LICENSE (ou LICENSE.txt) : décrit sous quels licenses est le projet (voir plus bas pour plus d'explication)
- *Choose hash algorithm* (facultatif) : nouvelle fonctionalité; change le type d'encodage des identifiants des objets (branches, pull requests, commits) pour prévenir de futurs attaques et amélioré la sécurité.


Vous venez de créer un *repository* et arrivé sur cette page : C'est votre dépôt sur Github !
![test repo](public/images/repo_initialized.png)

### Qui a les droits ?

Sur un dépôt publique comme privé, Guthub garde dans le projet une liste de *Collaborateurs*. 

Pour ajouter de nouveaux collaborateurs:
```mermaid
swimlane-beta LR
     subgraph Repository Page
          Settings[Bouton settings]
     end
     subgraph Settings Page
          Access[Section Access]
          Collab[Collaborators]
          Button[Bouton 'Add people']
     end
     Settings --> Access --> Collab --> Button

```
Ensuite vous ajoutez vos collaborateurs par leurs adresse Email ou leurs pseudo Github. Ils recevront une inviration a rejoindre le projet dans leurs boîte mail.

Voici les différences
| Fonctions / Rôle | Utilisateur (publique) | Collaborateur (publique) | Utilisateur (privé) | Collaborateur (privé) |
| ---- | ---- | ---- | ---- | ---- |  
| Consulté le repo | ✔️ | ✔️ | ❌ | ✔️ |
| Cloner le repo | ✔️ | ✔️ | ❌ | ✔️ |
| Faire un *fork* | ✔️ | ✔️ | ❌ | ✔️ |
| ouvrir une *pull request* | ✔️ | ✔️ | ❌ | ✔️ |
| Ouvrir une *issue* | ✔️ | ✔️ | ❌ | ✔️ |
| Ajouter des collaborateurs | ❌ | ❌ (sauf organsation + admin) | ❌ | ❌ (sauf organsation + admin) |
| Créer des branches, push sur la *main* et faire des *merges* | ❌ | ✔️ | ❌ | ✔️ |
| Changer les paramètres du repo | ❌ | ❌ (sauf organisation) | ❌ | ❌ |
| Administré les *pull requests* et *issues* | ❌ | ✔️ | ❌ | ✔️ |

### Remplir les détails

> [!Note] Cette partie n'est pas obligatoire pour un repo propre

Sur Github, la page de votre repository est une vrai vitrine. Sur les grands projets profesionnels, la section *about* a droite du repo est un résumé du projet, une carte de visite ! 
![About repo](public/images/about_repo.png)

Dans celle ci, vous pouvez : 
- mettre le lien du site lié au projet
- Montrer toutes les personnes qui on contribué a celui ci
- Ajouter des tags (pour la recherche)
- Ajouter les *releases* (versions déployés du projet)

## Remplir le *repository*

Dans cette partie, nous allons comprendre toute la paperasse présente sur des projets githubs : le *README*, la *License*, le *contributing*...

Si vous êtes étudiant en formation initial, vous n'allez que toucher au README qui est obligatoire pour tout projet à rendre sur Github. En entreprise, c'est le manager de votre équipe qui se charge de tous ces fcihiers (ou l'un de ses subornées)

> [!NOTE] Cette documentation n'est pas du code, elle est souvent rédigé dès le début du projet -excepté le *README* qui va souvent changer-

### Comment github reconnait ces fichiers ?
Github vérifie deux choses : le nom et l'emplacement du fichier markdown que vous créer.
Même si tout fichier markdown créer est lisible sur github, seuls certains sont intégré a l'interface.
![header docs](public/images/header_docs.png)

Dans l'ordre de priorité, Github regarde dans le repo : 
```text
Dossier /.github -> Racine du repo / -> dossier /docs
```

### Liste des fichiers reconnus par Github

|Nom du fichier| Rôle | Quand s'en servir |
|---|---|---|
|```README.md```| Présentation principale du dépôt ; affiché sous la liste des fichiers sur la page d'accueil (et dans certains dossiers). (Voir plus bas pour une aide a la création du readme)| Toujours : publique, privée, pour un devoir ou un projet personel. |
| ```CONTRIBUTING.md```| Guide de contribution ; mis en avant lors de l'ouverture d'issues ou de pull requests et dans l'onglet Insights / Community. | Le projet est publiqe et attend des contributions externes par les utilisateurs. |
|```CODE_OF_CONDUCT.md```| Charte de conduite ; liée dans le profil communautaire du dépôt. | Le projet est publique et destiné a un usage externe (utilisateurs, entreprises) |
|```SECURITY.md```| Politique de sécurité et signalement de vulnérabilités ; accessible via l'onglet Security. | Le projet est publique et destiné a un usage externe (utilisateurs, entreprises) |
|```SUPPORT.md```| Canaux d'aide et de support ; mis en avant dans la zone d'assistance du dépôt. | le projet est publique et destiné a un usage externe (utilisateurs, entreprises) |
|```LICENSE```| Sous quel license est distribué le projet (voir plus bas)| le projet est publique, souvent donné par le manager |
|```FUNDING.yaml```| La liste des sponsors de votre projet | Le projet est publique et financé (entreprises, instituts, écoles) |

## Contribuer au *repository*

> [!IMPORTANT] En entrepise, vous n'allez jamais push sur la main ou merge vos branches comme vous voulez ! 

Quand vous êtes seul sur un projet, vous êtes le seul maitre a bord et pouvez faire ce que vous voulez du projet.
Mais dès lors que vous collaborés avec d'autres personnes, vous allez devoir passer par plusieurs étapes de répartitions et validations des tâches avant de contribué à la branche principal du projet.

### Les branches

Vous commencerez toujours par créer une branche (Voir [Fiche Git](FicheGit.pdf) section 3).

Toutes vos branches doivent suivre les *Conventional Commits* avec le nom en ```kabab-cases```

Quelques exemples de noms de branches: 
```text
fix/erreur-dans-le-login
feat/calcul-des-probabilités
refactor/amelioration-requetes-https
```

Git va autotmatiquement regroupé les branches sous des dossiers grâce au caractère ```/```.
Sur Github, vous pourez donc afficher toutes les branches sous ```feat```, sous ```fix``` ect....

> [!NOTE] Vous pouvez créer une nouvelle branche directement depuis Github. Mais le mieux est de le faire depuis votre IDE ou CLI

### Les pull requests

Une fois votre travail terminé, vous ne pouvez pas directement l'envoyer sur la branche principale. Alors vous allez devoir créer une **pull request** ou **PR**.
Les intérêts :
- Relecture de code par vos pairs
- Vérification en amont des *merge conflicts*
- Correction à apporté, dicussions et maintenance

> [!NOTE] Entrainer vous déjà a faire des *pull requests* avec vos groupes de projet. ça vous aidera a vous y habituer sans perdre de temps a apprendre ça en entreprise !

#### Côté contributeur

##### Créer la PR
Pour créer une *pull request*, rendez-vous sur Github. La branche avec l'ajout le plus récent va souvent s'affiché en haut de votre page de repo
![PR notif](public/images/repo_header_pr.png)

Sinon, rendez vous dans l'onglet ```pull requests``` et cliquez sur ```new pull request```.
> [!WARNING] Une erreur classique sur des projets complexes ou forkés depuis un autre projet, est de se tromper de branches sur lesquels faire la pull request. Sur l'écran de création, vérifié ces champs avec a gauche : la branche sur laquel merge, a droite votre branche.
> ![compare branches](public/images/compare.png)

**Les pull requests peuvent se faire entre n'importe quel branches**

Après ça, vous arriverez sur la page de création de votre pull request !

![PR](public/images/PR.png)

**Explications des différents champs**
|Champ| Description|
|---|---|
|```Title```| Le titre de votre ajout / modification|
|```Description```| Une description clair et détaillé de ce que vous avez fait : ajout de dépendance, de code, qu'est ce qui change, qu'est ce qui risque de cassé, les améliorations futurs, les problèmes rencontrés|
|```Reviewers```| Qui va relire votre code |
|```Assignees```| Qui doit travailler sur cette pull request (une *pull request* peut se faire a l'envers, d'abord la PR et ses attendus, ensuite le code !)|
|```Tags```| (Optionel) Des tags pour identifié et classifié rapidement les PR|
|```Projects```| (Optionel) A quel projet la PR est associée|
|```Milestone```| (Optionel) Quel étape le projet va atteindre |
|```Developement```| (Optionel) A quel *issue* cette PR répond (voir plus bas)|


Votre Pull request est désormais visible ! 
![finished PR](public/images/finished_PR.png)

Sur cette page, on peut voir :
- Le message *ready to merge* : Github ne vous laisse pas merge si il y a des merges conflicts détecté, içi tout va bien
- *Checks* : ce sont des outils avancés de Github souvent effectué par des agents IA (problèmes de fuite, sécurité, langage, conventions)
- *Comments* : tous les commentaires laissés par els reviewers sur le code
- *Approval* : tous les reviewers doivent donnée leurs approbations avant de validé votre ajout.

##### Après un retour

Si votre PR est approuvé : félicitations vous n'avez plus rien a faire ! (**Ne merger pas vous même votre branche, ce sera un reviewer qui va le faire**)

Sinon on vous demandera des changements ou des explications. Dans ce cas la vous devrrez **Résoudre des commentaires**

![resolve Comment](public/images/resolve_comment.png)
Retourner sur votre branche : faire de nouveaux commits va automatiquement mettre a jour votre PR a la version la plus récente de votre branche. 
Après vos modifications, demandé un nouvel examen **sur la même PR** (En ouvrir une autre ne sert a rien)

![re-request](public/images/rerequest.png)
#### Côté reviewer

En tant que relecteur, votre but est de commenté et vérifié le travail de vos pairs selon plusierus critères. **Il n'existe pas une unique façon de relire du code**, mais voici un exemple de questions que vous devez vous posez en lisant une PR: 
- Est-ce que le code respecte les conventions ? (commentaires, PEP8, Flake ect...)
- Est-ce que le code s'exécute sur **votre machine** -"Chez moi ça fonctionne" n'est pas un critère suffisant pour dire que le code fonctionne. Lancer le code et les tests s'ils sont présents.
- Est-ce que le code répond bien a la PR ? -L'ajout d'une fonction de calcul ne devrait pas ajouté un script pour télécharger des données, sauf si explicitement justifié dans la PR-
- Est-ce que le code présente des défauts évidents et classique ? -Fonctions en double, boucles ```while```, code répété, cascade de ```ìf-elif-else```, scripts de milliers de lignes-

> [!IMPORTANT] Il n'est pas possible de trouver absoluments tous les défauts d'un code. C'est pour cela que le mieux est d'avoir plusieurs personnes en tant que reviewers d'une même PR : ça créer de la redodance et accélère la relecture.

LEs commentaires s'ajoutent directement sur github : dans la PR allez sous ```files``` pour affiché la liste des fichiers ajoutés / modifiés par la PR : 
![comments_pr](public/images/comment_pr.png)

**Chaque ligne de code peut a voir son commentaire, et chaque fichier peut avoir un commentaire globale**

Une fois vos comentaires écrits, appuyer sur le bouton ```submit review```

![finish_review](public/images/finish_review.png)

Trois options s'offre a vous : 
- *Comment* : simplement commenter
- *Approve* : approuve le code, c'est définitif! 
- *Request changes* : demande des changements a faire sur le code. Vous n'appouvez pas les changements.

> [!NOTE] Sur une même PR, il peut y avoir une, deux ou cents reviews ! Tout dépend de votre exigence.

### Les *issues*

Comme son nom l'indique, une *issue* est un problème qu'on a relevé sur le projet: documentation incomplète, bug quelconque, ralentissements, demande de nouvelles fonctionalités ect...

Pour un petit groupe de travail : cela vous permet de listé clairement tout ce que vous devriez ajouté, ou tous les problèmes créer lors de merges 

> un merge sans conflit ne veut pas dire sans problèmes ! 

Pour créer une *issue*, rendez vous sur la page de votre projet puis dans l'onglets ```issues``` puis le bouton ```new issue```, vous avez une nouvelle page d'ouverte :
![issue](public/images/issue.png)

Comme pour une PR, vous pouvez assigné cette *issue* a un collaborateur (optionel).
ensuite, vous pouvez lié cette *issue* a une branche déjà existante ou en créer une nouvelle a partir de l'issue. Pour ce faire : allez en bas a droite de la page, sous ```development```
![Issue review](public/images/issue_review.png)

> [!NOTE] Quand la PR lié a l'issue sera accepté / fermé, alors l'issue sera elle aussi fermé automatiquement par github ! Vous pouvez lié 10 issues maximum a une PR, et 10 PR a une seule issue.

### Les templates

écrire une PR ou une issue peut-être long et surtout **non conventionel**. Comme c'est un format libre, n'importe qui peut écrire ce qu'il veut. 

Ainsi, pour imposer des conventions d'écritures des PR et issues, nous allons crées des **templates** comme sur un éditeur de documents classiques.

Pour cela, sous le dossier ```.github```, créer un fichier ```PULL_REQUEST_TEMPLATE.md``` pour formaté vos PR et ```ÌSSUE_TEMPLATE/*.md``` avec autant de template d'issues que vous voudrez.
En ouvrant une nouvelle pull request ou issue, il y aura alors ce template de base dans la description : 
![pr_template](public/images/pr_template.png)


## Annexe
### Créer un super readme

Le ```README.md``` est le fichier qui présente et explique votre repo.

![exemple](public/images/readme_exemple.png)


La encore, il n'existe pas une unique façon d'écrire un ```README```, mais certaines informations sont essentiels.

> [!NOTE] Le paradigme ici : "Une personne qui n'y connais rien doit être capable d'installer et utiliser votre projet en lisant seulement le README"

On y retrouve donc: 
- Des badges de développement (verison de python, version du packager, badges de succès...)
- Une section installation (cloner le repo, mettre a jour les dépendances, installer node....)
- Une section lancement et utilisation (description des commandes fournis, comment s'en servir, quoi faire...)
- Une section *contributing* qui redirige vers le ```CONTRIBUTING.md```
- Une section license qui redirige vers ```LICENSE```

## Références
- Dépot du support : [https://github.com/Minetriforce/Fiche-Git](https://github.com/Minetriforce/Fiche-Git)
- Auteur de la fiche : *BOICOS Bari-joris*
- Propriétaire du dépot : *NGO Jonathan*
- Site web Github : [www.github.com](www.github.com)
- Template de projet : [Template by Josee9988](https://github.com/Josee9988/project-template/tree/master)
