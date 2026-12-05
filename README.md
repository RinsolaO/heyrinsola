# heyrinsola

Personal website for fitness and tech, built with plain HTML and CSS. No build step.

## Structure

```text
.
├── index.html              # home
├── fitness/
│   ├── index.html          # products
│   └── back-core/
│       ├── index.html      # free back + core cheat sheet sign-up
│       └── thank-you.html  # shown after sign-up
├── tech/
│   └── index.html
├── assets/
│   └── styles.css          # home, fitness, tech and 404 styles
└── 404.html
```

## Run locally

From the folder containing `index.html`:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Hosted on Cloudflare with the domain `heyrinsola.com`. Upload the site files with `index.html` at the top level.

## Email sign-ups

The form in `fitness/back-core/index.html` posts to Kit (form `10274149`).

- Keep the field names `email_address` and `fields[first_name]`.
- The confirmation email, cheat sheet delivery and thank-you redirect are set up in Kit.

## Styling

- The two pages in `fitness/back-core/` have their own inline styles. Other pages use `assets/styles.css`.
- Body font: Manrope. Headings: Bricolage Grotesque. Handwritten accents: Mansalva.
- Main purple: `#801A76`. Lilac: `#E3D3E4`. Background: `#F5F5F3`.
 