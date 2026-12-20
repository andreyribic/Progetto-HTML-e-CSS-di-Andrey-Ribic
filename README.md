# Portfolio UX/UI di Andrey Ribic

Portfolio realizzato con HTML, SCSS e Bootstrap come progetto del corso di UX/UI Design. Presenta i miei progetti, il curriculum e un modulo di contatto.

www.andreyribic.com

## Pagine

- `index.html`: homepage con presentazione e progetti
- `curriculum.html`: curriculum
- `contact.html`: modulo di contatto
- `meditactive.html`: case study MeditActive
- `includo.html`: case study IncluDO

## Tecnologie

- HTML5 e CSS3
- SCSS (compilato con Sass)
- Bootstrap 5.3.8 (via CDN)
- EmailJS per l'invio dei messaggi dal modulo di contatto
- Font: Inter, Libre Caslon Display, Manrope (Google Fonts)

## Struttura del progetto

```text
assets/
  sass/   file sorgente SCSS
  css/    CSS compilato (style.css)
*.html    pagine del sito
```

## Come usare il progetto

1. Clona il repository.
2. Installa le dipendenze: `npm install`
3. Compila lo SCSS in `assets/css`, con l'estensione Live Sass di VS Code (il percorso di salvataggio è `/assets/css`) oppure con Sass da terminale.
4. Apri `index.html` con un server locale, ad esempio Live Server.

Modifica sempre i file in `assets/sass`: il CSS in `assets/css` viene generato automaticamente.

## Autore

Andrey Ribic