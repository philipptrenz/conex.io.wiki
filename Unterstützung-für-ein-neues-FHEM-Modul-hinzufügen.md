![Übersicht](http://epvpimg.com/vuVveab.png)

# Beispiel FS20 --> HomeMatic

Zur Erstellung einer neuen Module Description wird am besten eine bereits existierende Beschreibung verwendet und die notwendigen Änderungen vornehmen. In diesem Beispiel wird eine neue Modul Description für ein eQ-3 HomeMatic Gerät erstellt mit der Funktionalität OnOff.

## Ausgangspunkt

jsonlist 2 Ausgabe eines cul_hm-Geräts:

````json
{
    "Name":"HM_Lampe",
    "PossibleSets":"clear:readings,trigger,register,oldRegs,rssi,msgEvents,attack,all getConfig:noArg getRegRaw inhibit:on,off off:noArg on-for-timer on-till on:noArg peerBulk peerIODev press regBulk regSet sign:on,off statusRequest:noArg toggle:noArg",
    "PossibleAttrs":"alias comment:textField-long eventMap group room [...] webCmd widgetOverride userattr",
    "Internals": {
        "CFGFN": "",
        "DEF": "2AB57901",
        "NAME": "HM_Lampe",
        "NOTIFYDEV": "global",
        "NR": "111",
        "NTFY_ORDER": "50-HM_2AB579_Sw",
        "STATE": "off",
        "TYPE": "CUL_HM",
        "chanNo": "01",
        "device": "HM_2AB579"
},
````

Die FS20 Module Description dient als Vorlage zu Erstellung einer neuen Module Description.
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

## Bearbeitungsprozess

Jeden einzelnen Knoten überprüfen und bei Unterschieden in der Module Description ändern. Dies führt zur Änderungen von folgenden Knoten:

* information/filename
* information/description
* information/author
* information/last_edited
* functions/get/requirements/attributes
* functions/get/properties/cases/regex

Die neue Datei unter _filename_ abspeichern und zu den bereits bestehenden Module-Descriptions hinzufügen. Nun kann die Funktionalität OnOff mit eQ-3 HomeMatic Gerät von der API genutzt werden.

## Neue cul_hm Module Description

````json
{
	"information": 
	{
		"filename": "cul_hm.json",
		"description": "Mapping instructions for the FHEM module CUL_HM",
		"author": "Philipp Trenz, Benjamin Brausse",
		"last_edited": "2017-08-08"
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
		"get": 
		[
			{
				"function_id": "OnOff",
				"requirements": 
				[
					{
						"mode": "contains_all",
						"key_path": "PossibleSets",
						"attributes": 
						[
							"on:noArg",
							"off:noArg"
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
							        "on"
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
			}
		],
		"set": 
		[
			{
				"function_id": "OnOff",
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
			}
		]
	}
}
````