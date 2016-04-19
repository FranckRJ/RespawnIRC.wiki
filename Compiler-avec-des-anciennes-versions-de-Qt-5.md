## Qt 5.3.2 ou inférieur

Pour compiler avec une version de Qt 5 inférieur à 5.4, vous devrez supprimer toutes les occurrences de `QRegularExpression::OptimizeOnFirstUsageOption`, elles se trouvent dans les fichiers `respawnIrc.cpp`, `parsingTool.cpp` et `showTopicMessages.cpp`.

Pour faire cela simplement, vous pouvez utiliser vim et appliquer ces commandes aux fichiers concernés :

    :%s/QRegularExpression::OptimizeOnFirstUsageOption//g
    :%s/ | //g
    :%s/, )/)/g