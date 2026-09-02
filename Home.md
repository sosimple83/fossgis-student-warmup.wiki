# 🏙️ Challenge 2: Flächenentsiegelung & Schwammstadt

Willkommen bei der Challenge 2 des Geodaten-Hackathons (#hack4GDI_DE). Diese Seite bietet euch alle relevanten Datenquellen, Starter-Projekte und Tutorials für eure Analyse.

## 🎯 Ziel & Arbeitsweise
- **80 % Standard-Track (Desktop-GIS):** Multikriterielle Entscheidungsanalyse (MCE) in QGIS oder ArcGIS Pro mit vorbereiteten Vektordaten.
- **20 % Advanced-Track (Code & Automation):** Eigene Python-Pipelines (`geopandas`), PostGIS-Queries oder QGIS-Modelle (`.model3`).
- **Jury-Pitch:** Interaktive Visualisierung der Ergebnisse über das bereitgestellte Streamlit-Dashboard.

---

## 📂 Datenpakete & Starter-Projekte

Alle Geodaten liegen bereinigt und georeferenziert im Ordner `/data` vor:

| Datenpaket | Inhalt | Status / Pfad |
| :--- | :--- | :--- |
| **Flächenpotenzial & Parks** | ALKIS Flurstücke (Öffentliche Hand), OSM Graues Band (Parkplätze), Parks > 2 ha | `data/mainz/` & `data/berlin_fk/` (Offline GPKG) |
| **Hintergrundkarten & Luftbilder** | Digitale Orthophotos (DOP) & TopPlusOpen Basiskarten | Per WMS eingebunden (siehe Setup-Anleitung) |
| **Erweiterte Kriterien (Optional)** | Klimadaten (LST/NDVI) & Sozialstruktur | Werden im Hackathon-Verlauf / Folgetermin vertieft |
| **Starter-Projekte** | Vorkonfigurierte QGIS-Projekte mit Layern & Symbolik | `mainz_starter.qgz`, `berlin_fk_starter.qgz` |

---

## 📚 Schritt-für-Schritt-Anleitungen
1. [[01-Starter-Setup-Offline-Export]] – In 5 Minuten zur ausfallsicheren lokalen Arbeitskopie
2. [[02-MCE-Filter-und-Verschneidungs-Spickzettel]] – Syntax-Vorlagen für QGIS-Filter, Puffer & Geoverarbeitung
3. [[03-Streamlit-Pitch-Viewer]] – Ergebnisse in 3 Klicks interaktiv vor der Jury präsentieren
4. [[04-Advanced-Track-Python-PostGIS]] – Für Programmierer, Automatisierungen & Abschlussarbeiten