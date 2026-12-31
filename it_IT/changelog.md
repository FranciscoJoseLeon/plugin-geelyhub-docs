# Registro delle modifiche - GeelyHub

## 1.0.1
- Aggiunta compatibilità con Debian 11, 12 e 13 Trixie (`os: 11..13.99`) e lingue in `info.json`.
- Aggiornato `geely_api.py` (modalità diretta) per **Starray EM-i (`P145-J1`)**: calcolo autonomia carburante/totale, stato tetto apribile (`sunroofOpenStatus`), filtro del valore sentinella `2047 min` e decimali TPMS completi.
- Rilevamento automatico di `P145` (Starray EM-i) e `E22H` (EX2) nel widget.
- Documentazione multilingua (`en_US`, `es_ES`, `fr_FR`, `de_DE`, `it_IT`).

## 1.0.0
- Versione iniziale per Jeedom Core 4.4+ con doppia modalità **Hub** e **Direct** e 11 lingue in `core/i18n/`.
