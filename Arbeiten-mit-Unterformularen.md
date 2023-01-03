Mitunter ist es nötig, eine vorher nicht bekannte Anzahl von Unterformularen vorzusehen. Beispiele:

* Es sollen Angaben zu eigenen Kindern erfasst werden. Für jedes Kind muss ein separates Unterformular (Name, Geschlecht, Geburtsort usw.) erzeugt werden.
* Es sollen Angaben zu mehreren Schüler:innen einer Klasse erfasst werden.

## Allgemeines Prinzip

Unterformulare sind im Kern Kopien von einem vorgegebenen Formularblock. In der Definition legt man diesen Block an und hat damit festgelegt, welche Formularelemente dazu gehören. Zur Syntax bitte [hier](Unterformulare) weiterlesen. Während der Durchführung gibt die Testperson die Anzahl der Unterformulare an. Daraufhin wird der Formularblock entsprechend oft kopiert.

Wenn während der Durchführung die Anzahl der Unterformulare eines Blockes geändert wird, passt der Player entsprechend an. Bei Verringerung der Zahl gehen bereits eingegebene Daten verloren.

Ein Formularblock kann weitere Definitionen für Unterformulare enthalten, d. h. es ist ein Schachteln möglich.

## Auswertung
Wichtig ist die Frage, wie die Antworten aus Unterformularen in die Antwortdaten gelangen. Das gewählte Datenformat `iqb-standard` erlaubt das Hinterlegen eines Wertes für `subform` als Text, legt aber dafür keine Regeln fest. Für die Daten aus dem Abi-Player ist folgendes implementiert:

* Jeder Block für Unterformulare hat eine ID. Diese wird im Kopf festgelegt (Syntax s. [hier](Unterformulare)). Im Datensatz steht sie zunächst für die Anzahl der Unterformulare, so wie die Testperson es eingegeben hatte.
* Jedes Unterformular hat für `subform` die ID des Formularblockes plus `_` plus eine laufende Zahl, beginnend mit `0`. Wenn also eine Variable im dritten Unterformular eines Formularblockes mit der ID `Kinder` einen Wert berichtet, dann hat deren `subform` den Wert `Kinder_2`.
* Sind Unterformulare in einem Unterformular möglich, dann werden die `subform`-Werte aneinandergehängt mit dem Trenner `##`. Wenn also eine Variable den `subform`-Wert `Kinder_2##Kuscheltiere_4` hat, dann handelt es sich um eine Information über das fünfte Kuscheltier des dritten Kindes.

Die Antwortdaten bleiben trotz der Schachtelung ein einfaches Array. Nur über die `subform`-Information kann die Schachtelung rekonstruiert werden.

Wer bei der Auswertung die IQB-Windowsanwendung [itc-ToolBox](https://github.com/iqb-berlin/itc-toolbox#readme) verwendet, erhält für jedes Unterformular eine neue Testperson, deren ID gebildet wird mit `<Testperson-ID>_<subform>`. Dadurch bleibt der Datensatz zweidimensional.

## Besonderheiten bei erforderlichen Eingaben

Der Player baut ein Unterformular erst, wenn die Testperson das Formular öffnet. Wurden z. B. durch die Testperson 4 Unterformulare festgelegt und noch keines davon geöffnet, ist dem Player nicht bekannt, ob es in diesem Unterformular Pflichtfelder gibt. Ein Weiterblättern ist also möglich, obwohl ggf. erforderliche Eingaben fehlen.