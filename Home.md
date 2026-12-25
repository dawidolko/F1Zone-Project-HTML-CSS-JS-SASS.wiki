# F1 Zone

![F1 Zone: a picture of the project above a band with its logo, its name and f1.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/images/banner.jpg)

F1 Zone is an unofficial demo poster shop for Formula 1 fans, built with plain HTML, SCSS and vanilla JavaScript. Nothing is for sale, and the site is not affiliated with Formula 1, the FIA or any team.

The catalogue of 24 car, circuit, helmet and detail posters lives in one JavaScript data file. The listing, the product modal and the cart all read from it, and the cart keeps its contents in the browser's `localStorage`.

**Live demo:** https://f1.dawidolko.pl

## Features

- Poster grid with category filters (cars, circuits, helmets, details), a search box and a "view more" button
- Bestseller slider and collection tiles that jump to a filtered grid
- Product modal with a full-size image and hover zoom
- Cart on a separate page (`cart.html`) that survives closing the tab, with live quantity and total in the navigation
- "Item already exists in cart" message instead of adding a duplicate
- Demo checkout form: it only checks that every field is filled, then clears the cart (no payment, no backend)
- Credits page listing the author, source and licence of every photo
- Accessibility panel (text size, contrast, font, motion) on every page

![F1 Zone on a desktop screen](https://raw.githubusercontent.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/main/docs/readme/desktop.webp)

## Tech stack

- HTML5, three pages: `index.html`, `cart.html`, `credits.html` (plus `404.html`)
- SCSS sources in `sass/`, compiled CSS in `css/`
- Vanilla JavaScript, no framework and no package.json
- AVIF and WebP images, self-hosted Oswald and Roboto fonts, Font Awesome Free icons

## Photos and licence

The photos come from Wikimedia Commons under CC0, CC BY and CC BY-SA licences. [CREDITS.md](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/blob/main/CREDITS.md) and the site's [credits page](https://f1.dawidolko.pl/credits.html) name every author, source, licence and change. The code is MIT ([LICENSE](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/blob/main/LICENSE)); the photos keep their own licences.

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
