# lente-ingrandimento

Licenza: [MIT](LICENSE) — uso libero anche commerciale, basta citare l'autore originale.

Aiuto visivo per ipovedenti: una lente di ingrandimento semplice, senza pubblicità e senza funzioni inutili.

## Cosa fa

- Si apre direttamente sulla fotocamera, a tutto schermo
- Zoom digitale fino a 8× (pinch con due dita, doppio tocco per alternare 1×/3×, pulsanti − e +)
- **Blocca** l'inquadratura con un tocco (di nuovo per sbloccare)
- **Leggi testo**: prima dell'OCR l'immagine viene pre-processata (equalizzazione istogramma + binarizzazione di Otsu, normale e invertita: cândia anche testo chiaro su sfondo colorato come le etichette arancioni) e si sceglie la versione con confidenza OCR maggiore; le modalità sono: solo rettangolo semplice / rettangolo con angoli mobili per raddrizzare la pagina (omografia) / automatico con rilevamento del blocco di testo centrale / tutto lo schermo; l'OCR ruota a qualsiasi angolo: stima lo skew con profilo di proiezione (a passi di 0.5° su -90..90, con rimozione delle linee lunghe) e, se serve, scandaglia tutti gli angoli a passi di 15°; le parole con lettura incerta sono evidenziate in giallo
- **🔦 Flash**: pulsante in alto a sinistra, separato dai controlli principali per evitare tocchi involontari; nascosto automaticamente se il telefono non supporta la torcia
- **Impostazioni** (⚙️ in alto al centro): lingua dell'app (italiano/inglese), palette colori (giallo consigliato, bianco alto contrasto, azzurro, verde), modalità lettura testo (solo rettangolo semplice / rettangolo con angoli mobili / tutto lo schermo senza riquadro), lingua del testo scansionato dall'OCR (italiano predefinito, inglese, italiano+inglese), flash automatico all'avvio sì/no. Le scelte restano salvate **sul singolo telefono** (localStorage), senza server: nessun dato condiviso tra dispositivi o utenti
- Nessuna immagine viene salvata sul telefono: i fotogrammi vivono solo in memoria e vengono scartati alla chiusura
- Nessuna pubblicità, nessun tracciamento, nessuna connessione a server esterni (l'OCR gira sul dispositivo)

## Come si usa

1. Servi la cartella in HTTPS (es. GitHub Pages) — la fotocamera richiede una connessione sicura
2. Apri l'URL con Chrome su Android
3. Menu ⋮ → "Aggiungi a schermata Home" per avere l'icona dell'app

## Note tecniche

- Web app (PWA): `index.html` + `manifest.webmanifest` + `sw.js`, nessun build necesario
- OCR via Tesseract.js caricato lazy dal CDN solo alla prima pressione di "Leggi testo"
- Su telefoni Android vecchi l'OCR può essere lento: in caso, aumentare lo zoom prima di scattare il testo
- Le icone PNG (192/512) sono maskable, adatte all'installazione su home
