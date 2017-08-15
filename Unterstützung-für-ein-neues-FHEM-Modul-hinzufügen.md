Zur Erstellung einer neuen Module Description wird am besten eine bereits existierende Beschreibung verwendet und die notwendigen Änderungen vornehmen. In diesem Beispiel wird eine neue Modul Description für ein eQ-3 HomeMatic Gerät erstellt.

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