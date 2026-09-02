# 📘 01. Starter-Setup (Offline-Export)

Um unabhängig von Konferenz-WLAN und Server-Latenzen zu arbeiten, exportiert ihr zu Beginn eure Arbeitskopie als lokales GeoPackage.

### Klick-Anleitung:
1. Öffnet `mainz_starter.qgz` (EPSG:25832) oder `berlin_fk_starter.qgz` (EPSG:25833) in **QGIS**. *(Daten liegen unter f"data/{stadt}/{stadt}.gpkg")*
2. Rechtsklick auf den Layer `ALKIS Flurstücke` -> **Exportieren** -> **Objekte speichern als...** *(geeigneten Ordner auswählen)*
3. Parameter wählen:
   - **Format:** `GeoPackage`
   - **Dateiname:** `data/work_data.gpkg`
   - **Layername:** `alkis_flurstuecke`
   - **KBS:** Layer-KBS beibehalten
4. Klickt auf **OK**. Wiederholt dies für weitere Live-Dienste nach Bedarf.

> **Tipp:** Alle weiteren Verschneidungen und Analysen führt ihr direkt auf eurer lokalen Datei `data/work_data.gpkg` durch.