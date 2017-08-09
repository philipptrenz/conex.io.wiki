








## Die Mapping-Modes

Die Mapping-Modes sind ein Bestandteil des Mapping-Layers und dienen als Hilfsmittel zur Konvertierung von Reading-Werten aus FHEM in die conex.io-Wertebereiche. Im nachfolgenden wird beschrieben, wie das Prinzip der Mapping-Modes funktioniert und weitere Modes hinzugefügt werden können.

Es sind drei verschiedene Arten von Mapping-Modes definiert:

* Requirement Modes (in Klasse src/main/java/mapping/get/functionMapper/RequirementValidator.java):

** contains_all
** one_of

* Extraction Modes (in Klasse src/main/java/mapping/get/functionMapper/ValueExtractor.java):

** direct
** contraint
** range

* Injection Modes (in Klasse src/main/java/mapping/set/FunctionValueToFHEMValueMapper.java):

** direct
** from_to
** range