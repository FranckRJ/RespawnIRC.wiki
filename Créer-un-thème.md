Pour créer un thème, il vous faudra créer un sous-dossier dans le dossier `themes` portant le nom de votre thème. Dans ce dossier vous devrez créer 3 fichier `style.css`, `model.txt` et `modelInfo.cfg`.  

Le fichier `style.css` contient la feuille de style utilisée pour le programme, les fichiers `model.txt` et `modelInfo.cfg` contiennent la mise en forme des messages.

![](http://image.noelshack.com/fichiers/2015/42/1444828217-respawnirc-themes-2.png)

L'image ci-dessus est obtenue en utilisant la feuille de style suivante:

	QMainWindow
	{
		background: black;
	}

	QMenuBar
	{
		background: orange;
	}

	QTextEdit
	{
		background: pink;
	}

	QLineEdit
	{
		background: pink;
	}

	QTextBrowser
	{
		background: blue;
	}

	QPushButton
	{
		background: red;
	}

	QPushButton#sendButton
	{
		background: brown;
	}

	QListView
	{
		background: purple;
	}

	QSplitter:handle
	{
		background: green;
	}

	QScrollBar
	{
		background: magenta;
	}

	QTabBar:tab
	{
		background: yellow;
	}

	QTabWidget:pane
	{
		border: 2px solid cyan;
	}

Veuillez consulter les pages suivantes pour plus d'aide concernant les feuilles de style avec Qt: [http://doc.qt.io/qt-5/stylesheet-syntax.html](http://doc.qt.io/qt-5/stylesheet-syntax.html),[http://doc.qt.io/qt-5/stylesheet-reference.html](http://doc.qt.io/qt-5/stylesheet-reference.html), [http://doc.qt.io/qt-5/stylesheet-examples.html](http://doc.qt.io/qt-5/stylesheet-examples.html).

![](http://image.noelshack.com/fichiers/2015/38/1442690431-theme-mise-en-forme.png)

Pour obtenir une mise en forme comme ci-dessus (celle par défaut), le fichier `model.txt` devra contenir ce code:

    <table><tr><td><%BUTTON_QUOTE%><%BUTTON_BLACKLIST%><%BUTTON_EDIT%>[<a style="color: <%DATE_COLOR%>;text-decoration: none" href="http://www.jeuxvideo.com/<%PSEUDO_LOWER%>/forums/message/<%ID_MESSAGE%>"><%DATE_MESSAGE%></a>] &lt;<a href="http://www.jeuxvideo.com/profil/<%PSEUDO_LOWER%>?mode=infos"><span style="color: <%PSEUDO_COLOR%>;text-decoration: none"><%PSEUDO_PSEUDO%></span></a>&gt;</td><td><%MESSAGE_MESSAGE%></td></tr></table>

Veuillez consulter la page suivante pour plus d'aide concernant les propriétés HTML et CSS supportées par Qt : [http://doc.qt.io/qt-5/richtext-html-subset.html](http://doc.qt.io/qt-5/richtext-html-subset.html).

Quant au fichier `modelInfo.cfg` il devra contenir celui-ci:

    <a style="color: black;text-decoration: none" href="quote:<%ID_MESSAGE%>:[<%DATE_MESSAGE%>] <<%PSEUDO_PSEUDO%>>">[C]</a> 
    <a style="color: black;text-decoration: none" href="blacklist:<%PSEUDO_LOWER%>">[B]</a> 
    <a style="color: black;text-decoration: none" href="edit:<%ID_MESSAGE%>">[E]</a> 
    black
    green
    dimgrey
    blue
    blue
    black
    grey
    red
    #3a9d23
    #db0f0f
    darkorange

La première ligne représente le code pour le bouton de citation.  
La seconde ligne représente le code pour le bouton d'ajout à la liste des ignorés.  
La troisième ligne représente le code pour le bouton d'édition de message.  
La quatrième ligne représente la couleur d'une date correspondant à un message non-édité.  
La cinquième ligne représente la couleur d'une date correspondant à un message édité.  
La sixième ligne représente la couleur par défaut d'un pseudo.  
La septième ligne représente la couleur du pseudo de l'utilisateur.  
La huitième ligne représente la couleur des liens.  
La neuvième ligne représente la couleur des balises «spoil».  
La dixième ligne représente la couleur des bordures d'une citation.  
La onzième ligne représente la couleur du soulignement des fautes.  
La douzième ligne représente la couleur du pseudo des modo.  
La treizième ligne représente la couleur du pseudo des admin.  
La quatorzième ligne représente la couleur de la date des PEMT.

Information importante: si le fichier comporte moins de 14 lignes les lignes manquantes seront remplacées par les valeurs par défaut.