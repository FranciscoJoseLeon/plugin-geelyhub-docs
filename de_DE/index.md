# GeelyHub Plugin für Jeedom

**GeelyHub** integriert Ihre vernetzten Geely-Fahrzeuge (EV, PHEV / EM-i oder ICE) in **Jeedom Core 4.4+** mit Echtzeit-Telemetrie, modernem Automotive-Widget und sicheren Fernbefehlen.

Es bietet **zwei Betriebsmodi** in einem einzigen Plugin:
1. **Hub-Modus (`hub`, empfohlen):** Verbindet sich mit Ihrem zentralen **Geely Hub** Server (Raspberry Pi / Docker, Standardport `8085`), sodass Familie, Home Assistant und iOS-Kurzbefehle die Sitzung ohne Abmeldung teilen.
2. **Direkt-Modus (`direct`):** Verbindet sich über den Python-Daemon (`geelyhubd`) direkt mit der Geely Cloud.

---

## Hauptfunktionen

- **Echtzeit-Telemetrie:** Batteriestand (`soc`), elektrische Reichweite (`range`), Kraftstoff- und Gesamtreichweite (`fuel_range`, `total_range`), Ladestatus (`charging_status`), Türen/Kofferraum/Motorhaube/Schiebedach/Fenster, Reifendruck TPMS (4 Räder), 12V-Batterie, Innen-/Außentemperatur, GPS (`location`), Kilometerstand (`odometer`).
- **Fernsteuerung:** Ver-/Entriegeln (mit Bestätigung & optionaler PIN), Klimatisierung (`climate_on` / `climate_off`, Zieltemperatur, Entfroster, G-Clean, Sitzheizung/-lüftung), Kofferraum, Schiebedach, geplantes Laden und Fahrzeugsuche.
- **Europäische & globale Modelle:** Automatische Erkennung von `EX5 / E5` (`E245`), `Starray EM-i` (`P145` / `G636`), `EX2` (`E22H`) und `Monjaro` (`KX11`).

---

## Installation & Konfiguration

1. Installieren Sie **GeelyHub** über den Jeedom Market (oder als ZIP-Datei).
2. Öffnen Sie **Plugins → Vernetzte Objekte → GeelyHub** und klicken Sie auf **Abhängigkeiten installieren**.
3. Wählen Sie den **Verbindungsmodus** (`Hub` mit URL `http://<IP>:8085` + API-Key `ghub_...` oder `Direct` mit Geely-E-Mail + CAPTCHA/OTP).
4. Speichern Sie die Konfiguration, starten Sie den **Daemon (`geelyhubd`)** und klicken Sie auf **Fahrzeuge synchronisieren**.

---

## Haftungsausschluss

- **Keine offizielle Partnerschaft:** GeelyHub ist ein unabhängiges Community-Projekt ohne Verbindung zu Geely Auto.
- **Nutzung auf eigene Gefahr (AGPL):** Keine Gewährleistung; lassen Sie niemals Kinder oder Tiere unbeaufsichtigt im Fahrzeug.
