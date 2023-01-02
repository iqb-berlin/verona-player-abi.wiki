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

#### Gruppe von Ankreuzkästchen
Manchmal möchte man mehrere Ankreuzkästchen mit einer gemeinsamen Instruktion zusammenfassen. Links wird dann diese Aufforderung bzw. Frage platziert, und rechts eine Liste von Ankreuzmöglichkeiten.

| Schlüsselwort | Parameter | Standardwert |
| :------------- | :------------- | :------------- |
| `checkboxes-start`| 1. Text links als Aufforderung oder Frage ||
| `checkbox`| Parameter identisch mit oben; es wird allerdings nur der erste Text verwendet ||
| `checkboxes-end`| beendet den Block; ohne Parameter ||


#### Beispiele
```
checkbox::task162ahmfF::0::Sie fühlen sich beunruhigt
multiple-choice::task3wtrtimeS::1::Ich fühle mich heute großartig::trifft gar nicht zu##trifft eher nicht zu##trifft eher zu##trifft voll zu
drop-down::ta33S::1::Ich fühlte mich gestern großartig::##trifft gar nicht zu##trifft eher nicht zu##trifft eher zu##trifft voll zu
checkboxes-start::Wann schauen Sie besonders gern aus dem Fenster?
  checkbox::fenster01::Morgens
  checkbox::fenster02::Mittags
  checkbox::fenster03::Abends
  checkbox::fenster04::Nachts
checkboxes-end
```

#### Antwortdaten

In den Daten sind bei Checkboxen `true` oder `false` gespeichert. Wenn eine Checkbox noch nicht gezeigt wurde, dann ist ihr Status `NOT_REACHED`, aber der Wert ist schon `false`. Erst wenn sie gezeigt wurde, sollte der Wert verwendet werden (Status `DISPLAYED`). Und wenn der Status `VALUE_CHANGED` berichtet wird, hat die Testperson bewusst einen Wert geändert.

Bei der Klappbox und der Gruppe von Radio-Buttons wird stets die Position der gewählten Option in die Antwortdaten geschrieben, beginnend mit `1`. Wenn eine Klappbox nicht als Pflichtfeld markiert ist, wird automatisch eine leere Option hinzugefügt, die dann den Antwortwert `1` erhält.
