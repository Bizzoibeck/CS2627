# AGENTS.md

Anweisungen für KI-Agenten (Claude Code, Codex, Cursor, …) in diesem Repo.

## Zweck

Materialsammlung für Module des WS 2026/27 an der Uni Bonn (Informatik 4). Die Module stehen in `courses.conf`:

| Ordner | Modul | Kursseite | Anki-Deck | Lösungsordner |
|---|---|---|---|---|
| `sysprog/` | Systemnahe Programmierung (BA-INF 034/129) | [Vorlesung](https://www.net.cs.uni-bonn.de/de/ag/ks/lehre/ws-202627/sysprog), [Kursmaterial](https://www.net.cs.uni-bonn.de/de/ag/ks/lehre/kursmaterial/ws-202627/sysprog) | `Sysprog` | ja |
| `kivs/` | Kommunikation in verteilten Systemen (BA-INF 101) | [Vorlesung](https://www.net.cs.uni-bonn.de/de/ag/ks/lehre/ws-202627/kivs), [Kursmaterial](https://www.net.cs.uni-bonn.de/de/ag/ks/lehre/kursmaterial/ws-202627/kivs) | `KIVS` | nein (Bearbeitung in separaten GitLab-Repos) |

Die wichtigsten Kursinfos (Termine, Fristen, Bewertung, Klausur) stehen in `<modul>/README.md`.

## Struktur

| Pfad | Inhalt |
|---|---|
| `courses.conf` | Ein Modul pro Zeile: `ordner\|kursmaterial-url\|anki-deck\|lösungsordner (ja/nein)` |
| `<modul>/Folien/` | Vorlesungsfolien |
| `<modul>/Übungszettel/` | Übungsblätter |
| `<modul>/Altklausuren/` | Altklausuren (bei SysProg zusätzlich die Signaturenliste) |
| `<modul>/Material/` | Zusatzmaterial |
| `<modul>/lösungen/übungszettel_NN/` | Eigene Bearbeitung der Übungsblätter (nur Module mit Lösungsordner = ja). In `vorgabe/` liegen die in das PDF eingebetteten Dateien |
| `<modul>/anki/LOG.md` | Protokoll, für welche Vorlesungen bereits Anki-Karten ergänzt wurden |
| `scripts/sync.sh` | Lädt neue oder geänderte Dateien aller Module (oder `sync.sh <ordner>`) von den Kursmaterial-Seiten (Dateien hinter Sciebo-Links) und sortiert sie nach der Abschnittsüberschrift der Seite ein (Folien, Übungen, Klausuren, sonst `Material/`). Legt bei Bedarf Lösungsordner an |
| `scripts/check-sync.sh` | Führt `sync.sh` aus, wenn der letzte erfolgreiche Abgleich (`.last_sync`) mindestens 3 Tage zurückliegt |
| `.claude/settings.json` | Claude-Code-Hook: ruft `check-sync.sh` bei jeder neuen Nutzeranfrage auf |

Die Skripte laufen unter macOS und Linux (bash und curl).

## Pflichten des Agenten

1. **Neue Materialien prüfen:** Zu Beginn jeder neuen Anfrage `./scripts/check-sync.sh` ausführen, sofern das nicht bereits ein Hook erledigt hat (in Claude Code passiert das automatisch). Das Skript tut nichts, wenn der letzte erfolgreiche Abgleich weniger als 3 Tage zurückliegt. Schlägt ein Abgleich fehl, wird es bei der nächsten Anfrage erneut versucht.
2. **Termine aktuell halten:** Wochenplan, „Nächste Abgaben“ und Klausurtabelle in der Root-`README.md` sowie die Modul-READMEs pflegen. Offizielle Klausurtermine stehen unter <https://bamainfo.informatik.uni-bonn.de/public/pa/20262-pruefungen.html> (wird auf der Prüfungsamt-Seite eingebettet).
3. **Neue Dateien melden:** Zeilen mit `NEU/AKTUALISIERT:` und `NEUER LÖSUNGSORDNER:` dem Nutzer mitteilen. Die neuen PDFs lesen (z. B. mit `pdftotext`) und die `README.md` des Moduls aktualisieren: Termine, Abgabefristen, Inhalte, Tabelle „Termine & Fristen“.
4. **ToDo-Liste:** Oben in der Root-`README.md` steht die ToDo-Liste des Nutzers (`- [ ]`). Punkte nur auf seinen Wunsch ergänzen oder abhaken (`- [x]`) bzw. entfernen.
5. **Vor der Klausur nachholen:** Die gleichnamige Liste in der Root-`README.md` sammelt Liegengebliebenes. Wenn der Nutzer mit der Klausurvorbereitung beginnt, nach Lernplänen fragt oder eine Klausur weniger als 4 Wochen entfernt ist, ihn **aktiv an offene Punkte dieser Liste erinnern**.
6. **Committen:** Neue Materialien und README-Änderungen nur auf Wunsch des Nutzers committen.

## Arbeitsweise mit dem Nutzer

Der Nutzer muss immer genau wissen, was er abgibt, und will selbst auf die Lösungen kommen.

- **Nur Dateien ändern, die der Nutzer ausdrücklich nennt.** Jede andere Änderung, auch eine kleine oder offensichtlich hilfreiche, erst vorschlagen und **vorher fragen**. Das gilt besonders in Abgabeordnern (`kivs/abgabe/`, `sysprog/lösungen/`).
- **Formale Fehler immer direkt melden:** Abgabeformat, Branch, PDF bzw. Export, `run.sh`/`Makefile`, Ordnerstruktur, kaputte Formatierung, Tippfehler.
- **Inhaltliche Fehler** in Übungslösungen (falsche Formel, falsches Ergebnis, Logikfehler) **nur ansprechen, wenn der Nutzer abgeben will** oder um einen Check bittet. Auch dann nur sagen, **dass und wo** etwas falsch ist, **keine Lösung verraten**, außer der Nutzer fragt ausdrücklich danach.
- **Kleine Anfragen klein halten:** Genau das Gefragte tun und kurz antworten, ohne Umbauten, Extra-Abschnitte oder Tutorials.

## Zugangsdaten

- **Die Kursmaterial-Seiten sind nur aus dem Informatik-Netz bzw. per VPN erreichbar** (seit dem Umzug auf `www.net.cs.uni-bonn.de` im November 2026; die alten Seiten unter `net-old.cs.uni-bonn.de` werden nicht mehr aktualisiert). Schlägt ein Abgleich mit „Kursseite nicht erreichbar“ fehl, dem Nutzer **sofort und direkt sagen, dass er den VPN einschalten soll**, und danach erneut synchronisieren. Nicht auf Umwegen (Websuche, Archive) suchen.
- Im Uni-Netz oder per VPN ist kein Login nötig; die Sciebo-Links sind öffentlich. Falls doch ein Login gefragt ist, liest `sync.sh` die Zugangsdaten aus `.env` (Vorlage: `.env.example`): standardmäßig `SYSPROG_USER`/`SYSPROG_PASS`, pro Modul überschreibbar mit `<ORDNER>_USER`/`<ORDNER>_PASS` (z. B. `KIVS_USER`).
- `.env` ist gitignored. **Zugangsdaten niemals committen** und nicht in README, AGENTS.md oder andere getrackte Dateien schreiben.
- Auf einem neuen Rechner: `cp .env.example .env` und die Werte eintragen. Der Nutzer kennt sie, sie stammen aus der 1. Vorlesung.

## Konventionen

- Dateinamen vom Server unverändert übernehmen. Einzige Ausnahme: `gitignore` wird zu `Material/gitignore.txt`.
- Alte Versionen von Folien (z. B. `…_v1012…` neben `…_v1019…`) nicht löschen, ohne den Nutzer zu fragen.
- **Neues Modul:** Zeile in `courses.conf` ergänzen, `./scripts/sync.sh <ordner>` ausführen, `<ordner>/README.md` und `<ordner>/anki/LOG.md` anlegen, das Anki-Deck anlegen und die Tabelle oben ergänzen. Landen Dateien fälschlich in `Material/`, die Schlüsselwörter für die Abschnittsüberschriften in `target_dir()` in `sync.sh` erweitern.

### Lösungsordner

- Für Module mit Lösungsordner = `ja` legt `sync.sh` pro Übungsblatt `<modul>/lösungen/übungszettel_NN/` an (NN = erste Zahl im Dateinamen des Blatts), mit einer `README.md`, die auf das Blatt verlinkt. In das PDF eingebettete Dateien (Vorlagen, Tests) werden mit `pdfdetach` nach `vorgabe/` entpackt; die eigene Lösung daneben anlegen, `vorgabe/` unverändert lassen.
- Ordner **nur für Blätter anlegen, die erschienen sind**, also keine Ordner auf Vorrat. Bestehende Lösungsordner nie überschreiben oder löschen.
- Ist die Nummer im Dateinamen nicht eindeutig, den Ordner von Hand anlegen und dem Nutzer Bescheid geben.

### Modul-spezifisch

- **KIVS:** Übungen werden in separaten GitLab-Repos bearbeitet, nicht hier. Keine Lösungsordner anlegen. Das GitLab-Abgaberepo darf nach `kivs/abgabe/` geklont werden; der Ordner ist in `.gitignore` ausgeschlossen und ist ein **eigenes Git-Repo**: Git-Befehle für die Abgabe dort ausführen (`git -C kivs/abgabe …`), nie dessen Inhalt in CS2627 committen.

- **SysProg:** Übungsblätter werden in `sysprog/lösungen/übungszettel_NN/` bearbeitet; abgegeben wird über die Flavius-/GitLab-Repos der Gruppe. Bei Übungsaufgaben erklären statt fertige Lösungen liefern: Alle Gruppenmitglieder müssen ihre Abgabe im Detail erklären können, und in der Klausur gibt es keine LLMs.
- **SysProg:** **Assembler nur in Intel-Syntax (NASM).** AT&T-Syntax ist nicht relevant, auch wenn Altklausuren sie verwenden: Aufgaben daraus nach Intel übertragen.

## Anki-Karten

Pro Modul ein eigenes Deck (siehe Tabelle oben bzw. `courses.conf`). Für Anki-Zugriffe den Anki-Skill des Nutzers verwenden; ist keiner verfügbar, die Anki-Tools (AnkiConnect) direkt nutzen.

### Ablauf

1. Der Nutzer erstellt während der Vorlesung eigene Karten und sagt danach, welches Modul und welche Vorlesung
   bzw. welcher Folienbereich behandelt wurde. Der Agent ergänzt Karten **nur für diesen
   Abschnitt**, nicht für spätere Kapitel und nicht noch einmal für frühere.
   Ist unklar, was behandelt wurde: `<modul>/anki/LOG.md` und das Datum prüfen und beim Nutzer nachfragen.
2. Vorher `./scripts/sync.sh <modul>` ausführen, damit die aktuellen Folien und Blätter vorliegen.
3. Bestehende Karten im Deck lesen, auch die Bilder auf der Rückseite. Nichts doppelt anlegen.
   **Karten des Nutzers nie ändern oder löschen.**
4. Quellen, alle drei zusammen:
   - **Folien** des behandelten Abschnitts (`<modul>/Folien/`): Was wurde gelehrt?
   - **Übungszettel** zum Thema (`<modul>/Übungszettel/`): Welche Fähigkeiten werden geübt?
   - **Altklausuren** und, falls vorhanden, Hilfsblätter wie die Signaturenliste (`<modul>/Altklausuren/`):
     Wie wird das Thema geprüft (Code schreiben, Traces, Erklärfragen, Multiple Choice, Fehler finden, Rechenaufgaben)?
     Was in der Klausur als Hilfsmittel beiliegt, muss nicht auswendig gelernt werden.
5. Karten **direkt anlegen, ohne vorher nachzufragen**. **Danach prüfen, ob sie wirklich im richtigen Deck
   liegen** (z. B. `deck:Sysprog tag:claude`). Das Batch-Anlegen hat Karten schon einmal trotz korrekter
   Deck-Angabe im Deck „Standard“ abgelegt. In dem Fall die Karten ins richtige Deck verschieben.
   Danach dem Nutzer eine kurze Liste zeigen (Vorderseite + Quelle). Anschließend anbieten, Anki mit AnkiWeb zu synchronisieren.
6. `<modul>/anki/LOG.md` ergänzen: Datum, Kapitel/Folienbereich, Anzahl der Karten, Stichworte.

### Umfang und Stil

- **Wenige, klausurrelevante Karten:** etwa 5–12 pro Vorlesung. Lieber Lücken in den Nutzerkarten
  schließen und typische Klausuraufgaben abdecken als jede Folie abbilden.
- Deutsch, Notiztyp `Basic`, eine Frage pro Karte, kurze Antworten.
  Code in `<pre><code>`, keine langen Folientexte.
- Mischung: Verständnis („Warum …?“, „Was passiert, wenn …?“), Anwendung (kleiner Code-Ausschnitt
  oder kleine Rechnung) und Klausur-Muster (Aufgabentypen aus Altklausuren in Kartengröße).
- **Kein Organisations- und Standardisierungswissen** (welches Gremium welche Schicht standardisiert, Standardnummern, Historie). Der Nutzer hält das nicht für klausurrelevant.
- Hilfsmittel, die in der Klausur beiliegen (z. B. x86-Befehlsreferenz, Signaturenliste), nicht abfragen.
  Stattdessen die Anwendung abfragen (richtige Register, signed/unsigned, Fallstricke).
- Tags: `claude`, `kap<N>` (z. B. `kap1`), `vl-<YYYY-MM-DD>` sowie die Quelle
  `folie`, `uebung` und/oder `klausur`.
