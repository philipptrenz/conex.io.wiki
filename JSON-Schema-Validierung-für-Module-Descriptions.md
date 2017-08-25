![Übersicht](http://epvpimg.com/ek57cab.png)

Es wurde eine JSON-Syntax zur Verarbeitung der Information in den Modul Descriptions entwickelt, welche zur Überprüfung der Informationen auf Richtigkeit und das Vermeiden von Fehlereingaben ausgelegt ist.

# JSON Schema

JSON Schema wird verwendet zur Validierung der Struktur und deren Inhalte. Es handelt sich hierbei um eine kontextfreie Grammatik mit der ähnlichen Funktionalität eines regulären Ausdrucks.

## Verwendungszweck

Aktuell wird JSON Schema zur Überprüfung der Modul Descriptions verwendet nach der Erstellung einer neuen Datei, um mögliche Fehler festzustellen in der Formatierung und/oder dem Format. Hierfür verwenden wir einen webbasierten JSON Schema Validator ([http://www.jsonschemavalidator.net/](Link)) zur Überprüfung der Module Descriptions.

Validierung:
![Validierung](http://epvpimg.com/2lpMdab.png)

## Ausblick

In Zukunft ist ein Editor angedacht, der basierend auf der JSON Schema Datei, mit dem man neue Module Descriptions leichter erstellen kann. Im Moment kann man dies bereits über einen bestehenden Web-Editor ([Link](http://jeremydorn.com/json-editor/)) tun und müsste nur noch eine lokales Werkzeug entwickelt werden. Zusätzlich wurde bereits eine überarbeitete Struktur der Module Descriptions erarbeitet, welche die set & get innerhalb eines Knotens abspeichert für eine Funktion und nur noch in der conex.io API eingepflegt werden müsste.

### Web-Editor:
![Editor](http://epvpimg.com/HBpLcab.png)

### Neue Struktur
![Neue_Struktur](http://epvpimg.com/wUEIcab.png)

