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

Entschieden am 2026-12-08, angepasst am 2026-12-10 nach Lektüre der drei SLF-Paper
(Details und Links in `docs/Protokoll.md`):

- Zielgrösse: Lawinengefahrenstufe wie im SLF-Bulletin, vier Klassen
  (Stufe 5 mit Stufe 4 zusammengelegt, wie im Referenzpaper). Nur trockene Lawinen.
- Gebiet: Wallis. Einheit: Station und Tag (wie im Datensatz).
- Horizont: Nowcast (Wetter als 24-h-Mittel 18–18 Uhr, Schneeprofil 12 Uhr).
- Technik: Python, Deep Learning (PyTorch), Training auf dem Windows-PC mit GPU.
- Anlass: Portfolio-/Bewerbungsprojekt, keine Frist genannt.
- Hauptdatenquelle: SLF-Datensatz auf EnviDat, DOI 10.16904/envidat.330, Daten bis Mai 2020.
  Zwei Dateien mit gleichen Merkmalen: `data_rf1_forecast.csv` (Label aus dem Bulletin)
  und `data_rf2_tidy.csv` (geprüfte Labels, vom SLF operativ bevorzugt).
- Messlatte: Random Forest des SLF, Trefferquote 0,74 / Macro-F1 0,70 (Bulletin-Labels)
  und 0,78 / 0,75 (geprüfte Labels). Bulletin und Beobachter stimmen selbst nur zu
  rund 75 % überein; deutlich mehr ist nicht zu erwarten.
- Was beim SLF fehlt und hier neu ist: Sequenzmodell, ordinale Zielgrösse,
  Zahlen für Gradient Boosting, Auswertung Wallis und Tage mit Stufenwechsel.

Roadmap:

1. Datenprüfung als Tor: erledigt. Daten reichen (Wallis: 33 Stationen, 88 283 Zeilen,
   1997–2020), liegen in `arbeit/envidat/`. Filter des Papers nachgerechnet, Zahlen stimmen.
   Lizenz ungeklärt (⚠️ zu prüfen): Rohdaten nicht ins Repo, nur Code und Download-Skript.
2. Baselines: Filter und 30 Merkmale des Papers übernehmen, Test = Winter 2018/19 und
   2019/20 (Spalte `set`), eigenes Validierungsset aus den Trainingswintern.
   Random Forest und Gradient Boosting, je auf beiden Dateien trainiert und ausgewertet.
   Masse: Macro-F1 (Hauptmass), Werte je Stufe, erwarteter Gefahrenwert,
   getrennt für Wallis und für Tage mit Stufenwechsel. **← nächster Schritt**
3. PyTorch-Modell: Sequenzmodell über die letzten Tage je Station, ordinale
   Verlustfunktion, auf der ganzen Schweiz trainiert, gleiche Auswertung wie in Schritt 2.
   Vortagesstufe nicht als Merkmal. SHAP für Baseline und PyTorch-Modell.
4. Ausbaustufe: 3D-Ansicht eines Walliser Gebiets mit `swissALTI3D`, mit historischen
   Testtagen statt Live-Daten; nur Hänge über 30° oberhalb der kritischen Höhe
   hervorheben, als regionale Stufe beschriften, Hinweis «nicht für Tourenentscheide».

Vor Schritt 2 zu prüfen (⚠️): Zenodo-Archiv von RAvaFcast (doi 10.5281/zenodo.10521973) –
enthält es den Winter 2020/21 als zusätzlichen Testwinter, und unter welcher Lizenz?

Nicht im Umfang: AvaFrame / Auslaufsimulation; Gelände-Features je Station;
Zusammenfassen je Warnregion (macht RAvaFcast bereits); Live-Vorhersage
(braucht Schneedeckensimulationen des SLF).

## Regeln

- **Nichts erfinden.** Unbelegtes als `⚠️ zu prüfen` markieren.
- Was im Chat entschieden wird, sofort festhalten (Datei oder `docs/Protokoll.md`),
  sonst ist es beim nächsten Fenster verloren.
- Zwischendateien nach `arbeit/`, nicht quer durchs Projekt.
