Willkommen im conex.io Wiki!

Hier werden weiterführende Informationen zur Installation und Nutzung sowie zur Weiterentwicklung des Projekts zur Verfügung gestellt.

**Unfortunately there's no English version of this documentation (yet), sorry!**

**NOTE: UNDER CONSTRUCTION!**

## Einleitung

(TODO)

## Für Anwender (FHEM-Nutzer)

In diesem Abschnitt sind hilfreiche Hinweise zur Installation und Konfiguration des Projektes dokumentiert.

[[Wie diese Software funktioniert]]

[[So wird die Software installiert]]

[[Unterstützung für ein neues FHEM-Modul hinzufügen]]

## Für Applikations-Entwickler (API-Nutzer)

Dieses Kapitel richtet sich an Entwickler, welche die Funktionalität der API in ihrer Software verwenden wollen, um darüber in FHEM eingerichtete Geräte zu steuern

[[Funktionsprinzip der API]]

[[Testen mit der Swagger UI]]

[[Generierung von Client-Code]]

## Für (potentielle) Developer

In diesem Abschnitt wird das grundlegende Wissen zur Verbesserung und Wartung des Projekts für Entwickler vermittelt. Zudem wird auf geplante Erweiterungen hingewiesen.

[[Die Softwarearchitektur]]

[[Die API-Spezifikation]]

[[Die Module Descriptions]]

[[Das Projekt in einer IDE öffnen]]

[[Known issues]]

[[Json-Schema Validierung für Module Descriptions]]

### Erweiterung der Funktionalität

Zum Stand August 2017 implementiert conex.io drei Functions (Funktionalitäten, auch _Device Function Descriptions_):
* **OnOff**: An- und Ausschalten von Geräten
* **Dimmer**: Helligkeitseinstellung für Leuchtmittel
* **ColorDimmer**: Helligkeits- und Farbeinstellung für Leuchtmittel

Das Systemdesign von conex.io ist dynamisch ausgelegt, sodass weitere Funktionalität, wie für Heizungs- oder Multimedia-Steuerung und ähnliches hinzugefügt werden kann. Im Nachfolgenden wird ein Leitfaden hierfür gegeben.

1. [[Hinzufügen einer neuen Funktion zur API]]
1. [[Hinzufügen eines neuen Mapping-Modes]]
1. [[Erweitern der Module Descriptions]]
1. [[Anpassen der Json-Schema Beschreibung]]

## Glossar

(TODO)