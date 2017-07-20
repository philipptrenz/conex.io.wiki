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
### Aktuelle Struktur

Im folgenden Beispiel wird der Aufbau aller JSON-Dateien gezeigt. Es ist in folgende Bereiche aufgeteilt, um die Lesbarkeit und Bearbeitung zu vereinfachen:
* information
* device_id
* type_id
* rooms
* groups
* functions

```json
{
	"information": 
	{
		...
	},
	"device_id": 
	{
		...
	},
	"type_id": 
	{
		...
	},
	"rooms": 
	{
		...
	},
	"groups": 
	{
		...
	},
	"functions": 
	{
		...
	}
}
```
#### information

In dem _information_ Abschnitt wird der Dateiname, die Beschreibung, der Author und das Datum der letzten vorgenommenen Änderungen abgespeichert.

```json
{
	"filename": "fs20.json",
	"description": "Mapping instructions for the FHEM module 'FS20'",
	"author": "Philipp Trenz, Benjamin Brausse",
	"last_edited": "2017-04-10"
}
```

#### device_id

Der Identifier für die _device_id_ wird in dem _key_path_ Knoten hinterlegt:

```json
{
	"key_path": "Name"
}
```

#### type_id

Der Identifier für die _type_id_ wird in dem _key_path_ Knoten hinterlegt:

```json
{
	"key_path": "Internals/TYPE"
}
```

#### rooms

Der Identifier für die _rooms_ wird in dem _key_path_ Knoten hinterlegt:

```json
{
	"key_path": "Attributes/room",
	"delimiters": ","
}
```

#### groups

Der Identifier für die _groups_ wird in dem _key_path_ Knoten hinterlegt:

```json
{
	"key_path": "Attributes/group",
	"delimiters": ","
}
```

#### functions

Die Funktionen werden in 2 Kategorien (set/get) aufgeteilt. Zuerst muss die _function_id und _class_name_ der entsprechenden Klasse 

* mode wird in dem folgenden Kapitel erleutert

```json
"functions": 
{
	"get": 
	[
		{
			"function_id": "onoff",
			"class_name": "io.swagger.model.OnOff",
			"requirements": 
			[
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
			],
			"properties": 
			[
				{
					"value_name": "isOn",
					"value_type": "boolean",
					"default": false,
					"key_path": "Readings/state/Value",
					"cases": 
					[
						{
							"extract_mode": "direct",
							"value": true,
							"regex": 
							[
								"on",
								"dim([0-9]{1,2}|100)%"
							]
						},
						{
							"extract_mode": "direct",
							"value": false,
							"regex": 
							[
								"off"
							]
						}
					]
				},
				{
					"value_name": "timestamp",
					"value_type": "date-time",
					"key_path": "Readings/state/Time",
					"format": "yyyy-MM-dd HH:mm:ss"
				}
			]
		},
		...
	],
	"set": 
	[
		{
			"function_id": "onoff",
			"class_name": "io.swagger.model.OnOff",
			"properties": 
			[
				{
					"value_name": "isOn",
					"value_type": "boolean",
					"command_type": "set",
					"reading": "",
					"cases": 
					[
						{
							"inject_mode": "direct",
							"value": true,
							"parameter": "on"
						},
						{
							"inject_mode": "direct",
							"value": false,
							"parameter": "off"
						}
					]
				}
			]
		},
		...
	]
}
```
#### Neue Struktur

* Wieso? 
* Warum? 
* Neuer Ansatz erklärt
* Beispiel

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

