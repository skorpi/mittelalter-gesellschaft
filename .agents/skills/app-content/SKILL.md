---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Gesellschaft im Mittelalter“ für Geschichte, Oberstufe. Strang `geschichte/mittelalter` der Lernkarte.
Nur Deutsch. 15 Seiten in 4 Kapiteln (das vierte: Jahreszahlen-Training).

## Curriculum

- Gymnasium, Rheinland-Pfalz, Jahrgangsstufe 11, erstes Halbjahr, Geschichte Grundkurs.
- Orientierung: eine Lernliste zur Kursarbeit (Stunden 01–08) mit Themen und Fachbegriffen. Sie bleibt lokal und
  kommt nicht ins Repo. Kein Lehrplan geprüft: Die App hat einen Strang, die Lernkarte gibt die Reihenfolge.
- Die Lernkarte endet bei Klasse 9–10. Die App übt Kompetenzen des Bands 7-8 auf Oberstufen-Niveau: mit Fachbegriffen,
  Quellenarbeit und genauen Jahreszahlen.
- Nicht geübt: begründet urteilen (Anforderungsbereich 3) und freie Texteingaben – Entscheidung der Creatorin. Einzige
  Ausnahme: Jahreszahlen werden eingetippt (Plan 02, Wunsch der Creatorin: „wie Vokabeln“).

## Competencies

Kapitel `land-und-herrschaft`:

1. `land-und-herrschaft/wiederholung` – Sammel-Wiederholung (`recap`), keine eigene Kompetenz:
   `geschichte/epochen` („Ich kann die Epochen Urgeschichte, Antike, Mittelalter und Neuzeit in die richtige
   Reihenfolge bringen und ungefähr datieren.“), dazu `geschichte/karl-der-grosse`, `geschichte/kaiserkroenung-800`,
   `geschichte/heiliges-roemisches-reich`. Vertieft: die vier Kriterien einer Epochengrenze.
2. `land-und-herrschaft/staende` – `staendegesellschaft`: „Ich kann die mittelalterliche Ständegesellschaft mit
   Geistlichen, Adligen und Bauern beschreiben.“
3. `land-und-herrschaft/grundherrschaft` – `grundherrschaft`: „Ich kann erklären, wie Bauern in der Grundherrschaft
   lebten und arbeiteten, zum Beispiel mit Abgaben, Frondiensten und Dreifelderwirtschaft.“
4. `land-und-herrschaft/lehnswesen` – `lehnswesen`: „Ich kann das Lehnswesen erklären: wer wem Land gab und wer dafür
   Treue und Dienste schuldete.“
5. `land-und-herrschaft/koenigsherrschaft` – `koenigserhebung`: „Ich kann an einer Königserhebung erklären, wie
   Rituale und Symbole wie Salbung und Krone die Herrschaft eines Königs rechtfertigten.“ Die Seite behandelt
   Königsherrschaft ohne Staat (personal, konsensual, rituell, reisend); die Karte hat dafür keine eigene Kompetenz.

Kapitel `kirche`:

6. `kirche/weltdeutung` – `glaube-im-mittelalter`: „Ich kann erklären, welche Rolle der christliche Glaube und die
   Kirche im Leben der Menschen im Mittelalter spielten.“ Link auf `christen-im-roemischen-reich`.
7. `kirche/kloster` – `kloster`: „Ich kann das Leben in einem Kloster beschreiben und erklären, warum Klöster für
   Glauben, Bildung und Wirtschaft wichtig waren.“
8. `kirche/investiturstreit` – `investiturstreit`: „Ich kann erklären, worum Kaiser und Papst im Investiturstreit
   stritten und warum Heinrich IV. nach Canossa ging.“ Drei Seiten: `investiturstreit` (Streitfrage),
   `stationen` (1075–1122), `quelle` (Quelleninterpretation am Dictatus Papae).

Kapitel `stadt`:

9. `stadt/gruendung` – `stadtgruendung`: „Ich kann erklären, warum im Mittelalter Städte gegründet wurden und was eine
   Stadt von einem Dorf unterschied, zum Beispiel Markt, Mauer und Stadtrecht.“
10. `stadt/stadtluft` – `stadtluft-macht-frei`: „Ich kann erklären, warum das Leben in der Stadt für viele Menschen
    anziehend war („Stadtluft macht frei“).“
11. `stadt/schichtung` – `stadtgesellschaft`: „Ich kann die Gesellschaft einer mittelalterlichen Stadt beschreiben:
    Patrizier, Handwerker in Zünften, Unterschichten und Minderheiten.“
12. `stadt/selbstverwaltung` – `selbstverwaltung-der-stadt`: „Ich kann erklären, wie sich die Bürger einer Stadt mit
    einem Rat selbst verwalteten und was eine Reichsstadt war.“

Kapitel `jahreszahlen`:

13. `jahreszahlen/training` – keine eigene Kompetenz; nennt alle Kompetenzen mit Jahreszahlen (`staendegesellschaft`,
    `lehnswesen`, `kloster`, `investiturstreit`, `stadtgruendung`, `stadtluft-macht-frei`; Hinweis
    `one-competency-per-page` ist gewollt). Übt alle Jahreszahlen gemischt.

Die Ids der Aufgaben stehen in den Seitendateien; sie folgen dem Schema `<seite>-<muster>-<n>`, z. B.
`grundherrschaft-zuordnen-1`.

## Content structure

- Jede Seite hat diese Abschnitte, Ids gleich auf allen Seiten, Titel passend zur Seite:
  1. `einstieg` – Ziel der Seite in zwei Sätzen (was man danach kann, worauf es aufbaut), dann eine leichte
     Einstiegsfrage (Muster M5 oder M6) mit Begründung.
  2. `erklaerung` – höchstens drei kurze Absätze, Fachbegriffe als `definition`, ein Schaubild.
  3. `quelle` – nur wo ein geprüfter Wortlaut da ist: Seite `kirche/quelle` (Dictatus Papae, Sätze II, III, VIII,
     XII, XXVII lateinisch als `quote`, darunter die eigene Übersetzung als Tabelle „Zeile | Übersetzung“ mit Zeilen
     1–5 für Fragen mit Zeilenbeleg). Adalbero von Laon wird auf `staende` nur in eigenen Worten wiedergegeben, weil
     der lateinische Wortlaut nicht geprüft werden konnte.
  4. `zeitleiste` – nur wo Jahreszahlen vorkommen; nie im selben Abschnitt wie eine Aufgabe zu denselben Jahren.
  5. `merke` – ein `note`-Kasten „Merke“ mit Merksätzen, je ein Gedanke pro Satz.
  6. `uebung` – mindestens vier Aufgaben, leicht → schwer, davon mindestens zwei `matching` oder `ordering`.
  7. `weiter` – ein Satz zur nächsten Seite (am Kapitelende ein Rückblick), dann als letzter Block ein eigener
     `text`-Block „Seite n von 15“, über alle Kapitel gezählt (Kapitel 1 Seiten 1–5, Kapitel 2 Seiten 6–10,
     Kapitel 3 Seiten 11–14, Kapitel 4 Seite 15).
- Die Wiederholung (Seite 1) hat nur `einstieg`, `erklaerung`, `uebung` (zwei Aufgaben) und `weiter`.
- Die Seite `stationen` hat `zeitleiste` vor `erklaerung`; zwischen Zeitleiste und Übung steht immer ein anderer
  Abschnitt.
- Länge: höchstens 350 Wörter Lesetext je Seite. Kein durchgehender Fall; jede Seite beginnt mit einer Quelle, einer
  Szene oder einer Frage aus der Kursarbeit.
- Selbsteinschätzung je Kapitel und für die ganze App.

## Terminology

- Ansprache: „du“, sachlich, Oberstufe. Nicht kindlich.
- Fachbegriffe genau wie auf der Lernliste der Creatorin: Grundherrschaft, Hörigkeit, familia, Lehnswesen, Investitur,
  Königsherrschaft, Reisekönigtum, Dictatus Papae, Kirchenbann, Konkordat, oratores, bellatores, laboratores, Zünfte,
  Patrizier, Bürgerrecht, Stadtrepublik. Dazu Salland, Hufenland, Fronhofsverband, Frondienste, Vasallität, Lehen.
- Jeder Begriff wird genau einmal als `definition` erklärt, auf der Seite, wo er zuerst gebraucht wird; das Glossar
  baut die Laufzeit daraus.
- Nicht verwenden: „Feudalismus“ als Ersatz für „Lehnswesen“; „Leibeigene“ als Ersatz für „Hörige“.
- „ora et labora“ ist eine spätere Kurzformel der Benediktsregel, kein Wortlaut der Regel: so bezeichnen.
- Jahreszahlen als Zahl („1077“), Monat nur, wo geprüft („Januar 1077“). „um“ bei ungefähren Jahren („um 1020“).
- Jahreszahlen nach dem Schulbuch der Creatorin, wo es von anderen Quellen abweicht: Adalbero „um 1020“, Erblichkeit
  der Lehen „im 12. Jahrhundert“ (nicht 1037).

## Exercise patterns

Regeln der Creatorin, für jede Aufgabe:

- Bei `single-choice` und `multiple-choice` zeigt die Laufzeit die Optionen in der Reihenfolge der Datei. Die richtige
  Option steht daher an wechselnder Stelle – mal vorn, mal in der Mitte, mal hinten, ohne Muster. Pro Seite die
  Positionen zählen.
- Jahreszahlen werden nie zur Auswahl vorgegeben, sondern eingetippt (M9). Jede Seite hat eine Tipp-Aufgabe: die Jahre
  der Seite (M9a/M9c) oder, ohne eigene Jahre, die Jahre der Seiten davor (M9b).
- Keine Jahreszahl, die eine Tipp-Aufgabe abfragt, in Aufgabentext, Tipp, Optionen, `info` oder Fehlermeldung irgendeiner
  Aufgabe – auch nicht als Hinweis („um 1125“, „Mitte des 12. Jahrhunderts“, „ein Jahr später“). Nur die `explanation`
  und der Lösungsweg derselben Tipp-Aufgabe nennen das Jahr. (Rückmeldung der Creatorin, Plan 02.)
- Keine Lösung in der Aufgabe: keine Jahreszahl im Text einer zeitlichen Ordnen-Aufgabe; kein Begriff der Lösung in der
  Frage; falsche Optionen gleich lang und gleich gebaut wie die richtige.
- Merksätze: ein Gedanke pro Satz; lieber zwei Merksätze als einer, der zwei Dinge mischt.

| Muster | Form | Beispiel (Seite, Aufgabe) |
|---|---|---|
| M1 Begriff zuordnen | `matching`, 4–5 Paare Begriff ↔ Bedeutung | `grundherrschaft`, `grundherrschaft-begriffe-1` |
| M2 Schaubild beschriften | `matching`: Nummer im Aufgaben-Schaubild ↔ Begriff | `grundherrschaft`, `grundherrschaft-schaubild-1` |
| M3 Zeitlich ordnen | `ordering`, 4–5 Ereignisse ohne Jahreszahl | `stationen` |
| M3g Zeitlich ordnen, neu gezogen | `generated` aus `src/data/investiturstreit.yaml` (`pick: 4`, `sortBy(events, date)`, `compare: order`) | `stationen`, `stationen-neu-1` |
| M9a Jahreszahl eintippen, neu gezogen | `generated` aus `src/data/jahreszahlen.yaml`, `pick: 1`, `where: ["e.seite == n"]`, Aufgabe `{{e.frage}} Tippe die Jahreszahl ein.`, `compare: { number: { format: integer } }`, Fehler ±1 „Knapp daneben“, Lösungsweg `{{e.loesung}}` | `stationen`, `stationen-jahreszahl-1`; `kloster` |
| M9b Jahreszahlen wiederholen | wie M9a mit `where: ["e.seite < n"]` auf Seiten ohne eigene Jahre | `grundherrschaft`, `grundherrschaft-wiederholen-1` |
| M9c Jahreszahl eintippen, fest | `number`, `tolerance: 0`, `mistakes` mit verwechselten Jahren; auf Seiten mit nur 1–2 Jahren (der Filter von M9a muss jeden zehnten Zug treffen) | `gruendung`, `gruendung-jahreszahl-1` |
| M5 Erklärung wählen | `single-choice`, 4 gleich gebaute Optionen, Grund je falscher | `grundherrschaft`, `grundherrschaft-warum-1` |
| M6 Fall entscheiden | `single-choice` zu einer kurzen Szene | `grundherrschaft`, `grundherrschaft-fall-1` |
| M7 Aussagen prüfen | `multiple-choice`, 1–3 richtig, höchstens eine je Seite | `kloster` |
| M8 Quellenschritt | `ordering` der vier Schritte; `matching` Leitfrage ↔ Schritt; `single-choice` „In welcher Zeile …?“ | `quelle` |

- Jede Aufgabe hat Feedback für jede falsche Antwort (was falsch ist, woran man es erkennt) und `examples` (richtig /
  typisch falsch).
- Kein eigener Vue-Baustein.

## Figures

- Eigene SVG-Schaubilder in `src/images/`, Lizenz CC BY 4.0, Quelle „eigene Zeichnung“. Von oben nach unten
  aufgebaut, lesbar bei 360 px, Schrift mindestens 14 px.
- Farben in allen Schaubildern gleich: Herrschende / obere Gruppe `#f2d7a6`, mittlere Gruppe / Vasallen `#dce6f2`,
  Bauern / Land / untere Gruppe `#e3edd5`, außerhalb des Schemas grau gestrichelt `#eeeeee`. Text schwarz `#222`.
- Zu jedem Struktur-Schaubild gibt es eine Aufgabenfassung mit nummerierten, leeren Feldern ①–⑥
  (`<name>-aufgabe.svg`), die nur in `uebung` steht.
- Schaubilder: `fronhofsverband`, `lehnswesen`, `staende`, `stadtschichtung`, `quelle-vier-schritte`.
- Bildunterschrift sagt, worauf man schauen soll; `alt` sagt, was zu sehen ist – in der Aufgabenfassung nur die
  Nummern, nie die Lösung.
- `src/data/jahreszahlen.yaml`: alle 25 Fragen zu Jahreszahlen (Felder `frage`, `antwort` als Zahl – bei „um“ die
  runde Zahl, bei Jahrhunderten die Zahl des Jahrhunderts –, `loesung`, `seite` 1–15, `kapitel` 1–3). Die Jahre des
  Investiturstreits stehen auch in `investiturstreit.yaml`: beide Dateien zusammen ändern.
- Die Zeitleiste auf `stationen` liest `src/data/investiturstreit.yaml`; die kurze Zeitleiste der Wiederholung (um 1450, 1492, 1517) steht als `events` direkt auf der Seite.

## Sources

- Lernkarte `geschichte` (lernapps.net, Quelle `map/geschichte.yaml` in `lernapps/apps`): Kompetenzen und
  `requires`.
- Fakten geprüft an Wikipedia (CC BY-SA 4.0, nur Fakten, keine Sätze): „Investiturstreit“, „Grundherrschaft“,
  „Lehnswesen“, „Stadtluft macht frei“, „Geschichte Münchens“, „Freiburg im Breisgau“, „Benediktsregel“, „Zeitalter“.
- Zusätzlich geprüft: „Adalbero von Laon“ (um 1025 Gedicht an König Robert), „Abtei Cluny“ (910), „Zisterzienser“
  (Cîteaux 1098), „Bettelorden“ (13. Jahrhundert), „Reisekönigtum“, „Salbung“; Dictatus Papae lateinisch nach der
  Edition Caspar 1920 (über Wikipedia „Dictatus papae“ und einen Abdruck der Edition).
- Nicht geprüft: der lateinische Vers Adalberos zur Dreiteilung (darum nicht zitiert) und die einzelnen Freiburger
  Zusicherungen von 1120 (nach der Lernliste und den Buchseiten der Creatorin).
- Quellen in der App: nur gemeinfreie lateinische Originale mit eigener Übersetzung (CC BY 4.0, als „eigene
  Übersetzung“ bezeichnet), mit nummerierten Zeilen.
- Das Material der Creatorin (Lernliste, Schulbuchseiten) bleibt lokal: kein Text, kein Bild, keine Übersetzung daraus.

## Adding a chapter or round

1. Kompetenz im Strang `mittelalter` der Karte wählen (`map/geschichte.yaml`), `requires` prüfen.
2. Ordner `src/<kapitel>/` mit `chapter.yaml` und einer Datei je Seite, Abschnitte wie unter „Content structure“.
3. Neue Jahreszahlen des Investiturstreits in `src/data/investiturstreit.yaml` ergänzen (Felder nur `date` als Text
   „JJJJ“ oder „JJJJ-MM“, `label`, `title`, `text`; jeder Datensatz alle vier; die Quelle als Kommentar oben). Für
   andere Themen eine eigene Datendatei mit denselben Feldern.
4. Aufgaben nach den Mustern M1–M8; Regeln der Creatorin prüfen (Positionen zählen, keine Lösung in der Frage).
5. Die Zeilen „Seite n von N“ auf allen Seiten neu nummerieren; das Kapitel `jahreszahlen` bleibt am Ende. Neue
   Jahreszahlen in `src/data/jahreszahlen.yaml` (mit `seite`, `kapitel`), die Seite bekommt M9a oder M9c; die
   `seite`-Nummern der späteren Einträge und die Filter `e.seite < n` von M9b anpassen.
6. 1 bis 3 ihrer Übungen in `selfAssessment` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt (je
   Kapitel in `chapter.yaml`; derzeit zwei Übungen je Inhaltsseite).
7. `npx --no -- lernapps check`, dann commit.

## Rules learned from mistakes

- Ein Beispiel des Assistenten (Canossa als Fehlvorstellung) war im Plan als Stolperstein der Creatorin vermerkt.
  Nur eintragen, was die Creatorin selbst sagt; eigene Beispiele bekommen keinen Schwerpunkt.
