Dans le dossier "theme" vous pourrez retrouver le fichier `maintheme.css` qui contient la feuille de style pour la fenêtre principale.

![](http://image.noelshack.com/fichiers/2015/38/1442684000-respawnirc-themes.png)

L'image ci-dessus est obtenue en utilisant la feuille de style suivante :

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
    
    QStackedWidget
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

Pour tout aide concernant les feuilles de style avec Qt, veuillez consulter la page suivante : [http://doc.qt.io/qt-5/stylesheet-examples.html](http://doc.qt.io/qt-5/stylesheet-examples.html).