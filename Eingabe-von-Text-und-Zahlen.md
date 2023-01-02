| Schlüsselwort | Parameter | Standardwert |
| :------------- | :------------- | :------------- |
| `input-text` | 1. Name der Variablen, in die die Eingabe gespeichert werden soll | *Angabe ist erforderlich*|
|  | 2. Pflichtfeld: `0`=nein, `1`=ja|`0`|
|  | 3. Text vor dem Eingabefeld (Eingabeaufforderung)|*kein Text*|
|  | 4. Text nach dem Eingabefeld|*kein Text*|
|  | 5. Anzahl von Zeilen (>1 bedeutet mehrzeiliges Eingabefeld)|1|
|  | 6. maximale Anzahl von Zeichen bei der Eingabe|*unbegrenzt*
| `input-number` | 1. Name der Variablen, in die die Eingabe gespeichert werden soll | *Angabe ist erforderlich*|
|  | 2. Pflichtfeld: `0`=nein, `1`=ja|`0`|
|  | 3. Text vor dem Eingabefeld (Eingabeaufforderung)|*kein Text*|
|  | 4. Text nach dem Eingabefeld|*kein Text*|
|  | 5. Minimalwert|*kein*|
|  | 6. Maximalwert|*kein*|

#### Beispiele
```
input-number::task12ahmfA::1::Teilaufgabe 1.2a (Analysis)::::0::10
input-text::note::0::Weitere Kommentare zu den Prüfungsaufgaben (optional)::::20??Abschließend haben Sie an dieser Stelle die Möglichkeit, zusätzliche Hinweise und Kommentare zu den Prüfungsaufgaben und Erwartungshorizonten festzuhalten.
input-number::A155f::1::Wieviel wiegt ungefähr eine Kuh?::kg::1::1000
```

#### Weitere Erläuterungen

Mehrzeilige Eingabefelder sind mindestens zwei Zeilen hoch, auch wenn sie leer sind. Bei der Eingabe vergrößert sich dann das Eingabefeld nach Bedarf. Die angegebene Obergrenze gilt nur für die Darstellung, nicht für den Inhalt, d. h. sollte mehr eingegeben werden, als in die angegebenen Zeilen passt, wird ein Scrollbalken eingeblendet und die weitere Eingabe ist nicht blockiert.

Ungültige Eingaben (z. B. Grenze des numerischen Feldes überschritten) erzeugen einen roten Hinweistext. Der eingegebene Wert wird nicht gespeichert.

Bei numerischen Eingaben ist als Dezimaltrennzeichen sowohl ein Komma als auch ein Punkt erlaubt. Bei der Auswertung muss beides vorgesehen werden.

Ein Pflichtfeld ist zunächst nicht hervorgehoben. Erst wenn das Eingabefeld besucht und ohne eine Eingabe verlassen wurde, ist ein roter Hinweistext eingeblendet.

#### Antwortdaten

Die Eingabe wird stets als `string` gespeichert, auch wenn es sich um eine Zahl handelt.