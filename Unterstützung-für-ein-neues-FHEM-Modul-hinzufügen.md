![Übersicht](http://epvpimg.com/Xrmogab.png)

# Erstellung einer neuen HomeMatic-Modulbeschreibung aus einer bereits bestehenden FS20-Modulbeschreibung

Zur Erstellung einer neuen Module Description wird am Besten eine bereits existierende Beschreibung verwendet und die notwendigen Änderungen vornehmen.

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

Die FS20 Module Description dient als Vorlage zu Erstellung einer neuen Module Description. Diese ist unter folgendem Pfad zu finden: `src/main/resources/fhem/descriptions/fs20.json`

## Bearbeitungsprozess

Jeden einzelnen Knoten überprüfen und bei Unterschieden in der Module Description ändern. Dies führt in diesem Fall zu Änderungen von folgenden Knoten:

* information/filename
* information/description
* information/author
* information/last_edited
* functions/get/requirements/attributes
* functions/get/properties/cases/regex

Der Dateiname muss der FHEM-Modulbezeichnung in Kleinbuchstaben mit der Endung `.json` enstsprechen und zu den bereits bestehenden Module Descriptions unter folgendem Pfad `src/main/resources/fhem/descriptions/` hinzugefügt werden. Nach Neustart von conex.io stehen die Geräte des neuen FHEM-Moduls an der API zur Verfügung.