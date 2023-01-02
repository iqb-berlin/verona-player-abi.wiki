![grafik](https://user-images.githubusercontent.com/35293259/210256614-5ea9c40c-1e5e-482a-9f00-7020f652007e.png)

```
iqb-scripted::1.0
title::Deine Nutzung der eat-Pakete
hr
text::Durch das Methodenteam des IQB wird eine Reihe von R-Paketen entwickelt und in Stand gehalten, die häufige Arbeitsprozesse automatisieren und vereinfachen sollen. Diese Pakete tragen das Präfix eat („Educational Assessment Tools“).

multiple-choice::nutzung_eat::1::Nutzt Du eat-Pakete in der Projektarbeit oder eigenen Forschungsarbeit?::Ja##Nein
if-start::nutzung_eat::2
  input-text::hindernis_nutzung::0::Gibt es etwas, das Dich an der Nutzung von (spezifischen) eat-Paketen hindert?::::6
if-end
if-start::nutzung_eat::1
  hr
  text::eatATA bietet Funktionen zur automatisierten Blockbesetzung bzw. zur automatisierten Erstellung von Testheften. 
  multiple-choice::eatATA::1::Nutzt Du eatATA?::Brauche ich nicht##Könnte ich gebrauchen, aber nutze ich nicht##Nutze ich
  if-start::eatATA::2
    input-text::eatATA2::0::Was hindert Dich an der Nutzung von eatATA?::::6
  if-end
  if-start::eatATA::3
    input-text::eatATA3_a::0::Wofür und wie häufig nutzt Du eatATA?::::6
    input-text::eatATA3_b::0::Was würdest Du Dir bei eatATA noch wünschen (Funktionalität, Dokumentation/Vignetten, Workshops etc.)?::::6
  if-end
  hr
  text::eatAnalysis bietet Hilfsfunktionen für beispielsweise das Speichern mehrerer Datenblätter in Excel-Tabellen oder das Weiterverarbeiten von lme4 Analyseergebnissen.
  multiple-choice::eatAnalysis::1::Nutzt Du eatAnalysis?::Brauche ich nicht##Könnte ich gebrauchen, aber nutze ich nicht##Nutze ich
  if-start::eatAnalysis::2
    input-text::eatAnalysis2::0::Was hindert Dich an der Nutzung von eatAnalysis?::::6
  if-end
  if-start::eatAnalysis::3
    input-text::eatAnalysis3_a::0::Wofür und wie häufig nutzt Du eatAnalysis?::::6
    input-text::eatAnalysis3_b::0::Was würdest Du Dir bei eatAnalysis noch wünschen (Funktionalität, Dokumentation/Vignetten, Workshops etc.)?::::6
  if-end
  hr
[...]
```

## Formulare über einfache Scripte

Oben sehen Sie ein Beispiel für ein Formular und darunter ist das Script dargestellt, das zu diesem Formular geführt hat. Ziel bei der Entwicklung war es zunächst, pro Zeile ein Element zu definieren. Denn diese Definitionen wurden nicht manuell eingegeben, sondern über eine Excel-Tabelle erzeugt. Nur so ließ sich die hohe Anzahl von Fragen und deren Rotation für verschiedene Zielgruppen bewältigen.

Mittlerweile sind weitere Formularelemente und Funktionen hinzugekommen: Unterformulare, Likert-Tabellen, Html, bedingtes Ein-/Ausblenden. Eine Liste der Elemente finden Sie rechts in dem Kasten. Das Prinzip ist stets, sehr komprimiert die Parameter zu übergeben.

## Arbeitsweise

Der Verona Player Abi kann nicht ohne eine Webanwendung verwendet werden, die die [Verona-Schnittstelle](https://verona-interfaces.github.io/) unterstützt, beispielsweise das [IQB-Testcenter](https://github.com/iqb-berlin/iqb-berlin.github.io/wiki/2-Testcenter). Wie jeweils die Definition des Formulars in dieses System gebracht wird, muss man dort nachlesen. Man kann den Player oder Definitionen auch getrennt davon ausprobieren: Bitte [hier](Ausprobieren-von-Definitionen) nachlesen!