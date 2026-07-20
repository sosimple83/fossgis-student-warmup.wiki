Checkliste zur Lösung:

**Spatial Index:** Hast du einen GIST-Index auf der Geometrie-Spalte? (CREATE INDEX idx_geom ON table USING GIST (geom);)

**Hardware:** Prüfe den RAM-Verbrauch deines Docker-Containers. (Empfehlung: Min. 8GB RAM für Geodaten-Prozesse).

**SRID-Check:** Stimmen die Koordinatensysteme überein? Nutze ST_Transform in deinen Views, um on-the-fly zu konvertieren.

**Tipp:** Wenn die DB lahmt, ist meistens ein fehlender Index schuld.