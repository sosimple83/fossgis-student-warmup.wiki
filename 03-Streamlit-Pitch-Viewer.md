# 📙 03. Streamlit Pitch-Viewer

Das bereitgestellte Streamlit-Dashboard dient euch als interaktives Präsentations- und Visualisierungs-Tool, um eure statischen GIS-Ergebnisse vor der Jury lebendig zu machen.

---

## 🎯 3-Schritte-Workflow

1. **Analyse in QGIS durchführen:**
   Führt eure Multikriterielle Analyse (MCE) in QGIS (oder ArcGIS Pro) durch. Welche Kriterien (Hitze, Soziales, Entsiegelung) ihr wie gewichtet, entscheidet ihr im Team.
2. **Ergebnis-Layer exportieren:**
   Speichert euren finalen Ergebnis-Layer als Vektordatei ab:
   - **Pfad:** `data/ergebnis.geojson` (oder `data/ergebnis.gpkg`)
   - **Empfohlene Attribute:** `standort`, `stadt`, `flaeche_m2`, `prioritaet` (Hoch/Mittel/Niedrig), `gesamt_score`, `massnahme`.
3. **Dashboard starten:**
   Öffnet ein Terminal im Hauptverzeichnis des Repositories:
   ```bash
   streamlit run app/app.py