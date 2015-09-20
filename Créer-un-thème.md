Dans le dossier "theme" vous pourrez retrouver le fichier `maintheme.css` qui contient la feuille de style pour la fenêtre principale.

![](http://image.noelshack.com/fichiers/2015/38/1442684000-respawnirc-themes.png)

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
    
    QListView
    {
        background: purple;
    }
    
    QSplitter::handle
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
    
    QTabWidget::pane
    {
        border: 2px solid cyan;
    }

Pour tout aide concernant les feuilles de style avec Qt, veuillez consulter la page suivante: [http://doc.qt.io/qt-5/stylesheet-examples.html](http://doc.qt.io/qt-5/stylesheet-examples.html).

Vous pouvez aussi changer la mise en forme des messages, pour ce faire il faudra modifier les fichiers `maintheme.txt` et `maintheme.cfg`.

![](http://image.noelshack.com/fichiers/2015/38/1442690431-theme-mise-en-forme.png)

Pour obtenir une mise en forme comme ci-dessus, le fichier `maintheme.txt` devra contenir ce code:

    <table><tr><td><%BUTTON_QUOTE%><%BUTTON_BLACKLIST%><%BUTTON_EDIT%>[<a style="color: <%DATE_COLOR%>;text-decoration: none" href="http://www.jeuxvideo.com/<%PSEUDO_LOWER%>/forums/message/<%ID_MESSAGE%>"><%DATE_MESSAGE%></a>] &lt;<a href="http://www.jeuxvideo.com/profil/<%PSEUDO_LOWER%>?mode=infos"><span style="color: <%PSEUDO_COLOR%>;text-decoration: none"><%PSEUDO_PSEUDO%></span></a>&gt;</td><td><%MESSAGE_MESSAGE%></td></tr></table>

Quant au fichier `maintheme.cfg` il devra contenir celui-ci:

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

Information importante: si le fichier comporte moins de 10 lignes il ne se chargera pas et les valeurs par défaut seront utilisées.