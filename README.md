# Spending Tracker

A private, single-page spending tracker. Import bank/credit-card statements (CSV or text-based PDF) and see
spending by category, store and month, plus income and savings. Everything runs in your browser and is stored in
that browser's local storage. Nothing is uploaded anywhere.

## Run locally
    python3 -m http.server 8080      # then open http://localhost:8080
(Or just double-click index.html. Use the server if your data seems to disappear between visits.)

## Deploy free on Vercel
    npm i -g vercel
    vercel          # first run: log in, accept the defaults (framework: Other, no build command)
    vercel --prod   # publish

Or push this folder to a GitHub repo and import it at https://vercel.com/new (no build settings needed).

## Notes
- Data is per browser and per site address. A new browser, device or URL starts empty; re-import your statements.
- The hosted site is public (the app only, never your data). Don't put real statements in a shared browser.
- vendor/ holds a bundled copy of pdf.js (Apache-2.0) so PDF import works offline.
