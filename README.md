# Corsa nel Bosco delle Meraviglie

Gioco di corsa 3D nel browser, ambientato nel bosco di Alice nel Paese delle Meraviglie.
Vince chi reagisce più in fretta agli ostacoli.

**Gioca:** https://stefanodoro91.github.io/bosco-meraviglie/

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

L'icona sopra l'ostacolo dice cosa fare; l'anello intorno si svuota esattamente quando arrivi sull'ostacolo.

## Note tecniche

- Un solo file, `index.html`, con grafica [three.js](https://threejs.org) caricata da CDN.
- Il multigiocatore passa da broker MQTT pubblici (EMQX e HiveMQ) tramite WebSocket: i giocatori si scambiano solo
  nome, posizione e tempi di gara. I broker sono pubblici e non cifrati end-to-end, quindi non scrivere dati personali nel nome.
- La qualità grafica si regola da sola in base al dispositivo.
