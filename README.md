# Royal Indian Wedding Invite

An animated, Rajasthani-themed royal wedding invitation website built with React 19, Vite and Tailwind CSS v4.

## Features

- Opening palace-door animation with a "Tap to open" prompt
- Hero section with the couple's names and falling rose petals (canvas)
- Scratch-to-reveal "Save the Date" card with a countdown and tap fallback
- Families, Our Story, photo gallery with lightbox, celebrations and venue sections
- Background music toggle
- Lazy-loaded sections with skeleton placeholders
- WhatsApp / Open Graph preview card, favicons and web manifest

## Customising

All the invitation content (names, date, families, story, photos, events, venue) lives in one file:

```
src/data/weddingData.js
```

Replace the images in `public/` (`photos/`, `opener-art.webp`, `og-image.jpg`) and `public/music.wav` with your own.

## Getting started

```bash
npm install
npm run dev      # start the dev server
npm run build    # production build in dist/
npm run preview  # preview the production build
npm run lint     # run oxlint
```
