# Édition des raccourcis

Depuis RespawnIRC 3.0 un éditeur de raccourcis est présent dans le logiciel, pour y accéder cliquez sur "Configuration" puis "Gérer les raccourcis".

## Éditer les raccourcis avant RespawnIRC 3.0

Pour ajouter un raccourci, rendez vous dans le fichier `resources/shortcut.txt` (s'il n'existe pas vous n'avez qu'à le créer) et ajoutez une nouvelle ligne comme suit :

    motDeBase nouveauMot

Où `motDeBase` est le mot à remplacer et `nouveauMot` est le mot qui le remplace (les majuscules sont importantes).  
Veillez à ne pas oublier l'espace entre les deux mots, sachant que `motDeBase` ne peut pas lui même contenir d'espace (contrairement à `nouveauMot`).

Notez bien que chaque occurrence de `motDeBase` sera remplacée, que le mot soit à l'intérieur d'un autre mot (comme par exemple « bon » dans « bonjour »), qu'il soit entouré par des espaces ou autre.

Les remplacements se font un par un dans l'ordre dans lequel ils apparaissent dans le fichier, si vous remplacez donc « a » par « b » puis à la ligne suivante vous remplacez « b » par « c », toutes les occurrences de « a » seront remplacées par « c ». 

**Information importante: après chaque changement du fichier `resources/shortcut.txt` vous devrez redémarrer le logiciel pour que les nouvelles règles soient prises en compte.**

# Utilisations possibles

## Stickers

Vous pouvez ajouter un code personnalisé pour les stickers, par exemple si vous souhaitez utiliser le code `:sticker_noel:` pour le sticker `[[sticker:p/1kkp]]` vous devrez avoir cette ligne dans votre fichier de raccourcis : 

    :sticker_noel: [[sticker:p/1kkp]]

## Images noelshack

De même que pour les stickers, vous pouvez ajouter un code personnalisé pour les images noelshack, par exemple si vous souhaitez utiliser le code `:image_hap:` pour l'image `http://image.noelshack.com/fichiers/2016/40/1475917921-18.gif` vous devrez avoir cette ligne dans votre fichier de raccourcis : 

    :image_hap: http://image.noelshack.com/fichiers/2016/40/1475917921-18.gif