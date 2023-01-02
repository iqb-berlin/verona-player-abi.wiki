Auf diesen Seiten wird die Nutzung des Verona-Players "Abi" beschrieben. Wählen Sie hierzu rechts ein Unterthema.

Kontakt: [iqb-tbadev@hu-berlin.de](mailto:iqb-tbadev@hu-berlin.de)

## Ziele

Dieser Player ist für Befragungen im Rahmen der Evaluation eines IQB-Projektes entstanden. Zwei Anforderungen standen dabei im Vordergrund:

* eine vorher nicht bekannte Anzahl von Unterformularen soll möglich sein
* die Syntax soll so simpel sein, dass sie leicht automatisch erzeugt werden kann (z. B. über Excel-Funktionen; hohe Anzahl von Fragen und komplexe Rotation)

## Aktuelle Verwendung

Nach wie vor werden die Datenerhebungen zur [Evaluation des Einsatzes von Aufgaben der Pools](https://www.iqb.hu-berlin.de/abitur/evaluation/) über diesen Player umgesetzt. Eine Vielzahl von Fragen für Lehrkräfte kann schnell erstellt werden. Die ansprechende responsive Gestaltung genügt den Anforderungen.

Darüber hinaus werden über diesen Player einfache Eingabeformulare umgesetzt, wenn nur Standardformate nötig sind und die Gestaltung eine untergeordnete Rolle spielt.

## Showcase

Das Team am IQB treibt besonderen Aufwand, den Code lesbar zu halten. Dadurch sollen Interessierte einen schnellen Einblick erhalten, wie ein Verona-Player mit Angular programmiert werden könnte. Die Kompexität der Programmierung ist vergleichsweise gering und eignet sich also gut für diesen Zweck. Dieses Wiki ist auch ausführlicher geführt, um typische Diskussionen über die Nutzung der Schnittstelle und über den Einsatz innerhalb einer Webanwendung zu fördern.

## Versionen

Die ersten Programmierungen datieren Mitte 2018. [Dan Bărbulescu](https://github.com/dan-barbulescu-dev) entwickelte auf Grundlage von JavaScript (Babel) die ersten Versionen. 2021 erfolgte ein Refacturing als Angular-Anwendung. Mit der Version 4.0 Ende 2022 wurde das bisherige proprietäre Antwortformat auf das IQB-Standardformat umgestellt.