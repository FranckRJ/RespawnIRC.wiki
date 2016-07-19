Certaines options ne sont pas modifiables via le logiciel lui-même, pour les modifier vous devrez éditer le fichier config.ini directement, voici une liste de ces options :  

- typeOfImageRefresh :  
Cette option définit la manière dont sont mis à jour les images affichées dans le logiciel, elle peut prendre 3 valeurs différentes : 0, 1 et 2, toutes les valeurs différentes de celles-ci seront considérés comme 0.  
 - 0 : les images doivent être mises à jour manuellement (en changent d'onglet ou en les surlignants par exemple).
 - 1 (valeur par défaut) : les images sont mises à jour une fois que toutes les images dans la liste d'attente sont téléchargées.
 - 2 : les images sont mises à jour dès qu'une image a fini de télécharger.

- noelshackImageWidth :  
Cette option détermine la largeur des miniatures noelshack, la valeur par défaut est 68.

- noelshackImageHeight:  
Cette option détermine la hauteur des miniatures noelshack, la valeur par défaut est 51.

Pour changer une de ces options, il suffit de rajouter une ligne contenant le nom de l'option, suivit d'un égal puis de la valeur de l'option. Si cette option est déjà présente dans le fichier, vous devrez modifier sa valeur plutôt que de créer une nouvelle ligne.  

Exemple : 

    typeOfImageRefresh=2