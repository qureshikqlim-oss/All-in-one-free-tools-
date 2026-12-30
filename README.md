# QuickTools Hub

A responsive React + Vite utility hub. Image compression, conversion, QR generation and text counting run in the browser.

## Requirements
- Node.js 18.18+ (Node 20 LTS recommended)
- npm

## Install and run
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```
Deploy the `dist/` folder to Netlify, Vercel, GitHub Pages (with correct base path), or any static hosting provider. No backend is required.

## Project structure
```text
quicktools-hub/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── src/
    ├── App.jsx
    ├── index.css
    └── main.jsx
```

## Before publishing / AdSense
- Replace `hello@example.com` on the Contact page with a real monitored address.
- Rewrite the Privacy Policy and Terms for your actual business, location, analytics, cookies and any ad network scripts. The included copy is starter text, not legal advice.
- Add original helpful content, clear navigation, working tools, and a custom domain.
- Ad placeholders are layout placeholders only; they do not load ads and do not guarantee AdSense approval. Add the official ad code only after approval and follow Google's policies.
- Test on current Chrome, Firefox, Safari and mobile browsers. Browser support for WebP encoding and clipboard permissions can vary.
- The app processes selected files locally; the optional ad provider you add later may have its own cookies/data practices, which must be disclosed.
