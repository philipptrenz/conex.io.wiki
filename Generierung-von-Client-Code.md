![Übersicht](http://epvpimg.com/ySs2aab.png)

Anhand der API-Spezifikationen lässt sich Clientside Code in über 40 Entwicklungssprachen generieren. Der Prozess einer Clientside Code-Generierung setzt sich aus folgenden Arbeitsschritten zusammen:
* Erstellen bzw. Öffnen der API-Spezifikation im Swagger Editor
* Auswahl von Clientside Code
* Swagger-Codegen Code-Generierung
* Einbindung in Applikation

In der Datei `src/main/resources/api-spec.yaml` befindet sich die API-Spezifikation, welche mit dem [Swagger Editor](http://editor.swagger.io) erstellt wurde.

![Clientside Codegenerierung](http://i.epvpimg.com/K8TFgab.png)

## Öffnen der API-Spezifikation im Swagger Editor

* Navigiere zu [Swagger Editor](http://editor.swagger.io)
* Wähle `File > Import URL`
* Gib `https://raw.githubusercontent.com/philipptrenz/conex.io/master/src/main/resources/api-spec.yaml` ein

## Client Generierung im Swagger Editor
* Wähle den Reiter `Generate Client`
* Wähle die zu generierene Entwicklungssprache aus
* Nach der Auswahl werden die benötigten Dateien der Entwicklungssprache als `.zip` heruntergeladen.

![Code-Generierung im Swagger Editor](http://i.epvpimg.com/DWvJfab.png)

Eine Beispiel Client-Generierung auf php-Basis generiert unter Anderem die API-Anbindung, das Ansteuern der API-Endpunkte als auch alle in der API-Spezifikation definierten API-Funktionalitäten.

Ein Beispiel von Code-Generierung zum Ansteuern der Endpunkte im php-Client:

![Php - Codegen (Endpunkte Ansprechen)](http://i.epvpimg.com/xOxgcab.png)