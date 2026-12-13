# Flex Cars Taxi Peterborough – Website

A one-page website for **Flex Cars Taxi Peterborough**: airport transfer fares and a contact form that emails enquiries.

Plain HTML and CSS, with a few lines of JavaScript. No build step: open `index.html` in a browser.

## Files

- `index.html` – the page (fares, why choose us, contact form)
- `css/style.css` – black and gold styling, mobile friendly
- `images/` – logo and airport photo cropped from the company flyer

## Editing fares

Fares are in `index.html` in two places: the list under `id="fares"` and the airport dropdown in the contact form. Update both.

## Contact form (FormSubmit)

The form posts to [FormSubmit](https://formsubmit.co), a free service that emails each submission to
`FlexCarsPeterborough@gmail.com`. No account is needed, but:

1. After the site is live, send one test message through the form.
2. FormSubmit emails an **activation link** to FlexCarsPeterborough@gmail.com. Click it.
3. From then on, every message arrives in that inbox.

To change the destination address, edit the form's `action` in `index.html`.

## Publishing free with GitHub Pages

1. Repository **Settings → General → Danger zone → Change visibility** to Public (free Pages needs a public repo on a free plan).
2. **Settings → Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
3. The site appears at `https://arsalanrasheed93.github.io/flex-cars-peterborough/` within a minute or two.
4. Optional: add your own domain (e.g. flexcarspeterborough.co.uk) under Settings → Pages → Custom domain.

## Fleet pictures

Each fleet card shows a photo of that car model from Wikimedia Commons (freely licensed; the
"Photo: Wikimedia Commons" link under each photo goes to its author and licence). These are stock
photos of the model, not your own cars. If a photo can't load, the gold drawing in `images/` is shown instead.

To use photos of your own cars, add them to `images/` (e.g. `corolla.jpg`), change the matching
`<img src="...">` in the `id="fleet"` section of `index.html`, and delete the credit line under it.

"Book this car" buttons jump to the form and pre-select that car.
