Über das Framework Swagger lässt sich anhand der API-Spezifikationen der yaml-Datei des Swagger Editors über das Modul Swagger-Codegen serverside und clientside Code in über 40 Entwicklungssprachen generieren. Im folgenden wird die Generierung von Clientside Code für z.B. Endgeräteanwendungen beschrieben.

In der Datei `src/main/resources/api-spec.yaml` befindet sich die API-Spezifikation, welche mit dem [Swagger Editor](http://editor.swagger.io) erstellt wurde. 

## Öffnen der API-Spezifikation im Swagger Editor

* Navigiere zu [Swagger Editor](http://editor.swagger.io)
* Wähle `File > Import URL`
* Gib `https://raw.githubusercontent.com/philipptrenz/conex.io/master/src/main/resources/api-spec.yaml` ein

## Client Generierung im Swagger Editor
* Wähle den Reiter `Generate Client`
* Wähle die zu generierene Entwicklungssprache aus
* Nach der Auswahl werden die benötigten Dateien der Entwicklungssprache als `.zip` heruntergeladen.

![Code-Generierung im Swagger Editor](http://i.epvpimg.com/DWvJfab.png)

Die Clientside Code-Generierung deckt in keinem Fall eine vollfunktionsfähige Client-Anwendung. Es werden lediglich Anbindungen und Funktionen über weitere Entwicklungsschritte erstellt.