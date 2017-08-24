![Übersicht](http://epvpimg.com/ucU6eab.png)

Mittels dem Framework Swagger lässt sich eine interaktive Dokumentation der API als Webinterface generieren. Neben der genannten Dokumentation, sind über die Swagger UI auch Testfälle für die einzelnen Endpunkte der Schnittstelle möglich. Die Spezifikationen der API, als auch die Endpunkte sind hier einsehbar.

![](http://i.epvpimg.com/D94jcab.png)

Für jeden Endpunkt sind zudem über `Expand Operations` alle erlaubten HTTP-Methoden aufgelistet. Alle anderen Methoden für den spezifischen Endpunkt sind nicht erlaubt.

![](http://i.epvpimg.com/QchLfab.png)

Ein Klick auf eine Methode – wie z.b. `POST` – eines Endpunktes öffnet alle Informationen für die entsprechende Methode. Neben der Beschreibung wird hier auch die `Response Class`, der `Response Code` als auch der Aufbau des zurückgegebenen Objektes einer erfolgreichen Anfrage angezeigt.

![](http://i.epvpimg.com/VrJ8dab.png)

Im Abschnitt `Parameters` lassen sich eigene Daten für einen Testversuch eintragen. Hierzu erhält man auch Informationen wie die Beschreibung, den Parametertypen (`Body` oder `Header`), als auch ein Beispiel `Model Schema`. Ein Klick auf das `Model Schema` füllt das Value Feld mit dem Model Schema Beispiel, sodass einzelne Werte schnell und in richtiger Konvention angepasst werden können.
Alle Response Nachrichten, die bereits im Swagger Editor definiert sind, werden hier mit möglichem `Response Model` als auch Header dargestellt.
Ein Klick auf `Try it out!` führt einen Testversuch mit den benötigten Parametern durch. Daraufhin wird ein Test basierend auf den realen Endpunkten und der damit verbundenen Logik ausgeführt.

![](http://i.epvpimg.com/cc1Yfab.png)

Eine Anfrage an die API für einen Test wird hierbei über CURL durchgeführt. Der gesamten CURL-Befehl wird im Abschnitt `Curl` dargestellt. 
Unter `Request URL` wird die URL der ausgeführten Conex.io Anwendung und des anzusprechenden Endpunktes angezeigt.
Der `Request Headers` zeigt alle Elemente des Headers der Anfrage an.

![](http://i.epvpimg.com/if02fab.png)

Im `Response Body` werden alle Elemente des Bodys der Antwort des Endpunktes der API abgebildet. Hier wird, sofern bei der Anfrage ein Fehler aufgetreten ist, ein entsprechender Fehler mit Exception, Beschreibung und Status zurückgegeben. Bei einer erfolgreichen Anfrage wären hier im Falle der Conex.io API angeforderte Systemressourcen, wie zum Beispiel Geräte oder eine Liste an Strings im JSON-Format, oder keine Elemente zu sehen.
Der `Response Code` wurde als gesonderter Abschnitt zuzüglich darunter hinzugefügt.
In `Response Headers` werden alle Elemente des Headers der Antwort des Endpunktes der API im JSON-Format abgebildet.