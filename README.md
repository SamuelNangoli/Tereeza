# Tereeza

Tereeza's responsive service website: friendly IT support, repairs and upgrades, networking, CCTV, website development, booking and payment systems, custom software, dashboards and ongoing technical support.

## Run locally

From the repository root:

```sh
python3 -m http.server 8000 --directory public
```

Open http://localhost:8000. No dependency installation, build step or backend is required.

## Deploy

The existing Vercel configuration serves the `public` directory and enables clean URLs. Keep the root directory at the repository root, the framework set to Other, and the output directory set to `public`. The existing domain and deployment settings should not need to change.

## Website structure

- `public/index.html`: redesigned homepage, services, hardware upgrades, web & software, process, team, inquiries and FAQs.
- `public/assets/site.css`: responsive light/dark styling.
- `public/assets/site.js`: filters, navigation, theme preference and WhatsApp quotation preparation.
- `public/services.html`, `public/how-it-works.html` and `public/meet-tereeza.html`: compatibility redirects to the matching homepage sections.
- `public/assets/hero.webp`, `hardware.webp` and `web.webp`: illustrative AI-generated imagery, compressed for web delivery.
- Existing brand assets, portraits, favicon and licenses are retained.

The site prepares a quotation inquiry and opens WhatsApp only when a visitor chooses to do so. It does not submit inquiries to a server or process payments.

## Contact

- WhatsApp: +256 753 480 959
- Email: tereezatech@gmail.com
- Instagram: @tereezatech
- Website: https://tereeza.trenttech.online/
