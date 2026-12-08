# Account & Billing Registration – The Messenger Network

A single-page billing registration form that replaces the monday.com WorkForm. It uses The Messenger Network's brand: Nunito, navy `#202a43`, green `#57d163`, orange `#ff8f1c`.

## Files
- `index.html`: the whole page (HTML, CSS and JS, no build step)
- `assets/`: TMN logos

## Connecting submissions
Set `SUBMIT_URL` at the top of the `<script>` in `index.html` to a webhook (Pabbly Connect, Make, Zapier or your own API). Each submission is POSTed as JSON:

- `fields`: readable values (phones in +27 E.164 format)
- `mondayColumnValues`: the same values keyed by the original monday board's column IDs, so a "Create item" step can map them directly
- `itemName`: the company name, used as the monday item name

While `SUBMIT_URL` is empty the form runs in demo mode and logs the payload to the browser console.

## Hosting
It's a static page, so any static host works: GitHub Pages, Netlify, Cloudflare Pages, or a WordPress page/iframe.
