Wird bei den Schlüsselworten title, header oder text der jeweilige Parameter
weggelassen, wird ein Zeilenabstand in der jeweiligen Höhe eingefügt.

| Schlüsselwort | Bedeutung | Parameter |
| :------------- | :------------- | :------------- |
| `title` | eine Zeile Text als oberste Gliederungsüberschrift | Text des Titels (optional)|
| `header` | eine Zeile Text als zweite Gliederungsüberschrift | Text der Überschrift (optional)|
| `text` | Standard-Text | Text (optional)|
| `html`| wird genau so in das Formular übernommen; dient der Lösung besonderer Layout-Probleme; Achtung: unsichere Inhalte wie Links werden herausgefiltert| Html-Text|
| `hr`| stellt eine horizontale Linie dar | *keine* |
| `rem`| leitet einen Kommentar ein, der bei der Verarbeitung ignoriert wird |  |

#### Beispiele
```
title::na sowas!
html::And now <strong>this text here is bolded</strong>
hr
text::Einfach nur so mal Text, der aber - wenn zu wenig Platz ist - auch mal umgebrochen wird.??Aber nicht vergessen: Ab und zu mit der Maus drüber!
rem::ab hier noch Nummern der Fragen prüfen!!!!!
header::Abschnitt 223
```