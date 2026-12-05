---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks. Never change a key or a value by hand.
# Archetype, as in the app's first plan. Allowed values: explainer, interactive, quiz.
archetype: explainer
# Current phase. Allowed values: explore, plan, code, commit.
phase: commit
# prePushFailures: failed pre-push runs of this increment, written by the hook.
prePushFailures: 0
# failedChecks: failed rules and runs, written by lernapps check and the hooks.
failedChecks: {}
---

# Increment: jahreszahlen

<!--
For you, the assistant. One increment of a published app: new competencies, chapters, pages, rounds, questions, or a
correction. The process is in AGENTS.md; this plan holds the method.
- `npx --no -- lernapps plan next` prints the task to do now, `plan done` ticks it and prints the next one.
- You write only below Goal, Key decisions, Notes, Answers, Content method and Retrospective, in the creator's
  language. Delete the comment of a section once the section is filled.
- The first version's decisions stand: archetype, content method, content guide. Never change an earlier plan.
- Work on the branch `increment/<NN>-<short name>`. Until Commit everything is local: push nothing.
-->

*Started 2026-12-05. Explore, Plan, Code, Commit.*

## Goal

Die Lernenden können alle relevanten Jahreszahlen der Lernliste und der Buchseiten auswendig: Die App zeigt ein
Ereignis, sie tippen das Jahr ein – wie beim Vokabellernen, auf jeder Seite und auf einer eigenen Trainingsseite.

## Key decisions

- Tippfelder nur für Jahreszahlen: Wunsch der Creatorin („Dafür dürfen dann doch auch Tippfelder benutzt werden“).
- Umfang A + B, C weg: Antwort der Creatorin.
- Erblichkeit der Lehen nach dem Schulbuch (12. Jahrhundert) statt 1037: Antwort der Creatorin.
- Katalog-Eintrag erst nach dieser Ergänzung: Antwort der Creatorin.
- `scope` bleibt wie in der ersten Version; die Seiten-Scopes nennen die neuen Jahreszahlen (Seite 4: 12. Jahrhundert,
  Seite 10: Unam Sanctam 1302).
- Seiten mit nur einem oder zwei Jahren (2, 4, 8, 10, 11, 12): feste Tipp-Aufgaben (`number`) statt `generated`, weil
  die Prüfung verlangt, dass ein Filter mindestens jeden zehnten Zug trifft (1–2 von 25 Ereignissen reichen nicht). (guess)
- Ungefähre Daten: Es zählt die runde Zahl („um 1450“ → 1450); Jahrhunderte als Zahl („13“); 1231/32 → 1231. (guess)

## Notes

### Keine neuen Kompetenzen

- Die Jahreszahlen gehören zu den Kompetenzen, die die App schon übt: `epochen` (Wiederholung), `staendegesellschaft`,
  `lehnswesen`, `kloster`, `investiturstreit`, `stadtgruendung`, `stadtluft-macht-frei`, dazu die Wiederholung von
  `kaiserkroenung-800` und `heiliges-roemisches-reich`.

### Die Jahreszahlen (A + B)

| Seite | Ereignis | Antwort | Quelle |
|---|---|---|---|
| 1 Wiederholung | Kaiserkrönung Karls des Großen | 800 | Wikipedia „Heiliges Römisches Reich“ |
| 1 Wiederholung | Kaiserkrönung Ottos I. | 962 | Wikipedia „Heiliges Römisches Reich“ |
| 1 Wiederholung | Buchdruck mit beweglichen Lettern (um) | 1450 | Buch S. 68 f. |
| 1 Wiederholung | Kolumbus landet in Amerika | 1492 | Buch S. 68 f. |
| 1 Wiederholung | Beginn der Reformation | 1517 | Buch S. 68 f. |
| 2 Ständelehre | Adalbero von Laon beschreibt die drei Stände (um) | 1020 | Buch S. 82 (M8a „um 1020“) |
| 4 Lehnswesen | Vasallen setzen die Erblichkeit der Lehen durch (Jahrhundert) | 12 | Buch S. 72 |
| 7 Klöster | Benediktsregel (um) | 540 | Wikipedia „Benediktsregel“ |
| 7 Klöster | Gründung der Abtei Cluny | 910 | Wikipedia „Abtei Cluny“, Buch S. 89 |
| 7 Klöster | Gründung von Cîteaux | 1098 | Wikipedia „Zisterzienser“ (Buch: „um 1100“) |
| 7 Klöster | Entstehung der Bettelorden (Jahrhundert) | 13 | Wikipedia „Bettelorden“, Buch S. 79 |
| 8 Investiturstreit | Dictatus Papae | 1075 | Lernliste |
| 9 Stationen | Lossagung in Worms; Absetzung und Kirchenbann; Fürsten drohen in Tribur | 1076 | Lernliste, Wikipedia |
| 9 Stationen | Canossa; Gegenkönig Rudolf | 1077 | Lernliste |
| 9 Stationen | Gegenpapst Clemens III. | 1080 | Lernliste |
| 9 Stationen | Kaiserkrönung Heinrichs IV. | 1084 | Lernliste |
| 9 Stationen | Tod Gregors VII. | 1085 | Wikipedia, Buch S. 91 |
| 9 Stationen | Wormser Konkordat | 1122 | Lernliste |
| 10 Quelle | Bulle „Unam Sanctam“ Bonifaz' VIII. | 1302 | Buch S. 90, 93 |
| 11 Stadtgründung | Freiburg im Breisgau | 1120 | Lernliste |
| 11 Stadtgründung | München | 1158 | Lernliste, Wikipedia |
| 12 Stadtluft | Gesetz zugunsten der Fürsten schränkt die Regel ein (1231/32) | 1231 | Wikipedia „Stadtluft macht frei“ |

- Neu im Text: 1302 „Unam Sanctam“ (Seite 10, kurzer Ausblick), Erblichkeit im 12. Jahrhundert (Seite 4, statt 1037).
  Alle anderen Jahre stehen schon in der App.
- Ungeprüft: keine. Widerspruch Cîteaux: Buch „um 1100“, Wikipedia 1098 – die App nennt 1098 und im Text „um 1100“
  nicht; beides ist mit der runden Angabe vereinbar.

### Didaktik

- Wie Vokabeln: Ereignis vorgeben, Jahr eintippen, sofort Rückmeldung, „Neue Aufgabe“ zieht ein anderes Ereignis.
- Auf Seiten mit eigenen Jahreszahlen: eine Tipp-Aufgabe nur mit den Jahren dieser Seite (ersetzt die Zuordnungen mit
  Jahren zur Auswahl auf den Seiten 7, 9, 11).
- Auf Seiten ohne eigene Jahreszahlen: eine Tipp-Aufgabe „Jahreszahlen wiederholen“ mit allen Jahren der Seiten davor.
- Neue Seite am Ende: „Jahreszahlen-Training“ mit allen Jahren gemischt.
- Typische Fehler im Feedback: Nachbarjahre beim Investiturstreit (1075/1076/1077), Freiburg ↔ München vertauscht.

### Neue Art von Inhalt

- Tipp-Aufgabe für Jahreszahlen: `generated` mit `pick: 1` aus einer neuen Datendatei `src/data/jahreszahlen.yaml`
  (Felder `frage`, `antwort` als Zahl, `seite` als Zahl 1–14), `where` filtert nach Seite, `compare: number` mit
  `format: integer`. Eingebaut, kein eigener Baustein.
- Trainingsseite: ein neues, viertes Kapitel „Jahreszahlen“ mit einer Seite, die alle Kompetenzen mit Jahreszahlen
  nennt. Die Prüfung meldet dafür den Hinweis `one-competency-per-page` (kein Fehler). (guess)
- Der Seitenzähler wird „Seite n von 15“ auf allen Seiten.

### Rückmeldung der Creatorin zur Vorschau

- Die Aufgabe zu 1231/32 nannte die Jahreszahl in der Frage. Auf allen Seiten geprüft und geändert: Fragen, Tipps,
  `info`-Texte und Fehlermeldungen nennen keine abgefragte Jahreszahl mehr und verraten sie auch nicht indirekt
  („um 1125“, „Mitte des 12. Jahrhunderts“, „ein Jahr später/früher“, „1158 ist München“). Regel im Leitfaden.

### Umfang

- Drin: die 22 Ereignisse oben (A + B). Draußen: Gruppe C (Avignon, Schisma, Konstanz, 1338, 1452, 1530, 1789, 1368,
  Lebensdaten).


### Entry draft

```yaml
title: Gesellschaft im Mittelalter
subject: geschichte
grades: [11, 12, 13]
summary: >-
  Land, Herrschaft, Kirche und Stadt im Hoch- und Spätmittelalter: kurze Erklärungen mit Schaubildern, einer
  Zeitleiste und einer Quelle. Auf jeder Seite üben die Lernenden Fachbegriffe, Strukturen und die vier Schritte der
  Quelleninterpretation; alle wichtigen Jahreszahlen tippen sie ein wie Vokabeln.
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
  - Jahreszahlen Mittelalter
creator:
  name: skorpi
  url: https://github.com/skorpi
source: https://github.com/skorpi/mittelalter-gesellschaft
commit: 7d59e902d01e5947ade1e53f0b97ea8ff4a0590c
fitness:
  account: false
  install: false
  storage: device
  thirdParty: none
  checked: false
```

- Erster Eintrag (aus Plan 01 zurückgestellt), jetzt mit Jahreszahlen in `summary` und `keywords`.
- Lokaler Listing-Check: Die App ist aus dieser Umgebung nicht erreichbar (Proxy); die Prüfung läuft im Pull Request.

## Explore


### Tasks

- [x] Read the README of the archetype's template (its path is in skill `lernapps-app`): what the app can do now.
      Tell the creator what is new, if it matters for this increment.
- [x] Load the content guide `.agents/skills/app-content/SKILL.md` and read the earlier plans in `.vibe/plans/`: what
      the app teaches, how its content is made, what is open.
- [x] Interview, one topic per question, the creator's words under "Answers": which competencies, chapters or rounds,
      for which school years; hurdles and examples; the amount; any change of look and feel or of terms. No answer:
      ask once more, then write your assumption with "(guess)".
- [x] Load skill `lernapps-content-research`. Research what the content guide does not cover. Write under "Notes":
      the new competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" the didactic approach per competency and the scope (in, out, data range).
- [x] The increment needs a kind of content the guide does not cover (a new page structure, screen, component or kind
      of exercise): load skills `lernapps-explainer-design` and `lernapps-exercise-patterns`. Else skip this task.
- [x] **Checkpoint:** research. Show in plain words: the new competencies by chapter, the didactic approach, the
      scope, every "(guess)", the sources and what is unchecked. Stop and wait. Changes: change them, then ask again.
      Creator: Ja

### Answers

- „die Jahreszahlen sind nicht alle dabei. Es müssen wirklich alle relevanten Jahreszahlen vorkommen. Auch in den
  Aufgaben? Auch in den Aufgaben, Punkt.“
- „die Jahreszahlen müssen geübt werden können wie Vokabeln. Das heißt, sie dürfen nicht Teil der Vorgabe sein, sondern
  sie müssen aktiv eingetragen werden können. Dafür dürfen dann doch auch Tippfelder benutzt werden. Die Jahreszahlen
  muss ich auswendig können.“
- „Genauso wie vorgeschlagen. Also A und B, C weg, das Buch bei den Lehen und den Katalog machen wir später.“
- Klassenstufen, Look, Begriffe: unverändert (erste Version).

## Plan

<!--
- Map the new content onto the app with the guide's patterns. The creator confirms the plan in one read.
- After the yes you work on your own.
-->

### Tasks

- [x] Load skill `lernapps-content-growth`. Add the tasks of Code as slices, one per competency, in the guide's
      order, one call each: `npx --no -- lernapps plan add --at slices "<task>"`. Say in each which sub-agent may
      write it in parallel, if any.
- [x] Write "Content method": the guide's patterns, figures and components per slice. Anything new: map it as skill
      `lernapps-explainer-design` says, and say why the guide's patterns do not fit.
- [x] Draw a sketch of each new component or interactive exercise, in `.vibe/sketches/`.
- [x] Show the creator, short: goal, new competencies by chapter, slices; in plain words what learners see and do and
      what is new. At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Ja

### Content method

- Neues Muster M9 „Jahreszahl eintippen“: `generated`, `given: e: { pick: 1, from: { data: jahreszahlen } }`,
  `where` nach `e.seite`, Aufgabe `{{e.frage}}`, `answer: { value: "e.antwort", compare: { number: { format: integer } } }`,
  Hinweis „Denk an die Ereignisse dieser Seite“; Lösungsweg nennt das Ereignis mit Jahr. Warum neu: M4 gibt die Jahre
  zur Auswahl vor – die Creatorin will sie aktiv eintragen (Vokabel-Lernen). M4 entfällt in der App.
- M9a Seiten mit eigenen Jahren (1, 2, 4, 7, 8, 9, 10, 11, 12): `where: e.seite == n`; ersetzt M4 auf den Seiten 7, 9, 11.
- M9b Seiten ohne eigene Jahre (3, 5, 6, 13, 14): `where: e.seite < n`, Titel „Jahreszahlen wiederholen“.
- Trainingsseite (Seite 15, Kapitel `jahreszahlen`, Seite `training`): Einleitung, die Tabelle aller Ereignisse in
  einem eigenen, zugeklappten Abschnitt „Zum Nachschlagen“ (nicht über den Aufgaben), drei M9-Aufgaben: Kapitel 1,
  Kapitel 2, Kapitel 3, dazu eine M9 mit allen. Kompetenzen der Seite: alle mit Jahreszahlen (Hinweis
  `one-competency-per-page`).
- Keine neuen Abbildungen. Datendatei `jahreszahlen.yaml` neu; `investiturstreit.yaml` bleibt für die Zeitleiste
  (gleiche Jahre an zwei Stellen: im Leitfaden vermerkt).
- Voraussetzungen unverändert; die Trainingsseite setzt alle Seiten davor voraus.

## Code

<!--
- Build locally on the branch, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
- What you cannot decide: choose, write it under "Key decisions" with "(guess)", go on.
- The creator asks for a change: say your reading in one sentence first.
-->

### Tasks

- [x] `git switch -c increment/<NN>-<short name>` from `main`. Commit this plan on it.
- [x] Load skill `lernapps-cli`. Update the app as its section "Update" says. Commit the update alone and fix its
      findings before any content. The update replaces the `lernapps-*` skills: read again those you use.
- [x] Load skill `lernapps-explainer` and the content guide.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool:
      `.agents/skills/lernapps-explainer/references/blocks.md` and
      `.agents/skills/lernapps-explainer/references/exercises.md`. A foreign language: also
      `references/language-tasks.md` in the same folder. A component in the plan: also `references/components.md`.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Datendatei src/data/jahreszahlen.yaml (22 Ereignisse, Felder frage, antwort, seite) und Musterseite Stationen: Zuordnung der Jahre durch die Tipp-Aufgabe ersetzen. Kein Unteragent.
- [x] Kapitel 1: Wiederholung, Ständelehre, Lehnswesen (12. Jahrhundert statt 1037) mit Tipp-Aufgabe ihrer Jahre; Grundherrschaft und Königsherrschaft mit Wiederholungs-Aufgabe. Kein Unteragent.
- [x] Kapitel 2: Weltdeutung (Wiederholung), Klöster (Tipp statt Zuordnung), Investiturstreit, Quelle (Ausblick Unam Sanctam 1302) mit Tipp-Aufgaben. Kein Unteragent.
- [x] Kapitel 3: Stadtgründung (Tipp statt Zuordnung), Stadtluft (1231), Schichtung und Selbstverwaltung (Wiederholung). Kein Unteragent.
- [x] Kapitel 4 Jahreszahlen-Training: neue Seite mit allen 22 Ereignissen; Zähler auf allen Seiten 'Seite n von 15'. Kein Unteragent.
<!-- tasks: slices (5 added): one per competency, as written in Plan -->
- [x] **Checkpoint:** the pattern page, after the first slice. A slice in a pattern the app already has: show it to
      the creator and go on. A new pattern: load skill `lernapps-learner-check`, do its learner check, fix what it
      finds, then ask the creator whether the others may follow it, and wait.
      Creator: Ja
- [x] Update the content guide so that it describes the app as it is now (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every changed screen, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.

## Commit

<!--
- Publish with the creator's yes. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
-->

### Tasks

- [x] If pages or exercises changed, load skill `lernapps-explainer-self-assessment` and update the self-assessment
      as it says. Commit.
- [x] Load skill `lernapps-github`. Push the branch, open the preview pull request and see its checks to green, as it
      says.
- [x] **Checkpoint:** publish. Show what the increment adds and the preview link. Ask whether it may go online. Stop
      and wait for the yes.
      Creator: Ja, online
- [x] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says: the pull request squash-merged into
      `main`, the run of `Pages` watched to its end.
- [x] Open the address the job `deploy` printed and confirm the new content. Never use a derived address.
- [x] (skipped: Die App ist noch nicht gelistet; der erste Eintrag folgt als eigene Aufgabe.) The app is listed and its entry changes (school years, summary): load skill `lernapps-listing` and write the
      changed entry. Else skip this task.
- [x] Fill the retrospective.
- [ ] Erster Katalog-Eintrag (zurückgestellt aus Plan 01): Eintrag schreiben, mit dem Listing-Check von lernapps/apps prüfen, Fork der Creatorin, Pull Request bis 'bestanden'.
- [ ] Commit this plan on `main` and push it. A push of only `.vibe/` publishes nothing.
- [ ] The entry changed: open the pull request to the catalog as skill `lernapps-listing` says, without asking first,
      and see it to "bestanden". Else skip this task: `npx --no -- lernapps plan skip "entry unchanged"`.
- [ ] **Checkpoint:** list. Tell the creator the result: the pull request and its result, or, when the entry did not
      change, that the catalog takes over the app by itself. Tick it with their reply.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

## Retrospective

### Phases reached

Commit; Checkpoints bestätigt: Recherche, Plan, Musterseite, Veröffentlichen. Die Ergänzung ist online. Der erste
Katalog-Eintrag folgt (aus Plan 01 zurückgestellt).

### Creator turns after the plan

3 Nachrichten nach der Bestätigung des Plans: Musterseite bestätigt; Rückmeldung zur Vorschau (eine Frage nannte die
Jahreszahl, dazu der Auftrag, alle Aufgaben darauf zu prüfen); Freigabe zum Veröffentlichen.

### Where I had to guess

- Ungefähre Daten: runde Zahl („um 1450“ → 1450), Jahrhunderte als Zahl, bei 1231/32 das erste Jahr.
- Feste Tipp-Aufgaben (`number`) auf Seiten mit nur 1–2 Jahren, weil ein Filter jeden zehnten Zug treffen muss.
- Trainingsseite als eigenes Kapitel mit mehreren Kompetenzen (Hinweis `one-competency-per-page`).
- Keine Nachschlage-Tabelle auf der Trainingsseite (es gibt keinen zugeklappten Block; die Lösungen stünden sonst
  über den Aufgaben).
- Fehler: Einmal verrieten Frage, Tipps und Rückmeldungen Jahreszahlen; die Creatorin fand es in der Vorschau. Jetzt
  Regel im Leitfaden.
- Ein Commit lief durch, obwohl der Build fehlschlug (doppelte Übung in der Selbsteinschätzung); sofort korrigiert.
