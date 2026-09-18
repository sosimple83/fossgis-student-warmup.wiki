# 🏙️ Challenge 2: Flächenentsiegelung & Schwammstadt (#hack4GDI_DE)

Willkommen bei der Challenge 2 des Geodaten-Hackathons (**#hack4GDI_DE**). In diesem Repository findet ihr alle Grundlagen, Starter-Projekte und Leitfäden, um versiegelte Verkehrsräume in multifunktionale Schwammstadt-Elemente zu transformieren.

---

### 🚀 Schnellstart in 3 Schritten

1. **Aufgabe & Story verstehen:**
   Lest euch das kommunale Planungsmandat und die Leitfragen in [`docs/CHALLENGE_STORY.md`](https://github.com/sosimple83/fossgis-student-warmup/blob/main/docs/CHALLENGE_STORY.md) durch.
2. **Daten in QGIS laden & analysieren:**
   Öffnet das passende vorkonfigurierte QGIS-Projekt (`mainz_starter.qgz` oder `berlin_fk_starter.qgz`) oder zieht die GeoPackage-Dateien direkt per Drag & Drop in QGIS:
   * **Mainz:** `data/mainz/mainz_base.gpkg`
   * **Berlin FK:** `data/berlin_fk/berlin_fk_base.gpkg`
   *(Den Klickpfad und fertige SQL-Filter findet ihr im [QGIS-Spickzettel](02-MCE-Filter-und-Verschneidungs-Spickzettel)).*
3. **Dashboard für den Pitch starten:**
   ```bash
   pip install -r requirements.txt
   streamlit run app/app.py


🎯 Ziel & Arbeitsweise
80 % Standard-Track (Desktop-GIS): Multikriterielle Entscheidungsanalyse (MCE) in QGIS (oder ArcGIS Pro) mit den vorbereiteten Vektordaten. Filterung, Pufferung und Verschneidung bis zur Priorisierung.

20 % Advanced-Track (Code & Automation): Eigene Python-Pipelines (geopandas), PostGIS-Queries oder visuelle Modellierung mit dem QGIS Graphical Modeler (.model3).

Jury-Pitch: Interaktive Präsentation der finalen data/ergebnis.geojson über das integrierte Streamlit-Dashboard (kein Folien-Stress).

### 📁 Datenpakete & Starter-Projekte

Alle Geodaten liegen bereinigt, topologisch geprüft und georeferenziert im Ordner `data/` vor:

| Datenpaket | Inhalt | Status / Pfad |
| :--- | :--- | :--- |
| **Flächenpotenzial & Parks** | ALKIS-Flurstücke (Öffentliche Hand), OSM Graues Band (Parkplätze), Parks > 2 ha | `data/mainz/` & `data/berlin_fk/` (Offline GPKG) |
| **Hintergrundkarten & Luftbilder** | Digitale Orthophotos (DOP) & TopPlusOpen Basiskarten | Per WMS schlüsselfertig in Projekten eingebunden |
| **Erweiterte Kriterien (Klima)** | Klimadaten / Hitzeinseln (LST/NDVI) zur Verschneidung | In den Basispaketen enthalten |
| **Validierung & Ground Truth** | Reale, bereits umgesetzte Schwammstadt-Projekte (z. B. Blücherstraße, Bergmannkiez) | `data/benchmark_entsiegelung.geojson` |
| **Starter-Projekte** | Vorkonfigurierte QGIS-Projekte mit Layern, Styles und Symbolik | `mainz_starter.qgz`, `berlin_fk_starter.qgz` |





📚 Schritt-für-Schritt-Anleitungen

[01-Starter-Setup-Offline-Export](https://www.google.com/search?q=01-Starter-Setup-Offline-Export&utm_source=gemini) – In 5 Minuten zur ausfallsicheren lokalen Arbeitskopie.

[02-MCE-Filter-und-Verschneidungs-Spickzettel](https://www.google.com/search?q=02-MCE-Filter-und-Verschneidungs-Spickzettel&utm_source=gemini) – Syntax-Vorlagen für QGIS-Filter, Puffer, Feldrechner und Troubleshooting.

[03-Streamlit-Pitch-Viewer](https://www.google.com/search?q=03-Streamlit-Pitch-Viewer&utm_source=gemini) – Ergebnisse in 3 Klicks interaktiv vor der Jury präsentieren.

[04-Advanced-Track-Python-PostGIS](https://www.google.com/search?q=04-Advanced-Track-Python-PostGIS&utm_source=gemini) – Für Automatisierungen, PostGIS-Workflows und weiterführende Abschlussarbeiten.
