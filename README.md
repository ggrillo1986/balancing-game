# Balancing Game PWA

Gioco PWA mobile-first, installabile su Android e utilizzabile anche da desktop.

## Avvio locale

Per provarlo correttamente serve un piccolo server web:

```bash
python3 -m http.server 8080
```

Aprire quindi:

```text
http://localhost:8080
```

## Pubblicazione rapida

Caricare l'intera cartella su uno dei seguenti servizi:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

La PWA deve essere pubblicata in HTTPS per consentire installazione e funzionamento offline.

## Installazione su Android

1. Aprire il sito con Chrome.
2. Toccare il menu con i tre puntini.
3. Selezionare "Installa app" o "Aggiungi a schermata Home".

## Funzioni incluse

- 128 livelli parametrizzati
- controllo touch tramite swipe verticale
- feedback rosso, giallo e verde
- punteggio e timer
- classifica locale Top 10
- audio sintetico attivabile e disattivabile
- modalità offline tramite service worker
- layout responsive
- tutorial
- schermata di pausa e risultato
