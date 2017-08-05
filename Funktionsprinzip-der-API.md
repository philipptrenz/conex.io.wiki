# Funktionsprinzip der API

Der API liegt das Programmierparadigma REST (engl. Representational State Transfer) zu Grunde. REST bezeichnet Prinzipien für das Design von Web Services, die darauf abzielen wie Systemressourcen über HTTP erreicht und verändert werden. Die wesentlichen Prinzipien für RESTful Services sind:
* Benutze explizite HTTP Methoden
* Be Stateless (Zustandslosigkeit)
* Verwendung von Verzeichnis-strukturierten URIs / das Ansprechen jeder einzelnen Ressource explizit
* Transfer von XML, JSON, oder Beiden.

**Folgende Endpunkte wurden definiert:**
```
POST /devices
PATCH /devices
POST /rooms
POST /groups 
POST /functions
```


## Filter-Objekt:
Das Ansprechen der Endpunkte über Verzeichnis-strukturierte URIs wurde nicht verwendet. Die alternative bietet ein dynamisches Request-Filtering. So wird bei einer Anfrage das so genante Filter-Objekt mit den Parametern der Geräte-Ids ebenso wie die Zuordnung über Raum-, Gruppen- und Funktions-Ids. Das Filter-Objekt lässt sich so jeweils durch die Parameter dynamisch erweitern.
Die Parameter `device_ids`, `room_ids`, `group_ids` und `function_ids` sind dabei jedoch immer erforderlich. Somit müssen bei einer Anfrage trotzdem immer alle Parameter im Filter-Objekt, welches im Request Body übermittelt wird, angegeben werden. 
Für eine PATCH-Anfrage, also eine Update-Anfrage wird das Filter-Objekt um die zu ändernde Funktion erweitert. Das Patcher-Objekt setzt sich somit aus Filter-Objekt und Funktions-Objekt zusammen. Das Filter-Objekt dient zur Filterung der Geräte und das Funktions-Objekt beinhaltet die Funktion mit den benötigten Werten, die geändert werden sollen. Somit besitzt das Funktions-Objekt auch ein Filtersystem, da eine Funktion eines Gerätes nur geändert werden kann, wenn die Geräte bzw. das zu ändernde Geräte die Funktion selbst auch besitzen bzw. besitzt.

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
    "parameter": "neuer_wert"
  }
}
```

## Design API:
Das Design wurde im Framework Swagger erstellt. Swagger bietet neben seinem Editor für die Erstellung und Pflege einer API auch noch Erweiterungen wie das swagger-codegen oder auch die Swagger UI. Anhand einer yaml-Datei lassen sich Kernelemente, Endpunkte und Spezifikation einer API beschreiben. Mit dieser Beschreibung nach Open-API-Spezifikation ist es möglich über die Swagger UI auch eine interaktive Dokumentation als Webinterface zu generieren.
Über das `swagger-codegen` ist es zudem möglich, die beschriebenen API-Spezifikationen des Swagger Editors als Clientside oder Serverside Code in über 40 Entwicklungssprachen zu generieren zu lassen. Da auch eine Integration in das Framework Spring unterstützt wird, lässt sich der so generierte Code direkt in die API einpflegen.  

So kann über den Swagger Editor z.B. eine neue Funktion einpflegt werden und diese mittels `swagger-codegen` generiert und sofort genutzt werden kann.