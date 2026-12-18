# Sfoglia — scanner per libri (PWA)

App web installabile: fotocamera dal vivo con scatto automatico, ritaglio, appiattimento della curvatura, pulizia, OCR italiano/inglese, export PDF / TXT / ZIP.
Tutto gira sul telefono: nessuna pagina viene caricata online.

## Pubblicazione su GitHub Pages
1. Crea un repository nuovo, ad esempio `sfoglia` (pubblico, oppure privato se il tuo piano consente Pages sui privati).
2. Carica **tutto il contenuto** di questa cartella nella radice del repository, mantenendo le sottocartelle `lib/` e `tess/`.
3. Settings → Pages → Source: *Deploy from a branch* → branch `main`, cartella `/ (root)` → Save.
4. Dopo un paio di minuti l'app è su `https://TUO-UTENTE.github.io/sfoglia/`.
5. Aprila con Chrome sul telefono → menu ⋮ → *Installa app* (o *Aggiungi a schermata Home*).

## Aggiornamenti
Quando modifichi i file, aumenta il numero di versione in `sw.js` (`sfoglia-v1` → `sfoglia-v2`), così il telefono scarica la versione nuova.

## File
- `index.html` — l'app
- `sw.js`, `manifest.webmanifest`, `icon-*.png` — installazione e uso offline
- `lib/` — generatore PDF (jsPDF) e motore OCR (Tesseract.js)
- `tess/` — dati OCR per italiano e inglese
