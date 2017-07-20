# JSON Schema Validierung für Modul Descriptions

Die FHEM Module Descriptions beschreiben die herstellerspezifischen Wertebereiche der FHEM-Module und deren Verknüpfung mit den Funktionalitäten der conex.io API. Hierfür wurde eine JSON-Syntax zur Verarbeitung der Information entwickelt. Zur Überprüfung der Informationen auf Richtigkeit in den Dateien und das Vermeiden von Fehlereingaben wurde eine kontextfreie Grammatik mit JSON Schema entwickelt. 

## JSON

Nachfolgend wird die aktuelle Struktur der JSON-Dateien erläutert, der herstellerspezifischen Modulbeschreibungen, um die Informationen aus der _jsonlist2_ zu extrahieren.

### Struktur

Die Module sind in folgende Bereiche aufgeteilt:
* information
* device_id
* type_id
* rooms
* groups
* functions

### Verwendungszweck

### Modularer Ansatz

* Eine Modulbeschreibung pro Hersteller
* Einfache Erweiterbarkeit

### Erweiterbarkeit

* Neue Module für neue Hersteller

### Mapping Modes

#### one_of

Beispiel: **huedevice.json**
```json
{
	"mode": "one_of",
	"key_path": "Attributes/subType",
	"attributes": 
	[
		"switch",
		"dimmer",
		"ctdimmer",
		"colordimmer",
		"extcolordimmer"
	]
}
```

#### contains_all

Beispiel: **fs20.json**
```json
{
	"mode": "contains_all",
	"key_path": "PossibleSets",
	"attributes": 
	[
		"on",
		"off"
	],
	"delimiters": " "
}
```

## JSON Schema

JSON Schema wird verwendet zur Validierung der Struktur und deren Inhalte. Es handelt sich hierbei um eine kontextfreie Grammatik mit der ähnlichen Funktionalität eines regulären Ausdrucks.

### Definition

* kontextfreie Grammatik

### Verwendungszweck

* Validierung der Information, richtiges Dateiformat

### Struktur

* Beispiele
* $ref
* $id
* Vererbung

### Workflow

* Editor/Neue Datei
* Programme/Werkzeuge

### Probleme

* Vererbung
* Allof/oneof

