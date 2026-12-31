# Registro de cambios - GeelyHub

## 1.0.1
- Añadida compatibilidad con Debian 11, 12 y 13 Trixie (`os: 11..13.99`) y metadatos de idiomas en `info.json`.
- Actualizado `geely_api.py` (modo directo) para modelos híbridos **Starray EM-i (`P145-J1`)**: cálculo de autonomía de combustible y total, estado de techo solar (`sunroofOpenStatus`), filtrado del centinela `2047 min` cuando no está cargando y decimales completos en TPMS.
- Añadido reconocimiento automático del código `P145` (Starray EM-i) y `E22H` (EX2) en el widget.
- Documentación multilingüe (`en_US`, `es_ES`, `fr_FR`, `de_DE`, `it_IT`).

## 1.0.0
- Versión inicial para Jeedom Core 4.4+ con doble modo: **Hub** (cliente para `geely-hub`) y **Direct** (Geely Cloud).
- Widget automotriz para escritorio y móvil con 11 idiomas en `core/i18n/`.
