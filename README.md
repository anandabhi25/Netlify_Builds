# Netlify Builds: Product Portfolio 2026

Anand Abhishek's fintech, payments and AI product portfolio, including product teardowns (Paytm, Razorpay, Pine Labs, Oolka, Satvic). A static site with no build step, kept here to deploy through Netlify.

## Structure

| Path | Purpose |
|---|---|
| `index.html`, `styles.css`, `app.js` | The site |
| `fonts/` | Self-hosted Portfolio Dot font, its licence, checksum and [notes](fonts/README.md) |
| `tools/build_dot_font.py` | Regenerates the font (needs Python and `fontTools`) |

## Run locally

```sh
python -m http.server 8000
```

Open <http://localhost:8000>.

## Deploy

Publish the repository root with no build command. Work goes from a feature branch to `dev`, then to `main`.
