Hier ist die extrem kompakte, aufgeräumte **Wiki-Startseite** inklusive der direkten Verlinkung auf eure automatisierte Geo-Pipeline und das Template, gefolgt von einer knackigen **Quickstart-Vorlage**.

---

### 1. Kompakter Entwurf für die Wiki-Startseite (`Home`)

Kopiere das in dein Wiki, damit es übersichtlich bleibt:

```markdown
# FOSSGIS Student Warm-up 🚀

Starthilfe für den Umstieg auf den Open-Source-Stack (PostGIS, QGIS, Python) für den [#hack4GDI_DE 2026](https://github.com/sosimple83/fossgis-student-warmup).

---

## 🛠️ Mitmachen in 3 Schritten (Wähle dein Zeit-Modell)

| Aufwand | Was du tust | Verlinkung / Ziel |
| :--- | :--- | :--- |
| **5–10 Min** | **Quickstart testen:** Docker-Setup lokal starten oder Typos korrigieren. | [Quickstart](#) |
| **30–60 Min** | **Schnipsel teilen:** Eine kurze *Recipe-Card* schreiben (z. B. PostGIS-Index). | Nutze das [_Template](https://github.com/sosimple83/fossgis-student-warmup/wiki/Vorlage-f%C3%BCr-neue-Seiten) |
| **ca. 2 Std** | **Mini-Projekt zeigen:** Eine komplette Daten-Pipeline dokumentieren. | [Geo-Pipelines](https://github.com/sosimple83/fossgis-student-warmup/wiki/Automatisierte-Geo%E2%80%90Pipelines%3A-Daten%E2%80%90Import-mit-Python-%26-PostGIS) |

> 💡 **Tipp für das Vernetzungstreffen (02.09.):** Klicke oben auf **„New Page“**, nutze das `_Template` und trage deinen Beitrag in die Sidebar ein!

---

## 📖 Inhaltsverzeichnis
1. **PostGIS für Einsteiger** (`ST_Buffer`, `ST_Intersection`, Joins)
2. **QGIS & PostGIS** (Verbindung zu `localhost`, Datenbank-Manager)
3. **Python & GeoPandas** (WFS-Streaming, DataFrames)

*(Tobey GIS & FOSSGIS Community)*

```

---

### 2. Vorlage für die Quickstart-Seite (`Quickstart`)

Erstelle im Wiki eine neue Seite namens `Quickstart` und füge diese extrem kurze, saubere Vorlage ein:

```markdown
# ⚡ Quick Start (In 5 Minuten startklar)

Hier bringst du die lokale Testumgebung (PostGIS + Streamlit) auf deinem Laptop zum Laufen.

### Voraussetzungen
* Docker & Docker Compose installiert

### Schritt 1: Repository klonen
```bash
git clone [https://github.com/sosimple83/fossgis-student-warmup.git](https://github.com/sosimple83/fossgis-student-warmup.git)
cd fossgis-student-warmup

```

### Schritt 2: Stack starten

```bash
docker compose up -d

```

### Schritt 3: Testen

* **PostgreSQL/PostGIS:** Läuft auf `localhost:5432`
* **Streamlit UI / App:** Öffne [[http://localhost:8501](https://www.google.com/search?q=http://localhost:8501)](https://www.google.com/search?q=http://localhost:8501) im Browser.

---

*Probleme beim Start? Schau in den [[Troubleshooting](https://www.google.com/search?q=Docker-Probleme)](https://www.google.com/search?q=Docker-Probleme)-Bereich.*

```

```