Willkommen im conex.io Wiki!

Hier werden weiterführende Informationen zur Installation und Nutzung sowie zur Weiterentwicklung des Projekts zur Verfügung gestellt.

**Unfortunately there's no English version of this documentation (yet), sorry!**

**NOTE: UNDER CONSTRUCTION!**

## Einleitung

In diesem Kapitel möchten wir conex.io vorstellen und auf die Problemstellung eingehen und das Ziel beschreiben, welches mit diesem Projekt gelöst werden soll.

Das Projekt conex.io ist ein Jahresprojekt der Hochschule Harz, welches über einen Zeitraum von zwölf Monaten entstanden ist. Hierfür hat eine Gruppe von fünf Studenten der Medieninformatik das Thema zur Entwicklung einer Abstraktionsebene zur Steuerung von Hausautomatisierungsgeräten bearbeitet.
Das Projekt wurde betreut von Professor Dr. Olaf Drögehorn und entstand in Kooperation mit dem IBM Client Innovation Center Germany GmbH.

### Problemstellung 

In FHEM findet die Anbindung von Aktoren und Sensoren über Module statt. Diese sind zuständig für die Kommunikation zwischen FHEM und Smart Home Geräten. Ebenso definieren diese die Darstellung und Steuerung der einzelnen Geräte. Die Problematik der Module besteht darin, dass diese nicht einheitlich angesprochen werden können. Gleiche Funktionalitäten werden für verschiedene Geräte von unterschiedlichen Herstellern unterschiedlich umgesetzt.

Die Steuerung der Geräte ist mit dem Standardinterface FHEMWEB möglich. In diesem werden alle Geräte und Funktionen abgebildet. Für die Konfiguration und Einrichtung von FHEM bietet FHEMWEB viele Funktionen und Möglichkeiten. Allerdings ist keine einheitliche Bedienung der Module gewährleistet. Als reine Steuereinheit ist FHEMWEB für Anwender, die mit der Thematik FHEM nicht vertraut sind, kritisch zu betrachten. Erwartet wird ein einfaches, verständliches und optisch modernes Interface, welches eine einheitliche Steuerung gewährleistet, was FHEMWEB nicht realisieren kann. 

Durch diese Problematik haben Front End Entwickler versucht mit Hilfe von Apps und Weboberflächeneine einheitliche modulunabhängige Steuerung zu entwickeln, wie sie zum Beispiel bei Sprachassistenten vorzufinden sind. Hierbei entsteht das Problem, dass die Abstraktion der Geräte bei jeder Anbindung neu gestaltet werden muss.

### Projektziel

Unsere Motivation ist es, eine größere Vielfalt an Apps und anderen Anwendungen für die Hausautomatisierung zu ermöglichen. Hierfür wird ein systemunabhängiger Kommunikationsstandard entworfen und implementiert. Software-Entwickler sind hierdurch in der Lage Anwendungen zu erstellen, welche in Zukunft nicht auf ein Hausautomatisierungssystem beschränkt sein müssen.


## Für Anwender (FHEM-Nutzer)

In diesem Abschnitt sind hilfreiche Hinweise zur Installation und Konfiguration des Projektes dokumentiert.

[[Wie diese Software funktioniert]]

[[So wird die Software installiert]]

[[Was ist eine Module Description?]]

[[So funktionieren Module Descriptions]]

[[Unterstützung für ein neues FHEM-Modul hinzufügen]]

## Für Applikations-Entwickler (API-Nutzer)

Dieses Kapitel richtet sich an Entwickler, welche die Funktionalität der API in ihrer Software verwenden wollen, um darüber in FHEM eingerichtete Geräte zu steuern

[[Funktionsprinzip der API]]

[[Testen mit der Swagger UI]]

[[Generierung von Client-Code]]

## Für (potentielle) Developer

In diesem Abschnitt wird das grundlegende Wissen zur Verbesserung und Wartung des Projekts für Entwickler vermittelt. Zudem wird auf geplante Erweiterungen hingewiesen.

[[Die Softwarearchitektur]]

[[Das Projekt in einer IDE öffnen]]

[[Known issues]]

[[Json-Schema Validierung für Module Descriptions]]

### Erweiterung der Funktionalität

Zum Stand August 2017 implementiert conex.io drei Functions (Funktionalitäten, auch _Device Function Descriptions_):
* **OnOff**: An- und Ausschalten von Geräten
* **Dimmer**: Helligkeitseinstellung für Leuchtmittel
* **ColorDimmer**: Helligkeits- und Farbeinstellung für Leuchtmittel

Das Systemdesign von conex.io ist dynamisch ausgelegt, sodass weitere Funktionalität, wie für Heizungs- oder Multimedia-Steuerung und ähnliches hinzugefügt werden kann. Im Nachfolgenden wird ein Leitfaden hierfür gegeben.

[[Hinzufügen einer neuen Funktion zur API]]

## Glossar

(TODO)