#Concepts de JSData

L'information est organisée autour de trois objets : `Resource`, `Record` et `Mapper`.

Une `Resource` est une abstraction de données, par exemple le type "`User`", le type "`Group`" ou le type "`Cluster`". En principe, on doit pouvoir effectuer des actions CRUD sur une `Resource`.

Un `Record` est une instance d'une `Resource`. Par exemple le groupe "_Binet Réseau_" est un `Record` de la `Resource` "`Group`".

Un `Mapper` est un objet qui associe les `Records` d'une `Resource` aux objets en mémoire. C'est cet objet qui va nous permettre de définir des services pour gérer nos `Resources`.
