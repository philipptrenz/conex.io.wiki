# JSON Schema Validierung für Modul Descriptions

Die FHEM Module Descriptions beschreiben die herstellerspezifischen Wertebereiche der FHEM-Module und deren Verknüpfung mit den Funktionalitäten der conex.io API. Hierfür wurde eine JSON-Syntax zur Verarbeitung der Information entwickelt. Zur Überprüfung der Informationen auf Richtigkeit in den Dateien und das Vermeiden von Fehlereingaben wurde eine kontextfreie Grammatik mit JSON Schema entwickelt. 

## JSON

### Struktur

Bsp.: FS20
```json
{
	"information": 
	{
		"filename": "fs20.json",
		"description": "Mapping instructions for the FHEM module 'FS20'",
		"author": "Philipp Trenz, Benjamin Brausse",
		"last_edited": "2017-04-10"
	},
	"device_id": 
	{
		"key_path": "Name"
	},
	"type_id": 
	{
		"key_path": "Internals/TYPE"
	},
	"rooms": 
	{
		"key_path": "Attributes/room",
		"delimiters": ","
	},
	"groups": 
	{
		"key_path": "Attributes/group",
		"delimiters": ","
	},
	"functions": 
	{
		...
	}
}
```


### Mapping Modes

### Modularer Ansatz

### Verwendungszweck

### Erweiterung

## JSON Schema

### Definition

### Verwendungszweck

### Workflow

### Probleme

