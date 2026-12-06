# Architecture

A multi-page static site. Each page loads a few plain scripts with `defer`; they share globals, so the load order matters.

## Folder structure

```text
F1Zone-Project-HTML-CSS-JS-SASS/
├── index.html      # catalogue: collections, bestsellers, poster grid, offer, contact
├── cart.html       # cart table, totals, demo payment form
├── credits.html    # photo authors, sources and licences
├── 404.html
├── js/
│   ├── data.js     # modalProduct: every poster
│   ├── main.js     # slider, grid, filters, search, view more, cookie notice
│   ├── modal.js    # product detail modal and image zoom
│   ├── cart.js     # cart state, localStorage, totals, payment form
│   └── footer.js   # mobile menu, copy-contact-to-clipboard, footer year
├── sass/           # SCSS partials (colours, sizes, mixins, reset, breakpoints, cart/)
├── css/            # compiled stylesheets the pages load
├── a11y/           # accessibility panel
├── fonts/  img/    # self-hosted fonts, hero, posters, collection tiles, brand
└── CREDITS.md
```

Browse it on GitHub: [js/](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/tree/main/js), [sass/](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/tree/main/sass).

## Modules

- **data.js** defines the global `modalProduct` array. It must load before the other scripts.
- **main.js** renders the bestseller slider (a fixed list of ids) and the poster grid, then wires the category filters, search, "view more" and the collection links.
- **modal.js** opens the detail view for a clicked poster from the same array, so the grid and the modal cannot disagree.
- **cart.js** keeps the cart in memory and mirrors it to `localStorage` under the key `CART` (only `id` and `numberOfUnits` are read back; price and title are looked up in `modalProduct` again on load). It also updates the totals in the navigation and runs the demo payment form on `cart.html`.
- **footer.js** handles the mobile menu and, on screens 768 px and wider, copies the clicked email or phone number to the clipboard instead of opening a mail or phone app.

## Data flow

```mermaid
flowchart LR
  D[js/data.js<br/>modalProduct] --> M[main.js<br/>grid and slider]
  D --> Mo[modal.js<br/>detail view]
  D --> C[cart.js]
  M -- add to cart --> C
  Mo -- add to cart --> C
  C <--> LS[(localStorage<br/>CART)]
  C --> N[nav totals and cart.html]
```
