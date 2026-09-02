
---

### Seite 4: `03-Streamlit-Pitch-Viewer.md`

```markdown
# 📙 03. Streamlit Pitch-Viewer

Nutzt das mitgelieferte Dashboard, um eure Ergebnisse interaktiv vor der Jury vorzuführen.

### Schritt 1: Ergebnis aus QGIS exportieren
Speichert euren final bewerteten Layer als Datei ab:
- **Pfad:** `data/ergebnis.geojson` (oder `data/ergebnis.gpkg`)
- **Pflicht-Attribute:** `standort`, `stadt`, `flaeche_m2`, `prioritaet` (Hoch/Mittel/Niedrig), `gesamt_score`, `massnahme`.

### Schritt 2: Dashboard starten
Öffnet ein Terminal im Hauptverzeichnis des Repositories:
```bash
streamlit run app.py