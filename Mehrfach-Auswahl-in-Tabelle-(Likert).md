Mit dem `likert` Element kann eine Liste von Fragen mit einer einheitlichen
Antwortskala definiert werden. Sie funktioniert ähnlich wie eine Liste von
exklusiven Checkboxen mit dem Unterschied, dass Antworten-Optionen nur einmal im Tabellenkopf definiert werden müssen. Diese Form ist sehr platzsparend und kann schnell beantwortet werden. 

| Schlüsselwort | Parameter | Standardwert |
| :------------- | :------------- | :------------- |
| `likert-start` | 1. Liste der Antwortoptionen jeweils getrennt durch `##` | *Angabe ist erforderlich*|
| likert | 1. Name der Variablen, in die die Eingabe gespeichert werden soll 2. (Frage)Text | *mindestens eine Angabe ist erforderlich*|
| `likert-end` | 1. keine | *Angabe ist erforderlich*|

#### Beispiele
```
likert-start::sehr hilfreich##eher hilfreich##teilweise hilfreich##eher nicht hilfreich##nicht hilfreich
    likert::task2useA::Abschnitt 1: Einleitung
    likert::task2useB::Abschnitt 2: Starten der Computer
    likert::task2useC::Abschnitt 3: Anmeldung
    likert::task2useD::Abschnitt 4: Steuerung über Testleitungskonsole
    likert::task2useE::Abschnitt 5: Speichern/Beenden
likert-end
```

#### Antwortdaten

Es wird für jede Zeile und damit Variable die Spalte der gewählten Option in die Antwortdaten geschrieben, beginnend mit `1`.
