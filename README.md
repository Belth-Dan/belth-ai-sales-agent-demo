# BELTH AI Sales Agent — Interactive Demo

Standalone static demo of the BELTH AI Sales Agent product. No backend, no API keys, and no real messages are sent.

## Features

- Lead search simulation
- Filterable leads table with bulk actions
- Lead detail and action tracking
- Email composer with copy-to-clipboard
- Multi-channel outreach (Facebook, call script, contact form)
- Campaign builder preview
- Admin & sales agent management

## Local preview

Open `index.html` in a browser, or serve the folder with any static file server:

```bash
npx serve .
```

## Deploy to Vercel

1. Push this repository to GitHub.
2. In [Vercel](https://vercel.com), click **Add New Project** → **Import** this repo.
3. Leave the default settings (static site, no build command).
4. Deploy — Vercel serves `index.html` at the root.

No environment variables required.

## Notes

- All data is fictional demo content.
- External dependency: [Google Fonts](https://fonts.google.com/) (Inter) for typography.
- Clipboard actions require a secure context (HTTPS or localhost).
