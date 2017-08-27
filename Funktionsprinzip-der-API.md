![Übersicht](http://epvpimg.com/XQkkeab.png)

Der API liegt das Programmierparadigma REST (engl. Representational State Transfer) zu Grunde. REST bezeichnet Prinzipien für das Design von Web Services, die darauf abzielen wie Systemressourcen über HTTP erreicht und verändert werden. Die wesentlichen Prinzipien für RESTful Services sind:
* Nutzung von expliziten HTTP Methoden
* Be Stateless (Zustandslosigkeit)
* Verwendung von Verzeichnis-strukturierten URIs
* Transfer mittels XML, JSON, oder Beiden.

Die API erfüllt die Prinzipien der Zustandslosigkeit und des Transfers mittels JSON. Dadurch unterliegt die API lediglich einer RESTlike Prägung. Die Bezeichnung RESTlike beschreibt eine Anlehnung an die REST-Prinzipien. Es müssen jedoch nicht alle Prinzipien erfüllt sein. Quelle: [RESTful Prinzipien](https://www.mittwald.de/blog/webentwicklung-design/webentwicklung/restful-webservices-1-was-ist-das-uberhaupt)

**Folgende Endpunkte wurden definiert:**
```
POST  /devices
PATCH /devices
POST  /rooms
POST  /groups 
POST  /functions
```

Die Endpunkte sind über die über die URI des Servers inklusive des Suffix des jeweiligen Endpunktes erreichbar (z.B. http://127.0.0.1/devices).
Die Endpunkte `POST /devices, /rooms, /groups und /functions` benötigen das Filter-Objekt im Request Body (siehe Kapitel Filter-Objekt, Aufbau Filter-Objekt) und liefern folgende Objekte und Listen zurück:
```
POST /devices - Liste von Geräte-Objekten (siehe Device.class)
POST /rooms - String-Array von room_Ids
POST /groups - String-Array von group_Ids
POST /functions - String-Array von function_Ids
```
Der Endpunkt `PATCH /devices` benötigt das Patcher-Objekt (siehe Kapitel Filter-Objekt, Aufbau Patcher-Objekt) im Request Body der Anfrage und liefert den HTTP-Status mit entsprechendem Response Code zurück.

## Filter-Objekt:

![Übersicht](http://epvpimg.com/ucU6eab.png)

Das Ansprechen der Endpunkte über Verzeichnis-strukturierte URIs wurde nicht verwendet. Die Alternative bietet ein dynamisches Request-Filtering. So wird bei einer Anfrage das so genannte Filter-Objekt mit den Parametern der Geräte-Ids ebenso wie die Zuordnung über Raum-, Gruppen- und Funktions-Ids übergeben. Das Filter-Objekt lässt sich so jeweils durch die Parameter dynamisch erweitern.
Die Parameter `device_ids`, `room_ids`, `group_ids` und `function_ids` sind dabei jedoch nicht immer erforderlich. Somit müssen bei einer Anfrage nicht immer alle Parameter im Filter-Objekt, welches im Request Body übermittelt wird, angegeben werden. Das Filter-Objekt ist jedoch in jedem Fall notwendig.

Für den Endpunkt `PATCH /devices`, also eine Anfrage zur Statusänderung an Geräten, wird das Filter-Objekt um die zu ändernde Funktion erweitert. Das Patcher-Objekt setzt sich somit aus dem Filter-Objekt und dem Funktions-Objekt zusammen. Das Filter-Objekt dient zur Filterung der Geräte und das Funktions-Objekt beinhaltet die Funktion mit `function_id`, dem `value` mit dem zu verändernden Wert.

### Aufbau Filter-Objekt:
```
{
  "device_ids": [
    "string"
  ],
  "function_ids": [
    "string"
  ],
  "group_ids": [
    "string"
  ],
  "room_id": [
    "string"
  ]
}
```
### Aufbau Patcher-Objekt:
```
{
  "filter": {
    "device_ids": [],
    "function_ids": [],
    "group_ids": [],
    "room_ids": []
  },
  "function": {
    "function_id": "string"
    "value": "neuer_wert"
  }
}
```

## Design-Tooling der API:

![Übersicht](http://epvpimg.com/ySs2aab.png)

Das Design der API wurde mittels des Frameworks Swagger erstellt. Swagger bietet neben seinem Editor für die Erstellung und Pflege einer API auch noch Erweiterungen wie das swagger-codegen oder auch die Swagger UI. Anhand einer yaml-Datei lassen sich Kernelemente, Endpunkte und Spezifikation einer API beschreiben. Mit dieser Beschreibung nach Open-API-Spezifikation ist es möglich über die Swagger UI auch eine interaktive Dokumentation als Webinterface (Standard: [http://127.0.0.1:8080/v0](http://127.0.0.1:8080/v0)) zu generieren.
Über das `swagger-codegen` ist es zudem möglich, die beschriebenen API-Spezifikationen des Swagger Editors als Clientside oder Serverside Code in über 40 Entwicklungssprachen zu generieren zu lassen. Clientside Code bietet die Unterstützung für Applikationen oder Anwendungen für die Anbindung an die API. Die Serverside Code-Generierung wird verwendet im neue Gerätefunktionen der API-Spezifikation in die conex.io mit einzupflegen.

### Erweiterbarkeit der API

API-Funktionalitäten werden ausschließlich im Swagger Editor angelegt und mittels swagger-codegen als Java-Objekt generiert.
Alle Funktionsobjekte (Java-Klassen) der API werden nicht im Projektumfang mitgereicht, sondern müssen über das `swagger-codegen-maven-plugin` mittels `maven-build` generiert werden. Hierbei werden nur API-Funktionalitäten der API-Spezifikation berücksichtigt.

### Wie ist eine neue Funktion über den Swagger-Editor und Maven einzupflegen ?

![Beispiel Funktion: Dimmer](http://i.epvpimg.com/b9NUeab.png)

Das folgende Beispiel zeigt eine Spezifikation der Funktion Dimmer. Die Eigenschaften einer Funktion nach Open-API-Spezifikation setzen sich aus dem Namen, der Beschreibung, dem Typ, der Funktionsreferenz und den Properties zusammen.
Eine Funktion beginnt dabei immer mit dem Namen, gefolgt von der `description` und dem `type: object`. In `allOf` werden die Objektreferenz `$ref = '#/definitions/Function'` für die Vererbung und die `properties` mit den verfügbaren Werten und Wertebereichen angegeben.
Im Beispiel der Funktion Dimmer wird ein `value` also ein Wert vom Typ `integer` mit dem Wertebereich `minimum: 0` bis `maximum: 255` und dem Standardwert (`default: 0`) 0 angelegt.
Als weiterer Wert wird ein Zeitstempel - `timestamp` - mit dem Typ `string` und dem Format: Datum (`format: date`) beschrieben.
Die Bezeichnung `value` oder `timestamp` sind dabei keine Schlüsselwörter, sondern folgen der eigenen Namenskonvention.

**Ein weiteres Beispiel:**

![Beispiel Funktion: ColorDimmer](http://i.epvpimg.com/duPfaab.png)

Die Funktion `ColorDimmer` zeigt zu dem auch die Möglichkeiten neuer Werte nach eigener Namenskonvention und der Vererbungshierachie auf. Die Funktion `ColorDimmer` referenziert auf die Funktion `Dimmer` und nicht auf das `Funktion`sobjekt. Das ermöglicht die Werte der Funktion `Dimmer` auch in der Funktion `ColorDimmer` nutzen zu können, ohne, dass eine erneute Spezifikation in der Funktion `ColorDimmer` notwendig ist.
Im Beispiel besitzt die Funktion ColorDimmer nun folgende Werte: `saturation` und `hue` als auch `value` und `timestamp`.

## Codegenerierung der Funktionen

![Übersicht (Spezifikation zu API-Code)](http://i.epvpimg.com/QYoddab.png)

Sobald die oben beschriebenen API-Spezifikationen über den Swagger Editor eingepflegt wurden, kann mittels dem swagger-codegen die API-Funktionalität als serverside Code im Anwendungsverzeichnis der conex.io generiert werden. Die hiermit erstellten Funktionen werden für die Abstraktion von FHEM-Modulen genutzt.
Hierfür gibt es zwei Möglichkeiten: Die Generierung mittels der IDE oder über die Kommandozeile.

**Ansteuerung des `swagger-codegen-maven-plugin` über die IDE:**
* Importiere das Projekt in die IDE
* Steuere ins Projektverzeichnis
* Öffne die `pom.xml`
* Wähle `Run As...` (oder ähnliche Funktionalität)
* Wähle `maven build` oder `maven compile` aus
* Die Funktionen werden im Verzeichnis `src/main/java/io.swagger.model` generiert. (Meist ist eine Aktualisierung des Projektes nach der Generierung nötig!)

**Ansteuerung des `swagger-codegen-maven-plugin` über die Kommandozeile:**
* Steuere ins Projektverzeichnis
* führe ein `mvn build` oder `mvn compile` aus
* Die Funktionen werden im Verzeichnis `src/main/java/io/swagger/model` generiert.

Erfolgreiche Ausgabe des `swagger-codegen-maven-plugin`:
![Swagger-Codegen Ausgabe](http://i.epvpimg.com/K80Vdab.png)