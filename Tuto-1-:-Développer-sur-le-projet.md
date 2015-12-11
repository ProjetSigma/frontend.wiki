# Installation

## Pré-requis
Il est nécessaire d'avoir une version de NodeJS récente (> v5) et une version de NPM récente (> v3). Vous pouvez télécharger les deux dernières version d'un coup ici : https://nodejs.org (choisir **Stable v5.2.0** à droite).

Il est aussi nécessaire d'avoir un éditeur de texte récent, par exemple Atom : https://atom.io/

## Installation

Celle-ci peut être relativement longue et prendre 300 - 400 Mo.
```
git clone git@github.com:ProjetSigma/frontend.git
cd frontend
npm install
```

## Vérification
Pour vérifier que le projet a bien été installé, on lance `npm start` depuis le dossier `frontend`. Cela doit ouvrir un navigateur avec la page d'accueil.



# Organisation

## Outils utilisés

Le langage principal utilisé est **Typescript** : http://www.typescriptlang.org/Handbook, les fichiers portent l'extension `.ts`. Ce langage n'est pas directement reconnu par les navigateurs, notre code est donc **compilé** en JavaScript (par `gulp` executé à la volée par `npm start` par exemple) que le navigateur peut comprendre. Toute la partie compilation est gérée dans le dossier `tools/`.

Le framework principal utilisé est **Angular (2)** : https://angular.io/docs/ts/latest/quickstart.html (en TypeScript donc). Cette partie (la plus importante) est dans le dossier `app/`.

Pour le design on utilise le langage **SASS** qui est ensuite compilé par `gulp` (encore) en CSS. Ça se passe dans le dossier `sass/`.

## Organisation

On regarde maintenant uniquement le dossier `app/`.

`assets/` contient des fichiers statiques comme des images.

`components/` : chaque page, ou chaque partie d'une page du site (un menu, une liste d'utilisateurs, le formulaire de connexion, la page d'un groupe) est un **composant** et a son dossier dans `components`.  
Par exemple, `components/login-form/` correspond au formulaire de connexion, `components/menu-bar/` correspond au menu de gauche, `components/users-list/` correspond à l'affichage de la liste de tous les utilisateurs.  
Chaque composant a un **template** dans un fichier `.html` qui correspond à ce qu'on affiche, et un fichier `.ts` qui permet de **définir le composant**, ses dépendances, et de le relier aux **services**.

`services/` : dans un site on ne fait pas qu'afficher des choses, il y a aussi un peu de logique, des échanges de données avec un serveur etc... Toutes ces choses qui ne sont pas directement liées à l'affichage sont dans ce dossier et sont appelées des `services`. Les composants dans le dossier `components/` font appel à ces services pour par exemple récupérer des données.  
On voit que `services/users/` contient trois fichiers, qui correspondent chacun à un service. `services/users/auth-service.ts` s'occupe par exemple de gérer la connexion. Et on peut voir que `components/users-list/users-list.ts` utilise le service `AuthService`.