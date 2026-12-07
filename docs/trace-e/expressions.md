# Espressioni TFT di Trace-E MK1

Il TFT ST7735 è configurato in orizzontale: **160 × 128 pixel**. Le bitmap sono monocromatiche (1 bit per pixel), ma il firmware disegna gli occhi a colori su fondo nero. Questo riferimento fotografa il sorgente alla revisione [`ef1b8f9`](https://github.com/alessietto3/Trace-E/tree/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5); non certifica l'aspetto o il comportamento sul robot.

## Catalogo delle emozioni

La colonna «Aspetto storico» riprende in forma sintetica il [catalogo originale del fork](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/README.md#L120), introdotto nella [PR #2](https://github.com/alessietto3/Trace-E/pull/2). Grazie a **Jennifer (Gemini)** per il contributo alla documentazione delle espressioni ricordato da Ale. La forma descritta è un riferimento grafico storico, non una conferma di ciò che mostra ogni frame.

| ID | Aspetto storico | Colore nel firmware | FPS base / talk |
| --- | --- | --- | --- |
| `happy` | Archi sorridenti | Ciano | 3 / 4 |
| `sad` | Palpebre inclinate verso il basso | Ciano | 2 / 3 |
| `angry` | Sopracciglia inclinate verso il centro | Rosso | 4 / 4 |
| `surprised` | Occhi alti e spalancati | Ciano | 3 / 4 |
| `sleepy` | Palpebre pesanti | Blu | 2 / 3 |
| `love` | Cuori | Magenta | 3 / 4 |
| `excited` | Occhi a stella | Giallo | 4 / 5 |
| `confused` | Occhi asimmetrici | Ciano | 3 / 4 |
| `thinking` | Sguardo verso l'alto | Ciano | 2 / 3 |

Le frequenze sono valori configurati, non misurati. Il [catalogo incorporato](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/firmware/260905-172052-az-delivery-devkit-v4/src/face-bitmaps-tft.h#L30) contiene anche `idle` (sguardo neutro), `idle_blink` (palpebre), `default` (nome da usare; gli asset incorporati si chiamano `defualt`), `cute` (magenta), `freaky` (ciano), `stand` (ciano) e `dead` (rosso). `rest` è blu. I colori sono scelti dal nome dell'espressione, non memorizzati nella bitmap; gli altri nomi ricadono sul ciano.

## Movimento, blink e Talk Mode

- **Pose:** [le sequenze](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/firmware/260905-172052-az-delivery-devkit-v4/src/movement-sequences.h#L77) associano `walk` a camminata avanti, indietro e svolte; `rest` al riposo e `stand` alla postura eretta. Gesti con volto dedicato: `wave`, `dance`, `swim`, `point`, `pushup`, `bow`, `cute`, `freaky`, `worm`, `shake`, `shrug`, `dead` e `crab`. La sequenza `shrug` richiama prima `dead` e poi `shrug`. Esistono anche pose per `happy`, `love`, `angry`, `sad`, `surprised` ed `excited`. L'associazione è nel codice; tempi e sincronia fisica non sono verificati qui.
- **Blink:** la tabella indica **7 fps** per `idle_blink`. Il [gestore idle](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/firmware/260905-172052-az-delivery-devkit-v4/src/Trace-E-firmware-main.ino#L1359) pianifica il primo battito dopo circa 3–7 s e prevede un secondo battito ravvicinato (120–220 ms) in alcuni cicli. Il [codice delle modalità](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/firmware/260905-172052-az-delivery-devkit-v4/src/Trace-E-firmware-main.ino#L1209) mostra però che, al cambio di nome, `setFace()` reimposta la modalità a boomerang dopo che `setFaceWithMode()` l'ha impostata. La durata effettiva del blink, il ritorno a idle e le animazioni richieste una sola volta restano da verificare.
- **Talk Mode:** la [pagina web](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/firmware/260905-172052-az-delivery-devkit-v4/src/captive-portal.h#L1027) antepone `talk_` ai nove ID della tabella quando invia `face` in modalità **solo faccia**. In modalità combinata e solo movimento invia invece `pose`; non promettere la variante talk durante le pose. È una selezione di frame, non sincronizzazione con audio o riconoscimento del parlato.

## Frame su MicroSD

- Cartella `/faces`. Per più frame usare `<nome>_0.bin`, `<nome>_1.bin`, ecc., senza buchi, fino a sei. In alternativa usare un singolo `<nome>.bin`.
- Ogni frame è un bitmap binario grezzo da **2.560 byte** (20 byte × 128 righe). Usare gli ID della tabella; per le varianti talk usare ID come `talk_happy`.
- [Il firmware](https://github.com/alessietto3/Trace-E/blob/ef1b8f97ae8d7ca61ed20049f3978d6ef5ddb8b5/firmware/260905-172052-az-delivery-devkit-v4/src/Trace-E-firmware-main.ino#L1172) prova prima la SD. Se non trova o non riesce a caricare il frame iniziale usa le bitmap incorporate. Dopo aver scelto la SD, se un frame successivo non si legge, il codice salta quel ridisegno: non va dato per scontato un passaggio alle bitmap incorporate a metà animazione.

## Verifiche

La [PR #1](https://github.com/alessietto3/Trace-E/pull/1) riporta che il passaggio a TFT è riuscito. Non verifica questo catalogo completo, i tempi di blink, le modalità talk o il fallback su SD. Per le prove MK1 e le altre evidenze storiche: [stato del progetto](../../PROJECT_STATUS.md).
