![Übersicht](http://epvpimg.com/Gg92aab.png)

# API-Layer
Der API-Layer ist eine Webschnittstelle zur Kommunikation mit Anwendungen (wie z.B. FrontEnds, Sprachassistenten oder Apps), nimmt Befehle zur Statusänderung für Geräte entgegen und liefert Werte des Hausautomatisierungsservers an eine anfragende Applikation.
Die API stellt folgende Endpunkte zur Verfügung:
```
POST /devices - Liste von Geräte-Objekten (siehe Device.class)
POST /rooms - String-Array von room_Ids
POST /groups - String-Array von group_Ids
POST /functions - String-Array von function_Ids

PATCH /devices - Führe eine Statusänderung / Funktionsänderung an Geräten durch
```

Die Endpunkte benötigen ein Filter-Objekt, welches die Paramter `device_ids`, `room_ids`, `group_ids` und `function_ids` besitzt. Weitere Informationen sind im [[Funktionsprinzip der API]] zu finden.
# Mapping-Layer
Der Mapping-Layer führt Anfragen des API-Layers aus, liest Daten aus dem Hausautomatisierungsserver aus, konvertiert Werte nach Systemkonvention und führt Statusänderungen an Geräten am Hausautomatisierungsserver aus.
Im Mapping-Layer werden Gerätedaten aus FHEM ausgelesen, aufbereitet und interpretiert. Zusätzlich wird in dieser Ebene die FHEM-Befehlsgenerierung zur Statusänderung von FHEM-Geräte übernommen.

## FHEM-Befehlsgenerierung (GET)
Anahnd des FHEM-Befehls jsonlist2 werden die Gerätedaten aus dem Datensatz von FHEM mittels dem JsonParser ausgelesen. Die ausgelesenen Geräte werden im DeviceMapper separiert. Für jedes Gerät werden erste Informationen ausgelesen und es wird jeweils ein Geräte-Objekt mit den extrahierten Informationen erstellt. Die FHEM-Gerätefunktionalitäten werden gesondert im FunctionMapper interpretiert und auf die unterstützten Funktionen der conex.io abgebildet. Die Funktionswerte werden anhand der Module Description auf ein einheitliches Format konvertiert.
## FHEM-Geräteabstraktion (SET)
Sobald eine Anfrage zur Gerätesteuerung am PATCH-Endpunkt der API getätigt wird, werden die Parameter des Filter-Objektes ausgelesen. Anhand der Parameter werden die Geräte gefiltert und über den FHEM-Connector an den Mapping-Layer übergeben.
Die Geräte werden anhand ihres Namens aufgeteilt. Für jedes Gerät wird die korrekte Module Descriptions ausgewählt und anhand dieser in das FHEM gerätespezifische Datenformat übersetzt. Alle so konvertierten Geräte werden für die Befehlsgenerierung in einer Liste zusammengefasst, die Befehle werden nach Vorschrift der Module Descriptions erstellt und an FHEM gesendet.
