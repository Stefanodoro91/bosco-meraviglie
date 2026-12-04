# Corsa nel Bosco delle Meraviglie

Gioco di corsa 3D nel browser, ambientato nel bosco di Alice nel Paese delle Meraviglie.
Vince chi reagisce più in fretta agli ostacoli.

**Gioca:** https://stefanodoro91.github.io/bosco-meraviglie/

**Versione 1** (grafica realistica, senza stili cartoon): https://stefanodoro91.github.io/bosco-meraviglie/v1/

Funziona su telefono (meglio in verticale) e su PC, con Chrome, Safari o Edge.
Non serve installare niente né creare un account.

## Modalità

- **Sfida allo Stregatto**: corsa contro lo Stregatto fino al traguardo.
- **Fuga infinita**: arriva più lontano che puoi, con checkpoint e difficoltà crescente.
- **Multigiocatore**: gara online contro altre persone.

## Giocare con un amico

1. Aprite entrambi il link qui sopra, ognuno dal proprio telefono, e scegliete **Multigiocatore**.
2. Uno dei due scrive il proprio nome e tocca **Crea una gara**.
3. L'altro vede la gara nell'elenco e tocca **Entra**.
4. Chi ha creato la gara tocca **Avvia la gara**: partite insieme sullo stesso circuito, con gli stessi ostacoli.

Fino a 6 giocatori per gara. Serve una connessione a internet stabile (Wi-Fi o 4G/5G).

## Comandi

| Telefono | Tastiera | Azione |
|---|---|---|
| scorri ← → | ← → oppure A / D | cambia corsia |
| tocca o scorri ↑ | ↑ oppure Spazio | salta |
| scorri ↓ | ↓ | abbassati |
| tasto COLPISCI | F | lancia l'arma raccolta |

L'icona sopra l'ostacolo dice cosa fare; l'anello intorno si svuota esattamente quando arrivi sull'ostacolo.

## Visori

Nel menu, sotto **Visore**, compaiono i pulsanti adatti al dispositivo. Nel visore la grafica è quella 3D di base, senza gli stili cartone.

- **Visori VR (Meta Quest, Pico)**: apri il link nel browser del visore e tocca **Gioca nel visore VR**.
  Levetta ← → per cambiare corsia, **A** (o levetta su) per saltare, **B** (o levetta giù) per abbassarti, **grilletto** per lanciare l'arma. Fuori dalla corsa: grilletto per partire o rigiocare, B per uscire.
- **Visori per telefono (tipo Cardboard)**: apri il link sul telefono, tocca **Visore per telefono**, gira il telefono in orizzontale e infilalo nel visore.
  Inclina la testa a destra o a sinistra per cambiare corsia, alza lo sguardo per saltare, abbassalo per abbassarti; le armi partono da sole. La corsa parte da sola dopo pochi secondi; due dita sullo schermo per uscire. Si può usare anche un controller Bluetooth.

## Rendering (Versione 2)

Dal menu scegli come viene disegnato il gioco:

- **Trip**: cartone animato che cambia stile mentre corri (fumetto, pastello, neon, acido, termico, mosaico). Cambia a ogni specchio attraversato, a ogni zona speciale e a ogni livello.
- **Cartone**: colori piatti e contorni a inchiostro, sempre uguale.
- **Versione 1**: la grafica realistica originale.

## Armi

Lungo la pista, dentro gli anelli arancioni, trovi asce, ricci e teiere: passaci sopra per raccoglierle (fino a 3) e lanciale all'avversario per rallentarlo.
Quando è l'avversario a colpire compare un avviso con il conto alla rovescia: abbassati, salta o cambia corsia in tempo.
In Fuga infinita, dal livello 2 lo Stregatto ti insegue e attacca sempre più spesso; colpirlo lo allontana e regala 3 secondi.

## Note tecniche

- Un solo file, `index.html`, con grafica [three.js](https://threejs.org) caricata da CDN.
- Il multigiocatore passa da broker MQTT pubblici (EMQX e HiveMQ) tramite WebSocket: i giocatori si scambiano solo
  nome, posizione e tempi di gara. I broker sono pubblici e non cifrati end-to-end, quindi non scrivere dati personali nel nome.
- La qualità grafica si regola da sola in base al dispositivo.
