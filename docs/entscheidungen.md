# Entscheidungen – Deutsch Trainer

Ältere Einträge: bis 12.10.2026 in `docs/archiv/entscheidungen-bis-2026-10-12.md`, 13.–20.10.2026 in `docs/archiv/entscheidungen-2026-10-13-bis-20.md`. Einträge älter als etwa 7 Tage wandern dorthin.

## 21.10.2026 – Prüfung 21.10., Durchgang 1 (D-1021-1 bis -5, -7, -9, -11, -13, -15)
- Theorie-Korrekturen und Ergänzungen in allen Themen d01–d16, Verbkarten mit voller DWDS-Tabelle (kommen, essen, trinken, schlafen, nehmen, wohnen, müssen, können, möchten, mögen, fehlen, betragen, trainieren), neue Wortkarten; Präteritum-Bildung nur noch als Erkennen (zuo).
- A1-Wendungen in d01–d02b gelten als bekannt (Prüfliste 29); Lehrplan aktualisiert; Titel d08/d08b ohne Ortsangabe; d35 mit Schulzählung 1.–4. Fall.
- Quellen-Nachprüfung: „Lift“ ist nicht das österreichische Normalwort (Goethe/ÖSD-B1-Liste: Aufzug D, A) – w01 korrigiert.

## 21.10.2026 – Prüfung 21.10., Durchgang 2 (D-1021-6)
- Alle Themen d01–d16 und w01–w06 auf Vielfalt überarbeitet: 332 neue Übungen aus vielen Alltagssituationen, 467 eintönige oder ratbare Übungen ausgeblendet (`aus`); je Thema 47–70 aktive Übungen, 40–52 % Satzbildung, ≤ 6 mc mit gleich langen Optionen.
- Wortpakete: ausziehen, putzen, Versicherung, Staatsbürgerschaft, Sport ergänzt; zwei Übungen in den richtigen Lernschritt verschoben.

## 22.10.2026 – Prüfung 22.10., Teil 1 (D-1022-2, -3, -4)
- Fehler korrigiert (u. a. Kilo/Kilos, den 2er, Aushang ohne Duzen, grüß Gott klein, falsche Verweise), Theorie-Lücken geschlossen (ab/bis, Reflexivverben, mir zu teuer, -ei/-ie, -nis, alle/beide, Angestellte, An deiner Stelle …, bin gesessen), neue Karten (denn = because, hängen regelmäßig, Steigerung, Reflexivverben), fehlende Lösungen ergänzt.
- Quellen-Nachprüfung: 45 Punkte, 41 belegt, 4 teilweise, keiner widerlegt.

## 22.10.2026 – Prüfung 22.10., Teil 2: höchstens 10 % je Szene (D-1022-1)
- Matthias: „25 % ist immer noch viel, vielleicht max 10 %“ – 381 neue, 399 ausgeblendete Übungen; in allen Grammatikthemen liegt keine Alltagsszene, kein Name und keine Stadt über 10 % der aktiven Übungen (Wortpakete mit eigenem Thema bis 16 %); Ersatz jeweils im selben Lernschritt und Format, neue Bereiche Schule, Bank, Reklamieren, Feste, Telefonieren. Prüfliste 30.

## 22.10.2026 – Titel d04 (D-1022-8)
- d04 heißt jetzt „Der Termin, die Rechnung, das Amt – der, die, das“, weil der Markt nur noch 9 % der Übungen ausmacht; ID unverändert.

## 22.10.2026 – Fälle verständlicher, kleinere Schritte (D-1022-10 bis -14)
- d35 jetzt 6 Lernschritte (je 10–11 Übungen, letzter 22); Abschnitt 6 geteilt in 6 (feste Präpositionen) und 6b (Wechselpräpositionen); Fall-Finder mit Spalte „→ case“ und 5 Beispielsätzen „Try it“. d36 jetzt 4 Schritte (Schritt 2 geteilt: ohne Artikel/alle/beide – Steigerung).
- Kasten „🇫🇮 For Finnish speakers“ in d35 (Abschnitte 1, 6b) und d05b (Abschnitt 1): Fälle-Partner, Ortsfälle ↔ wo/wohin, -lle ≈ Dativ mit Ausnahmen; Quellen Wiktionary, Wikipedia, Duden, DWDS. Prüfliste 31.
- d11 ohne d06 in `req` (Pronomen lehrt d35, Abschnitt 4) → frei schon nach d09b; vorgriff.json-Reihenfolge angepasst, 0 neue Vorgriffe.
- Fehlende B1/B2-Themen (D-1022-15) nicht gebaut: Matthias – Umfang reicht vorerst, weitere Themen entstehen aus Auroras Schwächen.

## 25.10.2026 – Tiefenprüfung D-1025-26 (Schlüssel, private Daten)
- Volle Historie beider Repos (alle Branches) auf Schlüssel, Supabase-URL, Berichte und persönliche Daten durchsucht: sauber, nur Test-Attrappen.
- E-Mail-Adressen nur in Autor-Metadaten früher Commits; Historie wird nicht umgeschrieben. Bericht: `docs/archiv/pruefung-2026-10-25/26-schluessel-privat.md`.

## 25.10.2026 – CI: Zeitgrenzen und Browser-Cache (D-1025-1)
- Prüf-Jobs brechen nach 30 Minuten ab statt bis zu 6 h zu hängen. Die Playwright-Installation hat je Versuch 4,5 Minuten und bis zu 3 Versuche, der Browser liegt im Actions-Cache (Schlüssel playwright-1.56.1).
- Die Workflows sind in beiden Repos gleich (Engine-Dateien, hier selbst eingetragen, weil „Engine übernehmen“ keine Workflows pushen darf).

## 25.10.2026 – Code-Review Engine (D-1025-21)
- KI-Antworten werden zentral normalisiert (Listen `tips`/`strengths`/`weaknesses` immer Arrays, JSON-Array auf oberster Ebene erlaubt); die Fortschritt-Ansicht stürzt bei alten oder fehlerhaften Berichten nicht mehr ab; Diagnose-Texte werden escaped (Engine opi-suomea 04999f2).
- Offen, weil sehr selten: Tag doppelt gezählt nach „Letzte Bewertung ändern“ am Rundenende (B5), Fehlerzweig zeigt evtl. altes Datum (B6). Bericht: `docs/archiv/pruefung-2026-10-25/21-code-review.md`.

## 25.10.2026 – Tiefenprüfung Sync, Speicher, Service Worker (D-1025-22, -23, -24)
- Kein dauerhafter Verlust im normalen Sync. Pausierte Runde auf zwei Geräten: Fix auf Branch `d1025-sync-runde` (opi-suomea), Merge nach OK. Service Worker lädt die Seite jetzt frisch (Engine 20d2f28).
- Speicher: Lektionen-Cache (~1 Mio. Zeichen) liegt im Gerätespeicher, den sich beide Apps teilen; Auslagern als eigener Branch vorgeschlagen. Bericht: `docs/archiv/pruefung-2026-10-25/22-23-24-sync-speicher-sw.md`.

## 25.10.2026 – Sprachprüfung aller Übungen (D-1025-8)
- 1596 Übungen geprüft; ein falscher mc-Schlüssel (w04 „die Kontos“), drei ungenaue Erklärungen, zwei unidiomatische Stellen und 20 fehlende gleichwertige Lösungen korrigiert.
- Neue Prüflisten-Zeile 32: mc-Distraktoren im Wörterbuch prüfen. Bericht: `docs/archiv/pruefung-2026-10-25/08-sprachpruefung.md`.

## 25.10.2026 – Antwortbewertung getestet (D-1025-12)
- Lokale Bewertung mit 16.489 richtigen und 26.615 gezielt falschen Varianten getestet: keine falsche Antwort als richtig. Behoben (Engine): kleiner Satzanfang in Satz-Lücken („→ ___“) galt ohne KI als falsch. Bericht: `docs/archiv/pruefung-2026-10-25/12-antwortbewertung.md`.

## 25.10.2026 – Finnisch-Kästen in 8 weiteren Themen (D-1025-10)
- „🇫🇮 For Finnish speakers“ neu in d01, d02b, d03, d04, d08, d09b, d11, d16 (kun = als/wenn, missä/mihin ↔ Dativ/Akkusativ, konditionaali ↔ Konjunktiv II …). Bericht: `docs/archiv/pruefung-2026-10-25/10-finnisch-kaesten.md`.

## 25.10.2026 – B1/B2-Abdeckung (D-1025-13)
- A1–A2 komplett gebaut; der Plan deckt B1 vollständig und B2 fast vollständig. Drei kleine Lücken (brauchen nicht … zu, Futur II rezeptiv, Funktionen von es) und Genitiv-Präpositionen in den Lehrplan übernommen. Bericht: `docs/archiv/pruefung-2026-10-25/13-b1-b2-abdeckung.md`.

## 25.10.2026 – Theorien geprüft (D-1025-9)
- Alle 31 Theorien geprüft; 34 Stellen korrigiert (zu absolute Regeln, Widersprüche zu Übungen, Bahnsteig statt Gleis in Österreich, Wiener ohne Endung, Dativ-Plural-n). Keine falsche Tabelle. Bericht: `docs/archiv/pruefung-2026-10-25/09-theorien.md`.

## 25.10.2026 – Wortschatz-Analyse (D-1025-14)
- Abgleich mit der B1-Wortliste (Goethe/ÖSD): etwa 38–45 % vorhanden. Fehlende Wörter in `docs/b1-woerter-fehlend.txt`; neue Übungen nehmen sie bevorzugt (`docs/ablauf-thema.md`). Bericht: `docs/archiv/pruefung-2026-10-25/14-wortschatz.md`.

## 25.10.2026 – Einstufungstest geprüft (D-1025-15)
- 169 Aufgaben: keine falsche; 6 gleichwertige Antworten ergänzt (umso, wer, darum/deswegen/daher, dieses Wochenende, in welcher, Ziffern), B4.7 „Ordination“, Titel A18 „More grammar (A1–B1)“. IDs unverändert. Bericht: `docs/archiv/pruefung-2026-10-25/15-einstufungstest.md`.

## 25.10.2026 – Simulation, Wiederholungsplan, KI-Aufträge, pruefen (D-1025-11, -20, -17, -27)
- Simulation: Coach-Nachbau beachtet jetzt die Lernschritt-Regel; Wiederholungen zu 82 % zum richtigen Zeitpunkt. Lernschritte mit vielen Schreibaufgaben (d01b/5, d01/5, d09/4) beim nächsten Bearbeiten auflockern.
- KI-Aufträge: fehlender Inhalt ist falsch, Antwortsprache verlangt, Eingaben als Daten (Engine). pruefen: Schutzprüfung „nur hinten anhängen“ lief für Lektionen wegen 1-MB-Puffer nicht – behoben, keine Verstöße. Berichte in `docs/archiv/pruefung-2026-10-25/`.

## 26.10.2026 – Teilpunkte, „Meine Schwächen“, ausgeblendete Übungen (D-1025-18, -19, -2)
- Engine: Teilpunkte bei Übungen mit mehreren Feldern; Karte „Meine Schwächen“ unter Fortschritt; ausgeblendete Übungen im Gerät nur als Platzhalter (−290 KB). CI: neuer Installationsversuch wartet auf abgebrochenes apt-get. Bericht: `docs/archiv/pruefung-2026-10-25/18-19-02-funktionen.md`.

## 26.10.2026 – Aufräumen und Handy (D-1025-3, -4, -25, -28)
- Engine: bewertung.js aus uebungen.js; Tabellenspalte auf dem Handy breiter. Opi-CLAUDE.md gekürzt. Entscheidungen 13.–20.10. ins Archiv. Bericht: `docs/archiv/pruefung-2026-10-25/03-04-25-28-aufraeumen.md`.

## 26.10.2026 – Tiefenprüfung abgeschlossen (D-1025-1 bis -29)
- Formen (D-1025-6): 142 Verben, 304 Nomen ohne Fehler. Alle Codes erledigt außer D-1025-7 (Bericht Aurora). Schlussübersicht: `docs/archiv/pruefung-2026-10-25/stand.md`.

## 03.12.2026 – Lernpfad: Pronomen vor Nebensätzen (D-1203-1)
- d06–d08b (Pronomen, Possessiv, Dativverben, Imperativ, Körper) stehen jetzt vor d03/d03b (als/wenn/wann, bevor/nachdem); d03 aus deren `req` entfernt. vorgriff.mjs: keine Treffer für d03-Stoff, die 12 Hinweise sind Demonstrativa („Ja, das ist meiner“); „wenn“ nur passiv in drei Lesetexten. Prüfvermerke erneuert.

## 03.12.2026 – Lange Lesetexte d01–d02b (D-1203-3, Paket 1/7)
- Je 2 neue `les`-Texte (155–174 Wörter, 5 mc-Fragen mit `x`) in d01, d01b, d02, d02b; neue Szenen/Namen/Städte, hörtauglich, Stoff nur bis zum Thema.
- 57 neue `GLOSS_EXTRA`-Einträge (u. a. übersiedeln, Pickerl, Postkasten, Melange mit „Germany: …“).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural und Österreich-Wörter; ohne Quelle: Bergrettung (durchsichtiges Kompositum).

## 03.12.2026 – Lange Lesetexte d04–d05b (D-1203-3, Paket 2/7)
- 11 neue `les`-Texte (155–180 Wörter, 4–5 mc-Fragen mit `x`): je 2 in d04, d04b, d05, d05b, 3 in d35; neue Szenen/Namen/Städte (Wels, Grinzing, Kitzbühel, St. Pölten), hörtauglich, Stoff nur bis zum Thema.
- 103 neue `GLOSS_EXTRA`-Einträge (u. a. Patschen, Gewand, Würstel, Semmelbrösel, Marillenknödel, Postkästen mit „Germany: …“).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural, Stammformen; Komposita ohne eigene Seite (Jackentasche, Sporttasche, Gaststube, Berghütte, Handyempfang, Packliste, Hüttenwirt, Schuhgeschäft, Stadtrad) über das Grundwort; ohne Quelle: Grinzing, St. Pölten (Ortsnamen).

## 03.12.2026 – Lange Lesetexte d09–d06b (D-1203-3, Paket 3/7)
- 8 neue `les`-Texte (150–200 Wörter, 4–5 mc-Fragen mit `x`), je 2 in d09, d09b, d06, d06b, im letzten Schritt: Zahnarzt in Villach, Christkindlmarkt (Eisenstadt), Daniel in Dornbirn, Samstag in Leoben, Nachhilfe in Hallein, Krimi für Frau Leitner (Gmunden), Heuriger in Baden, Umtauschen in Feldkirch; hörtauglich, Stoff nur bis zum Thema.
- 43 neue `GLOSS_EXTRA`-Einträge (u. a. Maroni, Trafik, Schularbeit, Kassabon, Gespritzter mit „Germany: …“; Ortsnamen mit Eintrag, Personennamen ohne).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural, Stammformen; Gespritzter, Heuriger, Trafik, Maroni über de.wiktionary; Punschstand ohne eigene Seite (Punsch + Stand). Prüfvermerk gesetzt.

## 03.12.2026 – Lange Lesetexte d07–d08b (D-1203-3, Paket 4/7)
- 8 neue `les`-Texte (154–173 Wörter, 4–5 mc-Fragen mit `x`), je 2 in d07, d07b, d08, d08b, im letzten Schritt: Picknick am Bodensee, Fundbüro in Innsbruck, Fahrradkauf in Steyr, Elternsprechtag in Krems, Fahrstunde in Klagenfurt, Putzen vor dem Fest (Bad Ischl), Frühdienst in Mödling, Wandern in Zell am See; hörtauglich, Stoff nur bis zum Thema.
- 51 neue `GLOSS_EXTRA`-Einträge (u. a. Bub, Mist, zusammenräumen, Kasnocken mit „Germany: …“; Ortsnamen mit Eintrag, Personennamen ohne).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural, Stammformen; Bub, Mist (Österreich), Kiosk, Pulli, Elternsprechtag über de.wiktionary; Kasnocken ohne eigene Seite (Kas + Nocke); ohne Quelle: Schmittenhöhe (Ortsname). Prüfvermerk gesetzt.

## 03.12.2026 – Lange Lesetexte d03–d34 (D-1203-3, Paket 5/7)
- 8 neue `les`-Texte (154–175 Wörter, 5 mc-Fragen mit `x`), je 2 in d03, d03b, d11, d34, im letzten Schritt: erster Winter in Lienz, die Oma erzählt (Wolfsberg), Morgen in der Bäckerei (Tulln), Hochzeit in Melk, neues Geschäft in Amstetten, Katze suchen (Bruck an der Mur), Flohmarkt in Kufstein, mit der Bim durch Linz; hörtauglich, Stoff nur bis zum Thema.
- 51 neue `GLOSS_EXTRA`-Einträge (u. a. Kipferl mit „Germany: Hörnchen“, das Stift vs. der Stift, Automat als n-Deklination; Ortsnamen mit Eintrag, Personennamen ohne).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural, Stammformen; Kipferl, Trauzeugin, das Stift, die Band, Teehaus, Lienz, Kufstein, Portugal über de.wiktionary; ohne Quelle: Wolfsberg, Tulln, Melk, Amstetten, Bruck an der Mur, Mur (Ortsnamen). Prüfvermerk gesetzt.

## 03.12.2026 – Lange Lesetexte d36–d16 (D-1203-3, Paket 6/7)
- 8 neue `les`-Texte (155–197 Wörter, 4–5 mc-Fragen mit `x`), je 2 in d36, d14, d15, d16, im letzten Schritt: Bauernmarkt in Graz, Zug oder Auto (Bregenz → Wien), erster Arbeitstag in Wiener Neustadt, Flohmarkt in Leibnitz, Wochenende in Neusiedl am See, Hütte bei Schladming, Termin beim Hausarzt (Kapfenberg), E-Mail an die Volkshochschule (Judenburg); Schwerpunkte Steigerung, Adjektivendungen, höflicher Konjunktiv II; hörtauglich, Stoff nur bis zum Thema.
- 63 neue `GLOSS_EXTRA`-Einträge (u. a. Kaspressknödel, Weingarten, Hüttenwirtin; Stuhl, Aprikose, Arztpraxis als bundesdeutsche Gegenstücke zu Sessel, Marille, Ordination; Ortsnamen mit Eintrag, Personennamen ohne).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural, Stammformen; Ordination (österr.), Kaspressknödel, Kipferl, Hüttenwirtin, Bauernmarkt, Halsschmerzen über de.wiktionary; Sparticket, Einstufungstest über Grundwort; ohne Quelle: österreichische Prägung von Weingarten, Ortsnamen. Prüfvermerk gesetzt.

## 03.12.2026 – Lange Lesetexte w01–w06 (D-1203-4, Paket 7/7)
- 6 neue `les`-Texte (150–250 Wörter, 4–5 mc-Fragen mit `x`), je 1 in w01–w06, im letzten Schritt: Wohnungsbesichtigung in Innsbruck, Vorstellungsgespräch in Linz, Unfall im Garten, Verlängerung der Aufenthaltsbewilligung, Paul kocht für Freunde, Radtour durch die Wachau. Nur Präsens und Hauptsätze (Stand d01–d02b).
- 52 neue `GLOSS_EXTRA`-Einträge (u. a. Stelleninserat, Schwammerlsauce, Marillenbaum mit bundesdeutschem Gegenstück, Röntgenbild, Sanitäter, Durchsage).
- Quellen: Wiktionary (en/de) für Formen, Genus, Plural, Stammformen; ohne Quelle: Bürokauffrau, Stelleninserat, Möbelfirma, Schwammerlsauce, Pilzsoße, Marillenbaum, Aprikosenbaum, „bis dahin“.

## 03.12.2026 – Mehr Auswahl-Übungen in d01b/5, d01/5, d09/4 (D-1203-5)
- Je 4 neue Übungen ohne Tippen hinten angehängt (nur `mc`, `zuo`, `ord`), damit diese Schritte nicht fast nur Schreiben sind: d01b ex102–105 (haben/sein, fahren mit Objekt, sich umziehen/umziehen, Sortieren, Satz ordnen), d01 ex146–149 (Perfekt ohne „seit“, Satzklammer, Zeitform erkennen, Präteritum → Infinitiv), d09 ex105–108 (Wegbeschreibung verstehen, „bis Linz“, der/den/dem nach Präposition, Satz ordnen mit „abbiegen“).
- Bestehende Übungen unverändert; je Thema höchstens 6 mc.
- Quellen: en.wiktionary (umziehen haben/sein, ausschlafen, aufwachen, schwimmen, abbiegen, Wartezimmer, Spital); „daheimbleiben“: Wiktionary nicht erreichbar, Form wie in den bisherigen Übungen.

## 04.12.2026 – Umsiedeln: Generation 2 → 3 (E-1009-18)
- Chat zu lang: `docs/uebergabe.md` angelegt, Nachfolger „Deutsch-Trainer (Lehrinhalte)“ gestartet; er archiviert den alten Chat und löscht die Übergabe.
- Die 7 Paket-Chats „Lange Texte 1/7–7/7“ (D-1203-3/-4) archiviert; alle Arbeit war gepusht.

## 04.12.2026 – Generation 3 übernommen (E-1009-18)
- Alten Chat (Generation 2) archiviert, `docs/uebergabe.md` gelöscht; nächster freier Code D-1204-1.

## 7.12.2026 – D-1207-1: d08b doppelten Telefondialog ersetzt
- Übung 74 (Kopie der ausgeblendeten Übung 60, gleicher Titel wie 72) mit `aus: true` ausgeblendet.
- Neuer Dialog 88 „Am Telefon: Ich verspäte mich“ (Sabine, Konzert) im letzten Schritt statt 74; übt sich verspäten, sich beeilen, sich freuen.
- Neue Wortkarte „sich verspäten“ (Formen: DWDS, en.wiktionary).

## 7.12.2026 – D-1207-4: Wortlisten d34, d35, d09b ergänzt
- d34 hat jetzt 10 Karten (vorher 0), d35 und d09b haben je 12 (vorher 4). Gewählt wurden die Wörter, die in den aktiven Übungen am häufigsten vorkommen. Die Karten sind nur hinten angehängt.
- Formen geprüft mit DWDS (Grammatikzeile) und Wiktionary (en). Automat, Name und Neffe sind als n-Nomen markiert, Beamte mit Adjektiv-Deklination.
- Magistrat und Hauptplatz stehen ohne Österreich-Hinweis, weil DWDS sie nicht als österreichisch markiert. Hausübung steht mit „Germany: Hausaufgabe“.

## 7.12.2026 – D-1207-3: Wiederholte Titel eindeutig gemacht
- 57 aktive Dialoge und Lesetexte mit wiederholtem Titel (z. B. 7× „Im Gasthaus“) haben einen unterscheidenden Zusatz aus dem eigenen Inhalt bekommen; Inhalt, Reihenfolge und IDs unverändert.
- d09b Übung 79 behält „Im Stiegenhaus“, weil `pruefen` sie sonst mit der ausgeblendeten Kopie (Übung 66) verwechselt; eindeutig ist der Titel trotzdem, weil d11 Übung 52 jetzt „Im Stiegenhaus: der Sessel“ heißt.

## 7.12.2026 – D-1207-2: neue Textsorten je Kapitel
- Je Grammatik-Thema eine neue `les`- oder `dlg`-Übung hinten angehängt (25 Übungen, d01–d16), damit jedes Kapitel Lese- und Dialogübungen hat (Audit des Hauptchats).
- Neue Wörter im Wörterbuch: „Hülle“, „Gästeliste“ (`GLOSS_EXTRA`). Nur angehängt, keine Indizes geändert.

## 8.12.2026 – Gesamtprüfung: Bericht M nach main (E-1207-71)
- `docs/pruefungen/2026-12-gesamtpruefung/M-inhalte-dt.md` von `pruefung/2026-12` übernommen, keine App-Änderung.
- Gesamtliste mit Umsetzungsprotokoll: Opi-Repo `docs/pruefungen/2026-12-gesamtpruefung/ergebnis.md`.

## 8.12.2026 – B1-Wortliste ins private Repo (D-1207-9)
- `docs/b1-woerter-fehlend.txt` (Auszug der Goethe/ÖSD-B1-Liste, urheberrechtlich geschützt) aus dem öffentlichen Repo entfernt; liegt jetzt im privaten Repo `lernprotokoll-privat` unter `deutsch-trainer/b1-woerter-fehlend.txt`.
- Git-Verlauf bleibt unverändert (Matthias). Verweis in `ablauf-thema.md:7` angepasst; Archiv und Prüfbericht bleiben als Verlauf.
