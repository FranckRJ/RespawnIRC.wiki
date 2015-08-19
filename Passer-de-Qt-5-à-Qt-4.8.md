Voici la listes des étapes pour passer de Qt 5 à Qt 4.8 (et peut-être même des versions encore en-dessous) :
- remplacez tout les `#include <QtWidgets` par des `#include <QtGui>`.
- ajoutez une ligne `widgets` dans le fichier .pro, partie "Qt", n'oubliez pas le ` \` après `network` sur la ligne juste au-dessus.
- remplacez tout les `QObject::connect(&sender, &Sender::signal, &receiver, &Receiver::slot)` par des `connect(&sender, SIGNAL(signal(parameter)), &receiver, SLOT(slot(parameter)))`.
- ajoutez `QTextCodec::setCodecForCStrings(QTextCodec::codecForName("UTF-8"));` dans le fichier main.cpp, dans la fonction main, juste après la déclaration d'une instance de respawnIrcClass.
- remplacez tout les `.toAscii()` par des `.toLatin1()`, ils sont essentiellement présent dans les fichier respawnIrc.cpp et connectWindow.cpp.

Certains ajouts nécessaire au fonctionnement du programme avec Qt 5 ne devraient pas empêcher son fonctionnement avec des versions antérieures, voici quand même la liste des modifications que vous devrez faire pour annuler ces ajouts :
- supprimez tout les `Qt::WindowCloseButtonHint` présent dans le constructeur des classes héritant de QDialog ainsi que le "ou" `|` associé.