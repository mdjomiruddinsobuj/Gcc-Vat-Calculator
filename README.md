# GCC VAT Calculator

A static VAT calculator for the six GCC states: UAE (5%), Saudi Arabia (15%), Bahrain (10%), Oman (5%), Qatar and Kuwait (no VAT yet). Add or remove VAT, use a custom rate, and see results in local currencies (AED, SAR, BHD, OMR, QAR, KWD).

Pages (in `src/`): `index.html` (calculator), `about.html`, `contact.html`, `privacy.html`, styled with Tailwind CSS v4.

## Build the CSS (no Node.js needed)

1. Download the Tailwind standalone CLI for your OS from https://github.com/tailwindlabs/tailwindcss/releases/latest and rename it `tailwindcss`.
2. Run:

```
./tailwindcss -i ./src/input.css -o ./src/output.css --minify
```

Add `--watch` while editing.

## Deploy

Upload the contents of `src/` except `input.css` (Cloudflare Pages: Workers & Pages → Create → Pages → Upload assets).
