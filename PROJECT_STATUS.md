# Stato del progetto Trace-E

Ultimo aggiornamento documentale: 2026-12-07. Revisione del sorgente alla base `ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5`. Non sono state eseguite compilazioni, caricamenti o prove al banco durante questa revisione.

## MK1: avanzamento fisico riportato

| Parte | Stato | Cosa manca |
| --- | --- | --- |
| Corpo inferiore e quattro gambe | Assemblati; geometria originale Sesame | Verifica di movimento, verso, centraggio e limiti dei servi |
| Testa personalizzata | In lavorazione | Screenshot CAD, verifica ingombri, supporti display e BMS, calotta/coperchio |
| Vano batteria | Ancora da riprogettare | Misure utili reali, scelta pacco e fissaggio; verifica ricarica e alimentazione sotto carico |
| Elettronica MK1 | Configurazione di riferimento: DevKit V4 ESP32-WROOM-32, 8 MG90S, ST7735, MicroSD | Collaudo integrato di alimentazione, display, SD, servi e rete |

**MK2** resta una fase successiva: PCB unica prevista, nessun esito di progetto o collaudo registrato qui.

## Presente nel sorgente, da collaudare

| Funzione | Evidenza dal codice | Prova da registrare |
| --- | --- | --- |
| Otto servi e pose | PWM e sequenze di movimento | Un canale alla volta, poi movimento e tenuta dell'alimentazione |
| TFT e MicroSD | Bitmap incorporate, animazioni, accesso ai frame su SD, SPI condiviso | Display, SD e uso alternato sul cablaggio reale |
| Wi-Fi, captive portal, HTTP/API | Modalità AP e station, provisioning e comandi di controllo | Avvio AP, passaggio/fallback di rete e risposte attese |
| mDNS, OTA e seriale | Codice di annuncio, aggiornamento e diagnostica | Verifica separata su rete di prova e procedura di recupero OTA |

Nessun risultato di build pulita o collaudo integrato è registrato nei documenti consultati. Questo non esclude prove individuali fatte in precedenza. Non confondere assemblaggio con verifica funzionale.

Per l'ordine dei lavori vedere [TODO.md](TODO.md); per pinout, fonti del firmware e limiti consultare [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md).
