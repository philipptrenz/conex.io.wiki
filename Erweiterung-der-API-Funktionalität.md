![Übersicht](http://epvpimg.com/CUjtgab.png)

Zum Stand August 2017 implementiert conex.io drei Functions (Funktionalitäten, auch Device Function Descriptions):

* OnOff: An- und Ausschalten von Geräten
* Dimmer: Helligkeitseinstellung für Leuchtmittel
* ColorDimmer: Helligkeits- und Farbeinstellung für Leuchtmittel

Das Systemdesign von conex.io ist dynamisch ausgelegt, sodass weitere Funktionalität, wie für Heizungs- oder Multimedia-Steuerung und ähnliches hinzugefügt werden kann. Im Nachfolgenden wird ein Leitfaden hierfür gegeben.

Im Nachfolgenden wird das Hinzufügen neuer Funktionalität (Function, auch _Device Function Description_) zur API beschrieben.

## Öffnen der API-Spezifikation im Swagger Editor

In der Datei `src/main/resources/api-spec.yaml` befindet sich die API-Spezifikation, welche mit dem [Swagger Editor](http://editor.swagger.io) erstellt wurde. 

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

## Erweitern der Mapping Modes

Für das Konvertieren von Gerätewerten aus FHEM zur conex.io-Konvention beziehungsweise aus der conex.io-Konvention in den Wertebereich eines FHEM-Moduls (für die Erstellung von FHEM-Befehlen) wurden zwei Arten von Mapping Modes erstellt, welche [hier](https://github.com/philipptrenz/conex.io/wiki/So-funktionieren-Module-Descriptions) erläutert sind. Die Extraction Modes und Injection Modes werden in der Module Description als Strategie für die Konvertierung von Werten verwendet. 

Wird die Anwendung um neue Funktionalität erweitert kann es passieren, dass die bisher definierten Mapping Modes zur Konvertierung von Werten für die neuen Funktionswerte nicht ausreichend sind. An dieser Stelle müssen neue Konvertierungsstrategien erdacht und implementiert werden.

Das Mapping von Werten von FHEM nach conex.io geschieht mit Hilfe der Extraction Modes in der Java-Klasse `src/main/java/mapping/get/functionMapper/ValueExtractor.java`. Für die Konvertierung von der conex.io-Konvention zurück in die modulspezifischen FHEM-Werte sind die Injection Modes in der Klasse `src/main/java/mapping/set/FunctionValueToFHEMValueMapper.java` implementiert.

Da die eventuell benötigte Konvertierungsstrategie nicht vorhersehbar ist, kann an dieser Stelle keine konkrete Anleitung gegeben werden. In jedem Fall sind jedoch nach Implementierung und Testen neue Modes in der Dokumentation zu den Module Descriptions in ihrer Verwendung und Bedeutung zu erläutern.