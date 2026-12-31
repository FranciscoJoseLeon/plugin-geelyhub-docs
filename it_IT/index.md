# Plugin GeelyHub per Jeedom

**GeelyHub** integra i tuoi veicoli Geely connessi (EV, PHEV / EM-i o ICE) in **Jeedom Core 4.4+**, offrendo telemetria in tempo reale, widget automotive moderno e comandi remoti sicuri.

Include **due modalità di funzionamento** in un unico plugin:
1. **Modalità Hub (`hub`, consigliata):** Si collega al tuo server centrale **Geely Hub** (Raspberry Pi / Docker, porta predefinita `8085`) per condividere la sessione tra famiglia, Home Assistant e Comandi Rapidi iOS senza disconnettere l'app ufficiale.
2. **Modalità Diretta (`direct`):** Si collega direttamente a Geely Cloud dal demone Python di Jeedom (`geelyhubd`), senza server esterno.

---

## Funzionalità principali

- **Telemetria in tempo reale:** Livello batteria (`soc`), autonomia elettrica (`range`), autonomia carburante e totale (`fuel_range`, `total_range`), stato di ricarica (`charging_status`), porte/bagagliaio/cofano/tetto apribile/finestrini, pressione TPMS (4 ruote), batteria 12V, temperature interna/esterna, coordinate GPS (`location`) e contachilometri (`odometer`).
- **Controllo remoto:** Blocco/sblocco porte (con conferma e PIN opzionale), climatizzazione (`climate_on` / `climate_off`, temperatura target, sbrinamento, G-Clean, sedili), bagagliaio, tetto apribile, ricarica programmata e localizzazione.
- **Modelli europei e globali:** Riconoscimento automatico di `EX5 / E5` (`E245`), `Starray EM-i` (`P145` / `G636`), `EX2` (`E22H`) e `Monjaro` (`KX11`).

---

## Installazione e configurazione

1. Installa **GeelyHub** dal Jeedom Market (o tramite file ZIP).
2. Apri **Plugin → Oggetti connessi → GeelyHub** e clicca su **Installa dipendenze**.
3. Scegli la **Modalità di connessione** (`Hub` con URL `http://<IP>:8085` + API Key `ghub_...` oppure `Direct` con email Geely + CAPTCHA/OTP).
4. Salva la configurazione, avvia il **Demone (`geelyhubd`)** e clicca su **Sincronizza veicoli**.

---

## Esclusione di responsabilità

- **Nessuna affiliazione ufficiale:** GeelyHub è un progetto indipendente non affiliato a Geely Auto.
- **Garanzia "così com'è" (AGPL):** Fornito senza garanzie; non lasciare mai bambini o animali incustoditi nel veicolo.
