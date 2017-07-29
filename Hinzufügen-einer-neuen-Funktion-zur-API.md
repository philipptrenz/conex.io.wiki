Im Nachfolgenden wird das Hinzufügen neuer Funktionalität (Function, auch _Device Function Description_) zur API beschrieben.

In der Datei `src/main/resources/api-spec.yaml` befindet sich die API-Spezifikation, welche mit dem [Swagger Editor](http://editor.swagger.io) erstellt wurde. 

## Öffnen der API-Spezifikation im Swagger Editor

* Navigiere zu [Swagger Editor](http://editor.swagger.io)
* Wähle `File > Import URL`
* Gib `https://raw.githubusercontent.com/philipptrenz/conex.io/master/src/main/resources/api-spec.yaml` ein

## Functions und die API-Spezifikation

Im unteren Bereich der Spezifikation finden sich die API-Models der _Functions_:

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

Da ein API-Endpunkt ein spezifisches Model erwartet und nur so Typsicherheit garantiert werden kann, wird eine Vererbungshierarchie genutzt. Dabei erwarten die API-Endpunkte stets den Typ `Function`, welcher als Attribut die `function_id` enthält.

Letztlich ist mit der Definition von `function_id` als _discriminator_ definiert, dass dieser Wert für die Auswahl der richtigen Mapping-Klasse verwendet wird. Entsprechend muss der Attribut-Wert von `function_id` dem Klassennamen entsprechen, also _OnOff_, _Dimmer_ oder _ColorDimmer_. Die Groß-/Kleinschreibung muss hierbei beachtet werden.

Die von `Function` abgeleiteten Klassen müssen nun `Function` als ihre Basisklasse definieren, was wie folgt geschieht:

```yaml
allOf:
      - $ref: '#/definitions/Function'
```

Jedoch ist auch das Erben von einem Model unter `Function` möglich. So erbt `ColorDimmer` von `Dimmer` und erhält hierbei neben der `function_id` von `Function` auch das Attribut `value`, welches die Helligkeit eines Leuchtmittels definiert. Dadurch wird in `ColorDimmer` lediglich die Attribute `hue` und `saturation` benötigt, um Farbwerte im Farbmodell [HSV](https://de.wikipedia.org/wiki/HSV-Farbraum) darstellen zu können.

## Erweitern der Funktionalität

Ein Model, welches die Temperatur von Temperatursensoren wiedergibt könnte wie folgt aussehen:

```yaml
Temperature:
  description: Generic temperature
  allOf:
    - $ref: '#/definitions/Function'
    - properties:
        value:
          description: Temperature value in Kelvin
          type: number
          minimum: 0
          default: 0
        timestamp:
          type: string
          format: date-time
```

Zuerst wird dem Model ein aussagekräftiger Name und eine Beschreibung geben. Nun wird wie oben beschrieben die Vererbung zu `Function` oder einem Model unter `Function` definiert. Schließlich werden die Attribute dieses Models festgelegt. 

Hierbei sollte möglichst genau spezifiziert werden, um welchen Datentyp es sich handelt, in welchem Wertebereich die Werte liegen dürfen und auch die Vergabe von Default-Werten ist meist sinnvoll. Eine ausführliche Dokumentation der möglichen Definitionen ist in der [**Swagger (OpenAPI) Specification**](https://swagger.io/specification/#items-object-50) zu finden.

Wurde die Datei _api-spec.yaml_ wie beschrieben erweitert, wird bei einem Neustart der Anwendung mit Hilfe von [Swagger Codegen](https://swagger.io/swagger-codegen/) anhand der Spezifikation eine neue Java-Klasse generiert, welche nun als Container für diese Funktionalität genutzt werden kann. 

Im [nächsten Schritt](https://github.com/philipptrenz/conex.io/wiki/Hinzufügen-eines-neuen-Mapping-Modes) wird beschrieben, wie ein neuer Mapping-Mode zur Konvertierung der FHEM-Werte zur einheitlichen conex.io-Darstellung hinzugefügt werden kann, falls die vorhandenen Mapping-Modes nicht ausreichen.