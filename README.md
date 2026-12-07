# Trace-E

Trace-E è un quadrupede sperimentale derivato da [Sesame Robot](https://github.com/dorianborian/sesame-robot) di [Dorian Todd](https://www.doriantodd.com/). MK1 conserva il corpo inferiore e le gambe Sesame, con una testa personalizzata in lavorazione e un firmware PlatformIO per ESP32. Il vano batteria resta da riprogettare.

| Versione | Stato |
| --- | --- |
| **MK1** | Prototipo in integrazione: AZ-Delivery DevKit V4 (ESP32-WROOM-32), otto MG90S, TFT ST7735 160×128 e MicroSD. Corpo e gambe assemblati; testa e collaudo integrato ancora aperti. |
| **MK2** | Evoluzione prevista con PCB unica. Non è la configurazione attuale di MK1. |

## Orientarsi nel progetto

- [Stato del progetto](PROJECT_STATUS.md): cosa è stato assemblato, cosa è nel sorgente, cosa non è ancora collaudato.
- [Contesto tecnico](PROJECT_CONTEXT.md): hardware, pinout, firmware, rete e periferiche.
- [Decisioni tecniche](TECHNICAL_DECISIONS.md) e [attività da completare](TODO.md).
- [Catalogo delle espressioni TFT](docs/trace-e/expressions.md): emozioni, animazioni, Talk Mode e frame su MicroSD.
- [Indice documentazione](docs/README.md) e [percorso per immagini e render Trace-E](docs/images/trace-e/README.md).

## Firmware MK1

Il target si trova in [`firmware/260905-172052-az-delivery-devkit-v4/`](firmware/260905-172052-az-delivery-devkit-v4/platformio.ini), non nel percorso Arduino del progetto originale. In una copia di lavoro, il solo comando di compilazione da radice è:

```sh
pio run -d firmware/260905-172052-az-delivery-devkit-v4 -e az-delivery-devkit-v4
```

Per questo target serve un `src/secret.h` locale e ignorato da Git, con le definizioni `OTA_PASSWORD`, `WIFI_SSID` e `WIFI_PASSWORD`. Per una compilazione isolata usare valori sintetici, con SSID e password Wi-Fi vuoti. Non committare il file. Il comando non carica il firmware né avvia OTA; l'esito di una build pulita non è ancora registrato.

Nel codice sono presenti animazioni TFT, gestione dei frame su MicroSD, controllo web via access point, collegamento opzionale a una rete Wi-Fi, mDNS e OTA. La presenza nel sorgente non equivale a verifica sul robot.

## Origine, guide e licenza

Il progetto originale è **Sesame Robot**, di **Dorian Todd**. La [guida di montaggio](docs/build-guide/README.md), il [cablaggio](docs/wiring-guide/README.md), i file CAD/STL, la distinta e gli strumenti Sesame restano nel repository come riferimenti storici: non sono istruzioni validate per l'elettronica o la testa di Trace-E MK1. Il [README precedente del fork](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/README.md) conserva anche la descrizione storica delle espressioni TFT e i collegamenti originali.

Licenza e attribuzioni esistenti: [Apache License 2.0](LICENSE).
