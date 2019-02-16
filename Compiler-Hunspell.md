# Compilation d'Hunspell

Pour compiler Hunspell vous pouvez suivre le guide officiel https://github.com/hunspell/hunspell/blob/master/README (ou https://github.com/hunspell/hunspell/blob/master/INSTALL) ou bien ce guide ci (qui expliquera en plus l'installation à faire pour RespawnIRC), sachez que si vous êtes sur linux les dépôts de votre distribution contiennent très probablement une version d'Hunspell déjà compilée, et si vous êtes sous windows vous pouvez télécharger une version d'Hunspell déjà compilée pour MSVC 2015 ici https://pijon.fr/RespawnIRC/dl/divers/hunspell.1.7.0.zip (ou une pour MSVC 2013 ici https://pijon.fr/RespawnIRC/dl/divers/hunspell.1.4.1.zip) et donc passer directement à la partie installation.

## Windows - Visual Studio

Pour compiler Hunspell avec Visual Studio, il vous suffit de télécharger les dernières sources via ce lien https://github.com/hunspell/hunspell/releases/latest, de les décompresser puis de vous rendre dans le dossier `hunspell/src/win_api`, de lancer le fichier `libhunspell.vcproj` avec Visual Studio et de compiler le tout en Release_dll.  
Une fois cela fait, rendez-vous dans le dossier `Release_dll/libhunspell` (se trouvant dans le même répertoire que le fichier .vcproj) et récupérez les fichiers `libhunspell.dll` et `libhunspell.lib` (vous verrez plus tard dans la partie "installation" l'endroit ou vous devrez les déplacer).

## Linux (TODO)

À faire. Vérifiez bien qu'Hunspell n'est pas disponible dans vos dépôts (paquet libhunspell-dev), s'il est disponible, passez directement à la partie installation.

# Installation d'Hunspell pour RespawnIRC

Il y a deux types d'installations, soit vous avez compilé Hunspell et donc vous disposez d'un fichiers libhunspell.lib ou libhunspell.a, soit vous avez téléchargé Hunspell depuis les dépôts de votre distribution et donc la librairie est installée dans votre système.

## Installation depuis libhunspell.lib/.a

Pour ce faire, vous n'avez qu'à créer un dossier nommé `hunspell` à la racine du projet (à côté du dossier `respawnIrc`, `resources`, `themes`, etc...) dans lequel vous créez un dossier nommé `lib` où vous placerez le fichier de la librairie (votre `libhunspell.lib` ou `libhunspell.a`) ainsi qu'un dossier `include` dans lequel vous mettrez les includes d'Hunspell (le dossier `hunspell/src/hunspell`). Pour être plus précis, en partant de la racine du projet, vous devrez trouver le fichier `hunspell.hxx` à cet endroit : `hunspell/include/hunspell/hunspell.hxx`.  
Une fois ceci fait, vous pourrez compiler RespawnIRC, mais vous ne pourrez pas l'utiliser, pour ce faire il vous faudra ajouter le fichier de lien dynamique d'Hunspell (`libhunspell.dll` ou `libhunspell.so`) dans le même dossier que celui de l'exécutable compilé.

ATTENTION : selon votre compilateur vous devrez peut-être remplacer le `-llibhunspell` du fichier `respawnIrc/respawnIrc.pro` par `-lhunspell`.

## Installation depuis une version téléchargée dans les dépôts

Il vous suffit de modifier les trois dernières lignes du fichier `respawnIrc/respawnIrc.pro`, à savoir : 

    LIBS += -L$$PWD/../hunspell/lib/ -llibhunspell
    INCLUDEPATH += $$PWD/../hunspell/include
    DEPENDPATH += $$PWD/../hunspell/include

Et de les remplacer par ça : 

    LIBS += -lhunspell

ATTENTION : selon votre compilateur vous devrez peut-être remplacer le `-lhunspell` par `-llibhunspell`.