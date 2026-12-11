[English](README.md) | **Italiano**

# Quanti dati servono a un piccolo detector?

Un esperimento di *learning curve* con YOLO11n sul dataset pubblico African Wildlife. Ho allenato lo stesso piccolo detector su 16, 32, 64 … fino a 1.027 immagini e ho misurato come si chiude, al crescere dei dati, il divario tra il punteggio sul train e quello sul test (cioè l'overfitting)

Il punto di questa repo è il metodo (una variabile alla volta, un test set fisso, più seed, un'ipotesi scritta prima di eseguire) e quello che dicono i numeri, non un detector di animali finito

## Domande

1. Quanto è grande il divario dovuto all'overfitting con sole 16 immagini, e quanto velocemente si chiude?
2. A quale dimensione del train set il punteggio di test inizia ad appiattirsi?
3. Con 64 immagini, quanto conta l'augmentation di default di Ultralytics?
4. *Elephant* e *zebra* sono già classi di COCO, *buffalo* e *rhino* no. Il modello pre-addestrato su COCO impara le classi che già conosce con meno immagini? (Ipotesi scritta prima di eseguire)
5. Quanto cambia il risultato solo cambiando il seed?

## Risultati

### A. Learning curve

Media ± deviazione standard su 3 seed. mAP50-95 ovunque, salvo dove indicato. Test = 216 immagini fisse, mai usate per allenare né per scegliere un checkpoint

| Immagini di train | Train | Test | Test mAP50 | Divario (train − test) | Range tra seed (test) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 16 | 0,992 ± 0,006 | 0,342 ± 0,020 | 0,516 | **0,651** | 0,038 |
| 32 | 0,989 ± 0,003 | 0,512 ± 0,014 | 0,715 | 0,477 | 0,028 |
| 64 | 0,990 ± 0,006 | 0,612 ± 0,047 | 0,822 | 0,378 | 0,088 |
| 128 | 0,964 ± 0,016 | 0,679 ± 0,016 | 0,866 | 0,285 | 0,031 |
| 256 | 0,931 ± 0,005 | 0,760 ± 0,007 | 0,938 | 0,170 | 0,014 |
| 512 | 0,911 ± 0,003 | 0,790 ± 0,005 | 0,953 | 0,121 | 0,009 |
| 1.027 | 0,905 ± 0,001 | 0,820 ± 0,005 | 0,967 | **0,085** | 0,009 |

![Learning curve e divario dovuto all'overfitting](figures/learning_curve.png)

### B. Augmentation con 64 immagini

Stesse 64 immagini, stessi 3 seed: cambia solo l'augmentation

| Augmentation | Train | Test | Divario |
| :--- | :---: | :---: | :---: |
| default di Ultralytics | 0,990 ± 0,006 | **0,612 ± 0,047** | 0,378 |
| nessuna | 0,944 ± 0,014 | **0,343 ± 0,035** | 0,601 |

### C. Punteggio di test per classe

Media di 3 seed, test mAP50-95

| Immagini di train | buffalo (nuova) | elephant (COCO) | rhino (nuova) | zebra (COCO) |
| :--- | :---: | :---: | :---: | :---: |
| 16 | 0,367 | 0,301 | 0,299 | 0,401 |
| 64 | 0,613 | 0,564 | 0,693 | 0,577 |
| 256 | 0,755 | 0,729 | 0,857 | 0,701 |
| 1.027 | 0,815 | 0,801 | **0,909** | **0,754** |

![Punteggio di test per classe](figures/per_class.png)

## Cosa è emerso

- **Il divario si chiude da 0,65 a 0,09.** Con 16 immagini il modello memorizza il train set (train 0,99) e su immagini nuove arriva solo a 0,34. Con il dataset completo il divario quasi sparisce
- **Le prime immagini valgono di più.** Passare da 16 a 32 immagini aggiunge +0,17 di test mAP50-95. Passare da 512 a 1.027 (515 immagini in più) aggiunge solo +0,03. La curva si appiattisce dopo circa 256 immagini: oltre ~0,82, un modello più grande è probabilmente una scommessa migliore di altre foto dello stesso tipo
- **L'augmentation è l'effetto singolo più grande dell'esperimento.** Con 64 immagini, spegnere l'augmentation fa scendere il test da 0,61 a 0,34, lo stesso punteggio di 16 immagini *con* augmentation. Qui l'augmentation di default vale circa 4 volte i dati. La differenza (0,27) è molto più grande del rumore tra seed
- **L'ipotesi su COCO era sbagliata.** Le due classi che COCO già conosce non imparano più in fretta. La zebra parte prima con 16 immagini ma finisce ultima, e il rhino, una classe nuova, è la migliore da 32 immagini in poi
- **Una spiegazione probabile sta nei dati, non nel pre-addestramento.** Nel test set, le immagini di zebre ed elefanti contengono più animali (zebra: 2,0 riquadri per immagine contro 1,4 del rhino) e riquadri molto più piccoli (area mediana del riquadro: 12% dell'immagine per la zebra contro 29% per il rhino). Oggetti piccoli e affollati sono più difficili da inquadrare con precisione, e la mAP50-95 penalizza i riquadri imprecisi. È una correlazione che ho controllato dopo aver visto i risultati, non qualcosa che l'esperimento era progettato per dimostrare
- **Il rumore tra seed cala con i dati.** Con 64 immagini i tre seed differiscono fino a 0,09 sul test, quanto l'intero salto da 64 a 128 immagini. Con il dataset completo differiscono di meno di 0,01. Con pochi dati, un solo run non basta per confrontare due configurazioni
- **L'esperimento è riproducibile.** Rieseguendo l'intero notebook in una nuova sessione Kaggle si ottengono gli stessi punteggi, run per run
- **Domanda aperta:** senza augmentation il punteggio di *train* è più basso (0,944 contro 0,990), anche se memorizzare dovrebbe essere più facile. Un motivo possibile è che il mosaic mette quattro immagini in ogni esempio, quindi il modello vede più oggetti a ogni passo. Non ancora verificato

## Come funziona

1. **Dati**: [African Wildlife](https://docs.ultralytics.com/datasets/detect/african-wildlife/) (CC BY 4.0), 4 classi, 1.027 immagini di train / 220 di validation / 216 di test, scaricate automaticamente da Ultralytics
2. **Controllo del leakage**: ogni immagine riceve un *difference hash* a 64 bit, e ogni immagine di val/test viene confrontata con l'immagine di train più simile. Quasi-duplicati tra gli split gonfierebbero il punteggio di test. Non ne è stato trovato nessuno
3. **Sottoinsiemi**: per ogni seed, le immagini di train vengono mescolate all'interno di ogni classe e poi alternate, così ogni sottoinsieme è bilanciato per classe e **annidato** (il set da 32 immagini contiene quello da 16, e così via). Un run più grande aggiunge solo dati
4. **Training**: YOLO11n con pesi pre-addestrati su COCO, immagini a 640, batch 16, seed fisso e `deterministic=True`. I sottoinsiemi piccoli ricevono più epoche (`epochs = clip(20000 / n, 60, 300)`), così ogni run fa un numero adeguato di passi di aggiornamento. La regola è stata fissata prima di vedere qualsiasi risultato
5. **Nessuna scelta del checkpoint**: niente validazione durante il training e niente early stopping. Ogni run si allena per il suo numero fisso di epoche e vengono valutati i pesi finali
6. **Valutazione**: ogni modello viene valutato sul proprio sottoinsieme di train, sul validation e sul test. Divario = train mAP50-95 − test mAP50-95
7. **Esperimenti**
   - **A, learning curve**: 7 dimensioni × 3 seed, augmentation di default
   - **B, augmentation**: 64 immagini, tutta l'augmentation spenta (mosaic, ribaltamenti, HSV, scala, traslazione, erasing), stessi 3 seed

## Contenuto della repo

- `wildlife_learning_curve.ipynb`: l'intera pipeline con i suoi output (download, EDA, controllo del leakage, sottoinsiemi, training, valutazione, grafici)
- `results.csv`: una riga per run (24 run) con precision, recall, mAP50 e mAP50-95 su train/val/test e mAP50-95 di test per classe
- `figures/`: i grafici prodotti dal notebook

## Come eseguirlo

Su Kaggle: crea un nuovo notebook, *File → Import notebook*, carica `wildlife_learning_curve.ipynb`, imposta *Accelerator* su **GPU T4** e *Internet* su **On**, poi *Save Version → Save & Run All*. L'esecuzione completa richiede circa 1 h 40 min su una T4 e gira in background

Ultralytics viene installato con `--no-deps` perché aggiornare numpy e pandas, già preinstallati su Kaggle, dentro una sessione in corso rompe gli import

## Limiti

- Un solo dataset e una sola taglia di modello. La curva descrive YOLO11n su queste foto, non la detection in generale
- 3 seed danno un'idea approssimativa del rumore, non un intervallo di confidenza
- Il numero di epoche cambia con la dimensione del dataset, quindi "più dati" vuol dire anche "un numero diverso di passaggi" (il numero totale di immagini viste cresce comunque con n)
- La spiegazione per classe (scene affollate e riquadri piccoli) è un'osservazione fatta a posteriori, non una causa verificata

## Prossimi passi

- Ripetere la curva con un modello più grande (YOLO11s) per capire se il plateau dopo ~256 immagini è un limite dei dati o del modello
- Verificare direttamente la spiegazione dell'affollamento: valutare ogni classe separatamente sulle immagini di test con un solo animale e con più animali
- Controllare le curve della loss di training dell'esperimento B per spiegare il train più basso senza augmentation

## Tecnologie

Python, Ultralytics YOLO11, PyTorch, OpenCV, pandas, matplotlib, Kaggle
