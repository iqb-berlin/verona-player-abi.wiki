Bei einer `checkbox` kreuzt man nur an. Bei `multiple-choice` werden die Optionen
untereinander dargestellt und es kann nur eine Option ausgewählt werden. Bei
`drop-down` werden die Optionen in eine Klappbox gepackt, was Platz spart.

| Schlüsselwort | Parameter | Standardwert |
| :------------- | :------------- | :------------- |
| `checkbox` | 1. Name der Variablen, in die die Eingabe gespeichert werden soll | *Angabe ist erforderlich*|
|  | 2. Pflichtfeld: `0`=nein, `1`=ja|`0`|
|  | Achtung: Pflichtfeld bedeutet hier, dass die Checkbox ausgewählt/angekreuzt sein muss (z. B. Zustimmung zu Datenschutzfragen).||
|  | 3. Text vor dem Eingabefeld (Eingabeaufforderung)|*kein Text*|
|  | 4. Text nach dem Eingabefeld|*kein Text*|
|  | Achtung: Als Wert der Variablen wird 'true' oder 'false'  gespeichert. Der Wert der Variable ist im Ausgangszustand immer 'false'.||
| `multiple-choice` oder `drop-down`| 1. Name der Variablen, in die die Eingabe gespeichert werden soll | *Angabe ist erforderlich*|
|  | 2. Pflichtfeld: `0`=nein, `1`=ja|`0`|
|  | 3. Text vor der Optionsliste (Eingabeaufforderung)|*kein Text*|
|  | 4. Liste der Optionen, jeweils getrennt durch `##`|*keine*|
|  | Achtung: Als Wert der Variablen wird die Position der gewählten Option gespeichert, beginnend mit `1`.||

#### Beispiele
```
checkbox::task162ahmfF::0::Sie fühlen sich beunruhigt
multiple-choice::task3wtrtimeS::1::Ich fühle mich heute großartig::trifft gar nicht zu##trifft eher nicht zu##trifft eher zu##trifft voll zu
drop-down::ta33S::1::Ich fühlte mich gestern großartig::##trifft gar nicht zu##trifft eher nicht zu##trifft eher zu##trifft voll zu
```