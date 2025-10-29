Une des premières erreurs que j’ai vues, c’est l’utilisation de « <= ». À cause de cela, la
boucle va accéder à un produit qui ne correspond pas et retourner undefined. À la ligne 8, le script tente d’accéder à « produit » au lieu de « produits », alors que « produit » n’existe pas. À la ligne 9, la variable « j » n’existe pas. Il y a aussi, à cette même ligne, une erreur de syntaxe qui entraîne l’usage d’un mauvais opérateur. Enfin, à la fin de la fonction, il manque une accolade et le nom utilisé pour l’appel de la fonction est incorrect.

###
Bonus

Pour le bonus, j’ai écrit la fonction en utilisant map, ce qui permet de copier le tableau d’origine tout en appliquant une transformation à chaque élément. Ensuite, j’ai conservé le if afin de cibler le type souhaité et je retourne le produit modifié avec la remise. De plus, j’ai ajouté toFixed() pour formater le prix avec deux chiffres après la virgule, afin de le rendre plus lisible. Enfin, j’ai reconverti le résultat en Number, car toFixed() transforme la valeur en chaîne de caractères. Et si ce n’est pas le bon type, je retourne le produit d’origine sans appliquer de transformation.