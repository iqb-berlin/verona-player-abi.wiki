`if-start` und `if-end` markieren einen Block von Elementen, der in Abhängigkeit des Wertes einer
Variablen gezeigt oder ausgeblendet wird. Dabei wird der eingegebene Wert
mit einem Sollwert verglichen. Mit `if-else` können Elemente ein-/ausgeblendet werden, wenn
der Wert **nicht** mit dem Sollwert übereinstimmt.

| Schlüsselwort | Parameter |
| :------------- | :------------- |
| `if-start` | 1. Name der Variablen, deren Wert geprüft werden soll|
|  | 2. Wert|
| `if-else` | *keine*|
| `if-end` | *keine*|

### Unterformulare
Wenn sich der Block in einem Unterformular befindet, wird die Variable zur Prüfung der Bedingung zunächst in diesem Unterformular gesucht. Danach wird in dem darüberliegenden Unterformular gesucht usw. Es ist nicht möglich, auf Variablenwerte eines anderen Unterformulars derselben Ebene bzw. außerhalb des genannten Pfades zuzugreifen.