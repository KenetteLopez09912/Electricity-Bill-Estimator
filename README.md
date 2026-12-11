# Electricity Bill Estimator

A single-page website. No build step, no server, no dependencies.

## Files
- `index.html` – the whole site (HTML, CSS and JavaScript in one file)

## Put it online
**Any web host (cPanel, shared hosting, VPS):**
Upload `index.html` to your site's public folder (often `public_html`).
To use a subfolder, upload it to e.g. `public_html/bill-estimator/` and open
`yourdomain.com/bill-estimator/`.

**GitHub Pages:** create a repository, upload `index.html`, then go to
Settings > Pages and choose the main branch as the source.

**Netlify / Cloudflare Pages:** drag and drop this folder onto the dashboard.

## Notes
- Use HTTPS (most hosts provide it free) so browser storage works reliably.
- Each visitor's saved months are stored in their own browser (localStorage);
  nothing is sent to or stored on your server.
- To change the default currency symbol, edit `value="$"` on the `id="cur"` input.
