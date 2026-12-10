# Protokoll

Ein Eintrag pro Sitzung, neueste oben: was entschieden wurde, was offen ist.

## 2026-12-10 – Paper gelesen, Datensatz gegen das Paper geprüft

Quelle: Pérez-Guillén et al. 2022, NHESS 22, 2031–2056 (PDF vollständig gelesen),
https://nhess.copernicus.org/articles/22/2031/2022/nhess-22-2031-2022.pdf

Die zwei Dateien:

- Gleiche Merkmale, unterschiedliche Labels. `data_rf1_forecast.csv` = Stufe aus dem
  Bulletin (Dforecast). `data_rf2_tidy.csv` = Teilmenge (Dtidy), bei der das SLF die Stufe
  mit Beobachter-Einschätzungen vor Ort, Lawinenbeobachtungen und Verifikationsstudien
  abgesichert hat (Anhang A). Nur rund 5 % der Labels wurden dabei geändert, sonst bestätigt.
- Stufe 4 in Dtidy nur bei belegter Lawinenaktivität; Stufe 1 nur jeden fünften Tag und
  ohne April. Dtidy ist dadurch ausgewogener, aber keine Zufallsstichprobe.

Geklärt:

- Stufe 5 wird im Paper mit Stufe 4 zusammengelegt: vier Klassen.
- `elevation_th` = kritische Höhe aus dem Bulletin. Stationen unterhalb sind in den
  Dateien bereits entfernt (selbst nachgerechnet). Exposition wird nicht berücksichtigt.
- Zeitbezug: Wetter = 24-h-Mittel von 18 Uhr bis 18 Uhr, Schneeprofil um 12 Uhr,
  Label = Bulletin für dieses Fenster. Das ist bereits ein Nowcast.
- Filter des Papers: Zeilen mit fehlenden Werten in den 30 gewählten Merkmalen weg,
  Schneehöhe `HS_mod` < 30 cm weg, Stufe 4 mit `HN72_24` < 30 cm weg.
  Selbst angewendet: ergibt exakt die Zahlen des Papers (RF1: 230 550 Training,
  25 848 Test, Test je Stufe 7574 / 9657 / 8020 / 597; RF2: 21 469 / 4072).
  Die EnviDat-Dateien enthalten also noch die ungefilterten Zeilen.
- 30 von 67 Merkmalen gewählt (Tabellen C1, C2). Fehlende Schwachschicht-Werte wurden
  mit dem Maximum aufgefüllt (bedeutet «keine Schwachschicht»).
- Modell: Random Forest, scikit-learn, Klassengewichte invers zur Häufigkeit,
  1000 Bäume (Tabelle B1), 5 zeitlich getrennte Folds, Auswahl nach Macro-F1.
- Ergebnisse Testset: RF1 gegen Dforecast Trefferquote 0,74 / Macro-F1 0,70;
  RF2 gegen Dtidy 0,78 / 0,75. F1 für Stufe 4: 0,57 bzw. 0,63.
- Obergrenze: Bulletin und Beobachter stimmen selbst nur in rund 75 % der Fälle überein.
- Schwächen laut Paper: Tage mit Stufenwechsel (0,67 bei Anstieg, 0,59 bei Rückgang,
  gegen 0,77 bei gleichbleibend), Ostschweiz, Altschneeproblem, Station gegen Region.
- Vortagesstufe als Merkmal hebt die Trefferquote auf 0,82, das Modell erkennt dann
  aber Wechsel kaum noch (0,43 / 0,29). Nicht verwenden.
- Andere Verfahren: «verschiedene getestet, Random Forest am besten», ohne Zahlen.
- Code des SLF: https://renkulab.io/gitlab/deapsnow/predictions_avalanche_danger-level_switzerland
- Keine Auswertung nach Kanton; Westen und Norden laut Paper über dem Durchschnitt.

Weiterhin ⚠️ zu prüfen:

- Lizenz der Daten (im Paper nicht genannt).
- Bedeutung von `warnreg` (Werte 15–21) und `sector_id`; im Paper nicht erklärt.
- 2 doppelte Station-Tag-Zeilen in `data_rf2_tidy.csv`.
- Folgepaper NHESS 25, 1331 (2025), auf der Paper-Seite als «Companion paper» verlinkt:
  nicht gelesen. https://nhess.copernicus.org/articles/25/1331/2025/
- Live-Betrieb: Die Merkmale brauchen SNOWPACK-Simulationen des SLF. Ob die aktuell
  öffentlich abrufbar sind, ist offen.

Vorschläge Claude für unseren Ansatz (noch nicht entschieden):

1. Vier Klassen wie im Paper, Filter des Papers übernehmen, Macro-F1 als Hauptmass.
2. Auf RF1 trainieren, auf beiden Testsets auswerten, zusätzlich nur Wallis.
3. PyTorch-Modell als Sequenzmodell über die letzten Tage je Station; gezielt die Tage
   mit Stufenwechsel auswerten.
4. Stufen als geordnete Grösse behandeln (ordinale Verlustfunktion).
5. Stationen je Warnregion zusammenfassen (im Paper als künftige Arbeit genannt).
6. Wahrscheinlichkeiten ausgeben und deren Kalibrierung prüfen.
7. 3D-Ansicht mit historischen Testtagen statt Live-Daten.

## 2026-12-10 – Roadmap angepasst

Von Max bestätigt, in `CLAUDE.md` («Stand») eingetragen:

- Vier Klassen statt fünf, Filter und 30 Merkmale des Papers, Macro-F1 als Hauptmass.
- Baselines auf beiden Dateien, eigenes Validierungsset, Auswertung zusätzlich für
  Wallis und Tage mit Stufenwechsel, erwarteter Gefahrenwert als zweite Grösse.
- PyTorch-Modell als Sequenzmodell mit ordinaler Verlustfunktion, SHAP für beide.
- 3D-Ansicht mit historischen Testtagen. Die Exposition steht nicht im Datensatz,
  deshalb nur kritische Höhe statt Kernzone.
- Gestrichen: Zusammenfassen je Warnregion, Live-Vorhersage, Kernzone als zweite Zielgrösse.

Nächster Schritt: Zenodo-Archiv prüfen, dann Schritt 2 (Baselines).

## 2026-12-10 – RAvaFcast-Paper gelesen

Quelle: Maissen, Techel, Volpi 2024, GMD 17, 7569–7593 (Zusammenfassung, Daten,
Methodenüberblick, Auswertung, Diskussion, Schluss gelesen; Abschnitte 4.2–5.3 zu
Interpolation und Aggregation nicht im Detail).
https://doi.org/10.5194/gmd-17-7569-2024

- Kein neuronales Netz. Drei Stufen: (1) derselbe Random Forest je Station,
  (2) räumliche Interpolation mit Gauss-Prozess auf 1-km-Raster, (3) Zusammenfassen
  je Warnregion inklusive Höhengrenze.
- Ergebnis: mittlere Tagestrefferquote 66 % (ganzes Gebiet), 70 % in den Alpen;
  Macro-F1 0,673. F1 für Stufe 4 in den Alpen 0,698, besser als der Random Forest allein.
- Der nachgebaute Random Forest erreicht dort nur 0,699 (Validierung) und 0,707 (Test)
  statt 0,74 – leicht anderer Datensatz und neuere SNOWPACK-Version. Auch die Autoren
  treffen die Zahl von 2022 also nicht genau.
- Aufteilung dort: Training bis 2017/18, Validierung 2018/19 und 2019/20,
  Test 2020/21. Sauberer als im Paper von 2022, das ohne eigenes Validierungsset arbeitet.
- Geländemerkmale (Höhe, Neigung, Krümmung, Exposition auf 1–32 km) wurden für die
  Interpolation getestet; am besten war nur Lage plus Höhe. Stützt unsere Entscheidung,
  Geländemerkmale wegzulassen.
- Höhenmodell dort EU-DEM v1.1 statt swissALTI3D (reicht über die Landesgrenze).
- Ordinales Modell oder Regression auf den Zwischenstufen: ausdrücklich als künftige
  Arbeit genannt, nicht umgesetzt. Die Klassifikation selbst behandelt die Stufen
  als unabhängige Klassen.
- Engpass laut Autoren: die Güte des Klassifikators in Stufe 1. Genau dort setzt
  unser Vorhaben an.
- Code und Daten: https://doi.org/10.5281/zenodo.10521973 – laut Paper mit allen
  nötigen Datensätzen. ⚠️ zu prüfen: Enthält das Archiv den Winter 2020/21 und die
  MeteoSchweiz-Stationen, und unter welcher Lizenz steht es? Das könnte einen
  zusätzlichen Testwinter liefern und die Lizenzfrage klären.

Stand der Vorschläge nach allen drei Papern:

- Offen und nicht vorweggenommen: Sequenzmodell / Deep Learning als Klassifikator,
  ordinale Zielgrösse, Vergleichszahlen für Gradient Boosting, Auswertung Wallis,
  Schwerpunkt Tage mit Stufenwechsel.
- Schon vorhanden beim SLF: Wahrscheinlichkeiten / erwarteter Gefahrenwert,
  Zusammenfassen je Warnregion, Exposition, Wetterprognose als Eingabe, SHAP.

## 2026-12-10 – Folgepaper 2025 gelesen

Quelle: Pérez-Guillén, Techel, Volpi, van Herwijnen 2025, NHESS 25, 1331–1351
(Einleitung, Methoden, Hauptergebnisse, Diskussion ab 7.2.2, Schluss und Anhang gelesen;
Abschnitte 5.3 bis 7.2.1 nur überflogen).
https://nhess.copernicus.org/articles/25/1331/2025/

- Kein neues Modell. Ausgewertet wird der Random Forest RF 2 (auf Dtidy trainiert)
  im Live-Test im Winter 2020/21. Das SLF hat sich also für das Modell mit den
  geprüften Labels entschieden.
- Übereinstimmung mit dem Bulletin: rund 70 % (in der Kernzone), im Nowcast und mit
  Wetterprognose (COSMO-1) etwa gleich gut. Abweichungen meist eine Stufe zu tief.
- Aus den Klassenwahrscheinlichkeiten wird ein stetiger «erwarteter Gefahrenwert»
  berechnet; Korrelation mit den Zwischenstufen (−, =, +) des SLF ≥ 0,86.
  Zwischenstufen seit Winter 2022/23 im Bulletin veröffentlicht.
- Vorhersagen auch für vier virtuelle Hangexpositionen (N, E, S, W, 38°); ausserhalb
  der Kernzone sinkt die Übereinstimmung deutlich.
- Erklärbarkeit mit SHAP. Wichtigste Merkmale: Neuschnee- und Triebschneesummen,
  `min_ccl_pen`. Stabilitätsindizes tragen wenig bei.
- Bestätigte Schwäche: Altschneeproblem (PWL). Das Modell senkt die Stufe dort
  schneller als das Bulletin. Die Autoren empfehlen bessere Stabilitätsmerkmale
  (Mayer et al. 2022, 2023), kein anderes Modellverfahren.
- Tagesmittel erfassen rasche Änderungen von Temperatur und Strahlung nicht (Abschnitt 7.2.1).
- Seit Winter 2021/22 läuft das Modell im operativen Dienst des SLF, alle 3 Stunden.
  Die Labels ab dann sind vom Modell beeinflusst und taugen nicht mehr als unabhängiger Test.
- Zusammenfassen je Warnregion gibt es bereits: Maissen et al. 2024 (RAvaFcast,
  GMD 17, 7569, https://doi.org/10.5194/gmd-17-7569-2024). Nicht gelesen, ⚠️ zu prüfen,
  auch ob dort ein neuronales Netz eingesetzt wird.
- Code des Live-Betriebs: https://gitlabext.wsl.ch/perezg/deapsnow_live_v1
- Datensatz unverändert envidat.330. Lizenz der Daten auch hier nicht genannt;
  das Paper selbst steht unter CC BY 4.0.

Folgen für die Vorschläge vom selben Tag:

- Vorschlag 5 (je Warnregion) und 6 (Wahrscheinlichkeiten) sind beim SLF schon umgesetzt,
  also nichts Neues. Als Vergleichsgrösse übernehmen: erwarteter Gefahrenwert.
- Weiterhin in beiden Papern nicht gemacht: Sequenzmodell / Deep Learning auf diesen Daten,
  ordinale Zielgrösse, Vergleichszahlen für andere Verfahren, Auswertung für das Wallis
  und für Tage mit Stufenwechsel als Schwerpunkt.
- Neu: SHAP für beide Modelle; Auswertung getrennt nach Lawinenproblem ist mit unseren
  Daten nicht möglich (Lawinenproblem fehlt im Datensatz).

## 2026-12-08 – Schritt 1: Datenprüfung EnviDat

Geladen nach `arbeit/envidat/` (nicht im Git), Quelle DOI 10.16904/envidat.330:

- `data_rf1_forecast.csv` (177 MB): 292 837 Zeilen, 78 Spalten, 130 IMIS-Stationen,
  1997-11-11 bis 2020-05-04. Label = Gefahrenstufe aus dem Bulletin (trocken).
- `data_rf2_tidy.csv` (16,5 MB): 29 296 Zeilen, 129 Stationen, 2001-12-01 bis 2020-04-23.
  Label = qualitätsgeprüfte Teilmenge. Fünf Spalten sind komplett leer
  (`Qg_mean`, `mAlbedo_mean`, `MS_Soil_Runoff_mean`, `TS3_mean`, `TS4_mean`).

Eine Zeile = eine Station an einem Tag: Tagesmittel Wetter, Kennwerte der simulierten
Schneedecke, `dangerLevel`, `elevation_th`, `sector_id`, `warnreg`, `set`.
Spalte `set` gibt den Split des Papers vor: Training Winter 1997/98–2017/18,
Test Winter 2018/19 und 2019/20 (saisonweise).

Wallis (Zuordnung über Kanton `VS` in der SLF-Stationsliste,
https://measurement-api.slf.ch/public/api/imis/stations):

| | RF1 | RF2 |
|---|---|---|
| Stationen | 33 | 33 |
| Zeilen | 88 283 (30 %) | 9 364 (32 %) |
| Stufe 1 / 2 / 3 / 4 / 5 | 14 669 / 37 619 / 33 869 / 2 041 / 85 | 2 461 / 2 937 / 3 354 / 589 / 23 |
| Train / Test | 77 650 / 10 633 | 7 492 / 1 872 |

Befund:

- Tor bestanden, was die Daten betrifft: Wallis ist mit 33 Stationen über 23 Winter gut abgedeckt.
- Stufen 4 und 5 sind selten (Wallis RF1: 2,3 % und 0,1 %). Trefferquote allein reicht
  als Mass nicht; je Stufe auswerten.
- Daten enden im Mai 2020. Ein Nowcast für «heute» braucht später aktuelle Eingaben
  (Wetter und Schneedeckensimulation) – Quelle dafür ⚠️ zu prüfen.
- Nur trockene Lawinen; Nassschnee ist nicht enthalten.
- 12 Stationscodes fehlen in der heutigen Stationsliste (BED2, SAA3, NEN2, DAV5, GUT3,
  ROT2, ROA4, RNZ2, VMA2, GUG2, BIN2, AUE2; zusammen 16 101 Zeilen in RF1).
  Kanton unbekannt, ⚠️ zu prüfen – einige könnten im Wallis liegen.
- Bedeutung von `warnreg` (Werte 15–21) und `elevation_th` (in RF1 bei 33 692 Zeilen leer):
  ⚠️ zu prüfen im Paper.
- Lizenz nicht geklärt: EnviDat nennt nur «WSL Data Policy», der Link zum Text liefert 404.
  Bis das geklärt ist: Rohdaten nicht ins Repo, nur Code und ein Download-Skript.
  Zitat laut EnviDat-Seite: Pérez-Guillén et al. (2022), EnviDat, doi:10.16904/envidat.330.

Entschieden (Max, 2026-12-10): Gradient Boosting (XGBoost oder LightGBM) läuft in
Schritt 2 als zweite Baseline neben dem Random Forest mit.

Nächster Schritt: Schritt 2 der Roadmap – Python-Umgebung anlegen, Download-Skript,
Random-Forest- und Gradient-Boosting-Baseline mit dem Split des Papers, Auswertung
Schweiz und Wallis getrennt.

## 2026-12-08 – Projektstart geklärt

Entschieden (Max):

- Zielgrösse: Gefahrenstufe 1–5 (regional, wie SLF-Bulletin).
- Horizont: Nowcast für den aktuellen Tag.
- Technik: Python mit Deep Learning (PyTorch, Windows-PC mit GPU).
- Anlass: Portfolio / Bewerbung. Keine Frist genannt.

Datenquellen (per Websuche gefunden, Seiten selbst noch nicht geöffnet – Inhalte ⚠️ zu prüfen):

- Hauptquelle: «Weather, snowpack and danger ratings data for automated avalanche
  danger level predictions», SLF/EnviDat, DOI 10.16904/envidat.330, CSV, WSL Data Policy.
  https://www.envidat.ch/dataset/54d7dc19-e70c-4998-bfb6-caffe41c83e6
- Referenzpaper dazu: Pérez-Guillén et al. 2022, NHESS 22, 2031. Random Forest,
  Trefferquote laut Paper 72–78 %. Dient als Vergleichswert.
  https://nhess.copernicus.org/articles/22/2031/2022/nhess-22-2031-2022.html
- SLF-Bulletin als CAAML und Warnregionen als GeoJSON:
  https://aws.slf.ch/api/bulletin/caaml · https://aws.slf.ch/api/warningregion/
  Nutzungsbedingungen: https://slf.ch/en/services-and-products/slf-data-service
  (Quellenangabe SLF Pflicht; offene Lizenz ⚠️ zu prüfen).
- SLF-Messdaten: https://measurement-api.slf.ch (Umfang, historische Tiefe ⚠️ zu prüfen).
- MeteoSchweiz-Stationsdaten, Open Data, Quellenangabe «MeteoSchweiz»:
  https://opendatadocs.meteoswiss.ch/a-data-groundbased/a1-automatic-weather-stations
- Nicht gewählt, zur Info: Nassschneelawinen-Datensatz (DOI 10.16904/envidat.384),
  Lawinenunfälle seit 1970/71 (DOI 10.16904/envidat.411).

Roadmap (von Max bestätigt):

1. Datenprüfung als Tor: Wallis-Abdeckung und Lizenz des EnviDat-Datensatzes.
   Reicht es nicht, Ausweichen auf Bulletin-Archiv plus Messdaten.
2. Saisonweiser Split, Random-Forest-Baseline, Vergleich mit dem Referenzpaper.
3. PyTorch-Modell: auf der ganzen Schweiz trainieren, auf dem Wallis auswerten.
   Grund: Wallis allein liefert für Deep Learning vermutlich zu wenig Daten (⚠️ zu prüfen in Schritt 1).
4. Ausbaustufe: 3D-Ansicht eines Walliser Gebiets mit `swissALTI3D`. Nur Hänge über 30°
   in der Kernzone hervorheben, als regionale Stufe beschriften, Hinweis «nicht für
   Tourenentscheide». Optional Kernzone (Expositionen, Höhenlage) als zweite Zielgrösse.

Verworfen (aus einem von Max eingebrachten Vorschlag):

- AvaFrame / Auslaufsimulation: andere Fragestellung, kein Bezug zum Vorhersagemodell.
  Angaben «BFW und SLF» und «Voellmy-Salm» im Vorschlag ⚠️ zu prüfen.
- Gelände-Features je Station: statisch, erklären die Tagesänderung der Stufe nicht.
  Erst sinnvoll zusammen mit der Kernzone.

Offen:

- Deckt der EnviDat-Datensatz das Wallis ausreichend ab (welche Stationen, welcher Zeitraum)? ⚠️ zu prüfen
- Dürfen Daten oder nur Code ins öffentliche Repo (WSL Data Policy)? ⚠️ zu prüfen
- Räumliche Einheit: Station oder Warnregion.
- Lizenz und Datenmenge von `swissALTI3D`: ⚠️ zu prüfen (erst für Schritt 4 nötig).

Nächster Schritt: EnviDat-Datensatz nach `arbeit/` laden und Spalten, Zeitraum,
Wallis-Stationen und Lizenz prüfen.

## 2026-12-08

- Projekt angelegt.
