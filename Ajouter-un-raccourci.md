Pour ajouter un raccourci, rendez vous dans le fichier `ressources/shortcut.txt` (s'il n'existe pas vous n'avez qu'à le créer) et ajoutez une nouvelle ligne comme suit :

    motDeBase nouveauMot

Où `motDeBase` est le mot à remplacer et `nouveauMot` est le mot qui le remplace (les majuscules sont importantes).  
Veuillez à ne pas oublier l'espace entre les deux mots, sachant que `motDeBase` ne peut pas lui même contenir d'espace (contrairement à `nouveauMot`).

Notez bien que chaque occurrence de `motDeBase` sera remplacée, que le mot soit à l'intérieur d'un autre mot (comme par exemple « bon » dans « bonjour ») ou qu'il soit entouré par des espaces ou autre.