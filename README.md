# FERRARO Plomberie

Single-page website for FERRARO, a plumber based in Sainte-Clotilde (Saint-Denis, La Réunion).
Plain HTML and CSS, no build step, hosted on GitHub Pages.

## Structure

```
index.html           page content, SEO metadata and schema.org data
assets/styles.css    mobile-first styles
assets/favicon.svg   site icon
```

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Deploy on GitHub Pages

1. Push the files to the `main` branch of a public repository.
2. In **Settings > Pages**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site is published at `https://<account>.github.io/<repository>/`.

## Custom domain

1. Add a `CNAME` file at the root containing the domain only, for example `www.example.re`.
2. At the registrar, point the DNS to GitHub Pages:
   - `www`: a `CNAME` record to `<account>.github.io`
   - apex domain: `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
3. In **Settings > Pages**, enter the domain and tick **Enforce HTTPS** once the certificate is ready.

See the [GitHub Pages custom domain guide](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Updating content

Contact details appear in several places in `index.html`: always search and replace every occurrence.

| Data | Where it appears |
|---|---|
| Phone `0692 09 24 09` | header, hero, contact section, call bar, legal notice; links use `tel:+262692092409` |
| WhatsApp `https://wa.me/262692092409` | hero card, contact section, call bar |
| Email `ferraro.plomberie06@gmail.com` | contact section, legal notice |
| Opening hours | hero card, contact section |
| Service area | zone section, schema.org `areaServed` |
| Phone, email, address, founding year | schema.org block in `<head>` |

The legal notice (`#mentions-legales`) is in the footer.

## Design rules

- Mobile first: base styles target phones; `min-width` media queries add the tablet (640px) and desktop (1024px) layouts. Check every change at 360px wide first.
- Colors, radii and spacing are CSS custom properties at the top of `assets/styles.css`.
- Icons are inline SVG symbols declared at the top of `index.html`.
- No external fonts, scripts, trackers or cookies. The legal notice says the site sets no cookie: keep it true, or update the notice.
