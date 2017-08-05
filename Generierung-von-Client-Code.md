Über das Framework Swagger lässt sich anhand der API-Spezifikationen der yaml-Datei des Swagger Editors über das Modul Swagger-Codegen serverside und clientside Code in über 40 über 40 Entwicklungssprachen generieren. Im folgenden wird die Verfahrensweise zur Einbindung neuer Funktionalität in die Conex.io API als auch die genereller Code-Generierung der Funktionen  genauer erklärt:
Damit eine Funktionalität über das Modul Swagger-Codegen generiert werden kann, muss zuerst eine Spezifikation der Funktionalität in der yaml-Datei des Swagger Editor angelegt werden.  

![](http://i.epvpimg.com/VBQcgab.png)

Im Beispiel wird eine Funktion für Geräte erstellt. Eine neue Funktion muss in jedem Fall eine Referenz auf die Defintion Function erhalten. Unter Properties lassen sich dann die Eigenschaften einer Funktion genauer beschreiben. Im Beispiel hat die newFunction einen Boolean-Wert, der standardmäßig als Falsch deklariert ist, und einen Datumswert als String-Datensatz.
Die nun in die yaml-Datei eingebundene Funktion, lässt sich nun vom swagger-codegen generieren. Hierfür genügt es im IDE oder auch in der Kommandozeile ein Maven build zu erstellen.

### Wie führe ich einen Building Prozess in Maven aus ?  

**In der IDE Entwicklungsumgebung:**
* Starte die IDE
* Installiere das Standard Maven-Plugin über den Marketplace
* Starte die IDE neu
* Wähle das Projekt aus
* Steuere ins Verzeichnis der pom.xml Datei und wähle diese aus
* Führe ein Run as… oder einen ähnlichen Befehl aus und wähle „maven build“
* die Funktionen wurden nun im Verzeichnis src/main/java/io/swagger/model generiert

**Mittels Kommandozeile:**
* Versichere dich, dass Maven installiert ist (ein „mvn“ genügt als Versuch in der Kommandozeile)
* Steuere ins Verzeichnis des Projektes
* führe nun ein mvn compile oder mvn build aus.
* die Funktionen wurden nun im Verzeichnis src/main/java/io/swagger/model generiert

![](http://i.epvpimg.com/K80Vdab.png)