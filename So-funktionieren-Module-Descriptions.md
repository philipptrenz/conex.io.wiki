# Einleitung

Modul Descriptions definieren die Funktionsweise der FHEM-Module. Für jedes einzelne FHEM-Modul existiert eine eigene Modul Description. Folgende können ohne Programmierkenntnisse per Texteditor erstellt und/oder angepasst werden. Somit ist die Modulunterstützung nicht Anwendung oder Frontend abhängig, sondern werden von FHEM-Entwicklern im Backend zu Verfügung gestellt. Unterschiedliche Wertebereiche gleicher Funktionalitäten haben dazu geführt diese in ein einheitliches Format zu konvertieren.

## Struktur/Aufbau

### device_id

### type_id

### rooms

### groups

### functions

## Mapping Modes

Für das Mapping anhand der Module Description, ist der Mapping Layer zuständig. Dabei wurden für die Zuordnung von Gerätefunktionen und für das Konvertieren von Gerätewerten aus FHEM zur conex.io-Konvention beziehungsweise aus der conex.io-Konvention in den Wertebereich eines FHEM-Moduls für die Erstellung von FHEM-Befehlen folgende Arten von Modi definiert:

* Requirement Modes, in Klasse src/main/java/mapping/get/functionMapper/RequirementValidator.java implementiert
* Extraction Modes, in Klasse src/main/java/mapping/get/functionMapper/ValueExtractor.java implementiert
* Injection Modes, in Klasse src/main/java/mapping/set/FunctionValueToFHEMValueMapper.java implementiert

### Requirement Modes

Die Requirement Modes ermöglichen die Selektierung, ob ein FHEM-Gerät eine entsprechende conex.io-Funktionalität (z.B. OnOnff, Dimmer oder ColorDimmer) unterstützt. Dabei stehen zwei Modi zur Verfügung:

* contains_all
* one_of

#### contains_all

Bei diesem Modus wird die conex.io-Funktion dem FHEM-Gerät zugeordnet, wenn der mit "key_path" festgelegte Knoten im Geräte-Objekt der jsonlist2-Befehlsausgabe die unter "attributes" definierten Strings enthält. Dabei wird der Inhalt des Knotens als Liste von Strings interpretiert, welche als Trennzeichen die unter "delimiters" definierten Zeichen verwenden. 


````json
...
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
...
````

Bei diesem Beispiel muss für eine erfolgreiche Funktionszuordnung der Inhalt des Knotens _PossibleSets_ zum Beispiel so aussehen:

```
"on on-for-timer off off-for-timer"
```

#### one_of

Text

````json
...
"requirements": [
	{
		"mode": "one_of",
		"key_path": "Attributes/subType",
		"attributes": [
			"switch",
			"dimmer",
			"ctdimmer",
			"colordimmer",
			"extcolordimmer"
		]
	}
],
...
````


### Extraction Modes

...

#### direct

...

#### range

...

#### contraint

...

### Injection Modes

...

####  direct

...

#### range

...

#### from_to

...