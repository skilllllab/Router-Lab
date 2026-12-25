# RouterLab

App web statica (HTML + JavaScript, nessuna build) che, dato un prompt, suggerisce **quale modello AI usare**, con quale **effort**, in quale **ambiente** (Claude Code / Codex / chat), quanto costerebbe a token via API e **quanto consuma del tuo abbonamento** (stima calibrata sui tuoi contatori). Pubblicabile su GitHub Pages.

## Cosa fa (e cosa non pretende di fare)

- **Routing**: classifica per categoria, complessità ed effort proporzionato; considera solo i modelli realmente accessibili con i tuoi abbonamenti (Claude Pro, ChatGPT Go, Gemini Plus, Perplexity Pro, Muse.ai). Abbonamento ≠ API ≠ piattaforma di terzi.
- **Costo API teorico**: calcolato con il listino reale, compresi gli scaglioni "oltre N token". Non è quello che paghi con un abbonamento a prezzo fisso.
- **Consumo dell'abbonamento**: i provider non pubblicano limiti numerici, quindi nessuna conversione "esatta" è possibile. L'app usa la **calibrazione**: registri quanto è salito il contatore d'uso del provider dopo un lavoro di cui conosci i token; da lì ricava "USD API-equivalenti per 1%" (mediana e intervallo min–max) e stima il consumo dei prossimi prompt. Senza misure mostra "non calibrato".
- **Ottimizzazione del prompt** con l'AI che scegli tu: Google Gemini, Anthropic, OpenAI, OpenRouter o un endpoint compatibile OpenAI, con modello a scelta (elenco suggerito + campo libero). La risposta dell'AI viene validata: effort e ambiente non eseguibili vengono ignorati e segnalati.
- **Impostazioni del prompt**: quanto cambiare il testo (Fedele, Migliora, Arricchisci), numero di regole, lunghezza, forma, lingua e parti da includere. Senza chiave API si possono copiare le istruzioni e incollarle in una chat.
- **Modalità**: App, Immagine, Video, Documento, Testo, Canzone, Automazione, con le scelte adatte a ciascuna; modelli pronti e profili personali.
- **Lavoro sul prompt**: dettagli mancanti, dati da completare, ritocchi, versioni e differenze.
- **Controllo della risposta** ricevuta da un'AI, con il messaggio per farla correggere.
- **Guida interattiva** per imparare a scrivere i prompt (18 lezioni con prove).
- **Tema chiaro/scuro** con interruttore (preferenza salvata; di default segue il sistema).

## Struttura

| Percorso | Contenuto |
|---|---|
| `index.html` | markup (script classici, nessun modulo ES) |
| `assets/app.css` | stile chiaro + override del tema scuro (generato da `scripts/gen-dark.js`) |
| `js/data.js` | catalogo modelli, caricamento di `data/*.json`, scaglioni di prezzo |
| `js/state.js` | stato, salvataggio, helper |
| `js/intent.js` | riconoscimento della richiesta: categoria, complessità, tipo di prompt |
| `js/modes.js` | modalità e relative scelte |
| `js/check.js` | dettagli che mancano nella richiesta (senza AI) |
| `js/library.js` | modelli pronti, profili, dettatura, bozza |
| `js/refine.js` | dati mancanti, ritocchi, versioni, differenze |
| `js/review.js` | controllo della risposta ricevuta |
| `js/guide.js` | lezioni e prove della guida |
| `js/archive.js` | preferiti, filtri, copia di sicurezza e ripristino |
| `js/promptstyle.js` | impostazioni del prompt generato |
| `js/core.js` | effort, costi, ambiente, ranking, multi-agente |
| `js/consumption.js` | calibrazione e stima del consumo dell'abbonamento |
| `js/providers.js` | provider AI, chiavi e impostazioni API |
| `js/gemini.js` | prompt di sistema e validazione della risposta dell'AI |
| `js/render.js`, `js/ui.js`, `js/main.js` | interfaccia |
| `data/prices.json` | listino API (aggiornato automaticamente) |
| `data/plans.json` | abbonamenti: prezzo, modelli inclusi, limiti, **stato di verifica** (a mano) |
| `data/price-sources.json` | mappa id modello → voce del listino pubblico |
| `scripts/update-prices.mjs` | scarica e converte il listino |
| `.github/workflows/update-prices.yml` | aggiornamento giornaliero dei prezzi |
| `tests/` | test con `node:test` (nessuna dipendenza npm) |
| `backup/` | file monolitico originale (riferimento) |

## Esecuzione in locale

Doppio clic su `index.html` (i file `data/*.json` non si caricano da `file://`: l'app usa i dati incorporati e lo segnala) oppure, meglio:

```
python -m http.server 8000
```

e apri `http://localhost:8000`. Tailwind viene caricato dal CDN (versione fissata 3.4.17): serve la rete.

## Test

```
node --test tests/
```

## Aggiornamento del listino prezzi

La GitHub Action `Aggiorna listino prezzi` gira ogni giorno (e a richiesta da *Actions → Run workflow*): scarica il listino pubblico LiteLLM, aggiorna `data/prices.json` e fa commit solo se qualcosa è cambiato. L'app mostra la data dell'ultimo aggiornamento e la fonte. La fonte è un aggregatore pubblico, non il listino ufficiale del produttore.

Nel repository serve: *Settings → Actions → General → Workflow permissions → Read and write permissions*.

## Dati curati a mano

`data/plans.json` (prezzi degli abbonamenti, modelli inclusi, limiti) non ha una fonte machine-readable: ogni voce ha `priceStatus`/`modelsStatus` (`verified`, `partial`, `unverified`). Le voci non verificate sono contrassegnate nell'app ("accesso non verificato"). Ricontrollale periodicamente sulle pagine ufficiali dei provider.

## Privacy e sicurezza

- Le chiavi API restano nel `localStorage` del browser (in chiaro) e vengono inviate solo al provider scelto, solo quando premi un pulsante che usa l'AI. Non usare chiavi di produzione su dispositivi condivisi.
- Premendo "Migliora il prompt", un ritocco o "Controlla la risposta", i testi coinvolti vengono inviati al provider scelto.
- La dettatura usa il riconoscimento vocale del browser: in Chrome l'audio è elaborato da Google.
- Bozza, archivio e profili restano nel browser. La copia di sicurezza non contiene le chiavi API.
- Le chiamate partono direttamente dal browser: un provider che non abilita CORS fallisce con un messaggio esplicito.
- Tailwind dal CDN non supporta Subresource Integrity. Per un controllo totale della catena si può sostituire con una build statica.

## Avvertenza

Punteggi e benchmark sono stime con fonte e data indicate nell'app; verificali prima di decisioni importanti.

## Licenza

© 2026 Antonio Muscarà (SkillllLab). Usare le app è gratis; per copiare o riusare il codice serve un permesso scritto: skilllllab@gmail.com. Le regole sono in [LICENSE](LICENSE).
