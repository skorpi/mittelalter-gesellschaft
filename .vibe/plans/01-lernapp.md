---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks. Never change a key or a value by hand.
# Archetype, null until chosen in Explore. Allowed values: explainer, interactive, quiz.
archetype: explainer
# Current phase. Allowed values: explore, plan, code, commit.
phase: commit
# prePushFailures: failed pre-push runs, written by the hook.
prePushFailures: 0
# failedChecks: failed rules and runs, written by lernapps check and the hooks.
failedChecks: {}
---

# Plan: lernapp, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- `npx --no -- lernapps plan next` prints the task to do now, `plan done` ticks it and prints the next one.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-03. Explore, Plan, Code, Commit.*

## Goal


Lernende der Oberstufe (Geschichte, Klasse 11) lesen kurze Erklärseiten zur Gesellschaft des Hoch- und
Spätmittelalters – Land, Herrschaft, Kirche, Stadt – und üben auf jeder Seite durch Zuordnen, Ordnen und Auswählen:
Fachbegriffe, Strukturen, Jahreszahlen am Zeitstrahl und die vier Schritte der Quelleninterpretation, ohne freie
Texteingabe.

## Key decisions


- Archetyp `explainer`: Die Themen brauchen erst Erklärung, Schaubilder, Zeitleiste und Quellentexte, dann Übungen auf
  jeder Seite. `quiz` fällt weg, weil es nichts erklärt; `interactive` fällt weg, weil es kein Spiel und keine
  Simulation gibt.
- Dauerhafte Katalog-App statt Üben-App: Wunsch der Creatorin.
- Eigene Texte statt Schulbuch: Das Buch ist urheberrechtlich geschützt, die App ist öffentlich.
- `scope` ja: Die App folgt der Lernliste der Creatorin; der Scope hält den Tutor bei diesen Inhalten und nimmt
  das Urteilen ausdrücklich heraus (`out`).
- Datendatei `investiturstreit.yaml` statt `ereignisse.yaml` (guess): Zeitleisten-Daten erlauben nur `date`, `label`,
  `title`, `text`; die neu gezogene Ordnen-Aufgabe soll nur Ereignisse eines Themas mischen. Sortiert wird nach `date`.
- Kein Wortlaut von Adalbero von Laon (guess): Der lateinische Vers ließ sich an keiner offenen Quelle prüfen; die Seite
  gibt ihn in eigenen Worten wieder. Dictatus Papae lateinisch geprüft, Übersetzung eigene.
- Selbsteinschätzung schon in Code angelegt (je Kapitel, zwei Übungen je Inhaltsseite), weil der Plan sie bei den
  Seiten-Aufgaben nennt.

## Notes


### Lernkarte (geschichte)

- Die Creatorin bringt den Inhalt selbst mit (Lernliste zur Kursarbeit + Schulbuchseiten). Keine Auftrags-Seite nötig.
- Die Karte hat nur die Bänder 5-6, 7-8, 9-10, kein Band 11-13. Die Lernliste vertieft Kompetenzen aus 7-8 auf
  Oberstufen-Niveau.
- Abgedeckte Kompetenzen der Karte (alle ohne App, `practisedBy` leer):
  - Strang `grundlagen`: `epochen` (5-6) – vertieft als „vier Kriterien einer Epochengrenze“.
  - Strang `mittelalter`: `staendegesellschaft`, `glaube-im-mittelalter` (7-8, Schritt 1); `grundherrschaft`,
    `lehnswesen`, `kloster`, `investiturstreit` (7-8, Schritt 2); `stadtgruendung`, `fuerstenmacht` (Fürsten im
    Investiturstreit, nur am Rand) (Schritt 3); `stadtluft-macht-frei` (Schritt 4); `stadtgesellschaft` (Schritt 5);
    `selbstverwaltung-der-stadt` (Schritt 6, „Stadtrepubliken“).
  - Keine eigene Kompetenz auf der Karte für: Quelleninterpretation in vier Schritten, Königsherrschaft ohne Staat
    (personal – konsensual – rituell – reisend). Nächstliegend: `quellenarten`, `quelle-und-darstellung` (5-6).
- Urheberrecht: Die Schulbuchseiten sind nur Material zum Lesen. Kein Text, kein Quellenauszug und kein Bild daraus
  kommt in die App; Texte und Aufgaben schreibe ich selbst, Schaubilder (Grundherrschaft, Lehnswesen) zeichne ich neu.

### So üben die Lernenden

- Strukturen darstellen (Grundherrschaft, Lehnswesen, Ständelehre, Stadtschichtung): erst ein selbst gezeichnetes
  Schaubild mit Erklärung, dann zuordnen (`matching`: Begriff → Rolle/Pflicht) und die passende Erklärung unter
  plausiblen falschen wählen (`single-choice` mit Begründung je Antwort).
- Chronologie Investiturstreit 1075–1122: Zeitleiste aus einer Datendatei der Ereignisse, dann Ereignisse ordnen
  (`ordering` / `generated` mit `compare: order`).
- Fachbegriffe: zuordnen Begriff ↔ Bedeutung (`matching`), aus einer Datendatei der Begriffe.
- Epochengrenze: die vier Kriterien an Beispielen erkennen (`multiple-choice`, `true-false` mit Grund).
- Quelleninterpretation (vier Schritte): kurze, freie oder selbst geschriebene Quellentexte als `quote` mit Herkunft;
  Fragen zur formalen Einordnung, zur Aussage mit Zeilenbezug, zum Kontext, zum Sachurteil (`single-choice`); die
  vier Schritte in die richtige Reihenfolge bringen (`ordering`). Das ganze Ausformulieren kann die App nicht prüfen.
- Nicht geübt: begründet urteilen (Anforderungsbereich 3) – die Creatorin will es nicht. Keine Eingabefelder für
  Texte oder Stichpunkte; nur Auswahl, Zuordnen und Ordnen.
- Jahreszahlen (Stolperstein der Creatorin): eine Datendatei aller Daten der Lernliste; auf jeder passenden Seite eine
  Zeitleiste und eine Ordnen-Aufgabe, dazu „Welches Jahr gehört zu …?“ mit typischen Verwechslungen als Fehlern.

### Regeln der Creatorin für alle Aufgaben und Texte (Checkpoint Recherche)

- Position der richtigen Antwort wechselt: Bei `single-choice` und `multiple-choice` zeigt die Laufzeit die Optionen
  in der Reihenfolge der YAML-Datei (ohne Mischen). Deshalb steht die richtige Option je Aufgabe an wechselnder Stelle –
  mal vorn, mal in der Mitte, mal hinten, ohne Muster; vor jedem Commit zähle ich die Positionen pro Seite nach.
  `matching` und `ordering` mischt die Laufzeit selbst und zeigt nie die richtige Reihenfolge.
- Keine Antwort in der Aufgabe: kein Jahr im Text einer Ordnen-Aufgabe nach Zeit, kein Begriff aus der Lösung in der
  Frage, keine Option, die sich durch Länge, Wortlaut oder Grammatik verrät; falsche Optionen gleich lang und gleich
  gebaut. Die Zeitleiste steht nie direkt über einer Aufgabe, die nach denselben Jahren fragt.
- Merksätze: ein Gedanke pro Merksatz; lieber zwei klare Merksätze als einer, der zwei getrennte Dinge mischt. Kurz,
  aber Qualität vor Kürze.
- Seitenzähler über die ganze App: Die Laufzeit hat einen Fortschrittsbalken oben auf jeder Inhaltsseite, gezählt über
  alle Seiten aller Kapitel („Seite 4 von 14“ als Beschriftung für Screenreader). Sichtbar als Zahl unten gibt es ihn
  nicht; dafür schreibe ich am Ende jeder Seite die Zeile „Seite n von 14“ als Text (guess). Fügt ein späteres Kapitel
  Seiten hinzu, werden alle Zeilen neu nummeriert (steht dann im Inhaltsleitfaden). Vorschlag eines sichtbaren
  Zählers an `lernapps/app-templates`.

### Strang und Kompetenzen nach Kapiteln

- Strang: `geschichte/mittelalter` (Karte: `explainerFocus: strand`). Reihenfolge nach `requires` der Karte.
- Kapitel 1 „Land und Herrschaft“:
  - Sammel-Wiederholung am Anfang („Das brauchst du hier“): `grundlagen/epochen` – Epochen und die vier Kriterien einer
    Epochengrenze (tiefgreifend, rückblickend konstruiert, kulturraumgebunden, fließend), Beispiele um 1500; dazu
    kurz `heiliges-roemisches-reich`, `karl-der-grosse`. Höchstens zwei Aufgaben.
  - `staendegesellschaft` – Ständelehre oratores, bellatores, laboratores und ihre Rechtfertigungen.
  - `grundherrschaft` – Fronhofsverband (Salland, Hufenland), Frondienste und Abgaben, Hörigkeit, familia.
  - `lehnswesen` – Vasallität und Lehen, Investitur, Rat und Hilfe gegen Schutz und Schirm.
  - `koenigserhebung` (guess) – Königsherrschaft ohne Staat: personal, konsensual, rituell, reisend. Die Karte hat
    dafür keine eigene Kompetenz; `koenigserhebung` (Rituale und Symbole legitimieren Herrschaft) ist die nächste.
    Vorschlag einer Kompetenz „Königsherrschaft ohne Staat“ an `lernapps/apps`.
- Kapitel 2 „Kirche und Weltdeutung“:
  - `glaube-im-mittelalter` – Klöster als Deutungszentren, die Kirche ordnet die Welt (Brücke zur Ständelehre).
  - `kloster` – Benediktsregel („ora et labora“), Reformorden (Cluny, Zisterzienser, Bettelorden), Klöster als
    Wirtschafts-, Bildungs- und Deutungszentren.
  - `investiturstreit`, Seite 1 – worum es ging: Laieninvestitur, Reichskirche, Dictatus Papae.
  - `investiturstreit`, Seite 2 – Stationen 1075–1122 am Zeitstrahl (Kirchenbann, Canossa, Gegenkönig, Gegenpapst,
    Kaiserkrönung, Wormser Konkordat).
  - `investiturstreit`, Seite 3 – Quelleninterpretation in vier Schritten an einem Auszug aus dem Dictatus Papae
    (eigene Übersetzung aus dem lateinischen Text), alle Schritte als Auswahl- und Ordnen-Aufgaben.
- Kapitel 3 „Stadt“:
  - `stadtgruendung` – Gründung im Interesse des Stadtherrn: München 1158 (Markt, Zoll, Münze an der Salzstraße),
    Freiburg 1120 (Zusicherungen an die Kaufleute).
  - `stadtluft-macht-frei` – „Stadtluft macht frei nach Jahr und Tag“.
  - `stadtgesellschaft` – Patrizier, Zünfte, Unterschicht, nebenständische Gruppen; Bürgerrecht.
  - `selbstverwaltung-der-stadt` – Rat, Reichsstadt, Stadtrepublik.
- Voraussetzungen, die die App nicht übt (Karte, `requires`), je Seite:
  - Sammel-Wiederholung Kapitel 1 deckt ab: `grundlagen/epochen`, `karl-der-grosse` (für `lehnswesen`),
    `kaiserkroenung-800` (für `koenigserhebung`), `heiliges-roemisches-reich` (für `investiturstreit`).
  - `glaube-im-mittelalter` braucht `christen-im-roemischen-reich`: ein Link im Text der Seite.
  - Alle anderen Voraussetzungen übt die App selbst auf früheren Seiten: `staendegesellschaft` → `grundherrschaft`,
    `lehnswesen`, `kloster`; `glaube-im-mittelalter` → `investiturstreit`; `grundherrschaft` → `stadtgruendung` →
    `stadtluft-macht-frei` → `stadtgesellschaft` → `selbstverwaltung-der-stadt`.
- Seiten insgesamt: 1 Wiederholung + 4 + 5 + 4 = 14 Seiten in 3 Kapiteln.
- Selbsteinschätzung je Kapitel und für die ganze App (Fachbegriffe und Jahreszahlen gemischt).
- `fuerstenmacht` nur als Satz auf der Seite Investiturstreit 2 (Fürsten nutzen den Streit), keine eigene Seite.

### Wie die Lernenden dahin kommen – und welcher Fehler abgefangen wird

- `epochen` (Wiederholung): an Buchdruck, Amerika 1492 und Reformation 1517 prüfen, welches Kriterium eine Grenze
  stützt. Fehler: „1500 ist für die ganze Welt eine Zeitwende“ (nicht kulturraumgebunden gedacht).
- `staendegesellschaft`: aus einem kurzen Quellenauszug ableiten, wer betet, kämpft, arbeitet und warum das als
  gottgewollt galt. Fehler: Stadtbürger und Kaufleute in einen der drei Stände einordnen.
- `grundherrschaft`: im Schaubild des Fronhofsverbands selbst zuordnen, wer Salland und wer Hufenland bewirtschaftet.
  Fehler: Grundherrschaft mit Lehnswesen verwechseln (Herr–Bauer statt Herr–Vasall, Unfreie statt Freie).
- `lehnswesen`: die zwei Seiten (Vasallität, Lehen) im Schaubild füllen und die Pflichten paarweise zuordnen.
  Fehler: Lehen = Eigentum (es bleibt beim Herrn und fällt zurück); Investitur nur kirchlich gedacht.
- `koenigserhebung` (Königsherrschaft ohne Staat): an Beispielszenen erkennen, welches Merkmal (personal,
  konsensual, rituell, reisend) gemeint ist. Fehler: eine Hauptstadt mit Behörden annehmen.
- `glaube-im-mittelalter`: aus Aufgaben der Kirche (Seelenheil, Ordnung der Welt) ableiten, warum Kirche die Weltdeutung
  bestimmte. Fehler: Kirche nur als Gebäude oder Privatsache sehen.
- `kloster`: Merkmale den Orden zuordnen (Benediktiner, Cluny, Zisterzienser, Bettelorden). Fehler: Bettelorden
  lebten abgeschieden auf dem Land (sie lebten in Städten); „ora et labora“ als wörtliches Zitat der Regel.
- `investiturstreit` 1–3: Positionen von Papst und König aus Aussagen ableiten; Stationen ordnen; Quelle schrittweise
  erschließen. Fehler: Jahreszahlen 1075/1076/1077/1080/1084/1122 vertauscht (Stolperstein der Creatorin:
  „Jahreszahlen bzw. Zeitstrahl“); Reihenfolge Bann ↔ Absetzung; Wormser Konkordat als Sieg einer Seite statt
  Kompromiss; Canossa als Ende des Streits – gleichrangig mit allen anderen, kein Schwerpunkt.
- `stadtgruendung`: aus den Vorteilen für den Stadtherrn (Markt, Zoll, Münze) ableiten, warum er gründet. Fehler:
  Städte entstanden nur „von selbst“; München 1158 und Freiburg 1120 vertauscht.
- `stadtluft-macht-frei`: an einem Fall entscheiden, ob jemand nach „Jahr und Tag“ frei ist. Fehler: sofort frei mit
  dem Betreten der Stadt.
- `stadtgesellschaft`: Gruppen nach Vermögen, Ehre und Recht in die Schichtung ordnen. Fehler: alle Stadtbewohner
  waren Bürger mit gleichen Rechten.
- `selbstverwaltung-der-stadt`: zuordnen, wer im Rat sitzt und was eine Reichsstadt von einer Landstadt unterscheidet.
  Fehler: Stadtrepublik = Demokratie mit Wahlrecht für alle.

### Umfang

- Drin: alle Themen der Lernliste (Stunden 01–08) – Epochengrenze, Land, Herrschaft, Investiturstreit, Kirche und
  Ständelehre, Stadt –, alle 15 Fachbegriffe der Lernliste im Glossar, die vier Schritte der Quelleninterpretation.
- Draußen: begründet urteilen (Wunsch der Creatorin); freie Texteingaben (Wunsch der Creatorin); Kreuzzüge, Pest,
  Hanse, Juden im Mittelalter, Kurfürsten (nicht auf der Lernliste); Bilder und Texte aus dem Schulbuch
  (Urheberrecht).
- Datenbereich Zeitstrahl: alle Jahreszahlen der Lernliste und der geprüften Quellen – um 1020 (Ständelehre, not
  checked), 1075, 1076, 1077 (Canossa und Gegenkönig), 1080, 1084, 1085, 1120, 1122, 1158, 1231/32, um 1450, 1492,
  1517; Cluny 910 und Cîteaux 1098 nur nach Prüfung.
- Sprache: nur Deutsch, Fachbegriffe genau wie auf der Lernliste.
- Die App prüft keine ausformulierten Antworten; das sagt sie den Lernenden auf der Quellen-Seite.

### Vorschläge an lernapps.net (Text zum Einreichen)

- An `lernapps/apps` (Lernkarte Geschichte, Strang `mittelalter`): neue Kompetenz „Königsherrschaft ohne Staat“ –
  „Ich kann erklären, wie ein König im Hochmittelalter ohne Hauptstadt und Behörden herrschte: personal, konsensual,
  rituell und reisend.“ Voraussetzungen: `lehnswesen`, `koenigserhebung`. Grund: In der Oberstufe (z. B.
  Rheinland-Pfalz, Jahrgangsstufe 11) ist das ein eigener Inhalt; die Karte hat nur die Königserhebung.
- An `lernapps/app-templates` (Explainer): sichtbarer Seitenzähler „Seite n von N“ unter jeder Inhaltsseite, gezählt
  über die ganze App. Grund: Lernende wollen sehen, wie viel sie insgesamt geschafft haben; der Fortschrittsbalken
  oben nennt die Zahl nur Screenreadern. Diese App schreibt die Zeile bis dahin von Hand als Text.

### Durchsicht nach den Regeln der Creatorin (Code)

- Antwortpositionen bei `single-choice` über alle Seiten: Stelle 1 neunmal, 2 neunmal, 3 zehnmal, 4 achtmal; auf
  keiner Seite zweimal hintereinander dieselbe Stelle. `multiple-choice` wechselnd (1+3, 2+4, 1+4).
- Keine Jahreszahl in zeitlichen Ordnen-Aufgaben; eine Option, die durch ihre Länge auffiel (Seite 13), angeglichen.
- Merksätze: je ein Gedanke; zwei Sätze geteilt, einer gekürzt, Merke-Kasten auf Seite 10 ergänzt.
- Zeilen „Seite n von 14“ stimmen auf allen 14 Seiten.

### Ganze App als Lernende geprüft (Code)

- Selbst durchgespielt (kein Unteragent): Reihenfolge der Seiten, Übergänge „Wie es weitergeht“, Fachbegriffe vor
  ihrer Definition, gleiche Jahreszahlen auf allen Seiten, Zähler „Seite n von 14“.
- Behoben: „Grundherren“ stand auf Seite 2 vor der Erklärung der Grundherrschaft (Seite 3) – umformuliert. Der
  Hinweis auf das Lehnswesen am Ende von Seite 3 bleibt als Ausblick.
- Auf Seite 3 (Musterseite) früher behoben: Begriffe der nächsten Seite („Vasall“, „Lehen“) als falsche Antworten.

### Quellen (geöffnet)

- Lernkarte: https://lernapps.net/apps/map/geschichte.json – verified (Stränge, ids, „Ich kann“-Sätze, `requires`).
- Lehrplan: nicht nötig (App mit Strang). Reihenfolge der Kapitel folgt der Lernliste, innerhalb der Kapitel der Karte.
- „Investiturstreit“, https://de.wikipedia.org/wiki/Investiturstreit – verified, CC BY-SA 4.0, nur Fakten: Dictatus
  Papae Frühjahr 1075; Hoftag Worms 24.1.1076 (Absetzungsforderung an Gregor); Bann Februar 1076 (Fastensynode);
  Tribur Oktober 1076 (Drohung mit Neuwahl); Canossa Januar 1077; Rudolf von Rheinfelden März 1077; Bann 1080,
  Gegenpapst Clemens III. (Brixen 1080); Kaiserkrönung Ostern 1084; Tod Gregors 1085 in Salerno; Wormser Konkordat
  23.9.1122 (Heinrich V., Calixt II.; Verzicht auf Ring und Stab, Belehnung mit den Regalien durch das Zepter).
- „Grundherrschaft“, https://de.wikipedia.org/wiki/Grundherrschaft – verified, CC BY-SA 4.0: Fronhof, Salland unter
  dem Meier, Hufen gegen Zins und Naturalabgaben, Frondienste, Zehnt, Abgabe beim Erbfall; „familia“ dort nicht
  erklärt → aus der Lernliste.
- „Lehnswesen“, https://de.wikipedia.org/wiki/Lehnswesen – verified, CC BY-SA 4.0: Vasallität und Lehen, Handgang,
  Treueid, Rat und Hilfe / Schutz und Schirm, Investitur mit symbolischer Übergabe, Erblichkeit 1037.
- „Stadtluft macht frei“, https://de.wikipedia.org/wiki/Stadtluft_macht_frei – verified, CC BY-SA 4.0: Frist ein Jahr
  und ein Tag; Einschränkung durch das Statutum in favorem principum 1231/32.
- „Geschichte Münchens“, https://de.wikipedia.org/wiki/Geschichte_M%C3%BCnchens – verified, CC BY-SA 4.0: Augsburger
  Vergleich 14.6.1158 unter Barbarossa; Heinrich der Löwe zerstört die Föhringer Brücke des Freisinger Bischofs;
  Zoll, Markt- und Münzrecht; ein Drittel der Einnahmen an Freising.
- „Freiburg im Breisgau“, https://de.wikipedia.org/wiki/Freiburg_im_Breisgau – verified: Konrad von Zähringen, 1120
  Markt- und Stadtrecht. Die einzelnen Zusicherungen stehen dort nicht → aus der Lernliste, sonst „not checked“.
- „Benediktsregel“, https://de.wikipedia.org/wiki/Benediktsregel – verified: Benedikt von Nursia, Monte Cassino,
  stabilitas loci, Gehorsam, Abt. Dort nicht belegt: die Formel „ora et labora“ als Wortlaut der Regel, Cluny 910,
  Cîteaux 1098, Bettelorden → in der App als spätere Kurzformel bezeichnen; Gründungsjahre „not checked“.
- Epochen: Wikipedia „Zeitalter“ (aufgerufen über Epoche_(Geschichte)) – verified: Epochen als nachträgliche
  Betrachtungsformen, Dreiteilung eurozentrisch. Ereignisse um 1500 dort nicht → Lernliste, „not checked“.
- Ständelehre: kein Artikel geöffnet (Adresse nicht gefunden) → „not checked“; Inhalt nach der Lernliste.

### Entry draft

```yaml
title: Gesellschaft im Mittelalter
subject: geschichte
grades: [11, 12, 13]
summary: >-
  Land, Herrschaft, Kirche und Stadt im Hoch- und Spätmittelalter: kurze Erklärungen mit Schaubildern, einer
  Zeitleiste und einer Quelle. Auf jeder Seite üben die Lernenden mit Zuordnen, Ordnen und Auswählen Fachbegriffe,
  Jahreszahlen und die vier Schritte der Quelleninterpretation.
url: https://skorpi.github.io/mittelalter-gesellschaft/
strand: geschichte/mittelalter
keywords:
  - Mittelalter Oberstufe
  - Investiturstreit üben
  - Grundherrschaft Lehnswesen
  - Ständegesellschaft
  - mittelalterliche Stadt
  - Quelleninterpretation Geschichte
  - Geschichte Klasse 11 Rheinland-Pfalz
creator:
  name: skorpi
  url: https://github.com/skorpi
source: https://github.com/skorpi/mittelalter-gesellschaft
commit: fc0c8d636b5dc3265080648141b7fae0f9266979
fitness:
  account: false
  install: false
  storage: device
  thirdParty: none
  checked: false
```

- Klassenstufen 11–13 (guess): gebaut für Klasse 11, passt für die ganze Oberstufe.
- Name beim Urheber: der GitHub-Name „skorpi“ (guess), kein Klarname; die Creatorin kann ihn ändern.
- Suchwörter: die Antwort der Creatorin „passt“ auf den Vorschlag bei „Finding the app“.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live: at
      their own address, free and public, and once listed as a copy on lernapps.net. Say that the technical part
      (GitHub) comes at the end and that you do it.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and read the learning map of the subject as it says. The creator brings
      the content themselves (material, a word list, the pages): note under "Notes" which competencies of the map it
      covers. Else write the skill's assignment, with its story; the creator's yes answers the topics Content and
      Amount. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says: read the README of each archetype in question, then tell the
      creator in plain words what the chosen one can and cannot do. Write the archetype and its reason under "Key
      decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: ja (nach den Änderungen: Canossa kein Schwerpunkt; Antwortpositionen wechseln; keine Lösung in der Frage; ein Gedanke pro Merksatz; Seitenzähler über die ganze App)

### Answers


- Goal: what learners do in the app, what they learn.
  - „Dort ist eine Lernliste mit Themen und Seitenangaben, und die entsprechenden Seiten“ (Lernliste zur Kursarbeit,
    Stunden 01–08: Epochen, Grundherrschaft, Lehnswesen, Königsherrschaft, Investiturstreit, Kirche und Ständelehre,
    Stadt; dazu Fachbegriffe und die vier Schritte der Quelleninterpretation). Weg: „Dauerhafte Katalog-App“, nicht
    die Üben-App.
- Learners: subject, school year, prior knowledge.
  - „Gymnasium, Rheinland-Pfalz, Jahrgangstufe 11, erstes Halbjahr, Geschichte Grundkurs.“
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
  - „a ist am wichtigsten, b ist aber auch wichtig, nur bitte keine Tippfelder, wo Texte oder Stichpunkte verlangt
    werden, sondern z.B. nur aufgaben wie Reihenfolge der Schritte zuordnen, c ganz weglassen“ (a = Wissen und
    Fachbegriffe, b = Quelleninterpretation in vier Schritten, c = begründet urteilen). Kein Vorbild aus dem Katalog
    genannt.
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
  - „Jahreszahlen bzw. Zeitstrahl“
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
  - „nein, alle Materialien sind vollständig“ (auf: Ich schreibe alles selbst nach Lernliste und Buchseiten; weiteres
    Material?). Kein weiteres Material.
- Amount: how much content in the first version; what comes later.
  - „a“ (alle Themen der Lernliste: Epochen, Land, Herrschaft mit Investiturstreit, Kirche und Ständelehre, Stadt,
    Fachbegriffe, Quelleninterpretation; etwa 12–15 Seiten).
- Languages: German only, or German and English. Never English only.
  - „nur Deutsch“
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
  - fixed by the archetype (explainer: ruhig wie ein Arbeitsblatt, Dunkelmodus folgt dem Gerät).
- Terms: the creator's words for the main things in the app, used everywhere.
  - „alle Fachbegriffe genau so wie auf der Lernliste“
- Finding the app: what teachers and parents would search for.
  - „passt“ (zum Vorschlag: Mittelalter Oberstufe, Investiturstreit üben, Grundherrschaft Lehnswesen,
    Ständegesellschaft, mittelalterliche Stadt, Quelleninterpretation Geschichte, Geschichte Klasse 11
    Rheinland-Pfalz).

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read. After the yes you work on your own.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: ja

### Content method


#### Aufbau (Map the content)

- Strand-App `geschichte/mittelalter`; eine Kompetenz je Seite, `investiturstreit` über drei Seiten. Reihenfolge nach
  `requires`. 3 Kapitel, 14 Seiten (Seitenliste und Voraussetzungen: „Notes“ → „Strang und Kompetenzen nach
  Kapiteln“). Kapitel-Ordner `land-und-herrschaft`, `kirche`, `stadt`.
- Seite 1 ist die Sammel-Wiederholung (`recap: [geschichte/epochen, geschichte/karl-der-grosse,
  geschichte/kaiserkroenung-800, geschichte/heiliges-roemisches-reich]`, Ids nach der Karte geprüft in Code), keine
  Szene, höchstens zwei Aufgaben. `christen-im-roemischen-reich` wird auf der Seite `glaube-im-mittelalter` verlinkt.
- Abschnitts-Ids auf allen Seiten gleich: `einstieg` (Einstiegsfrage), `erklaerung` (Text + Schaubild), `quelle`
  (wo eine Quelle da ist), `zeitleiste` (wo Jahreszahlen vorkommen), `merke`, `uebung`. Titel je Seite passend
  („Ausprobieren“ nirgends, es gibt nichts zu bedienen).
- Letzter Block jeder Seite: der Absatz „Seite n von 14“ (über alle Kapitel gezählt).
- Ansprache „du“ (guess), sachlich, Oberstufe; kein durchgehender Fall, jede Seite beginnt mit einer echten Quelle,
  einer Szene oder einer Frage aus der Kursarbeit (guess).

#### Abbildungen (eigene SVG, Lizenz CC BY 4.0, gleiche Farben in der ganzen App)

- `fronhofsverband.svg` – Grundherr oben; darunter links Salland mit Fronhof, rechts Hufenland mit Hufenbauern; Pfeile
  „Frondienste“ und „Abgaben“ nach oben, „Schutz, Land“ nach unten. Lernhandlung: Die Lernenden lesen ab, wer welches
  Land bewirtschaftet, und ordnen danach Begriffe den Feldern zu. Die Aufgaben-Kopie hat leere, nummerierte Felder.
- `lehnswesen.svg` – zwei Spalten: personale Seite (Vasallität: Handgang, Treueid; Rat und Hilfe ↔ Schutz und Schirm)
  und dingliche Seite (Lehen: Land, Ämter, Rechte; Investitur); Herr oben, Vasall unten, Aftervasall darunter.
  Lernhandlung: Pflichten paarweise zuordnen, Lehen vom Eigentum unterscheiden.
- `staende.svg` – drei Felder nebeneinander (beten, kämpfen, arbeiten) mit lateinischem Namen, ein vierter grauer
  Kasten „Bürger in der Stadt?“ außerhalb. Lernhandlung: erkennen, dass das Schema die Stadtbürger nicht erfasst.
- `stadtschichtung.svg` – Stufen von oben nach unten: Patrizier, Zunfthandwerker (Mittelschicht), Unterschicht; daneben
  ein eigener Kasten „nebenständische Gruppen“; Randspalte „Bürgerrecht ja/nein“. Ohne Zahlen (die Quellen streiten
  über Anteile).
- `quelle-vier-schritte.svg` – vier Kästen in einer Spalte (formale Einordnung → inhaltliche Analyse → historischer
  Kontext → Sachurteil), je mit zwei Leitfragen. Nur auf der Quellen-Seite, nicht über der Ordnen-Aufgabe der
  Schritte (die steht in einem anderen Abschnitt und zeigt die Kästen nicht).
- Zeitleisten (`timeline`) aus `src/data/ereignisse.yaml`, nur im Abschnitt `zeitleiste`, nie im selben Abschnitt wie
  eine Aufgabe zu denselben Jahren.
- Bei 360 px: alle Schaubilder von oben nach unten aufgebaut, Text mindestens 14 px.

#### Datendateien

- `src/data/ereignisse.yaml`: ein Datensatz je Ereignis – `id`, `jahr` (Zahl), `datum` (Text, z. B. „Januar 1077“),
  `ereignis`, `kapitel`, `geprueft` (Quelle). Liest die Zeitleiste und die `generated`-Ordnen-Aufgabe.
- Fachbegriffe stehen als `definition`-Blöcke auf der Seite, auf der sie zuerst gebraucht werden; das Glossar baut
  die Laufzeit daraus. Kein Begriff doppelt definiert.

#### Quellen in der App

- Nur gemeinfreie Originaltexte (Latein) mit eigener Übersetzung (CC BY 4.0, gekennzeichnet „eigene Übersetzung“);
  Wortlaut des Originals in Code an einer offenen Quelle prüfen (Wikisource o. Ä.), sonst keine Quelle zeigen.
  Vorgesehen: Adalbero von Laon (Ständelehre, „nunc orant, alii pugnant…“), Dictatus Papae (Sätze 2, 3, 12, 27),
  Wormser Konkordat (je ein Satz). Kein Text aus dem Schulbuch, auch keine Übersetzung daraus.
- Zeilennummern: Quellen auf der Quellen-Seite mit nummerierten Zeilen, damit Fragen „In welcher Zeile …?“ möglich
  sind (Zeilenbeleg wie in der Kursarbeit).

#### Übungsmuster

| Muster | Art der Kompetenz | Form (fest / variiert) | Beispiel |
|---|---|---|---|
| M1 Begriff zuordnen | zuordnen | `matching`, 4–5 Paare Begriff ↔ Bedeutung; Begriffe der Lernliste fest, Paare je Seite | Salland ↔ „Land, das der Herr mit Frondiensten bewirtschaften lässt“ |
| M2 Schaubild beschriften | zuordnen, Strukturen | `matching`: Nummer im Schaubild ↔ Begriff; das Aufgaben-Schaubild hat nur Nummern | ① ↔ Hufenbauern |
| M3 Zeitlich ordnen | ordnen | `ordering`, 4–5 Ereignisse **ohne Jahreszahl im Text**; Laufzeit mischt | Bann – Canossa – Gegenkönig – Konkordat |
| M3g Zeitlich ordnen (neu gezogen) | ordnen | `generated`, `pick: 4, distinct: true`, `compare: order` aus `ereignisse.yaml`, Text ohne Jahre; „Neue Aufgabe“ zieht neue Ereignisse | wechselnde 4 Ereignisse der App |
| M4 Jahr zuordnen | zuordnen, Daten | `matching` Ereignis ↔ Jahr, Jahre mit typischen Nachbarn (1075/1076/1077) | Wormser Konkordat ↔ 1122 |
| M5 Erklärung wählen | erklären | `single-choice`, 4 gleich lange, gleich gebaute Optionen, jede falsche mit Grund; Position der richtigen wechselt | „Warum gründete Heinrich der Löwe einen Markt an der Isar?“ |
| M6 Fall entscheiden | anwenden | `single-choice` zu einer kurzen Szene, Optionen wie M5 | Eine Magd lebt seit 8 Monaten in der Stadt – ist sie frei? |
| M7 Aussagen prüfen | beurteilen von Fakten | `multiple-choice` 4–5 Aussagen, 1–3 richtig, Grund je Aussage; höchstens eine je Seite | Merkmale der Bettelorden |
| M8 Quellenschritt | Quelle erschließen | `ordering` der vier Schritte; `matching` Leitfrage ↔ Schritt; `single-choice` „In welcher Zeile …?“ mit Zeilennummern; `single-choice` Verfasser/Standpunkt/Adressat | Zeile mit dem Anspruch, Kaiser abzusetzen |

- Je Kompetenz: `staendegesellschaft` M2, M1, M5, M8 (Zeile); `grundherrschaft` M2, M1, M5, M6; `lehnswesen` M2, M1,
  M6, M5; `koenigserhebung` M6, M1, M5, M7; `glaube-im-mittelalter` M1, M5, M6, M7; `kloster` M1, M4, M5, M7;
  `investiturstreit` 1: M1, M5, M8 (Zeile), M6; 2: M3, M4, M3g, M5; 3: M8 (alle vier Formen), M1;
  `stadtgruendung` M4, M5, M1, M6; `stadtluft-macht-frei` M6 (zwei Fälle), M5, M1; `stadtgesellschaft` M2, M1, M5,
  M6; `selbstverwaltung-der-stadt` M1, M5, M6, M7. Wiederholung: zwei Aufgaben (M5 zu den Kriterien, M3 Epochen).
- Damit auf keiner Seite drei Viertel Auswahl-Aufgaben: jede Seite hat mindestens zwei `matching`/`ordering`.
- Erfolg: Bei `matching` und `ordering` ist nur eine Lösung richtig; bei `single-choice` ist genau eine Option
  vertretbar (sonst M7). Jede Aufgabe hat `examples` (richtig / typisch falsch) für den Build.
- Kein eigener Vue-Baustein: alle Muster gehen mit eingebauten Blöcken (`prefer-built-in-block`).

#### Seiten: Einstieg · Wechsel · Ergebnis · Fall

1. Wiederholung Epochen: Einstieg „War 1492 für die Menschen in China eine Zeitwende?“ · lesen → Zeitleiste ansehen →
   zwei Aufgaben · Ergebnis: eine Epochengrenze mit vier Kriterien prüfen · Fall: Buchdruck, Amerika, Reformation.
2. Ständelehre: Einstieg „Wer fehlt in diesem Bild der Gesellschaft?“ · Quelle (Adalbero) → Schaubild → zuordnen →
   Zeile finden · Ergebnis: Ständeschema samt Rechtfertigung erklären · Fall: Adalbero von Laon um 1020.
3. Grundherrschaft: Einstieg „Wem gehört das Feld, das der Bauer pflügt?“ · Schaubild → beschriften → Fall · Ergebnis:
   Fronhofsverband selbst beschriftet · Fall: ein Fronhof mit Salland und Hufen.
4. Lehnswesen: Einstieg „Was bekommt ein Ritter, der einem Herrn dient?“ · Schaubild → Pflichten paaren → Fall
   (Lehen fällt zurück) · Ergebnis: Unterschied Grundherrschaft ↔ Lehnswesen benennen · Fall: eine Belehnung mit
   Handgang und Eid.
5. Königsherrschaft ohne Staat: Einstieg „Wo war die Hauptstadt des Reiches?“ · vier Merkmale → Szenen zuordnen ·
   Ergebnis: vier Merkmale an Beispielen erkennen; Rückblick auf Kapitel 1 · Fall: ein Hoftag.
6. Kirche und Weltdeutung: Einstieg „Wer erklärte im Mittelalter, warum es Hunger und Krieg gibt?“ · lesen → zuordnen
   → Fall · Ergebnis: Kirche als Deutungsmacht erklären · Fall: Predigt nach einer Missernte.
7. Klöster und Orden: Einstieg „Was hat ein Kloster mit einem Bauernhof gemeinsam?“ · Text → Orden zuordnen → Jahre
   zuordnen · Ergebnis: vier Ordensformen unterscheiden · Fall: ein Tag im Kloster nach der Benediktsregel.
8. Investiturstreit 1: Einstieg „Wer soll einen Bischof einsetzen – König oder Papst?“ · Positionen lesen →
   Quellensatz → zuordnen · Ergebnis: Streitfrage und beide Positionen erklären · Fall: Dictatus Papae 1075.
9. Investiturstreit 2: Einstieg „Ordne drei Ereignisse, ohne nachzusehen“ · Zeitleiste ansehen (eigener Abschnitt) →
   ordnen → Jahre zuordnen → neu gezogen ordnen · Ergebnis: Stationen 1075–1122 sicher in Reihenfolge; Zeitleiste
   aller Jahre · Fall: die Stationen des Konflikts.
10. Investiturstreit 3 – Quelleninterpretation: Einstieg „Mit welchem Schritt fängst du an?“ · vier Schritte
    ansehen → an der Quelle je Schritt eine Aufgabe → Schritte ordnen · Ergebnis: eine Quelle in vier Schritten
    erschlossen; Rückblick auf Kapitel 2 · Fall: Dictatus Papae mit Zeilennummern.
11. Stadtgründung: Einstieg „Warum zerstört ein Herzog eine Brücke?“ · Fall München → Freiburg → Jahre zuordnen ·
    Ergebnis: Gründungsmotive des Stadtherrn erklären · Fall: München 1158, Freiburg 1120.
12. Stadtluft macht frei: Einstieg „Ab wann ist ein entlaufener Höriger frei?“ · Rechtssatz → zwei Fälle → zuordnen ·
    Ergebnis: Fälle nach „Jahr und Tag“ entscheiden · Fall: eine Magd und ein Knecht in der Stadt.
13. Soziale Schichtung: Einstieg „Waren alle Stadtbewohner Bürger?“ · Schaubild → beschriften → Fall · Ergebnis:
    Schichtung samt Bürgerrecht darstellen · Fall: Einwohner einer Reichsstadt um 1400.
14. Selbstverwaltung: Einstieg „Wer regierte eine Stadt ohne König?“ · Text → zuordnen → Aussagen prüfen · Ergebnis:
    Rat, Reichsstadt, Stadtrepublik unterscheiden; Rückblick auf die ganze App und Hinweis auf die Selbsteinschätzung ·
    Fall: ein Ratsbeschluss.

- Wiederholung mit Absicht: Jahreszahlen kommen auf ihrer Seite und in der neu gezogenen Ordnen-Aufgabe (Seite 9)
  vor; Begriffe in Text, Schaubild und Zuordnung – jeweils anders, nie wortgleich.

#### Wie ein späteres Kapitel dazukommt

- Kompetenz aus dem Strang `mittelalter` wählen, Ordner anlegen, Seiten nach demselben Abschnitts-Schema; Ereignisse
  in `ereignisse.yaml` ergänzen; die Zeile „Seite n von N“ auf allen Seiten neu nummerieren; Regeln der Creatorin
  (Antwortpositionen, keine Lösung in der Frage, ein Gedanke pro Merksatz) gelten weiter.

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
- What you cannot decide: choose, write it under "Key decisions" with "(guess)", go on.
- The creator asks for a change: say your reading in one sentence first, then change every place it holds for
  (`feedback-applied-everywhere`).
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-explainer`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool:
      `.agents/skills/lernapps-explainer/references/blocks.md` and
      `.agents/skills/lernapps-explainer/references/exercises.md`. A foreign language: also
      `references/language-tasks.md` in the same folder. A component in the plan: also `references/components.md`.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Musterseite 3 Grundherrschaft (Kapitel land-und-herrschaft): Schaubild fronhofsverband.svg (Erklär- und Aufgabenfassung), Begriffe Grundherrschaft, Hörigkeit, familia als definition, vier Aufgaben (M2, M1, M5, M6) mit wechselnden Antwortpositionen, Merke, Zeile 'Seite 3 von 14'. Zeigt: wie jede Seite aussieht.
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] **Checkpoint:** the pattern page. Load skill `lernapps-learner-check` and do its learner check on the page. Fix
      what it finds. Then show the creator the page and ask whether the others may follow it. Stop and wait. A
      change: change the pattern first.
      Creator: ja
- [x] Seiten 1-2: Sammel-Wiederholung Epochen (recap, zwei Aufgaben) und Ständelehre mit staende.svg und geprüfter Adalbero-Quelle (Latein + eigene Übersetzung, Zeilennummern). Zeigt: Einstieg in die App.
- [x] Seiten 4-5: Lehnswesen mit lehnswesen.svg und Königsherrschaft ohne Staat; Selbsteinschätzung Kapitel 1. Zeigt: Kapitel 1 komplett.
- [x] Datendatei src/data/ereignisse.yaml mit allen geprüften Jahreszahlen; Seiten 6-7: Kirche und Weltdeutung, Klöster und Orden. Zeigt: Zeitdaten an einer Stelle.
- [x] Seiten 8-10: Investiturstreit (Streitfrage; Stationen mit Zeitleiste und neu gezogener Ordnen-Aufgabe; Quelleninterpretation Dictatus Papae mit quelle-vier-schritte.svg); Selbsteinschätzung Kapitel 2. Zeigt: Kapitel 2 komplett.
- [x] Seiten 11-14: Stadtgründung, Stadtluft macht frei, soziale Schichtung mit stadtschichtung.svg, Selbstverwaltung; Selbsteinschätzung Kapitel 3 und der ganzen App. Zeigt: Kapitel 3 komplett.
- [x] Durchsicht aller Seiten nach den Regeln der Creatorin: Antwortpositionen zählen, keine Lösung in Fragen, ein Gedanke pro Merksatz, Zeilen 'Seite n von 14' stimmen; Vorschläge an lernapps/apps (Kompetenz Königsherrschaft ohne Staat) und lernapps/app-templates (sichtbarer Seitenzähler) als Text für die Creatorin.
<!-- tasks: pages (6 added): the other pages or screens, after the pattern -->
- [x] Update the content guide so that it describes the app as built (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [x] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds and write under "Notes" what you
      fixed.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [x] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [x] Load skill `lernapps-github`. Set up the repository and Pages as it says. Ask for the repository's name and
      every click only the creator can make, in one message.
- [x] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [x] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
      Creator: ja
- [x] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says: `work` into `main` as one squash commit,
      the run of `Pages` watched to its end.
- [x] Open the address the job `deploy` printed and confirm that the app shows. Never use a derived address.
- [x] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [x] Fill the retrospective.
- [x] Commit this plan on `main` and push it: the listing check and the review read it there.
- [x] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
      Creator: den Katalog machen wir später (zuerst die Ergänzung Jahreszahlen: A und B, C weg, das Buch bei den Lehen)
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

### Phases reached

Commit; Checkpoints bestätigt: Recherche, Plan, Musterseite, Veröffentlichen. Die App ist online. Den
Katalog-Eintrag hat die Creatorin zurückgestellt: Sie will zuerst eine Ergänzung zu den Jahreszahlen (nächster Plan).

### Creator turns after the plan

10 Nachrichten nach der Bestätigung des Plans: Musterseite bestätigt; Name des Repositorys; GitHub-Konto bestätigt;
Repository angelegt (die Sitzung durfte keins anlegen); Zugriff der Claude-App freigegeben (Push wurde abgelehnt);
Hinweis, dass Pages schon eingestellt war; Freigabe zum Veröffentlichen; Frage nach dem Stand; Wunsch nach einer
Ergänzung zu den Jahreszahlen. Über dem Ziel von 3, vor allem wegen der Einrichtung auf GitHub.

### Where I had to guess

- Lernkarte von lernapps.net aus der Shell nicht erreichbar: Ids aus `map/geschichte.yaml` in `lernapps/apps`
  gelesen; `competencies-on-map` blieb ein Hinweis.
- „Königsherrschaft ohne Staat“ ohne eigene Kompetenz: an `koenigserhebung` gehängt.
- Sichtbarer Seitenzähler fehlt im Explainer: als Textzeile „Seite n von 14“ von Hand.
- Antwort-Reihenfolge: Die Laufzeit mischt Auswahl-Optionen nicht; Positionen von Hand verteilt und gezählt.
- Wortlaut Adalberos nicht prüfbar: nur in eigenen Worten.
- Datendatei `investiturstreit.yaml`, weil Zeitleisten-Daten keine Zusatzfelder erlauben.
- Ansprache „du“, Klassenstufen 11–13 und Urheber-Name „skorpi“ im Eintrag.
- Selbsteinschätzung schon in Code statt in Commit.
- Unteragenten nicht eingesetzt (Lernenden-Check selbst gemacht), weil die Sitzung sie nur auf Wunsch erlaubt.
