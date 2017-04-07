Welcome to the oneUpGrader wiki!
Wir benutzen Gradle als Build-System, um die Dependencies automatisch zu verwalten und die Client-Anwendung automatisch als ausführbar gepackte Jar-Datei zu erstellen. Dafür einfach den Task "createAll" in der build.gradle des Clients ausführen. Entweder über die IDE oder über die Konsole (Gradle muss korrekt installiert sein) mit `gradle createAll`

Die ausführbare Jar mit den Dependencies mitgepackt findet man im Ordner `../Client/build/libs`