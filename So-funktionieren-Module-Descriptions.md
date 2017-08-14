# Prozess

Alle Informationen werden zum Start der Software aus FEHM ausgelesen und Anhand der dafür vorliegenden Modul Description interpretiert. Folgende Schritte werden dafür durchlaufen:

1. Informationen werden aus "jsonlist2" ausgelesen
2. Anwendung der Interpratationsvorschriften für die von FHEM gelieferten Werte
3. Zuordnung der zutreffenden Funktionen
4. Werte Konvertierung in unser einheitliches Datenformat

## Beispiel

Das folgende Beispiel beschreibt die Interpreation eines FS20-Gerät aus FHEM:

FHEM-Gerät:
````json
{ 
    "Name": "FS20_Lampe", 
    "PossibleSets": "dim06% dim100% dim12% dim18% ... off ... on ...",     
    "PossibleAttrs": " ... ",
    "Internals": { 
	 "BTN": "56", 
	"DEF": "1234 56", 
	"NAME": "FS20_Lampe", 
	"NR": "85", 
	"STATE": "dim75%", 
	"TYPE": "FS20", 
	"XMIT": "1234" 
     }, 
    "Readings": {
	 "state": { "Value":"dim75%", "Time":"2017-08-06 12:43:47" } }, 
    "Attributes": { 
	 "IODev": "CCD", 
	 "model": "fs20di", 
	"room": "Wohnzimmer" 
    } 
}
````

Modul Description
````json
{
    "value_name":"value",
    "value_type": "integer",
    "default": 0,
    "key_path": "Readings/state/Value",
    "cases": [
        {
            "extract_mode": "range",
            "minimum": 0,
            "maximum": 100,
            "regex": "dim([0-9]{1,2}|100)%"
        },
        {
            "extract_mode": "direct",
            "constraint": "min",
            "regex": [ "off" ]
        },
        {
            "extract_mode": "direct",
           "constraint": "max",
            "regex": [ "on" ]
        }
    ]
}
````

conex.io-Gerät
````json
{
    "devices": [
        {
        "device_id": "FS20_Lampe",
        "type_id": "fs20",
        "room_ids": [
                "Wohnzimmer"
        ],
        "group_ids": [ ],
        "functions": [
                {
                        "function_id": "OnOff",
                        "isOn": true,
                        "timestamp": "2017-08-06T10:43:47.000Z"
                },
                {
                        "function_id": "Dimmer",
                        "value": 191,
                        "timestamp": "2017-08-06T10:43:47.000Z"
                 }
        ]
}
````

## Aufbau

Die Struktur der Modul Descriptions wird durch das von uns erstellte Schema beschrieben. Ziel war es alle FHEM-Module mit ihren verschiedenen Eigenschaften zu vereinen. Dies geschieht durch unsere vordefinierte Struktur, die durch ihre festen Bereiche und dynamischen Knoten geprägt wird. Somit können neue Funktionen und neue Module leicht erstellt und hinzugefügt werden. Die Modul Descriptions werden in folgende Bereiche aufgeteilt:

* information
* device_id
* type_id
* rooms
* groups
* functions

### information

Im Bereich "information" werden alle Grundeigenschaften der Moduldescription beschrieben und beinhalten folgende Knoten:

* filename: Dateiname der Modul Description
* description: Kurze Beschreibung über das Modul
* author: Ersteller der Datei
* last_edited: Datum der letzten Änderung

### device_id

Im "key_path"-Knoten steht der Pfad zur Auslesung des Names.

### type_id

Im "key_path"-Knoten steht der Pfad zur Auslesung des Modells.

### rooms

Im "key_path"-Knoten befindet sich der Pfad zur Auslesung der Räume. Zusätzlich muss im "delimiters"-Knoten das Trennungszeichen angeben werden, wenn sich das Gerät in mehr als einem Raum befindet.

### groups

Im "key_path"-Knoten befindet sich der Pfad zur Auslesung der Gruppen. Zusätzlich muss im "delimiters"-Knoten das Trennungszeichen angeben werden, wenn sich das Gerät in mehr als einer Gruppe befindet.

### functions

Der "functions"-Bereich wird in "set" zur Auslesung und Konvertierung und "get" zur Erstellung eines FHEM-Befehls unterteilt. Diese werden anhand der jeweiligen "function_id" identifiziert und zugewiesen.

## Mapping Modes

Für das Mapping anhand der Module Description, ist der Mapping Layer zuständig. Dabei wurden für die Zuordnung von Gerätefunktionen und für das Konvertieren von Gerätewerten aus FHEM zur conex.io-Konvention beziehungsweise aus der conex.io-Konvention in den Wertebereich eines FHEM-Moduls für die Erstellung von FHEM-Befehlen folgende Arten von Modi definiert:

* Requirement Modes, in Klasse src/main/java/mapping/get/functionMapper/RequirementValidator.java implementiert
* Extraction Modes, in Klasse src/main/java/mapping/get/functionMapper/ValueExtractor.java implementiert
* Injection Modes, in Klasse src/main/java/mapping/set/FunctionValueToFHEMValueMapper.java implementiert

### Requirement Modes

Die Requirement Modes ermöglichen die Selektierung, ob ein FHEM-Gerät eine entsprechende conex.io-Funktionalität (z.B. OnOff, Dimmer oder ColorDimmer) unterstützt. Dabei stehen zwei Modi zur Verfügung:

* contains_all
* one_of

#### contains_all

Bei diesem Modus wird die conex.io-Funktion dem FHEM-Gerät zugeordnet, wenn der mit "key_path" festgelegte Knoten **alle **im Geräte-Objekt der jsonlist2-Befehlsausgabe die unter "attributes" definierten Strings enthält. Dabei wird der Inhalt des Knotens als Liste von Strings interpretiert, welche als Trennzeichen die unter "delimiters" definierten Zeichen verwenden. 


````json
...
"requirements": [
	{
		"mode": "contains_all",
		"key_path": "PossibleSets",
		"attributes": [
			"on",
			"off"
		],
		"delimiters": " "
	}
],
...
````

Bei diesem Beispiel muss für eine erfolgreiche Funktionszuordnung der Inhalt des Knotens _PossibleSets_ zum Beispiel so aussehen:

```
"on on-for-timer off off-for-timer"
```

#### one_of

Bei diesem Modus wird die conex.io-Funktion dem FHEM-Gerät zugeordnet, wenn der mit "key_path" festgelegte Knoten **eine** im Geräte-Objekt der jsonlist2-Befehlsausgabe die unter "attributes" definierten Strings enthält.

````json
...
"requirements": [
	{
		"mode": "one_of",
		"key_path": "Attributes/subType",
		"attributes": [
			"switch",
			"dimmer",
			"ctdimmer",
			"colordimmer",
			"extcolordimmer"
		]
	}
],
...
````


### Extraction Modes

Die Extraction Modes dienen dem Auslesen und Konvertierung der Werte aus FHEM in das conex.io-Datenformat. Hierfür stehen drei Modi zur Verfügung:

* direct
* range
* constraint

#### conex.io-Datenformate

##### OnOff

* Beschreibung: Generic On-Off switch
* type: boolean


##### Dimmer

* Beschreibung: Generic slider
* type: integer
* minimum: 0
* maximum: 255

##### ColorDimmer(Erbt von Dimmer)

Hue:
* Beschreibung: Color value in degrees
* type: integer
* minimum: 0
* maximum: 359

Saturation:
* Beschreibung: Saturation of color
* type: integer
* minimum: 0
* maximum: 255

#### direct

Bei diesem Modus wird der Wert genau einem Wert, welcher im Knoten "value" festgelegt ist und dem regulären Ausdruck entspricht im Knoten "regex", zugeordnet. 

````json
...
{
	"extract_mode": "direct",
	"value": true,
	"regex": [
		"on",
		"dim([0-9]{1,2}|100)%"
	]
}
...
````

Bei diesem Beispiel muss für eine erfolgreiche Auslesung des Werts der Inhalt des Knotens _STATE_ zum Beispiel wie folgt aussehen:

```
"STATE": "on"
```
oder
```
"STATE": "dim75%"
```

#### range

Bei diesem Modus wird der Wert in Bezug auf den durch _minimum_- und _maximum_-Knoten festgelegten Wertebreich ausgelesen. Zusätzlich wird der Wert aus dem _key_path_-Knoten durch den regulären Ausdruck extrahiert und anhand des Wertebereichs konvertiert.

````json
...
"key_path": "Readings/state/Value",
...
{
	"extract_mode": "range",
	"minimum": 0,
	"maximum": 100,
	"regex": "dim([0-9]{1,2}|100)%"
}
...
````

#### constraint

Dieser Modus ist eine Erweiterung des _range_-Mode und dient zur Auslesung des Minimum und Maximum der Dimmer-Funktion. Hierfür wird der Extraction Mode _direct_ verwendet und als Einschränkung _max_ bzw. _min_ gesetzt.

````json
...
{
	"extract_mode": "direct",
	"constraint": "min",
	"regex": [
		"off"
	]
},
{
"extract_mode": "direct",
	"constraint": "max",
	"regex": [
		"on"
	]
}
...
````

### Injection Modes

Die Injection Modes dienen dem Zusammenbau eines FHEM konformen Befehls. Hierfür stehen drei Modi zur Verfügung:

* direct
* range
* from_to

####  direct

Bei diesem Modus wird anhand einer zugewiesen Funktion ein conex.io-Gerät verändert. Hierfür wird der gewünschte Befehl aus dem conex.io-Datenformat in einen FHEM konformen Befehl übersetzt und abgeschickt.

````json
...
"value_name":"value"
...
"command_type":"set",
...
{
	"inject_mode": "direct",
	"value": true,
	"parameter": "on"
}
...
````

Bei diesem Beispiel muss für einen erfolgreichen Befehl die Werte aus dem _command_type_-, _value_name_- und _paramenter_-Knoten ausgelesen werden. Der zusammengebaute Befehl sieht wie folgt aus:

```
set FS20_Lampe on
```

#### range

Bei diesem Modus wird ein conex.io-Gerät durch eine zugewiesene Funktion verändert. Zur Erstellung eines FHEM-Befehlt wird die gewünschte Information aus dem conex-io-Datenformat extrahiert und in das FHEM-Modul spezifische Format anhand des _minimum_- und _maximum_-Knoten konvertiert und an den Server abgeschickt.

````json
...
"value_name": "value",
"value_type": "integer",
"command_type":"set",
"reading":"bri",
"cases": [
	{
		"inject_mode": "range",
		"minimum": 0,
		"maximum": 254,
		"prefix": "",
		"suffix": ""
	}
]
...
````

#### from_to

Bei diesem Modus wird zur Übersetzung aus dem conex.io-Datenformat die Genauigkeit reduziert, in dem die Intervalle einzeln durch die _from_- und _to_-Knoten definiert sind mit dem entsprechenden Wert im _parameter_-Knoten. Abschließend wird der Befehl analog der anderen Modi zusammengebaut und abgeschickt.

````json
...
{
	"inject_mode": "from_to",
	"minimum": 0,
	"maximum": 100,
	"mapping": [
		{
			"from": 0,
			"to": 0,
			"parameter": "off"
		},
		{
			"from": 1,
			"to": 6,
			"parameter": "dim06%"
		},
...
		{
			"from": 94,
			"to": 100,
			"parameter": "dim100%"
		},
````

Bei diesem Beispiel wird folgender Befehl erzeugt, wenn die Lampe auf 94% Helligkeit gestellt werden soll:

```
set FS20_Lampe dim100%
```
