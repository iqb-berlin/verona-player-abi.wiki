`repeat-start` und `repeat-end` markieren einen Block von Elementen, der während der Beantwortung dynamisch
mehrfach erzeugt wird. Dazu muss die befragte Person eine Zahl eingeben, die die Anzahl der Wiederholungen steuert.
Alle Variablennamen der im Block befindlichen Eingabeelemente erhalten für den jeweiligen Blockdurchlauf einen Suffix: `_` + laufende Nummer des aktuellen Blockdurchlaufes, beginnend mit `_1`.

Innerhalb des Blocks ist es möglich Ein- und Ausblendungen vorzunehmen (s. u.). Hierbei ist möglich sich auf Variablen innerhalb des Blocks oder Variablen auf höchster Ebene zu beziehen. Bei Verschachtelung mehrerer Schleifen kann man sich nicht auf Variablen anderer Schachtelungsebenen beziehen.

| Schlüsselwort | Parameter | Standardwert |
| :------------- | :------------- | :------------- |
| `repeat-start` | 1. Name der Variablen, in die die Eingabe (Anzahl) gespeichert werden soll | *Angabe ist erforderlich*|
|  | 2. Text vor dem Eingabefeld (Eingabeaufforderung)|*kein Text*|
|  | 3. Text für die Überschrift zu Beginn jeden Blockes (Blocknummer wird jeweils dynamisch dahinter gesetzt)|'Block'|
|  | 4. Maximalwert für die Anzahl der Blöcke|10|
| `repeat-end` | *keine* ||
