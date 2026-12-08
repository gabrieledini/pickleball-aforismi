# Aforisma Pickleball del giorno

Una pagina web che mostra un aforisma sul pickleball per ogni giorno dell'anno (365 frasi, più una speciale per il 29 febbraio).

## Funzionalità

- Aforisma del giorno calcolato in base alla data
- Navigazione tra i giorni con i pulsanti *Ieri* / *Oggi* / *Domani* o con lo swipe sullo smartphone
- Condivisione dell'aforisma (condivisione nativa del telefono o copia negli appunti)
- **Installabile come app** (PWA) con la sua icona, e consultabile anche offline

## Installare l'app sullo smartphone

- **Android (Chrome):** apri la pagina → menu ⋮ → *Installa app*
- **iPhone (Safari):** apri la pagina → *Condividi* → *Aggiungi alla schermata Home*

## Struttura

| File | Contenuto |
|------|-----------|
| `index.html` | La pagina, con aforismi, stile e logica |
| `manifest.webmanifest` | Nome, colori e icone dell'app |
| `sw.js` | Service worker per installazione e uso offline |
| `icons/` | Icone per Android, iOS e browser |
| `netlify.toml` | Configurazione per la pubblicazione su Netlify |

## Pubblicazione

Il sito è statico: non serve nessuna build. Su Netlify basta importare questo repository, e la configurazione in `netlify.toml` fa il resto. Ogni push su `main` aggiorna il sito.

Dopo aver modificato i file, aggiorna `VERSION` in `sw.js` (es. `aforismi-v2`) perché chi ha installato l'app riceva la nuova versione.

## Licenza

Il codice è distribuito sotto licenza [MIT](LICENSE). Eventuali citazioni di terzi restano dei rispettivi autori.
