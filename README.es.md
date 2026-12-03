[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | 🇪🇸 **Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Pagine

![Pagine: fotografía, cuenta, lee tu libro](docs/screenshot-pagine-es.png)

![Demostración de Pagine: fotografía, cuenta, capítulos, busca — paso a paso](docs/demo-pagine-es.gif)

Web app, tu **cuaderno local para libros**: fotografía cada página, pega o dicta su texto, agrupa en capítulos — con conteo de palabras, avance de lectura, gráfico por página, búsqueda full-text en notas y exportar libro TXT. Todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 📖 Flujo de página: foto + texto + notas por página, numeración auto, capítulos con datalist
- 🔢 Conteos live, total/media, gráfico de barras palabras-por-página
- 📑 Pestaña Capítulos agrupa páginas con rangos y totales
- 🔍 Búsqueda full-text en páginas y notas, exportar CSV + libro TXT entero
- 📤 Cero dependencias, instalable, 100% offline, 🌐 5 idiomas UI

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pagine.git
cd BoduareLabs-NEW-Pagine
```

1. Abre `index.html` (o `python3 server.py`).
2. + Página: fotografía, pega o dicta el texto, pulsa Contar palabras, Guarda.
3. Capítulos agrupa páginas; Buscar encuentra pasajes; TXT guarda todo el libro.

## Privacidad

Todo queda en tu dispositivo (localStorage). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
