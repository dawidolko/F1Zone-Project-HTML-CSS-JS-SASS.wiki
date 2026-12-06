# FAQ

### Can I just double-click index.html?

The shop works, but the accessibility panel (`/a11y/a11y-panel.js`), the favicon (`/img/brand/mark.svg`, `/logo.png`) and the 404 page's "back" link use root-relative paths. From `file://` they resolve to the root of your disk and fail. Serve the folder with `python3 -m http.server` instead.

### I compiled the SCSS and the styles broke. Why?

The files in `css/` have been edited after the last Sass build, and `css/site.css` has no SCSS source at all. Edit `css/*.css` directly, as the README says.

### Where is the cart stored, and how do I reset it?

In `localStorage` under the key `CART`. Clear it in the browser's dev tools or empty the cart and place a demo order. The cookie notice uses the key `cookie`.

### Does the checkout send anything?

No. The payment form only checks that every field is filled, shows "The order has been accepted!" and empties the cart. Nothing leaves the browser.

### Clicking the email or phone link does not open my mail app.

On screens 768 px and wider, `js/footer.js` copies the address or number to the clipboard and shows a short message. Below that width it opens the `mailto:` or `tel:` link.

### A poster I removed from data.js still shows in someone's cart.

It will not: on load, `cart.js` drops any saved id that is no longer in `modalProduct`.

### Why do my .htaccess changes do nothing on the live site?

The live site is on GitHub Pages, which ignores `.htaccess`. See [[Deployment]].

### Can I reuse the photos?

Only under their own licences. CC BY-SA photos stay CC BY-SA in their edited versions. Check [CREDITS.md](https://github.com/dawidolko/F1Zone-Project-HTML-CSS-JS-SASS/blob/main/CREDITS.md) for each file.
