# I Got Gas

A single-page site comparing gas prices at 61 stations in Herriman, Riverton, Bluffdale, South Jordan and West Jordan, Utah: Walmart, Maverik, Costco, Sam's Club, 7-Eleven, Murphy, Holiday and Chevron.

Open `index.html` in a browser, or serve it with GitHub Pages (Settings → Pages → deploy from the `main` branch).

## Where the prices come from

- Walmart, Costco, Sam's Club, 7-Eleven, Murphy: each company's own store pages
- Maverik: Maverik's live store locator (loyalty.maverik.com/locations)
- Holiday and Chevron: GasBuddy reports, since neither publishes prices on its website

Prices are a snapshot from Dec 1, 2026 and do not update on their own. Edit the JSON in the `<script id="state">` block of `index.html` to change them. The "Save" price boxes on each card only keep changes when the page is hosted as a Claude artifact; on GitHub Pages they last until the page is reloaded.

## Pages

- `index.html`: the main page. A simple, phone-first list that also works on computers: pick Gas and/or Diesel and the grades, filter by city or brand, and stations are sorted cheapest first. Tap a station for directions. "Remember" saves a visitor's choices in their own browser; "Reset" clears them.
- `full.html`: the full-details version, linked from the bottom of the main page. Shows every grade per station, Maverik club prices and where each price came from.
