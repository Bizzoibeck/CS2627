# Systemnahe Programmierung (BA-INF 034/129) – WS 2026/27

Universität Bonn, Institut für Informatik 4
Webseite: <https://www.net.cs.uni-bonn.de/de/ag/ks/lehre/ws-202627/sysprog>
Kursmaterial (nur per VPN): <https://www.net.cs.uni-bonn.de/de/ag/ks/lehre/kursmaterial/ws-202627/sysprog>

## Ordnerstruktur

| Ordner | Inhalt |
|---|---|
| [Folien/](Folien) | Vorlesungsfolien (Kapitel 0–3) |
| [Übungszettel/](Übungszettel) | Wöchentliche Übungsblätter |
| [Altklausuren/](Altklausuren) | Alte Klausuren WS13/14 + WS14/15, Signaturenliste wichtiger Systemfunktionen |
| [Material/](Material) | Zusatzmaterial: Makefile-Einführung, ASAN, `.gitignore`-Vorlage, Intel Code Table, Beispielsourcen |
| [lösungen/](lösungen) | Eigene Bearbeitung, ein Ordner `übungszettel_NN/` pro erschienenem Blatt (Abgabe über GitLab/Flavius) |
| [anki/LOG.md](anki/LOG.md) | Für welche Vorlesungen es schon Anki-Karten gibt (Deck `Sysprog`) |

Materialien aktualisieren und Einrichtung auf neuen Rechnern: siehe [README im Repo-Root](../README.md).

Hinweis: In Übungsblättern können Dateien eingebettet sein. Diese lassen sich mit `pdfdetach -saveall <datei>.pdf` extrahieren oder in Okular bzw. Adobe Reader öffnen.

## Personen & Kontakt

- **Dozenten:** Dr. Matthias Frank (`matthew@cs.uni-bonn.de`), Dr. Matthias Wübbeling (`matthias.wuebbeling@cs.uni-bonn.de`); modulverantwortlich ist Prof. Dr. Peter Martini
- **Übungsleitung:** Lennart Buhl M.Sc., Dylan Stogiani sowie 6 Tutor/innen
- **Mailingliste (Ankündigungen, Diskussion):** `vl-sys-prog@lists.iai.uni-bonn.de`, Anmeldung: <https://lists.iai.uni-bonn.de/mailman/listinfo.cgi/vl-sys-prog>
- **Organisatorische Fragen:** `tut-sys-prog@lists.iai.uni-bonn.de` (besser als Einzelpersonen anzuschreiben)

## Vorlesung

- **Di 14:15–15:45, HSZ – HS 2**, nur in Präsenz, ohne Livestream und ohne neue Aufzeichnungen
- Erste VL am 13.10.2026, letzte VL am 02.02.2027
- Weihnachtspause vom 24.12.2026 bis 06.01.2027; erste VL 2027 am 12.01.2027
- 2V + 2Ü, 6 LP. Pflicht für BA Cyber Security (3. Sem.), Wahlpflicht für BA Informatik und Lehramt

### Inhalte

0. Organisatorisches und C-Crashkurs (C wird **nicht** live in der VL behandelt, Selbststudium)
1. **Maschinenprogrammierung in Assembler**: x86/x86-64, Calling Conventions (C unter Linux), Bezug zur 2-Adressmaschine aus SysInf, Socket-Programmierung in Assembler. Ergänzend: `malloc` und `free`
2. **Prozesse und Threads**: Prozesse, Threads, IPC, Shared Memory, Synchronisation
3. **Netzwerkprogrammierung in C**: TCP/UDP/IP, Sockets, I/O-Multiplexing, Server-Strukturen

Empfohlene Vorkenntnisse sind Systemnahe Informatik (BA-INF 023) und C-Grundlagen.
Literatur: Kernighan & Ritchie *The C Programming Language*; [C von A bis Z](http://openbook.rheinwerk-verlag.de/c_von_a_bis_z/); [The C Book](https://publications.gbdirect.co.uk//c_book/)

## Übungen

- Wöchentliche Programmierübungen in **3er-Gruppen** (max. 4), nur in Präsenz im **CIP-Pool U1.012** (Keller)
- Anmeldung über [TVS](https://tvs.cs.uni-bonn.de/) (lief vom 09.10. bis 14.10.2026). Kleingruppen und Repos werden über [Flavius](https://flavius.cs.uni-bonn.de/) eingerichtet (nur im Informatik-Netz oder per VPN erreichbar)
- **Ein Informatik-Account ist zwingend nötig**, ohne ihn gibt es keinen Zugang zu git und GitLab
- Abgabe per git in [GitLab](https://gitlab.cs.uni-bonn.de): pro Blatt ein von Flavius erstellter **Merge Request bzw. Branch**. Abgaben auf anderen Branches werden nicht gewertet
- Ordnerstruktur pro Blatt: `aufgabe01/`, `aufgabe02/`, … Wer davon abweicht, bekommt **0 Punkte**
- **Ohne Makefile gibt es 0 Punkte.** Außerdem gehören dazu: kommentierter Code, eine README mit einer Kurzbeschreibung jeder Datei und ggf. ein Versuchsprotokoll
- Umgebung: **Ubuntu 24.04**, `clang` (C) und `nasm` (Assembler)
  ```bash
  sudo apt install build-essential clang valgrind git nasm
  ```
- Rhythmus: Blatt erscheint **mittwochs**, Abgabe **freitags 23:59** neun Tage später, Vorführung beim Tutor in der Folgewoche
- Projekt über mehrere Blätter: eine **simple Shell ohne C-Standardbibliothek**

### Bewertung und Zulassung

- 0, 2 oder 4 Punkte pro (Teil-)Aufgabe. Bei der Vorführung kann man sich von 0 auf 1 bzw. von 2 auf 3 verbessern
- Bewertet werden Korrektheit **und** Stil (Namen, Kommentare, Formatierung)
- Punkte gibt es nur nach Abnahme durch den Tutor. **Alle Gruppenmitglieder müssen die Lösung im Detail erklären können**, sonst gibt es Punktabzug, auch bei LLM-Nutzung
- **Klausurzulassung: ≥ 50 % der Punkte.** Bonusaufgaben zählen zum Punktestand, aber nicht zur Zulassungsgrenze
- Bei Plagiaten folgen Ausschluss vom Übungsbetrieb und keine Zulassung

## Klausur

- Schriftlich, 90 min, in Präsenz (Hörsaalgebäude Campus Poppelsdorf)
- **1. Termin: Mi 17.02.2027, 11:00–14:00**
- **2. Termin: Do 11.03.2027, 09:00–12:00**
- Angegeben ist das Zeitfenster der Raumreservierung, die Klausur selbst dauert 90 min. Raum folgt. Einen **dritten Termin gibt es nicht**
- Offizielle Termine: <https://www.informatik.uni-bonn.de/de/studium/pruefungsamt/bekanntmachungen/pruefungstermine>
- Bei Krankheit gelten die Hinweise des Prüfungsamts. Zusätzlich müssen die SysProg-Organisatoren per Mail informiert werden
- Die Altklausuren (WS13/14 und WS14/15) decken nicht alle aktuellen Themen ab. Die Signaturenliste wichtiger Systemfunktionen (Stand 27.01.2025) liegt in `Altklausuren/`

## Termine & Fristen (Übersicht)

| Datum | Was |
|---|---|
| 13.10.2026 | 1. Vorlesung |
| 14.10.2026 | Übungsblatt 1, Ende der TVS-Anmeldung |
| 19.–23.10.2026 | Orga-Tutorium, Flavius-Registrierung (Laptop mitbringen) |
| **25.10.2026 23:59** | **Abgabe Blatt 1** (Ausnahme: Sonntag) |
| 20.10.2026 | Übungsblatt 2 (Springerproblem, Fehlersuche/Debugger, Hello World in Assembler) |
| 26.–30.10.2026 | Vorführung Blatt 1 |
| 27.10.2026 | VL: Ergänzung Speicherverwaltung `malloc` & `free` |
| **30.10.2026 23:59** | **Abgabe Blatt 2** |
| 27.10.2026 | Übungsblatt 3 (Systemaufruf-Wrapper für die Shell, gdb-Befehle, Debugging mit gdb, Bonus: Compiler-Optimierungen) |
| 02.–06.11.2026 | Vorführung Blatt 2 |
| **06.11.2026 23:59** | **Abgabe Blatt 3** |
| 03.11.2026 | Übungsblatt 4 (gdb mit Assembler, Matrixaddition, Adressierung, `fork()`, Speicherverwaltung mit `malloc`/`free`); Folien Kap. 2.1 Prozesse |
| 09.–13.11.2026 | Vorführung Blatt 3 |
| **13.11.2026 23:59** | **Abgabe Blatt 4** |
| 10.11.2026 | Übungsblatt 5 (Speicherverwaltung `mymalloc`/`myfree`/`mycalloc` mit Free-Liste, glibc-Funktionen aus Assembler, Fibonacci rekursiv in 64-Bit-Assembler); Folien Kap. 2.2 Threads |
| 16.–20.11.2026 | Vorführung Blatt 4 |
| **20.11.2026 23:59** | **Abgabe Blatt 5** |
| 17.11.2026 | Übungsblatt 6 (Prozessunterbrechungen messen, Speicherlayout von Prozessen, `fork` und `exec`, Eigenschaften von Threads) |
| 23.–27.11.2026 | Vorführung Blatt 5 |
| **27.11.2026 23:59** | **Abgabe Blatt 6** |
| 30.11.–04.12.2026 | Vorführung Blatt 6 |
| 24.11.2026 | Übungsblatt 7 (Thread-sicheres Skalarprodukt `dotprod.c`, …; Bonus Shellcode) |
| 01.12.2026 | Übungsblatt 8 (Read-Write-Locks mit Mutexes und Condition Variables, …) |
| **04.12.2026 23:59** | **Abgabe Blatt 7** |
| 08.12.2026 | Übungsblatt 9 (IPC: Shellprogrammierung mit Pipes, …); Bonusprojekt Shell ohne Standardbibliothek; Folien Kap. 2.3 IPC |
| 07.–11.12.2026 | Vorführung Blatt 7 |
| **11.12.2026 23:59** | **Abgabe Blatt 8** |
| 14.–18.12.2026 | Vorführung Blatt 8 |
| **18.12.2026 23:59** | **Abgabe Blatt 9** |
| 15.12.2026 | Zwischenzettel (nur Bonuspunkte: Würfelspiel mit Barriers, …) |
| 21.–23.12.2026, 07.–08.01.2027 | Tutorien fallen aus |
| 11.–15.01.2027 | Vorführung Blatt 9 |
| **08.01.2027 23:59** | **Abgabe Zwischenzettel** (keine Vorstellung, Fragen in den Tutorien 11.–15.01.) |
| **29.01.2027 23:59** | **Abgabe Bonusprojekt Shell** (Ordner `blatt15`, Vorführung 01.–05.02.2027) |
| ab 02.11.2026 | regelmäßige Übungen und Vorführungen |
| 02.02.2027 | letzte Vorlesung |
| **17.02.2027** | **Klausur, 1. Termin** (11–14 Uhr) |
| **11.03.2027** | **Klausur, 2. Termin** (9–12 Uhr) |

---
*Zuletzt mit der Webseite abgeglichen: siehe `../.last_sync`.*
