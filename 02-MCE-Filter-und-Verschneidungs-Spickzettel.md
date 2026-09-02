# 📗 02. MCE-Filter- & Verschneidungs-Spickzettel

Dieser Spickzettel liefert euch die QGIS-Ausdrücke. Welche Kriterien ihr wie gewichtet, entscheidet ihr selbst als Team.

### 1. Öffentlichen Grund filtern (ALKIS)
Attributtabelle öffnen -> *Objekte über Ausdruck wählen* (`Ctrl + F3`):
```sql
"t_eigentuemer" ILIKE '%Kommune%' 
OR "t_eigentuemer" ILIKE '%Stadt%' 
OR "t_eigentuemer" ILIKE '%Land%' 
OR "t_eigentuemer" ILIKE '%Bezirk%' 
```

[Ausführliche Dokumentation der Ausdrücke](https://docs.qgis.org/3.44/en/docs/user_manual/expressions/functions_list.html)