# Deployment

## GitHub Pages from the repo root

The site is published with GitHub Pages straight from the `main` branch, root folder (`/`). There is no build and no workflow file: Pages serves the committed HTML, CSS, JS and images as they are.

- [CNAME](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/blob/main/CNAME) sets the custom domain `f1.dawidolko.pl`.
- `index.html` sits at the repo root, which is what a root-folder Pages source needs. The `docs/` folder only holds README images.
- `robots.txt` and `sitemap.xml` point to `https://f1.dawidolko.pl`.

## .htaccess

[.htaccess](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/blob/main/.htaccess) sets gzip, cache and security headers for an Apache server. GitHub Pages ignores `.htaccess`, so these rules only take effect if the folder is served by Apache.

## Environment variables

None. The site has no build step and reads no environment variables.
