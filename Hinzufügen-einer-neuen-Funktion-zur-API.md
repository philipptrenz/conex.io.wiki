Im Nachfolgenden wird das Hinzufügen neuer Funktionalität (Function, auch _Device Function Description_) zur API beschrieben.

In der Datei `src/main/resources/api-spec.yaml` befindet sich die API-Spezifikation, welche mit dem [Swagger Editor](http://editor.swagger.io) erstellt wurde. 

# Öffnen der API-Spezifikation im Swagger Editor

* Navigiere zu [Swagger Editor](http://editor.swagger.io)
* Wähle `File > Import URL`
* Gib `https://raw.githubusercontent.com/philipptrenz/conex.io/master/src/main/resources/api-spec.yaml` ein

# Erweitern der Funktionalität

Im unteren Abschnitt der Spezifikation finden sich die API-Models:

```yaml
[...]
  Function:
    description: Base Class for all functions
    type: object
    discriminator: function_id
    properties:
      function_id:
        type: string
    required:
      - function_id
  OnOff:
    description: Generic On-Off switch
    allOf:
      - $ref: '#/definitions/Function'
      - properties:
          isOn:
            type: boolean
            default: false
          timestamp:
            type: string
            format: date-time
  Dimmer:
    description: Generic slider switch
    type: object
    allOf:
      - $ref: '#/definitions/Function'
      - properties:
          value:
            type: integer
            minimum: 0
            maximum: 255
            default: 0
          timestamp:
            type: string
            format: date-time
  ColorDimmer:
    description: Generic color dimmer using the hsv color model
    type: object
    allOf:
      - $ref: '#/definitions/Dimmer'
      - properties:
          hue:
            description: Color value in degrees
            type: integer
            minimum: 0
            maximum: 359
            default: 0
          saturation:
            description: Saturation of color
            type: integer
            minimum: 0
            maximum: 255
            default: 0
[...]
```
