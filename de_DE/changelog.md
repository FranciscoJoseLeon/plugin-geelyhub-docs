# Änderungsprotokoll - GeelyHub

## 1.0.1
- Unterstützung für Debian 11, 12 und 13 Trixie (`os: 11..13.99`) sowie Sprachmetadaten in `info.json` hinzugefügt.
- `geely_api.py` (Direkt-Modus) für **Starray EM-i (`P145-J1`)** aktualisiert: Kraftstoff-/Gesamtreichweite, Schiebedach-Status (`sunroofOpenStatus`), Filter für `2047 min` im Ruhezustand und volle TPMS-Dezimalstellen.
- Automatische Modellerkennung für `P145` (Starray EM-i) und `E22H` (EX2) im Widget.
- Mehrsprachige Dokumentation (`en_US`, `es_ES`, `fr_FR`, `de_DE`, `it_IT`).

## 1.0.0
- Erstveröffentlichung für Jeedom Core 4.4+ mit **Hub**- und **Direct**-Modus sowie 11 Sprachen in `core/i18n/`.
