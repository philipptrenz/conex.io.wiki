...

## Mapping Modes

Für das Mapping anhand der Module Description, ist wie an vorheriger Stelle bereits erwähnt der Mapping Layer zuständig. Dabei wurden für die Zuordnung von Gerätefunktionen und für das Konvertieren von Gerätewerten aus FHEM zur conex.io-Konvention beziehungsweise aus der conex.io-Konvention in den Wertebereich eines FHEM-Moduls für die Erstellung von FHEM-Befehlen folgende Arten von Modi definiert:

* Requirement Modes, in Klasse src/main/java/mapping/get/functionMapper/RequirementValidator.java implementiert
* Extraction Modes, in Klasse src/main/java/mapping/get/functionMapper/ValueExtractor.java implementiert
* Injection Modes, in Klasse src/main/java/mapping/set/FunctionValueToFHEMValueMapper.java implementiert

### Requirement Modes

````json
[...]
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
[...]
````

Die Requirement Modes ermöglichen die Selektierung, ob ein FHEM-Gerät eine entsprechende conex.io-Funktionalität (z.B. OnOnff, Dimmer oder ColorDimmer) unterstützt. Dabei kann 

...