# Freccette — Segnapunti 🎯

Segnapunti mobile per le freccette: partite da **101 / 301 / 501 / 701 / 1001**, **leg** e **set**, partecipanti illimitati con il loro nome, **average a 1 e 3 frecce**, statistiche per fasce di punteggio, **undo/redo di ogni turno**, stampa/PDF. Funziona offline come PWA e salva tutto nel browser.

Ispirato a [darts-scoring.com](https://darts-scoring.com/), senza pubblicità né account.

## Funzioni

- **Partecipanti**: aggiungi tutti i giocatori che vuoi (in ordine di tiro) e puoi aggiungerne altri anche a partita in corso.
- **Tipo di partita**: 101, 301, 501 (predefinito), 701, 1001.
- **Leg e set**: 1 leg secco oppure best of 3…21; nessun set oppure best of 3…21 set. A ogni leg il giocatore di partenza si alterna.
- **Chiusura su doppio** (attivabile/disattivabile): fa bust chi va sotto zero o resta a 1. Con la chiusura diretta il bust c'è solo andando sotto zero.
- **Turno sempre pronto, nessuna scheda**: sotto i due punteggi c'è un tastierino fisso (dock) con i tasti 0–9, ⌫, ✓, i tasti rapidi (180, 140, 100, 60, 26, 0), il turno attuale e il punteggio digitato con l'anteprima ("Restano 61", "BUST", "CHECKOUT!"). Non si apre nessuna finestra: i totali dei giocatori restano sempre visibili sopra mentre digiti e il turno passa da solo al giocatore successivo dopo la conferma.
- **Chiusura consigliata**: quando restano 2–170 punti, la scheda del giocatore di turno e il dock mostrano la combinazione suggerita (es. 141 → T20 T19 D12, 50 → BULL). Se il numero non è chiudibile in 3 frecce compare un avviso.
- **Inverti turno**: il pulsante ⇄ nel dock passa il turno al giocatore successivo senza segnare punti; dal menu puoi anche **invertire l'ordine di tiro** di tutta la partita.
- **Ultimi punteggi per giocatore**: sotto il punteggio di ogni giocatore c'è la sua colonna con gli ultimi turni (punteggio e punti rimasti), così si vede a colpo d'occhio chi ha fatto cosa.
- **Layout desktop**: su computer i punteggi diventano giganti (fino a ~96 px) affiancati, le colonne degli ultimi turni stanno sotto ciascun giocatore e il dock si dispone su due colonne (display e tasti rapidi a sinistra, tastierino a destra) così resta spazio per lo storico; su mobile il dock è impilato e si compatta sugli schermi bassi.
- **Undo / redo**: le frecce ↶ e ↷ nel dock tornano indietro o avanti di un turno (o di una qualunque azione: cambio turno, aggiunta giocatore, ordine, rivincita). Lo storico copre gli ultimi 80 passi.
- **Average**: media a 3 frecce e a 1 freccia per ogni giocatore, aggiornata a ogni turno (i bust contano 0 punti su 3 frecce lanciate).
- **Statistiche**: turni, frecciate lanciate, leg/set vinti e distribuzione dei punteggi per fasce (180, 160–179, 140–159, 120–139, 100–119, 80–99, 60–79, 0–59).
- **Stampa / PDF**: dalla schermata statistiche o dal menu, con riepilogo e fasce per tutti i giocatori.
- **Extra**: suoni del tastierino (attivabili/disattivabili), schermo intero, rinomina partita, rivincita con gli stessi giocatori, più partite salvate, backup/ripristino JSON.

## Regole usate

- Si parte dal punteggio iniziale e si scala il totale delle 3 frecce di ogni turno.
- **Bust** (chiusura su doppio): punteggio maggiore di quello rimasto, oppure arrivo a 1. I punti del turno non vengono scalati e il turno passa al giocatore successivo; il turno resta valido a statistiche con 0 punti.
- **Checkout**: chi arriva esattamente a 0 vince il leg (si assume la chiusura su doppio quando l'opzione è attiva). Con i set, il leg vinto assegna il leg; chi raggiunge i leg necessari vince il set e si riparte da zero con il leg successivo.
- **Chiusura consigliata**: tabella standard delle chiusure in 3 frecce con doppio finale (2–170). Sono esclusi i numeri non chiudibili in 3 frecce (159, 162, 163, 165, 166, 168, 169). Con "chiusura diretta" il suggerimento usa qualunque freccia come ultima.
- La partita finisce quando un giocatore raggiunge i leg necessari (senza set) o i set necessari.
- **Average 3 frecce** = punti segnati / turni giocati; **average 1 freccia** = punti segnati / frecciate lanciate (3 per turno).

## Installazione sul telefono

1. Apri l'indirizzo HTTPS del sito dal telefono.
2. **Android/Chrome**: menu ⋮ → *Aggiungi alla schermata Home*.
3. **iPhone/Safari**: Condividi → *Aggiungi a Home*.

I dati restano nel `localStorage` del browser: per spostarli su un altro dispositivo usa **Esporta backup** / **Importa backup** nella schermata iniziale.

## Sviluppo

Tutto in un unico `index.html` (CSS e JS inline, nessuna dipendenza, nessun build step), più `manifest.webmanifest`, `sw.js` e le icone in `icons/`.

```bash
python3 -m http.server 8765
# apri http://127.0.0.1:8765
```

## Licenza

MIT — vedi [LICENSE](LICENSE).
