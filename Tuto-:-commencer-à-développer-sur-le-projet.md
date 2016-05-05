# Installation

## Pré-requis
Il est nécessaire d'avoir une version de NodeJS récente (> v5) et une version de NPM récente (> v3). Vous pouvez télécharger les deux dernières version d'un coup ici : https://nodejs.org (choisir **Stable v5.2.0** à droite).

Il est aussi nécessaire d'avoir un éditeur de texte récent, par exemple Atom : https://atom.io/ avec le package pour gérer le TypeScript.

## Installation

Celle-ci peut être relativement longue et prendre 300 - 400 Mo. Elle se fait en ligne de commande depuis le répertoire où se trouve le `frontend` : 

```
git clone git@github.com:ProjetSigma/frontend.git
cd frontend
```

 On utilise d'abord le _package manager_ de Node.js, `npm`, pour installer le module de compilation de **Typescript** globalement : 

```bash
npm install -g ts-node
```

Ensuite, on installe toutes les autres dépendances avec : 

```
npm install
```

## Vérification
Pour vérifier que le projet a bien été installé, on lance `npm start` depuis le dossier `frontend`. Cela doit ouvrir un navigateur avec la page d'accueil.

# Organisation

## Outils utilisés

Le langage principal utilisé est **Typescript** : http://www.typescriptlang.org/Handbook, les fichiers portent l'extension `.ts`. Ce langage n'est pas directement reconnu par les navigateurs, notre code est donc **compilé** en JavaScript (par `gulp` executé à la volée par `npm start` par exemple) que le navigateur peut comprendre. Toute la partie compilation est gérée dans le dossier `tools/`. Tout code JavaScript est du TypeScript valide. TypeScript rajoute des fonctionnalités au langage (comme la vérification des types des variables, les annotations...).

Le framework principal utilisé est **Angular (2)** : https://angular.io/docs/ts/latest/quickstart.html (en TypeScript donc). Cette partie (la plus importante) est dans le dossier `app/`.

Pour le design on utilise le langage **SASS** qui est ensuite compilé par `gulp` (encore) en CSS. Ça se passe dans le dossier `sass/`.

## Organisation

On regarde maintenant uniquement le dossier `src/`. Chaque page, ou chaque partie d'une page du site (un menu, une liste d'utilisateurs, le formulaire de connexion, la page d'un groupe) est un **composant** et a son dossier dans `components`.  

Par exemple, `login-form/` correspond au formulaire de connexion, `menu-bar/` correspond au menu de gauche, `users/users-list/` correspond à l'affichage de la liste de tous les utilisateurs.  
Chaque composant a un **template** dans un fichier `.html` qui correspond à ce qu'on affiche, et un fichier `.ts` qui permet de **définir le composant**, ses dépendances, et de le relier aux **services**. Éventuellement, un fichier `.scss` contient le CSS du composant.

Il y a dans le `src/` un dossier spécial : `shared/`. Il contient plusieurs sous-dossiers :
* `assets/` contient des fichiers statiques comme des images.
* `services/` : dans un site on ne fait pas qu'afficher des choses, il y a aussi un peu de logique, des échanges de données avec un serveur etc... Toutes ces choses qui ne sont pas directement liées à l'affichage sont dans ce dossier et sont appelées des `services`. Les composants dans le dossier `src/` font appel à ces services pour par exemple récupérer des données. `services/auth-service.ts` s'occupe par exemple de gérer la connexion, et on peut voir que `components/users-list/users-list.ts` utilise le service `AuthService`. Le fichier `services/api-service.ts` contient le service `APIService` qui interagit avec l'API Rest du serveur.
* `resources/` : chaque ressource servie par l'API Rest est également définie côté client dans un fichier placé dans ce dossier. Par exemple, les utilisateurs sont des ressources de type `User`, définie dans le fichier `resources/user.ts`. Un tel fichier contient également les définitions des relations entre ressources ou les actions non CRUD permises par l'API Rest.

# Angular

## "Single-page webapp"

Regarder la partie 2.a. de : http://br.ntag.fr/angular/#/cours?scrollTo=ng-intro

## Les composants

Dans Angular, tout est **component**.

Composant minimal :
```TypeScript
@Component({
})
export class NomDuComposant {
}
```

On va distinguer deux sortes de composants : ceux qui affichent des choses, qu'on peut aussi appeler **directives** et qui vont dans le dossier `components/` ; et les services qui n'affichent rien.

Un exemple de directive :
```TypeScript
@Component({
    selector: 'users-list', // Le nom de la directive
    templateUrl: './components/users-list/users-list.html', // Le template
    providers: [UserService], // Si on veut utiliser d'autres composants qui sont des services, on les liste ici
    directives: [NgFor] // Si on veut utiliser des composants qui affichent des choses dans notre template, on les liste ici
})
export class UsersListComponent {
}
```

Si une autre directive "importe" `UserListComponent` et met dans son template `<users-list></users-list>` alors cette balise sera remplacée par le template `components/users-list/users-list.html`.


Un exemple de service :
```TypeScript
@Component({
    providers: [Http, HTTP_PROVIDERS]
})
export class UserService {
}
```

Là c'est beaucoup plus court. Ce service a juste besoin de deux autres composants `Http` et `HTTP_PROVIDERS` qui font en fait partie du core d'Angular.