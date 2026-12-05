![BeeLadybug](https://beeenginejs.com/wp-content/uploads/2026/10/Gemini_Generated_Image_mkk161mkk161mkk1.jpg)

# BeeLadybug Docs

Sorgenti HTML della documentazione di [BeeLadybug](https://www.npmjs.com/package/bee-ladybug),
l'overlay di telemetria e ispezione visiva per Canvas, DOM, Python e AI.

Online: https://beeenginejs.com/ladybug/inizia/

## Struttura

- `plugin-wordpress.html` — pagina Plugin (il plugin WordPress, a parte dalla libreria: vedi sotto)
- `preview.html` — pagina Inizia (installazione, quick start, tasti)
- `concetti.html` — pagina Concetti (Core cieco, contratto `sendData`, clock)
- `src/adapters/CanvasAdapter.html` — pagina CanvasAdapter (entità, opzioni, pacchetti, overlay, autoPump, metodi, report)
- `src/adapters/WebDOMAdapter.html` — pagina WebDOMAdapter (box model, hover, watch, mutazioni, metodi, report)
- `src/adapters/CSSAdapter.html` — pagina CSSAdapter (CSS hunt F6, scansione S, pin P, controlli, opzioni, Issues/Inspect, metodi, report, limiti)
- `src/adapters/AntAdapter.html` — pagina AntAdapter (soglia di mutazioni, finestra, setRoot, report)
- `src/adapters/SpiderAdapter.html` — pagina SpiderAdapter (long task, risorse lente, report)
- `src/python/PythonBridge.html` — pagina PythonBridge (WebSocket, ingest, metriche, report)
- `src/core/BeeLadybugCore.html` — pagina API del Core (opzioni, sendData, clock, registro adapter, assistenti, report)
  Nel pacchetto npm il modulo Python sta in `src/adapters/python/PythonBridge.js`. La pagina Risorse non è ancora scritta.

Ogni pagina pubblicata è un frammento da incollare in un blocco HTML personalizzato di WordPress.
Le pagine dei moduli si scrivono solo dopo una revisione del codice di quel modulo.
La documentazione segue la versione `0.6.19` di `bee-ladybug` (badge in alto e URL CDN negli snippet). Su npm, `latest` è ancora `0.6.18`: gli snippet della CDN rispondono dopo la pubblicazione di `0.6.19`.

## Pagina Plugin (a parte)

`plugin-wordpress.html` non fa parte della documentazione della libreria `bee-ladybug`. Racconta un prodotto diverso: **BeeLadybug per WordPress**, il plugin che apre l'inspector dalla barra di amministrazione del sito pubblico. Per questo ha un numero di versione suo, **1.0.0**, e non segue la `0.6.19` della libreria.

Il plugin è lo stesso inspector dell'estensione per Chrome e Firefox, impacchettato per WordPress. Lo vede solo chi ha il permesso `manage_options` (di norma l'amministratore): i visitatori non caricano gli script. Un clic apre e chiude il pannello senza ricaricare la pagina. Trova overflow, click bloccati, conflitti `!important` e stacking context, ed esporta un report HTML che resta sul computer. Nessuna richiesta esterna, nessun dato raccolto. Licenza GPLv2 o successiva.

- Slug online: `/ladybug/plugin/` → https://beeenginejs.com/ladybug/plugin/
- Codice del plugin: https://github.com/antonioprosperi2-svg/beeladybug-wordpress
- Download: la pagina Releases del repository del plugin (per ora non è nella directory di WordPress.org)
- Stile: tutto il CSS sta sotto `.bld-plugin`, quindi incollandola non cambia l'aspetto delle altre pagine Ladybug.
- Immagini: ogni miniatura si ingrandisce con la lente e con il click (lightbox).

### File multimediali usati dalla pagina

Stanno già nella Libreria media di WordPress, in `/wp-content/uploads/2026/12/`. Per cambiarne uno, carica il nuovo file e sostituisci l'indirizzo nell'attributo `src` della relativa `<img>` dentro `plugin-wordpress.html`.

| Dove nella pagina | File |
| --- | --- |
| Immagine in alto | `screenshot3_1280x800.png` |
| Passo 1, pulsante nella barra | `Screenshot-2026-12-03-213952.png` |
| Passo 2, si apre sulla pagina | `screenshot2_1280x800.png` |
| Passo 3, layout e CSS hunt | `screenshot1_1280x800.png` |
| Passo 4, report | `Screenshot-2026-12-03-212757.png` |
| Copertina del video (`poster`) | `banner-1544x500-1.png` |
| Video | `Registrazione-dello-schermo-2026-12-03-211750.mp4` |

Il pulsante Download scarica `beeladybug.nuovo.zip` dalla release `v1.0.0` del plugin.

### Due righe da parte mia

Il plugin è nato perché volevo guardare i miei siti WordPress con lo stesso strumento che uso per i giochi e le pagine: aprirlo con un clic, trovare il problema, chiuderlo, senza installare niente nel browser.

Made by [Antonio Prosperi](https://beeenginejs.com), operaio di giorno, sviluppatore di notte. 🐝

## Anteprima locale

Apri la cartella in VS Code e avvia **Go Live**, poi apri `plugin-wordpress.html`, `preview.html`, `src/core/BeeLadybugCore.html`, `concetti.html`, `src/adapters/CanvasAdapter.html`, `src/adapters/WebDOMAdapter.html`, `src/adapters/CSSAdapter.html`, `src/adapters/AntAdapter.html`, `src/adapters/SpiderAdapter.html` o `src/python/PythonBridge.html`.

## Stato

| Pagina | Stato |
| --- | --- |
| Plugin (WordPress, v1.0.0) | pronta in `plugin-wordpress.html` |
| Inizia | pubblicata |
| Concetti | pronta in `concetti.html` |
| CanvasAdapter | pronta in `src/adapters/CanvasAdapter.html` |
| WebDOMAdapter | pronta in `src/adapters/WebDOMAdapter.html` |
| CSSAdapter | pronta in `src/adapters/CSSAdapter.html` |
| AntAdapter | pronta in `src/adapters/AntAdapter.html` |
| SpiderAdapter | pronta in `src/adapters/SpiderAdapter.html` |
| PythonBridge | pronta in `src/python/PythonBridge.html` |
| API (Core) | pronta in `src/core/BeeLadybugCore.html` |
| Risorse | non scritta |

## Licenza

MIT — Antonio Prosperi