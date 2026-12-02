# Portfolio — Diego Marinelli

Sito portfolio one-page per **Diego Marinelli**, Full-Stack Web & Mobile Developer.
Costruito con HTML, CSS e JavaScript vanilla, Tailwind CSS via CDN e nessun passaggio di build.

## Contenuto

- Hero con typewriter e terminale Linux interattivo
- Tre progetti con filtri per area tecnica
- Quattro aree di competenza
- Percorso di formazione ed esperienze
- Contatti con copia email e download del CV
- Layout responsive, animazioni leggere, supporto a `prefers-reduced-motion`

## Anteprima locale

Il sito è statico: basta aprire `index.html` nel browser.
Per testare correttamente clipboard, font e percorsi, è consigliato un server locale:

```powershell
cd D:\Mio_sito
python -m http.server 8000
```

Poi apri <http://localhost:8000/>.

## Pubblicazione su GitHub Pages

1. Assicurati che `index.html`, `assets/` e `.nojekyll` siano sul branch `main`.
2. Vai su **GitHub → repository → Settings → Pages**.
3. In **Build and deployment** seleziona **Deploy from a branch**.
4. Scegli branch `main` e cartella `/ (root)`, poi **Save**.
5. Dopo qualche minuto il sito sarà disponibile su:

   <https://diegomari2005.github.io/mio-sito-portfolio/>

Il file `.nojekyll` evita che GitHub Pages processi i file con Jekyll.

## Struttura

```text
.
├── index.html                     # sito completo (CSS + JS inclusi)
├── assets/
│   ├── CV_Diego_Marinelli.pdf     # curriculum scaricabile
│   └── og-cover.png               # immagine per anteprima social
├── .nojekyll
└── README.md
```

## Note

- Il CV è raggiungibile da `assets/CV_Diego_Marinelli.pdf`.
- I metadati Open Graph usano l'URL pubblico di GitHub Pages: se il nome del repository cambia, aggiorna `canonical`, `og:url` e `og:image` in `index.html`.
- Le card dei progetti usano mockup CSS/SVG: non servono immagini aggiuntive.
- Il terminale è una demo client-side: nessun comando viene eseguito sul sistema.
