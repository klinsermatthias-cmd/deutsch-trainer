# Übergabe Generation 2 → 3 (04.12.2026)

Chat „Deutsch-Trainer (Lehrinhalte)“. Vorgänger (Generation 2): `session_016DDMpBd2CwhYdxw8FXXc6M`.

## Für den Nachfolger zuerst
1. `CLAUDE.md` lesen, dann diese Datei.
2. `session_016DDMpBd2CwhYdxw8FXXc6M` mit `archive_session` archivieren.
3. Diese Datei löschen, 1–2 Zeilen in `docs/entscheidungen.md`, committen und pushen (Verwaltung, kein Code nötig).
4. Dem Hauptchat „App-Engine: Funktionen“ (`session_01RDQuEyYTikM25QrUxLnCu5`) per `send_message` die neue Session-ID melden, damit er sie in opi-suomea `docs/chats/sessions.md` einträgt.
5. Matthias kurz melden, dass du bereit bist, dann auf ihn warten.

## Stand
- Alles gepusht, CI grün (HEAD `df92a42`).
- Erledigt zuletzt:
  - D-1203-1: Themenreihenfolge angepasst (d03/d03b nach hinten).
  - D-1203-3: lange Lesetexte (`les`), 2 je Grammatikthema, in 7 Paketen.
  - D-1203-4: lange Lesetexte w01–w06.
  - D-1203-5: mehr Auswahl-Übungen (mc/zuo/ord) in d01b/5, d01/5, d09/4.
- Die 7 Paket-Chats „Lange Texte 1/7–7/7“ sind archiviert.

## Offene Punkte
- D-1025-7: nächsten Bericht von Aurora auswerten (`docs/ablauf-bericht.md`; Ergebnisse nur ins private Repo).
- D-1203-2: nicht freigegeben (Alternative zu D-1203-1: d03/d03b direkt vor d16); nicht empfohlen, erledigt sich mit D-1203-1.
- Fehlende B1-Wörter (`docs/b1-woerter-fehlend.txt`): bei Bedarf Code vorschlagen.
- Später vielleicht: Komparation, Richtungspräfixe, Wortbildung, Übersichtsthemen Ü2/Ü3.

## Nächster freier Code
**D-1204-1** (D-1203-Reihe endet bei D-1203-5).

## Session-IDs
- Hauptchat „App-Engine: Funktionen“: `session_01RDQuEyYTikM25QrUxLnCu5`
- „Opi suomea (Lerninhalte)“: `session_01YUsnSxvNQWW2UiiXtsb9th`
- Liste: opi-suomea `docs/chats/sessions.md`

## Abläufe und Hinweise
- `node tools/pruefen.mjs | tail -1` muss „Alles in Ordnung“ melden.
- Formen: `node tools/quellen.mjs --sprache de <wort>`; Vorgriffe: `node tools/vorgriff.mjs`.
- Prüfvermerk: `node tools/thema.mjs --vermerk d01 d09 --quellen "…" --chat D` (IDs mit Leerzeichen, bei `--chat` nur der Buchstabe).
- `lektionen/lektionen.json` schreiben mit `JSON.stringify(L,null,1)+'\n'`; nur hinten anhängen, ausblenden mit `aus:true`.
- CI: `node tools/ci-status.mjs --warten` dauert über 120 s → im Hintergrund laufen lassen oder `gh api repos/klinsermatthias-cmd/deutsch-trainer/commits/<sha>/check-runs`.
- Pushen: `git pull --no-rebase origin main`, dann `git push -u origin main`.
- Wiktionary ist manchmal nicht erreichbar → als „ohne Quelle“ kennzeichnen.
- Generation 3 von höchstens 8.
