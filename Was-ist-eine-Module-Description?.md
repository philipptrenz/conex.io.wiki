![Übersicht](http://epvpimg.com/RLJmcab.png)

Die FHEM Module Descriptions beschreiben die herstellerspezifischen Wertebereiche der FHEM-Module und deren Verknüpfung mit den Funktionalitäten der conex.io API.

# Erklärung

Modul Descriptions definieren die Funktionsweise der FHEM-Module. Für jedes einzelne FHEM-Modul existiert eine eigene Modul Description und können ohne Programmierkenntnisse per Texteditor erstellt und/oder angepasst werden. Somit ist die Modulunterstützung nicht Anwendung oder Frontend abhängig, sondern werden von FHEM-Entwicklern im Backend zu Verfügung gestellt. 

Zusätzlich musste wegen verschiedener Wertebereiche bei gleicher Funktionalität ein einheitliches Datenformat definiert werden. Aus diesem Grund wurde eine dynamische Struktur in _JSON_ entwickelt, um die unterschiedlichsten FHEM-Module zu unterstützen. Die Sprache _JSON_ wurde ausgewählt, weil diese für Menschen einfach zu lesen/schreiben ist und bereits in FHEM verwendet wird.

## Problematik

In diesem Beispiel werden die verschiedenen Wertebereiche der Dimm-Funktion zwischen FS20 und Philips Hue aufgezeigt. Bei FS20 wird der Wert in 6% Intervallen Schritten erhöht, wobei Philips Hue einen Helligkeitswert von 0-254 setzen kann.

FS20:

```
dim06% dim12% dim18% dim25% dim31% dim37% dim43% dim50% ...
```

vs

HUEDevice

```
bri <value> [<ramp-time>]set brighness to <value>; range is 0-254.
```