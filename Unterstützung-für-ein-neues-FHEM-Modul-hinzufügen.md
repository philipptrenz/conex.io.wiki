![Übersicht](http://epvpimg.com/vuVveab.png)

# Beispiel FS20 --> HomeMatic

Zur Erstellung einer neuen Module Description wird am besten eine bereits existierende Beschreibung verwendet und die notwendigen Änderungen vornehmen. In diesem Beispiel wird eine neue Modul Description für ein eQ-3 HomeMatic Gerät erstellt mit der Funktionalität OnOff.

## Ausgangspunkt

jsonlist 2 Ausgabe eines cul_hm-Geräts:

````json
{
    "Name":"HM_Lampe",
    "PossibleSets":"clear:readings,trigger,register,oldRegs,rssi,msgEvents,attack,all getConfig:noArg getRegRaw inhibit:on,off off:noArg on-for-timer on-till on:noArg peerBulk peerIODev press regBulk regSet sign:on,off statusRequest:noArg toggle:noArg",
    "PossibleAttrs":"alias comment:textField-long eventMap group room suppressReading userReadings:textField-long verbose:0,1,2,3,4,5 do_not_notify:1,0 showtime:1,0 rawToReadable unit expert:0_defReg,1_allReg,2_defReg+raw,3_allReg+raw,4_off,8_templ+default,12_templOnly,251_anything param actAutoTry:0_off,1_on aesCommReq:1,0 ignore:1,0 dummy:1,0 IODev IOList IOgrp rssiLog:1,0 actCycle hmKey hmKey2 hmKey3 serialNr firmware .stc .devInfo actStatus autoReadReg:0_off,1_restart,2_pon-restart,3_onChange,4_reqStatus,5_readMissing,8_stateOnly burstAccess:0_off,1_auto msgRepeat hmProtocolEvents:0_off,1_dump,2_dumpFull,3_dumpTrigger aesKey:5,4,3,2,1,0  repPeers peerIDs tempListTmpl levelRange levelMap cyclicMsgOffset event-on-change-reading event-on-update-reading event-aggregator event-min-interval stateFormat:textField-long timestamp-on-change-reading model:ASH550,ASH550I,CCU-FHEM,CMM,DORMA_BRC-H,DORMA_RC-H,DORMA_atent,HM-CC-RT-DN,HM-CC-RT-DN-BoM,HM-CC-SCD,HM-CC-TC,HM-CC-VD,HM-Dis-EP-WM55,HM-Dis-TD-T,HM-Dis-WM55,HM-ES-PMSw1-DR,HM-ES-PMSw1-Pl,HM-ES-PMSw1-Pl-DN-R1,HM-ES-PMSw1-Pl-DN-R2,HM-ES-PMSw1-Pl-DN-R3,HM-ES-PMSw1-Pl-DN-R4,HM-ES-PMSw1-Pl-DN-R5,HM-ES-PMSw1-SM,HM-ES-TX-WM,HM-LC-AO-SM,HM-LC-BL1-FM,HM-LC-BL1-PB-FM,HM-LC-BL1-SM,HM-LC-Bl1-FM-2,HM-LC-Bl1-SM-2,HM-LC-Bl1PBU-FM,HM-LC-DDC1-PCB,HM-LC-DIM1L-CV,HM-LC-DIM1L-PL,HM-LC-DIM1T-CV,HM-LC-DIM1T-FM,HM-LC-DIM1T-PL,HM-LC-DIM2L-CV,HM-LC-DIM2L-SM,HM-LC-DIM2T-SM,HM-LC-Dim1L-CV-2,HM-LC-Dim1L-CV-644,HM-LC-Dim1L-Pl-2,HM-LC-Dim1L-Pl-3,HM-LC-Dim1L-Pl-644,HM-LC-Dim1PWM-CV,HM-LC-Dim1PWM-CV-2,HM-LC-Dim1T-CV-2,HM-LC-Dim1T-CV-644,HM-LC-Dim1T-DR,HM-LC-Dim1T-FM-2,HM-LC-Dim1T-FM-644,HM-LC-Dim1T-FM-LF,HM-LC-Dim1T-Pl-2,HM-LC-Dim1T-Pl-3,HM-LC-Dim1T-Pl-644,HM-LC-Dim1TPBU-FM,HM-LC-Dim1TPBU-FM-2,HM-LC-Dim2L-SM-2,HM-LC-Dim2L-SM-644,HM-LC-Dim2T-SM,HM-LC-Dim2T-SM-2,HM-LC-Ja1PBU-FM,HM-LC-RGBW-WM,HM-LC-SW1-BA-PCB,HM-LC-SW1-FM,HM-LC-SW1-PB-FM,HM-LC-SW1-PL,HM-LC-SW1-PL-OM54,HM-LC-SW1-PL2,HM-LC-SW1-SM,HM-LC-SW1-SM-ATMEGA168,HM-LC-SW2-DR,HM-LC-SW2-FM,HM-LC-SW2-PB-FM,HM-LC-SW2-SM,HM-LC-SW4-BA-PCB,HM-LC-SW4-DR,HM-LC-SW4-PCB,HM-LC-SW4-SM,HM-LC-SW4-SM-ATMEGA168,HM-LC-SW4-WM,HM-LC-Sw1-DR,HM-LC-Sw1-FM-2,HM-LC-Sw1-PCB,HM-LC-Sw1-Pl-3,HM-LC-Sw1-Pl-CT-R1,HM-LC-Sw1-Pl-CT-R2,HM-LC-Sw1-Pl-CT-R3,HM-LC-Sw1-Pl-CT-R4,HM-LC-Sw1-Pl-CT-R5,HM-LC-Sw1-Pl-DN-R1,HM-LC-Sw1-Pl-DN-R2,HM-LC-Sw1-Pl-DN-R3,HM-LC-Sw1-Pl-DN-R4,HM-LC-Sw1-Pl-DN-R5,HM-LC-Sw1-SM-2,HM-LC-Sw1PBU-FM,HM-LC-Sw2-DR-2,HM-LC-Sw2-FM-2,HM-LC-Sw2PBU-FM,HM-LC-Sw4-DR-2,HM-LC-Sw4-PCB-2,HM-LC-Sw4-SM-2,HM-LC-Sw4-WM-2,HM-MOD-EM-8Bit,HM-MOD-Em-8,HM-MOD-Re-8,HM-OU-CF-PL,HM-OU-CFM-PL,HM-OU-CFM-TW,HM-OU-CM-PCB,HM-OU-LED16,HM-PB-2-FM,HM-PB-2-WM,HM-PB-2-WM55,HM-PB-2-WM55-2,HM-PB-4-WM,HM-PB-4DIS-WM,HM-PB-4DIS-WM-2,HM-PB-6-WM55,HM-PBI-4-FM,HM-RC-12,HM-RC-12-B,HM-RC-12-SW,HM-RC-19,HM-RC-19-B,HM-RC-19-SW,HM-RC-2-PBU-FM,HM-RC-4,HM-RC-4-2,HM-RC-4-3,HM-RC-4-3-D,HM-RC-4-B,HM-RC-8,HM-RC-Dis-H-x-EU,HM-RC-KEY3,HM-RC-KEY3-B,HM-RC-Key4-2,HM-RC-Key4-3,HM-RC-P1,HM-RC-SEC3,HM-RC-SEC3-B,HM-RC-Sec4-2,HM-RC-Sec4-3,HM-SCI-3-FM,HM-SEC-KEY,HM-SEC-KEY-O,HM-SEC-KEY-S,HM-SEC-MDIR,HM-SEC-MDIR-2,HM-SEC-MDIR-3,HM-SEC-RHS,HM-SEC-RHS-2,HM-SEC-SC,HM-SEC-SC-2,HM-SEC-SCo,HM-SEC-SD,HM-SEC-SD-2,HM-SEC-SFA-SM,HM-SEC-TIS,HM-SEC-WDS,HM-SEC-WDS-2,HM-SEC-WIN,HM-SEN-EP,HM-SEN-MDIR-SM,HM-SWI-3-FM,HM-Sec-Cen,HM-Sec-Sir-WM,HM-Sen-DB-PCB,HM-Sen-LI-O,HM-Sen-MDIR-O,HM-Sen-MDIR-O-2,HM-Sen-MDIR-WM55,HM-Sen-RD-O,HM-Sen-Wa-Od,HM-Sys-sRP-Pl,HM-TC-IT-WM-W-EU,HM-WDC7000,HM-WDS10-TH-O,HM-WDS100-C6-O,HM-WDS100-C6-O-2,HM-WDS20-TH-O,HM-WDS30-OT2-SM,HM-WDS30-OT2-SM-2,HM-WDS30-T-O,HM-WDS40-TH-I,HM-WDS40-TH-I-2,HM-WS550,HM-WS550LCB,HM-WS550LCW,HM-WS550Tech,IS-WDS-TH-OD-S-R3,KFM-Display,KFM-Sensor,KS550,KS550LC,KS550TECH,KS888,OLIGO-smart-iq-HM,PS-Th-Sens,PS-switch,ROTO_ZEL-STG-RM-DWT-10,ROTO_ZEL-STG-RM-FDK,ROTO_ZEL-STG-RM-FEP-230V,ROTO_ZEL-STG-RM-FSA,ROTO_ZEL-STG-RM-FST-UP4,ROTO_ZEL-STG-RM-FWT,ROTO_ZEL-STG-RM-FZS,ROTO_ZEL-STG-RM-FZS-2,ROTO_ZEL-STG-RM-HS-4,ROTO_ZEL-STG-RM-WT-2,Roto_ZEL-STG-RM-FFK,Roto_ZEL-STG-RM-FSS-UP3,S550IA,Schueco_263-130,Schueco_263-131,Schueco_263-132,Schueco_263-133,Schueco_263-134,Schueco_263-135,Schueco_263-144,Schueco_263-145,Schueco_263-146,Schueco_263-147,Schueco_263-155,Schueco_263-157,Schueco_263-158,Schueco_263-160,Schueco_263-162,Schueco_263-167,Schueco_263-xxx,SensoTimer-ST-6,WDF-solar,WS888 subType:AlarmControl,KFM100,THSensor,blindActuator,blindActuatorSol,dimmer,display,keyMatic,motionAndBtn,motionDetector,outputUnit,powerMeter,powerSensor,pushButton,remote,repeater,rgb,senBright,sensRain,sensor,singleButton,siren,smokeDetector,swi,switch,thermostat,threeStateSensor,timer,tipTronic,virtual,winMatic cmdIcon devStateIcon devStateStyle fp_HMTouch icon sortby webCmd widgetOverride userattr",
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

## Prozess

Jeden einzelnen Knoten überprüfen und bei Unterschieden in der Module Description ändern. Dies führt zur Änderungen von folgenden Knoten:

* information/filename
* information/description
* information/author
* information/last_edited
* functions/get/requirements/attributes
* functions/get/properties/cases/regex

Datei unter _filename_ abspeichern und zu den bereits bestehenden Module-Descriptions hinzufügen. Nun kann die Funktionalität OnOff mit eQ-3 HomeMatic Gerät genutzt werden.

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