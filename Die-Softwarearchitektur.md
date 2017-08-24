Im Nachfolgenden wird die System-Architektur der conex.io-Applikation erläutert. 

Hierbei handelt es sich um einen zweischichtigen Aufbau. Der Mapping-Layer übernimmt die Kommunikation mit FHEM und die Abstraktion der Geräte anhand ihrer Funktionalität, der API-Layer bildet die abstrahierten Geräte an einer RESTlike-API ab.

Eine anfangs geplante dritte Systemebene, ein Datenbank-Layer zur Zwischenspeicherung von Gerätewerten zur Entlastung der FHEM-Installation, wurde verworfen, da mit der in FHEM-Version 5.8 implementierten longpoll-Option _websocket_ ein effizienter und ressourcenschonender Mechanismus zur Kommunikation mit FHEM zur Verfügung steht.

Da das Systemdesign FHEM-unabhängig für Hausautomatisierungsserver entworfen wurde, wird FHEM nachfolgend auch als Smart Home Automation Server bezeichnet.

# API-Layer

![Übersicht](http://epvpimg.com/WJAReab.png)

Funktion des API-Layers:

* Webschnittstelle zur Kommunikation mit Anwendungen
* Liefert Werte des Smart Home Automation Server an eine anfragende Applikation
* Nimmt Befehle zur Statusänderung für Geräte entgegen

Um die an einen Hausautomatisierungsserver angebundenen Geräte steuern und dessen Daten auslesen zu können, verfügt conex.io über eine Webschnittstelle (engl. Application Programming Interface, kurz: API).

Der API liegt das Programmierparadigma REST (engl. Representational State Transfer) in der Ausprägung _RESTlike_ zu Grunde. Dies bedeutet, dass nicht alle Anforderungen an ein vollständiges REST-Design erfüllt werden müssen. Zur Kommunikation mit der API wird das Datenformat JSON (engl. JavaScript Object Notation) verwendet.

Für Design, Implementierung, Dokumentation und Tests der Schnittstelle wurden unter anderem folgende Frameworks verwendet:

* _Swagger_ bietet neben einem Beschreibungsformat für REST-Schnittstellen zahlreiche Werkzeuge um das Entwickeln von APIs zu vereinfachen
* _Spring_ ist ein Java-Framework zur Implementierung von REST-Schnittstellen
* _JUnit_ dient zum Testen der API-Controller und des Mapping-Layers
  
Nach dem Entwurf des Designs der API wurde dieses mit Hilfe des Werkzeugs _Swagger Editor_ festgehalten. Dies geschieht mit der Beschreibungssprache _YAML_, womit Aufbau der Schnittstelle, deren Endpunkte und die akzeptierten JSON-Objekte festgehalten werden. Durch diese maschinenlesbare Definition der API  ist eine Weiterverarbeitung der Informationen mit Softwaretools möglich, wie zur Code-Generierung.

Folgende Endpunkte wurden definiert:

* POST  /devices
* PATCH /devices
* POST  /rooms
* POST  /groups
* POST  /functions

Hierbei wird von der gängigen Methode bei REST-Schnittstellen, jede Ressource über eine eigene URL anzusprechen, abgewichen. Die anzusprechenden „Smart Home“-Geräte werden über ein Filter-Objekt spezifiziert. Dabei ist das Ansprechen einer qualifizierten Liste von Geräten über deren Geräte-IDs ebenso wie die Zuordnung über Raum-, Gruppen- oder Funktions-IDs möglich. So können nicht nur einzelne Geräte, sondern ebenfalls Gruppen von Geräten exakt benannt werden. Das Filter-Objekt wird im Request Body der Anfrage übermittelt. Da das HTTP-Verb _GET_ so spezifiziert ist, dass Parameter ausschließlich in der URL übergeben werden müssen, wird zur Vermeidung von Kompatibilitätsproblemen mit Client-Bibliotheken für GET-Anfragen das HTTP-Verb _POST_ gewählt.

Neben den API-Endpunkten werden mit dem Swagger Editor ebenfalls die gültigen JSON-Objekte zur Kommunikation mit der Schnittstelle und zur Rückgabe von Daten in der Beschreibungssprache YAML definiert. Im Besonderen werden die so genannten _Device Function Descriptions_ (engl. Gerätefunktionsbeschreibungen) festgelegt. Für diese werden mit dem Werkzeug _Swagger Codegen_ beim Kompilieren des Projekts aus der YAML-Beschreibung Java-Klassen-Dateien erzeugt.

**TODO: Grafik wo was liegt**

„Smart Home“-Geräte definieren sich neben einer Geräte-ID und der Zuordnung zu Räumen und Gruppen über die Funktionalität. Die in YAML definierten Device Function Desciptions beschreiben allgemein Funktionsteile, welche Geräte unterstützen können. So ist zum Beispiel die Funktion des Ein- und Ausschaltens, die Wahl eines Dimm-Wertes  oder eine Farbauswahl jeweils eine definierte Funktion. Durch die Zuordnung der standardisierten Funktionen zu einem Gerät ergibt sich dessen Funktionsvielfalt. Kann zum Beispiel eine Lampe sowohl ein- und ausgeschalten wie auch gedimmt werden, werden ihr vom nachfolgend erläuterten Mapping-Layer die beiden Funktionen zugeordnet. So können Geräte mit ähnlichen Funktionalitäten verschiedener Hersteller oder Hausautomatisierungssysteme auf gleiche Weise über den API-Layer angesprochen werden.

Mit Swagger UI wird eine interaktive Dokumentation der REST-Schnittstelle erzeugt. Über diese Webanwendung können direkt Anfragen, zum Beispiel für Adhoc-Tests, an die Schnittstelle gerichtet werden.


# Mapping-Layer

![Übersicht](http://epvpimg.com/vzWgfab.png)

Funktion des Mapping-Layers:

* Führt Anfragen des API-Layer aus
* Liest Daten aus dem Hausautomatisierungsserver aus und konvertiert Werte nach Systemkonvention
* Führt Statusänderungen an Geräten am Hausautomatisierungsserver aus

Da es keine einheitliche Abbildung von „Smart Home“-Geräten in Hausautomatisierungsservern gibt, müssen die Werte eines Servers beim Einlesen in conex.io abstrahiert und in eine einheitliche Konvention gebracht werden. Dafür kommt ein Mechanismus zum Einsatz, welcher das Einlesen von Gerätewerten aus FHEM ermöglicht wie auch das Absetzen von Steuerungsbefehlen an FHEM. Diese Aufgabe übernimmt der Mapping-Layer.

Der verwendete Mechanismus liest alle Gerätedaten mit dem FHEM-Befehl _jsonlist2_ aus dem Server aus. Die enthaltenen Daten werden anhand der so genannten _Module Descriptions_ interpretiert, da FHEM selbst keine einheitliche Form für Geräteabbildungen enthält und diese sich je nach Anbindungsmodul in FHEM unterscheiden.
Die Module Descriptions sind für jedes FHEM-Modul definierte JSON-Dateien, welche Interpretationsvorschriften für die von FHEM gelieferten Werte enthalten.

![Beispiel FS20-Gerät zu conex.io-Gerät](http://epvpimg.com/K9Akcab.png)

Somit können die Werte geparst und in den conex.io-eigenen Wertebereich konvertiert werden. Dabei  findet eine Zuordnung zu den in YAML definierten Device Function Descriptions statt.

Dieser Mechanismus wird spezifisch für die FHEM-eigene Geräterepräsentation und deren Werteausgabe im Datenformat JSON definiert und durch editierbare JSON-Dateien für Mapping-Anweisungen konfigurierbar ausgestaltet.