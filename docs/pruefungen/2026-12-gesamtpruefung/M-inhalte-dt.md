# M – Inhalte Deutsch-Trainer (Gesamtprüfung Dezember 2026)

Stand 07.12.2026, Chat „Deutsch-Trainer (Lehrinhalte)“. Prüfgegenstand: `lektionen/lektionen.json`, `js/glossar.js`/`GLOSS_EXTRA`, Theorien, `docs/` des DT-Repos. Während des Prüfstopps wurde **nichts** an Inhalten geändert. Keine Lernergebnisse in dieser Datei (öffentliches Repo).

Hintergrund aus R3 (`opi-suomea: docs/pruefungen/2026-12-gesamtpruefung/R-recherche/R3-deutsch.md`): Ziel B1 → B2; wahrscheinlichster Prüfungsweg ÖIF/ÖSD B2. Dort zählen Lesen von Foren, Regeln und Medientexten sowie formelle Schreibanlässe.

## Kennzahlen (Stichtag 07.12.)
- 31 Themen mit Prüfvermerk-Feld, **1.690 aktive Übungen**: tr 382, gap 367, les 182, mc 155, dlg 130, sch 127, ord 121, tab 91, luk 68, zuo 67. Viele ausgeblendete (`aus: true`) Übungen in frühen Themen (d01 85, d05 82, d02 81 …): Folge von „nur hinten anhängen“, kein Fehler.
- Anteil Übungen mit Hinweis (`h`) je Thema 33–55 %.
- Lesetexte: 5–7 pro Thema, davon 33 dokumentartige Texte, fast alle Briefe, E-Mails oder Nachrichten.
- Österreichische Wörter, Häufigkeit im Inhalt: Paradeiser 94, Sackerl 73, Ordination 72, Erdäpfel 53, Meldezettel 44, Magistrat 40, Jänner 34; Bezirkshauptmannschaft 0, Matura 0.
- Medien- und Textsorten-Wörter: ORF 0, Fernsehen 0, Meinung 0, Blog 0, Leserbrief 1, Anzeige 2, Durchsage 3, Forum 4, Hausordnung 9, Inserat 18, Radio 19.
- `node tools/pruefen.mjs`: „Alles in Ordnung · 1 Hinweis“ (siehe Befund 5).

## Befunde

| # | Befund | Schwere | Aufwand | Beleg | Vorschlag |
|---|---|---|---|---|---|
| 1 | **B1-Kerngrammatik fehlt.** Gebaut ist fast nur A1–A2 (d01–d16, d34–d36). Nur geplant: d10 Perfekt mit Modalverben, d12 Verben mit Präpositionen, d17 Passiv („Passiv“ kommt im Inhalt 0-mal vor), d18 Genitiv, d19 Relativsätze, d20 zu-Infinitiv, d21/d22 Präteritum, d25 Konnektoren, d26 Konjunktiv II. B2-Themen d27–d33 ebenfalls nur geplant. | hoch | groß (je Thema ein Chat) | `docs/lehrplan.md`, Zählung in `lektionen.json`, R3 Abschnitt Grammatik | **D-1207-7:** Reihenfolge der nächsten Themen d12 → d19 → d20 → d17 → d10, danach d25, d26, d18, d21/22; Lehrplan entsprechend umstellen. |
| 2 | **Keine Medien- und Nachrichtentexte.** Lesetexte sind fast nur private oder amtliche Briefe und Nachrichten. Es fehlen Kurzmeldung, Forumsbeitrag, Meinung, Leserbrief, Durchsage, Wetterbericht, Hausordnung als längerer Text. Genau diese Sorten prüft B2 (Goethe B2 Lesen, ÖIF B2). | hoch | mittel | Zählung oben; R3 Prüfungstabelle [Q6][Q18] | **D-1207-8:** in jedem neuen Thema ab d12 mindestens 2 `les` als Medien- oder Forumstext (selbst verfasst, ORF-Stil, keine fremden Texte kopieren). |
| 3 | **`docs/b1-woerter-fehlend.txt` im öffentlichen Repo.** 1.405 Zeilen aus dem Goethe/ÖSD-B1-Abgleich (Commit 770cba7, D-1025-14). (a) Gibt große Teile einer urheberrechtlich geschützten Liste wieder; `lehrplan.md` sagt, die Liste kommt nie ins Repo. (b) Datenqualität: 6 Schweizer Varianten (Trottoir, grillieren, Konfitüre, parkieren …), ca. 54 Bruchstücke oder gebeugte Formen („wortet“, „biert“, „immt“, „Not-“, „selb-“, „abonnierte“, „gebadet“). (c) Veraltet: 274 Wörter gibt es inzwischen in der App. | mittel (rechtlich) | klein | Datei selbst, `git log`, `lehrplan.md`, `entscheidungen.md:63` | **D-1207-9:** Datei aus dem öffentlichen Repo entfernen (Git-Verlauf bleibt; Neuschreiben des Verlaufs nur mit Matthias' OK). Bereinigte Arbeitsliste ins private Repo `lernprotokoll-privat`; im öffentlichen Repo nur eine eigene kurze Prioritätenliste ohne Listenreihenfolge. Verweise in `ablauf-thema.md:7` anpassen. |
| 4 | **Wortschatzlücken mit Alltagswert.** Nach Lemma-Abgleich fehlen noch ca. 471 Nomen, 322 Verben, 338 andere. Der Wert ist zu hoch, weil Grundverben wie ändern, benutzen, ansehen in gebeugter Form vorkommen. Wirklich fehlend und wichtig sind u. a. die Durchsage, der Beitrag, die Sendung, abonnieren, berichten, die e-card (D: Versichertenkarte), die Mehrwertsteuer, der Vorrang (D: Vorfahrt), die Einbahnstraße, einzahlen, genehmigen, bestätigen, ablehnen, ankündigen, mitteilen, sich beschweren, behaupten, weshalb, wieso, sogar, bloß, halt. | mittel | mittel | Abgleichskript (Scratchpad, nicht committet) | **D-1207-10:** diese Wörter vorrangig in die Übungen von d12, d19, d20 und in die Wortpakete (D-1207-5) einbauen; jedes Wort mit Quelle prüfen. |
| 5 | **Prüfvermerke veraltet.** `pruefen.mjs` meldet „Prüfvermerk veraltet“ für 30 von 31 Themen (alle außer w02): Die Themen wurden nach dem letzten Prüfvermerk geändert (meist Anhänge, Hinweise, Glossar). Damit sagt der Vermerk nichts mehr aus. | mittel | mittel | `node tools/pruefen.mjs --lang` | **D-1207-11:** nach dem Prüfstopp alle geänderten Themen nachprüfen (nur die Änderungen seit dem Vermerk, per `git diff`) und neu stempeln; künftig Vermerk im selben Commit wie die Änderung erneuern. |
| 6 | **Fehlalarm in `pruefen.mjs` zu `glossar.js`.** Die Prüfung meldet Engine-Code in `js/glossar.js` als Inhaltsproblem (bereits früher an den Hauptchat gemeldet). Engine-Datei, hier nicht änderbar. | niedrig | klein | Ausgabe `pruefen.mjs` | Meldung an den Hauptchat (E-Code dort); kein D-Code. |
| 7 | **Niveau-Angaben uneinheitlich.** `lvl`: d04/d04b A1, d05 A1/A2, meist A2, d14/d15 „A2+“, d16 „A2++“, d03/d03b B1, d35/d36 „A2–B1“, w01–w06 B1. „A2++“ ist kein GER-Wert; d03 als B1 passt nicht zum Inhalt. | niedrig | klein | `lektionen.json` Feld `lvl` | **D-1207-12:** nur GER-Stufen und „A2+/B1+“ zulassen; d16 → A2+, d03/d03b nach Inhalt prüfen; `pruefen.mjs`-Wunsch an Hauptchat, unbekannte Werte zu melden. |
| 8 | **Österreich-Kennzeichnung in 44 Schreibweisen.** 117 Markierungen, z. B. „(Austria)“, „(Austrian; Germany: …)“, „(Austria: der Installateur, Germany: der Klempner)“, teils mit `<i>`. Einige nennen kein bundesdeutsches Wort. Meldezettel wird uneinheitlich erklärt („Meldebescheinigung“ / „Anmeldeformular / Meldebescheinigung“). | niedrig | mittel | Suche in `lektionen.json`, `GLOSS_EXTRA` | **D-1207-13:** einheitlich „(Austria; Germany: …)“; fehlende D-Wörter mit Quelle ergänzen; bestehende Texte nur ändern, wo Aurora sie sieht (Glossar, Hinweise). |
| 9 | **Wiederholte Lesesituationen.** „Brief vom Kindergarten“ 4-mal; Brief und E-Mail dominieren. | niedrig | klein | Suche `les`-Titel | in D-1207-8 enthalten (Textsorten streuen). |
| 10 | **Hinweis-Anteil niedrig in einzelnen Themen.** d06b 33 %, d34 und d08b 36 % (Durchschnitt höher). Bei schwierigen `gap`/`tr` hilft ein Hinweis auf die Regel. | niedrig | klein | Zählung Feld `h` | **D-1207-14:** in diesen drei Themen Hinweise zu den häufigsten Fehlerstellen ergänzen (Ergänzung, kein Umsortieren). |
| 11 | **Theorie: viele Querverweise.** d05 (Stichprobe) ist klar, kurz, englisch, mit österreichischen Beispielen (Karfiol, Gutschein), verweist aber oft auf „d35, section X“. Für eine Lernerin am Handy ist Springen mühsam. | niedrig | klein | Theorie d05 | ohne Code; bei der nächsten Überarbeitung je Verweis eine Ein-Satz-Zusammenfassung mitgeben. |

## Gut gelöst
- Umfang und Mischung der Übungsformate (10 Formate, 1.690 aktive Übungen); falsche Übungen werden in der Runde wiederholt.
- Österreichisches Standarddeutsch ist durchgehend präsent (Paradeiser, Sackerl, Ordination, Meldezettel, Magistrat, Jänner). Geprüfte Stichproben stimmen mit Wiktionary überein: Paradeiser m., Sackerl n., Ordination f., Fauteuil m./n., Kasten m. (`tools/quellen.mjs`). R3 bestätigt: Das füllt eine echte Lücke in DaF-Lehrwerken.
- Theorien (Stichprobe d05) sind auf Englisch, knapp und mit Tabellen; passend für Aurora.
- Die Regeln „nur hinten anhängen“ und „Themen-IDs nie ändern“ sind eingehalten (Ausblenden statt Löschen).
- `pruefen.mjs` läuft ohne Fehler; Prüfliste und Quellenregel sind verankert.

## Nicht geprüft
- Sprachliche Richtigkeit aller 1.690 Übungen (nur Stichproben).
- Alle Theorietexte im Detail (nur d05 vollständig).
- Alle österreichischen Wörter mit Quelle (nur die fünf oben genannten).
- Lernstand und Berichte von Aurora (privat, gehört nicht in dieses Repo).
- Der Wortabgleich ist lemma-basiert und überschätzt die Lücken (gebeugte Formen).
- Der geparkte Branch `arbeit/d1207-5` (Wortpakete) ist nicht Teil dieser Prüfung.

## J-Teil: Dokumente des DT-Repos

| Datei | Zweck | Wer liest | Aktuell? | Widersprüche / Doppelungen | Token-Kosten | Vorschlag |
|---|---|---|---|---|---|---|
| `CLAUDE.md` (46 Z.) | Regeln des Chats | jeder DT-Chat, immer | ja | – | klein, immer geladen | so lassen |
| `docs/entscheidungen.md` (147 Z.) | Verlauf der Entscheidungen | bei Bedarf | ja | – | mittel | ältere Jahre später ins Archiv |
| `docs/lehrplan.md` | Themenplan | beim Planen | **teilweise**: „Nächste Schritte“ veraltet | sagt „B1-Liste nie ins Repo“, aber `b1-woerter-fehlend.txt` liegt im Repo | mittel | „Nächste Schritte“ nach D-1207-7 neu schreiben |
| `docs/ablauf-thema.md` (36 Z.) | Ablauf Thema bauen | beim Bauen | ja | verweist auf `b1-woerter-fehlend.txt` | klein | Verweis anpassen (D-1207-9) |
| `docs/ablauf-bericht.md` (15 Z.) | Berichte auswerten | bei Berichten | ja | – | klein | so lassen |
| `docs/quellen.md` (24 Z.) | Quellenliste | bei jeder Prüfung | ja | – | klein | R3-Quellen (ÖIF, Sprachportal) ergänzen |
| `docs/theorie-entwuerfe.md` (926 Z.) | Vorlagen einfacher Theorien | beim Theorie-Schreiben | teils (viele schon umgesetzt) | doppelt zu den Theorien in `lektionen.json` | **hoch** | umgesetzte Entwürfe ins Archiv; nur offene behalten |
| `docs/ki-qualitaet.md` (10 Z.) | Notizen zur Coach-Qualität | selten | unklar | – | klein | mit Prüfliste zusammenlegen oder archivieren |
| `docs/simulation-2026-10-20.md` (19 Z.) | einmalige Simulation | niemand mehr | **nein** | – | klein | ins Archiv |
| `docs/b1-woerter-fehlend.txt` (1.405 Z.) | B1-Lücken | beim Bauen | **nein** (274 erledigt) | Lehrplan-Regel, Urheberrecht | hoch, falls gelesen | D-1207-9 |
| `lektionen/pruefliste.md` (40 Z.) | Pflicht-Prüfliste | vor jedem Push | ja | – | klein | so lassen |
| `lektionen/pruefliste-beispiele.md` (29 Z.) | Beispiele zur Prüfliste | bei Bedarf | ja | – | klein | so lassen |
| `lektionen/README.md` (23 Z.) | Regeln `lektionen.json` | beim Bauen | ja | – | klein | so lassen |
| `docs/archiv/` | Abgeschlossenes | nur bei Bedarf | – | – | nur bei Bedarf | so lassen |
| `docs/uebungsformate.md` (Engine) | Formate | beim Bauen | ja | Beispiele finnisch; `tr dir` aus Opi-Sicht beschrieben, für DT verwirrend | mittel | Wunsch an Hauptchat: DT-Hinweis zu `dir` (CLAUDE.md Punkt 4 gilt) |

**Aufräumvorschlag (D-1207-15):** `simulation-2026-10-20.md` und umgesetzte Teile von `theorie-entwuerfe.md` ins Archiv; `ki-qualitaet.md` in die Prüfliste übernehmen; Lehrplan „Nächste Schritte“ neu; Verweise auf `b1-woerter-fehlend.txt` anpassen. Spart beim Themenbau geschätzt mehrere tausend Tokens pro Chat.

## Fragen an Matthias
1. **D-1207-7:** Reihenfolge der nächsten Grammatikthemen d12 → d19 → d20 → d17 → d10 – einverstanden?
2. **D-1207-8:** Medien- und Forumstexte (selbst verfasst) in jedem neuen Thema – einverstanden?
3. **D-1207-9:** `b1-woerter-fehlend.txt` aus dem öffentlichen Repo entfernen und bereinigt ins private Repo legen? Soll zusätzlich der Git-Verlauf bereinigt werden (aufwändig, nur auf ausdrücklichen Wunsch)?
4. **D-1207-10 bis D-1207-15:** Wortschatz-Prioritäten, Prüfvermerke erneuern, Niveau-Angaben, Österreich-Kennzeichnung, Hinweise, Dokumente aufräumen – alle nach dem Prüfstopp umsetzen?
5. Ist die ÖIF-Integrationsprüfung B2 ein Ziel für Aurora? Dann würden wir Schreibanlässe (formelle E-Mail, Beschwerde, Forumsbeitrag) stärker üben.
