# Historique des versions - GeelyHub

## 1.0.1
- Ajout de la compatibilité Debian 11, 12 et 13 Trixie (`os: 11..13.99`) et des langues dans `info.json`.
- Mise à jour de `geely_api.py` (mode direct) pour **Starray EM-i (`P145-J1`)** : calcul de l'autonomie carburant/totale, état du toit ouvrant (`sunroofOpenStatus`), filtrage de la valeur `2047 min` hors charge et décimales TPMS complètes.
- Détection automatique des codes `P145` (Starray EM-i) et `E22H` (EX2) dans le widget.
- Documentation multilingue (`en_US`, `es_ES`, `fr_FR`, `de_DE`, `it_IT`).

## 1.0.0
- Version initiale pour Jeedom Core 4.4+ avec double mode **Hub** et **Direct**, et 11 langues dans `core/i18n/`.
