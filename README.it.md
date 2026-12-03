[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Pagine

![Pagine: fotografa, conta, leggi il tuo libro](docs/screenshot-pagine-it.png)

![Demo Pagine: fotografa, conta, capitoli, cerca — passo passo](docs/demo-pagine-it.gif)

Web app, il tuo **quaderno locale per i libri**: fotografa ogni pagina, incolla o detta il testo, raggruppa in capitoli — con conteggio parole, avanzamento lettura, grafico per pagina, ricerca full-text nelle note ed export libro TXT. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 📖 Flusso pagina: foto + testo + note per pagina, numerazione auto, capitoli con datalist
- 🔢 Conteggi parole live, totale/media, grafico a barre parole-per-pagina
- 📑 Scheda Capitoli raggruppa le pagine con intervalli e totali parole
- 🔍 Ricerca full-text in pagine e note, export CSV + libro TXT intero
- 📤 Zero dipendenze, installabile, 100% offline, 🌐 5 lingue UI

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pagine.git
cd BoduareLabs-NEW-Pagine
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Pagina: fotografa, incolla o detta il testo, premi Numera parole, Salva.
3. Capitoli raggruppa le pagine; Cerca trova i passi; TXT salva tutto il libro.

## Privacy

Tutto resta sul tuo dispositivo (localStorage).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
