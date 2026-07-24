# Willkommen im FOSSGIS-Wiki für Einsteiger! 🚀

Hier sammeln wir mundgerechte Tutorials für Studierende, um den Umstieg von proprietären Systemen auf den Open-Source-Stack zu erleichtern.

**🤝 Wie du dieses Wiki mit Inhalt füllst (Mitwirkenden-Leitfaden)**
Du möchtest dieses Wiki mit eigenen Beiträgen befüllen und weißt nicht, wie viel Zeit du einplanen musst? Wir arbeiten mit drei klaren Modellen – wähle einfach die Stufe, die zu deinem Zeitbudget passt:

**Stufe 1: 5 bis 10 Minuten (Der Quickstart & Check)**
Konkretes Beispiel: * Der Mitwirkende öffnet die Quickstart-Seite im Wiki, kopiert sich den Befehl docker compose up -d in seine Konsole, lässt den PostGIS-Stack auf seinem Laptop hochfahren und sieht nach zwei Minuten die funktionierende Weboberfläche im Browser.

Oder: Er entdeckt im bestehenden Text einen Tippfehler im Dateipfad (/data_prep statt /data-prep) und korrigiert diesen direkt über den Bearbeiten-Button.

**Stufe 2: 30 bis 60 Minuten (Der Recipe-Maker / Code-Schnipsel)**
Konkretes Beispiel: * Der Mitwirkende erstellt eine neue Wiki-Seite zum Thema „Wie lege ich einen räumlichen Index in PostGIS an?“.

Er nutzt das Template und schreibt:

Ziel: Langsame Abfragen bei großen Geodaten-Tabellen beschleunigen.

Code-Schnipsel: CREATE INDEX idx_flurstuecke_geom ON flurstuecke USING GIST (geom);

Fehlerbehebung: Hinweis, dass vorab das Koordinatensystem (SRID) überprüft werden muss.

Er verlinkt die Seite in der Sidebar unter PostGIS für Einsteiger.

****Stufe 3: ca. 2 Stunden (Der Projekt-Showcase / Best Practice)****
Konkretes Beispiel: * Der Mitwirkende dokumentiert ein komplettes Mini-Projekt im Wiki: „Automatisierter Import von ALKIS-Geodaten via Python-Skript und GeoPandas nach PostGIS“.

Er baut eine vollständige Dokumentation auf:

Voraussetzungen: Python 3.11, GeoPandas und aktive PostgreSQL/PostGIS-Verbindung.

Vollständiger Ablauf: Bereitstellung des Python-Skripts, das die NAS/XML-Daten einliest, in ein GeoDataFrame konvertiert und direkt per to_postgis() in die Datenbank schreibt.

Troubleshooting: Behandlung von typischen Encoding-Fehlern (UTF-8 vs. ISO-8859-1) beim Einlesen deutscher Behördendaten.

Er testet das Skript einmal von A bis Z durch, fügt Screenshots und den Code bei, sodass es jeder Teilnehmer fehlerfrei nachbauen kann.

## 📖 Inhaltsverzeichnis (Hier suchen wir euren Input!)

### 1. 🦫 PostGIS für Einsteiger
*Wie übersetzen wir klassische Geoprocessing-Tools in performante SQL-Abfragen?*
* [ST_Buffer: Pufferzonen berechnen](PostGIS-ST_Buffer)
* [ST_Intersection: Flächen verschneiden](PostGIS-ST_Intersection)
* [Räumliche Joins leicht gemacht](PostGIS-Spatial-Joins)

### 2. 🔌 QGIS & PostGIS-Anbindung
*Wie hole ich die Daten aus der Datenbank auf den Bildschirm?*
* [Schritt-für-Schritt: Verbindung zu localhost herstellen](QGIS-Datenbankverbindung)
* [Datenbank-Manager in QGIS nutzen](QGIS-DB-Manager)

### 3. 🐍 Python & GeoPandas Quickstarts
*Daten-Pipelines schreiben ohne Klick-Marathon.*
* [ALKIS- und OSM-WFS-Dienste direkt streamen](Python-WFS-Streaming)
* [Spatially Enabled DataFrames für Einsteiger](Python-GeoPandas-Einstieg)

---
*Tipp fürs Vernetzungstreffen: Wähle einfach oben "New Page", erstelle eine der verlinkten Seiten und fülle sie mit deinem Lieblings-Code-Snippet!*