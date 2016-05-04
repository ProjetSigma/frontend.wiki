#Concepts de JSData

L'information est organisée autour de trois objets : `Resource`, `Record` et `Mapper`.

Une `Resource` est une abstraction de données, par exemple le type "`User`", le type "`Group`" ou le type "`Cluster`". En principe, on doit pouvoir effectuer des actions CRUD sur une `Resource`.

Un `Record` est une instance d'une `Resource`. Par exemple le groupe "_Binet Réseau_" est un `Record` de la `Resource` "`Group`".

Un `Mapper` est un objet qui associe les `Records` d'une `Resource` aux objets en mémoire. C'est cet objet qui va nous permettre de définir des services pour gérer nos `Resources`.  

#DataStore et cache

JSData fournit un outil qui permet de stocker les objets en mémoire cache, et donc d'éviter de faire des appels à l'API REST pour des objets déjà vus. Il s'agit du `DataStore`.

Les `Mappers` sont attachés à un `DataStore` de telle sorte que tout appel à une ressource sur le serveur est mise en cache, de même que toute création d'une nouvelle instance d'une ressource.

Le service `APIService` possède donc un attribut `store` de type `DataStore`. Par exemple, pour récupérer un utilisateur grace à son id, on utilisera l'instruction suivante :
```[typescript]
APIService.store.find('user', 3)
```
Cette fonction renvoie un objet de type `JSData.utils.Promise`. On peut donc utiliser la méthode `.then()` pour exploiter le résultat.