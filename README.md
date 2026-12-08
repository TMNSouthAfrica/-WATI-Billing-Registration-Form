# Account & Billing Registration – The Messenger Network

A single-page billing registration form that replaces the monday.com WorkForm. It uses The Messenger Network's brand: Nunito, navy `#202a43`, green `#57d163`, orange `#ff8f1c`.

## Files
- `index.html`: the whole page (HTML, CSS and JS, no build step)
- `assets/`: TMN logos

## Where submissions go
Each completed registration is POSTed to the Pabbly Connect webhook set in `PABBLY_WEBHOOK_URL` (top of the `<script>` in `index.html`). It's sent as form fields (`application/x-www-form-urlencoded`), so each value shows up as its own field in Pabbly:

`submission_id`, `submitted_at`, `form_name`, `company_name`, `vat_registered`, `vat_number`, `main_contact_name`, `main_contact_email`, `main_contact_mobile`, `accounts_same_as_main`, `accounts_contact_name`, `accounts_email`, `accounts_phone`, `street_address`, `street_address_line_2`, `city`, `province`, `postal_code`, `country`, `popia_consent`, `page_url`

Phone numbers are in +27 format (e.g. `+27821234567`). `submission_id` stays the same if someone retries, so you can filter duplicates in Pabbly.

## Hosting
It's a static page, so any static host works: GitHub Pages, Netlify, Cloudflare Pages, or a WordPress page/iframe.
