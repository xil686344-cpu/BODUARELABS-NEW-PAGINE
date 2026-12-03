[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | 🇩🇪 **Deutsch**

# ★ Pagine

![Pagine: fotografieren, zählen, Buch lesen](docs/screenshot-pagine-de.png)

![Pagine-Demo: fotografieren, zählen, Kapitel, Suche — Schritt für Schritt](docs/demo-pagine-de.gif)

Web-App, dein **lokales Buchheft**: jede Seite fotografieren, Text einfügen oder diktieren, in Kapiteln gruppieren — mit Wortzählung, Lesefortschritt, Pro-Seite-Diagramm, Volltextsuche in Notizen und Buch-TXT-Export. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 📖 Seitenfluss: Foto + Text + Notizen pro Seite, Auto-Nummerierung, Kapitel per Datalist
- 🔢 Live-Zählung, gesamt/Schnitt, Wörter-pro-Seite-Balken
- 📑 Reiter Kapitel gruppiert Seiten mit Bereichen und Summen
- 🔍 Volltextsuche in Seiten und Notizen, CSV- + Buch-TXT-Export
- 📤 Null Abhängigkeiten, installierbar, 100 % offline, 🌐 5 UI-Sprachen

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pagine.git
cd BoduareLabs-NEW-Pagine
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Seite: fotografieren, Text einfügen oder diktieren, Wörter zählen drücken, Speichern.
3. Kapitel gruppiert Seiten; Suche findet Stellen; TXT speichert das ganze Buch.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Interne Doku auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
