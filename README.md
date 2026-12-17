# GREEN BAK website

A responsive Vite + React website for GREEN BAK fresh basil.

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
```

The production site is generated in `dist/`.

## Netlify deployment

This repository includes `netlify.toml` and a Netlify Function at `netlify/functions/submit-order.mjs`.
Netlify build settings are already configured:
- Build command: `npm run build`
- Publish directory: `dist`
- Functions directory: `netlify/functions`

Add these environment variables in Netlify Site configuration → Environment variables:
- `RESEND_API_KEY` — private Resend API key (never commit it to GitHub)
- `ORDER_FROM_EMAIL` — a sender address verified in your Resend account, e.g. `GREEN BAK <orders@your-verified-domain.tld>`

Order notifications are sent to `ordersbaslic@gmail.com`. Email delivery will not work until both variables are configured and the sender domain/address is verified with Resend.

## Order pricing

Fresh basil is priced at 20 TND per kg. The order form offers 200 g, 500 g and 1 kg presets, plus a custom grams field. The displayed `TOTAL ESTIMÉ` is calculated from the entered weight.

## Security

Do not add API keys, passwords, or other secrets to source files or GitHub. Use Netlify environment variables.
