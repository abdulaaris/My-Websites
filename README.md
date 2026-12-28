# i-Fa Design — My Websites Portfolio

A modern, responsive portfolio page showcasing 16 websites (Professional v2: hero stats, category filters, search, WhatsApp footer) built by i-Fa Design.

## Live behaviour

- Each website is shown as a stylish card.
- Cards themselves are **not** links.
- Click the **Visit Website** button on a card to open that website in a **new tab**.
- A search box at the top filters the cards instantly.

## Files

- `index.html` — the complete portfolio. Single file, no build step required.

## How to use

1. Open `index.html` in any modern browser.
2. Search for a website, if needed.
3. Click its button to visit it in a new tab.

To host it, upload `index.html` to any static host (for example Vercel, Netlify or GitHub Pages).

## Websites included (16)

| # | Website | Link |
|---|---------|------|
| 1 | i-Fa Design | https://ifadesign.vercel.app/ |
| 2 | LinkiFa | https://linkifa.vercel.app/ |
| 3 | ColoriFa | https://colorifa.vercel.app/ |
| 4 | TypiFa | https://typifa.vercel.app/ |
| 5 | QuoteFa | https://quotifa.vercel.app/ |
| 6 | CanviFa | https://canvifa.vercel.app/ |
| 7 | iLmiFa — Core Super Admin | https://ilmifa.vercel.app/core/login |
| 7 | iLmiFa — HIMC Portal | https://ilmifa.vercel.app/m/hidayathul-islam-madarasa-chapalla/login |
| 8 | VociFa | https://vocifa.vercel.app/ |
| 9 | QRForge Ai | https://qrcod-pied-three.vercel.app/ |
| 10 | ShortiFa | https://shortifa.vercel.app/ |
| 11 | Capital Case | https://capital-case-seven.vercel.app/ |
| 12 | Typing-iFa | https://typingifa.vercel.app/ |
| 13 | Cafe Corner | https://cafecor.vercel.app/ |
| 14 | KanVarter | https://kanvarter.vercel.app/ |
| 15 | iFa Sports Studio | https://ifasports.web.app/app/ |
| 16 | iFa Drop | https://ifadrop.vercel.app/ |

Note: iLmiFa has two portal links in a single card. The VociFa Render backend dashboard link from the bookmarks file is intentionally not included, as it is a backend admin link, not a public website.

## Design

- Compact cards, no fixed height
- Gradient icon and button per card
- Feel-good animations: staggered fade-up on load, hover lift with shine sweep, icon tilt/scale, button lift with moving arrow
- Professional English copy
- Responsive: 2 cards per row on mobile (up to 768 px)

## Adding a new website

Copy one `.card` block in `index.html`, then change:

1. The `--g` gradient (optional)
2. The icon
3. The `<h2>` title
4. The short `<p>` description
5. The button `href` — keep `target="_blank" rel="noopener noreferrer"`

## Source

Links were taken from the `MY WEBSITES` folder in the user's `bookmarks.html` export.

© i-Fa Design
