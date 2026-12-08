# Protokoll

Ein Eintrag pro Sitzung, neueste oben: was entschieden wurde, was offen ist.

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
