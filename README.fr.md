[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | 🇫🇷 **Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Pagine

![Pagine : photographie, compte, lis ton livre](docs/screenshot-pagine-fr.png)

![Démo de Pagine : photographie, compte, chapitres, cherche — pas à pas](docs/demo-pagine-fr.gif)

Web app, ton **carnet local pour les livres** : photographie chaque page, colle ou dicte son texte, regroupe en chapitres — avec comptes de mots, progression, graphique par page, recherche full-text dans les notes et export livre TXT. Tout reste sur ton appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctions

- 📖 Flux de page : photo + texte + notes par page, numérotation auto, chapitres via datalist
- 🔢 Comptes live, total/moyenne, diagramme mots-par-page
- 📑 Onglet Chapitres regroupe les pages avec plages et totaux
- 🔍 Recherche full-text dans pages et notes, export CSV + livre TXT entier
- 📤 Zéro dépendance, installable, 100 % hors-ligne, 🌐 5 langues UI

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Pagine.git
cd BoduareLabs-NEW-Pagine
```

1. Ouvre `index.html` (ou `python3 server.py`).
2. + Page : photographie, colle ou dicte le texte, touche Compter les mots, Enregistrer.
3. Chapitres regroupe les pages ; Recherche trouve les passages ; TXT enregistre tout le livre.

## Confidentialité

Tout reste sur ton appareil (localStorage). La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
