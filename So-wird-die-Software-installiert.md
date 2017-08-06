Nachfolgend wird detailliert erläutert, wie die conex.io-Applikation installiert und mit FHEM verbunden wird.

# Systemvoraussetzungen

**Damit conex.io mit FHEM kommunizieren kann, ist zwingend mindestens die FHEM-Version 5.8 notwendig.**

conex.io ist als Java-Applikation systemunabhängig und wurde bereits auf zahlreichen Systemen erfolgreich getestet. Unter anderem im Parallelbetrieb mit FHEM auf einem Raspberry Pi B und Raspberry Pi 2. Auch eine Ausführung unter Linux, MacOS und Windows ist problemlos möglich.

Folgende Software muss auf dem Zielsystem installiert sein:
* Java 8
* Maven
* git

Auf einem Raspberry Pi ist dies einfach über folgenden Befehl möglich:
```shell
sudo apt-get update && sudo apt-get install oracle-java8-jdk maven git
```

# Konfiguration in FHEM

Die Applikation nutzt zur Anbindung an FHEM den _jsonlist2_-Befehl zum initialen Abruf aller Geräte und anschließend eine Instanz des FHEM-Moduls _FHEMWEB_ zum Empfang von Statusänderungen an Geräten. Der Übersicht wegen ist es sinnvoll, für die Verbindung zwischen FHEM und conex.io eine eigene _FHEMWEB_-Instanz anzulegen.

Dies kann über die Eingabezeile einer bestehenden FHEMWEB-Instanz erreicht werden:
* Navigiere auf das Webfrontend der FHEM-Installation (meist unter http://\<ip-adresse\>:8083/fhem)
* Wähle einen freien Netzwerkport, z.B. `8089`
* Gebe folgenden Befehl in die Befehlszeile ein: `define conex.io FHEMWEB 8089`. Soll conex.io nicht auf dem gleichen Gerät ausgeführt werden, muss der Befehl wie folgt lauten: `define conex.io FHEMWEB 8089 global`
* Damit FHEM alle Statusänderungen an conex.io schickt, muss das Attribut `longpoll` zu `websocket` geändert werden. Dies kann über die Einstellungsseite des FHEMWEB-Geräts erfolgen
* Schließlich muss das Attribut des FHEMWEB-Geräts `csrfToken` auf `none` gesetzt werden

Das _csrfToken_ ist ein Sicherheitsfeature für FHEM und dient zum Schutz vor "Cross Site Resource Forgery"-Angriffen. Als Standard ist ab FHEM-Version 5.8 der Wert _csrfToken_ auf _random_ gesetzt, dies wird jedoch von conex.io noch nicht unterstützt und muss daher deaktiviert werden.

# Installation von conex.io

* Klone das Repository, z.B. mit dem Kommando `git clone https://github.com/philipptrenz/conex.io/`
* Wechsele in das Verzeichnis _conex.io_
* Öffne die Datei unter `src/main/resources/application.properties` in einem Texteditor
* Füge für `fhem.url` die IP-Adresse der FHEM-Installation ein. Falls FHEM auf dem gleichen System wie conex.io betrieben wird, lautet die Zeile also `fhem.url=127.0.0.1`
* Füge für `fhem.port` den oben für das FHEMWEB-Gerät festgelegten Port ein
* Wurde für das FHEMWEB-Gerät ein Nutzername und Passwort festgelegt, können diese Variablen als `fhem.username` und `fhem.password` angelegt werden. Andernfalls einfach leer lassen.
* Schließlich kann der zu verwendende Port der conex.io-API unter `server.port` geändert werden

**Bitte beachten:** Vor und nach den Gleichheitszeichen keine Leerzeichen einfügen!

Nun sollte die application.properties etwa wie folgt aussehen:

```
springfox.documentation.swagger.v2.path=/api-docs
server.contextPath=/v0
server.port=8080
spring.jackson.date-format=io.swagger.RFC3339DateFormat
spring.jackson.serialization.WRITE_DATES_AS_TIMESTAMPS=false
fhem.url=127.0.0.1
fhem.port=8089
fhem.timeout=3000
fhem.username=
fhem.password=
```

# Starten von conex.io

Mit folgendem Befehl aus dem Projektverzeichnis wird der Quellcode kompiliert und das Projekt gestartet:

```
mvn spring-boot:run
```

Alternativ kann ein JAR-File generiert werden. Hierfür wird der Befehl `mvn package` ausgeführt. Die generierte JAR-Datei wird im Ordner `target` des Projektverzeichnisses abgelegt und kann nach Wechseln in den Ordner mit dem Befehl `java -jar conex.io-*.jar` ausgeführt werden.

# Aufrufen der interaktiven API-Dokumentation

Unter folgender Adresse kann nach dem Starten der Anwendung die interaktive API-Dokumentation betrachtet werden und Anfragen an die API gestellt werden. Die Platzhalter `<fhem.url` und `<fhem.port>` müssen mit den in der _application.properties_ gesetzten Werten ersetzt werden.

```
http://<fhem.url>:<fhem.port>/v0
```

# conex.io bei Boot ausführen

Das Spring-Framework bietet die Möglichkeit, eine vollständig ausführbare Applikation für Unix-Systeme (z.B. Raspberry Pi) zu erstellen, womit conex.io als Service im System konfiguriert werden kann, um unter anderem die Applikation beim Starten des Betriebssystems automatisch auszuführen. 

Im oben beschriebenen Weg zur Generierung der JAR-Datei sind bereits alle nötigen Einstellungen vorgenommen. Nun kann die generierte JAR auf Debian-basierten Systemen mit einem Softlink in das Verzeichnis `/etc/init.d/` verlinkt werden ...


```shell
sudo ln -s target/conex.io-0.0.1.jar /etc/init.d/conex.io
```

... und anschließend als Service via `service conex.io start` angesprochen werden. Mit dem Befehl `update-rc.d myapp defaults <priority>` kann nun auch der Autostart bei Boot des Systems festgelegt werden.

Nähere Informationen dazu sind hier zu finden: 
https://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html