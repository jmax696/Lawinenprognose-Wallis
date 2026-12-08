# Lawinenprognose-Wallis

Prediction-Modell für Lawinen im Wallis.
Angelegt am 2026-12-08. Antwortsprache mit Max: **Deutsch**.

## Dateien

| Pfad | Inhalt |
|---|---|
| `README.md` | Kurzbeschreibung des Projekts |
| `docs/Protokoll.md` | Ein Eintrag pro Sitzung, neueste oben: was entschieden, was offen |
| `arbeit/` | Zwischendateien, darf jederzeit geleert werden, nicht im Git |

## Git

- Eigenes GitHub-Repo, `origin` = https://github.com/jmax696/Lawinenprognose-Wallis
- Nur mit ausdrücklichem Ja committen oder pushen. Kein `Co-Authored-By` in Commits.

## Claude Code

Claude Code: Abschnitt „🏔️ Lawinen Wallis“ in der Seitenleiste.

## Stand

Entschieden am 2026-12-08 (Details und Links in `docs/Protokoll.md`):

- Zielgrösse: regionale Lawinengefahrenstufe 1–5 wie im SLF-Bulletin.
- Gebiet: Wallis. Räumliche Einheit (Station oder SLF-Warnregion): ⚠️ zu prüfen.
- Horizont: Nowcast (aktueller Tag, aus gemessenem Wetter und Schneedecke).
- Technik: Python, Deep Learning (PyTorch), Training auf dem Windows-PC mit GPU.
- Anlass: Portfolio-/Bewerbungsprojekt, keine Frist genannt.
- Hauptdatenquelle: SLF-Datensatz auf EnviDat, DOI 10.16904/envidat.330.
  Inhalt, Wallis-Abdeckung und Lizenz (WSL Data Policy, öffentliches Repo): ⚠️ zu prüfen.

Roadmap (entschieden am 2026-12-08):

1. Datenprüfung als Tor: EnviDat-Datensatz nach `arbeit/` laden, Spalten, Zeitraum,
   Wallis-Stationen und Lizenz prüfen. Reicht es nicht, Ausweichen auf
   Bulletin-Archiv plus Messdaten. **← nächster Schritt**
2. Saisonweiser Split, Random-Forest-Baseline, Vergleich mit dem Referenzpaper.
3. PyTorch-Modell: auf der ganzen Schweiz trainieren, auf dem Wallis auswerten.
4. Ausbaustufe: 3D-Ansicht eines Walliser Gebiets mit `swissALTI3D`; nur Hänge
   über 30° in der Kernzone hervorheben, als regionale Stufe beschriften, Hinweis
   «nicht für Tourenentscheide». Optional Kernzone als zweite Zielgrösse.

Nicht im Umfang: AvaFrame / Auslaufsimulation; Gelände-Features je Station.

## Regeln

- **Nichts erfinden.** Unbelegtes als `⚠️ zu prüfen` markieren.
- Was im Chat entschieden wird, sofort festhalten (Datei oder `docs/Protokoll.md`),
  sonst ist es beim nächsten Fenster verloren.
- Zwischendateien nach `arbeit/`, nicht quer durchs Projekt.
