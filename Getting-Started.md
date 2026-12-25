# Getting Started

There is no build step and no dependencies to install. You need a browser and, ideally, any static web server.

## Clone

```bash
git clone https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS.git
cd F1Zone-Project-HTML-CSS-JS-SASS
```

## Run

Serve the folder from its root (recommended, see [[FAQ]] for why):

```bash
python3 -m http.server   # then open http://localhost:8000
```

Opening `index.html` directly also works for the shop itself, but a few root-relative files will not load.

<img src="https://raw.githubusercontent.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/main/docs/readme/mobile.webp" alt="F1 Zone on a phone" width="300">

## Change the styles

Edit the files the pages actually load:

- `css/site.css` - shared styles
- `css/main.css` - home page and credits page
- `css/cart.css` - cart page

The SCSS in `sass/` is older than these files. The README warns that compiling `sass/` over `css/` would undo later fixes, so there is no Sass command to run.

## Add a poster

Add an object to the `modalProduct` array in [js/data.js](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/blob/main/js/data.js) with an `id`, `title`, `price`, `instock`, `category`, `shape`, `alt`, `img` and photo credit fields. Put the image in `img/posters/` as `name.webp` plus a `name-540.webp` thumbnail. The grid uses the thumbnail and the modal uses the full image.

## Tests and lint

The repo has no tests and no lint configuration.
