# Road Ride

Official website for **Road Ride**, a corporate employee transportation company providing reliable daily commute, dedicated shuttle, private bus rental, group travel and tour services for businesses and organisations.

## About

Road Ride's primary identity is corporate employee mobility — daily pickup and drop, dedicated transportation and flexible commuting solutions for IT companies and other organisations. Private bus rentals, group travel and tours are offered as secondary services.

**Founder:** Vinith
**Co-Founder:** Saravanan

## Project Structure

```
Project.K/
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── images/   — section photography
│   └── icons/    — favicon / icon assets
└── README.md
```

## Tech Stack

Plain HTML5, CSS3 and vanilla JavaScript — no build step, no frameworks.

## Running Locally

Open `index.html` directly in a browser, or serve the folder with any static file server, e.g.:

```
npx serve .
```

## Deployment

Deployed on Vercel from this repo (static site, no build step — zero config needed). Live at the free Vercel subdomain: **https://roadride.vercel.app**

The domain `roadride.com` is already registered by an unrelated third party (since 2002, parked on GoDaddy) and is not currently owned by Road Ride. `index.html`, `robots.txt` and `sitemap.xml` all point at `roadride.vercel.app` for now — if a custom domain is bought later, update the canonical/OG/Twitter tags in `index.html` and the URLs in `robots.txt` and `sitemap.xml` to match, then add the domain in the Vercel project's Settings → Domains.

## Notes

- The enquiry form validates input client-side; it is not yet wired to a backend or email service.
- Section photography is sourced under the Unsplash License.
- The Road Ride logo (`assets/icons/road-ride-logo.png`, `road-ride-icon.png`, `favicon.png`) was supplied by the client and processed to a transparent background. The header uses a light background so the logo's fixed dark-green colouring stays legible; the footer wraps it in a white badge for the same reason. Swap these files directly if the logo is updated.
- Please double-check `vinith@roderide.com` in the Contact section and footer — it doesn't match the `roadride.com` domain used for `saravanan@roadride.com`. Update it if it was meant to be `vinith@roadride.com`.
