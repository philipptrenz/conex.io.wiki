Nachfolgend wird detailliert erläutert, wie nach der erfolgreichen Installation die conex.io-Applikation mit FHEM verbunden wird.

Die Applikation nutzt zur Anbindung an FHEM den _jsonlist2_-Befehl zum initialen Abruf aller Geräte und anschließend eine Instanz des FHEM-Moduls _FHEMWEB_ zum Empfang von Statusänderungen an Geräten. Der Übersicht wegen ist es sinnvoll, für die Verbindung zwischen FHEM und conex.io eine eigene _FHEMWEB_-Instanz anzulegen.

Dies kann über die Eingabezeile einer bestehenden FHEMWEB-Instanz erreicht werden:
* Navigieren Sie auf das Webfrontend Ihrer FHEM-Installation (meist unter http://<ip-adresse>:8083/fhem)
* Geben Sie folgenden Befehl in die Befehlszeile ein: `define conex.io FHEMWEB 8089`. Soll conex.io nicht auf dem gleichen Gerät ausgeführt werden, muss der Befehl wie folgt lauten: `define conex.io FHEMWEB 8089 global`
* Damit FHEM alle Statusänderungen an conex.io schickt, muss das Attribut `longpoll` zu `websocket` geändert werden. Dies kann über die Einstellungsseite des FHEMWEB-Geräts erfolgen.
* Schließlich muss das Attribut `csrfToken` auf `none` gesetzt werden.






 `websocket` from the FHEM module `FHEMWEB` to connect to your FHEM installation.
Therefor define a new FHEMWEB device, set attributes `longpoll` to `websocket` and `csrfToken` to `none` (current workaround).

* Install Java 8, Maven and git
* Clone repo with `git clone https://github.com/philipptrenz/conex.io/` and switch to this folder
* Open `src/main/resources/application.properties` and configure `fhem.url`, `fhem.port` as well as the optional credentials to fit the FHEMWEB device in your FHEM installation
* Run with `mvn spring-boot:run` *OR* generate a runnable JAR with `mvn package` (can be found in the `target` folder)

The software fetches all devices via `jsonlist2` on boot and receives updates by `longpoll`. Also on global events (fhem.cfg saved, new devices installed, ...) all data gets updated with `jsonlist2` to stay in sync, no reboot is required.