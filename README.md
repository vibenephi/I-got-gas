# I Got Gas

A single-page site comparing gas prices at 61 stations in Herriman, Riverton, Bluffdale, South Jordan and West Jordan, Utah: Walmart, Maverik, Costco, Sam's Club, 7-Eleven, Murphy, Holiday and Chevron.

Open `index.html` in a browser, or serve it with GitHub Pages (Settings → Pages → deploy from the `main` branch).

## Where the prices come from

- Walmart, Costco, Sam's Club, 7-Eleven, Murphy: each company's own store pages
- Maverik: Maverik's live store locator (loyalty.maverik.com/locations)
- Holiday and Chevron: GasBuddy reports, since neither publishes prices on its website

Prices are a snapshot from Dec 1, 2026 and do not update on their own. Edit the JSON in the `<script id="state">` block of `index.html` to change them. The "Save" price boxes on each card only keep changes when the page is hosted as a Claude artifact; on GitHub Pages they last until the page is reloaded.

## Phone version

`mobile.html` is a simpler, phone-first version of the same data: pick a grade, filter by city or brand, and stations are sorted cheapest first. Tap a station to open it in Google Maps. On GitHub Pages it will be at `/mobile.html`. To make it the main page instead, rename it to `index.html` (and rename the current `index.html` to something like `full.html`).
