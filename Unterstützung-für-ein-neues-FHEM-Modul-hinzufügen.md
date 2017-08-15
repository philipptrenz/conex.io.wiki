# Beispiel FS20 --> HomeMatic

Zur Erstellung einer neuen Module Description wird am besten eine bereits existierende Beschreibung verwendet und die notwendigen Änderungen vornehmen. In diesem Beispiel wird eine neue Modul Description für ein eQ-3 HomeMatic Gerät erstellt mit der Funktionalität OnOff.

## Ausgangspunkt

jsonlist 2 Ausgabe eines cul_hm-Geräts:

````json
{
      "device_id": "HM_Lampe",
      "type_id": "cul_hm",
      "room_ids": [
            "Wohnzimmer"
      ],
      "group_ids": [
            "Deckenlampe",
            "Stimmung"
      ],
      "functions": [
            {
                  "function_id": "OnOff",
                  "isOn": false,
                  "timestamp": "2017-08-04T14:27:27.000Z"
            }
      ]
}
````

FS20 Module Description
````json
{
	"information": {
		"filename": "fs20.json",
		"description": "Mapping instructions for the FHEM module 'FS20'",
		"author": "Philipp Trenz, Benjamin Brausse",
		"last_edited": "2017-04-10"
	},
	"device_id": {
		"key_path": "Name"
	},
	"type_id": {
		"key_path": "Internals/TYPE"
	},
	"rooms": {
		"key_path": "Attributes/room",
		"delimiters": ","
	},
	"groups": {
		"key_path": "Attributes/group",
		"delimiters": ","
	},
	"functions": {
		"get": [
			{
				"function_id": "OnOff",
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
				"properties": [
					{
						"value_name": "isOn",
						"value_type": "boolean",
						"default": false,
						"key_path": "Readings/state/Value",
						"cases": [
							{
								"extract_mode": "direct",
								"value": true,
								"regex": [
									"on",
									"dim([0-9]{1,2}|100)%"
								]
							},
							{
								"extract_mode": "direct",
								"value": false,
								"regex": [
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
			}
		],
		"set": [
			{
				"function_id": "OnOff",
				"properties": [
					{
						"value_name": "isOn",
						"value_type": "boolean",
						"command_type":"set",
						"reading":"",
						"cases": [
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
			}
		]
	}
}
````