#Templates

Puisque les données que l'on affiche dans les templates sont récupérées sur le backend, les objets qui les contiennent sont d'abord vides puis remplis. Donc à chaque fois dans le template que l'on cherche à accéder à un champ de l'objet, il faut d'abord tester si celui existe grâce à `*ngIf`.