# Plugin GeelyHub pour Jeedom

**GeelyHub** intègre vos véhicules Geely connectés (EV, PHEV / EM-i ou ICE) dans **Jeedom Core 4.4+**, avec télémétrie en temps réel, widget automobile moderne et commandes à distance sécurisées.

Il propose **deux modes de fonctionnement** dans un seul plugin :
1. **Mode Hub (`hub`, recommandé) :** Se connecte à votre serveur central **Geely Hub** (Raspberry Pi / Docker, port par défaut `8085`) afin de partager la session entre la famille, Home Assistant et les Raccourcis iOS sans déconnecter l'application officielle.
2. **Mode Direct (`direct`) :** Se connecte directement à Geely Cloud depuis le démon Python de Jeedom (`geelyhubd`), sans serveur externe.

---

## Fonctionnalités principales

- **Télémétrie en temps réel :** Niveau de batterie (`soc`), autonomie électrique (`range`), autonomie carburant et totale (`fuel_range`, `total_range`), état de charge (`charging_status`), ouvrants/coffre/capot/toit ouvrant/vitres, pressions TPMS (4 roues), batterie 12V, températures intérieure/extérieure, coordonnées GPS (`location`), odomètre (`odometer`) et dernière synchronisation (`last_update`).
- **Contrôle à distance :** Verrouillage/déverrouillage des portes (avec confirmation et code PIN optionnel), climatisation (`climate_on` / `climate_off`, température cible, dégivrage, G-Clean, sièges), coffre, toit ouvrant, charge programmée, localisation et actualisation (`refresh`).
- **Modèles européens et globaux :** Détection automatique `EX5 / E5` (`E245`), `Starray EM-i` (`P145` / `G636`), `EX2` (`E22H`) et `Monjaro` (`KX11`).

---

## Installation et configuration

1. Installez **GeelyHub** depuis le Jeedom Market (ou via fichier ZIP).
2. Ouvrez **Plugins → Objets connectés → GeelyHub** et cliquez sur **Installer les dépendances**.
3. Dans la **Configuration du plugin** :
   - Choisissez le **Mode de connexion** :
     - **`Hub`** : renseignez l'URL de votre Geely Hub (ex. `http://192.168.0.102:8085`) et votre **API Key** (`ghub_...`).
     - **`Direct`** : saisissez votre email Geely, région (`EU`, `GLOBAL`, `APAC`), code pays ISO-2 (`FR`, `ES`) et suivez l'assistant CAPTCHA + OTP par email.
   - Définissez l'**Intervalle d'interrogation** (recommandé : `5` minutes) et le **Port socket local** (`55100`).
4. Enregistrez et démarrez le **Démon (`geelyhubd`)**.
5. Cliquez sur **Synchroniser les véhicules** pour découvrir vos équipements.

---

## Avertissement et limitation de responsabilité

- **Aucune affiliation officielle :** GeelyHub est un plugin indépendant non affilié à Geely Auto ni à Zhejiang Geely Holding Group.
- **Garantie « en l'état » (AGPL) :** Fourni sans garantie ; l'utilisateur est seul responsable des commandes à distance et de l'état de la batterie 12V.
- **Sécurité :** Ne laissez jamais d'enfants ou d'animaux sans surveillance dans le véhicule.
