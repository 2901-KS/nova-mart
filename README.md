# NOVA MART — E-commerce Homepage

A responsive frontend-only e-commerce assessment project based on the Google Stitch design.

## Features
- Responsive desktop and mobile navigation
- Product search by title/category
- Category filtering
- Product cards with INR pricing, ratings and discounts
- Add to cart, quantity controls, remove item and clear cart
- Live cart count and subtotal
- Cart persistence using browser localStorage
- Demo checkout confirmation (no payment is collected)
- Newsletter form validation and confirmation

## Run locally
Open `index.html` directly, or run a local server:

```bash
python -m http.server 5500
```

Visit http://localhost:5500.

## Deploy on Vercel
1. Extract this ZIP and push its contents to a GitHub repository.
2. In Vercel, select **Add New → Project** and import the repository.
3. Framework preset: **Other**.
4. Leave the build command blank.
5. Set output directory to `.` (project root).
6. Deploy.

Alternatively, use the Vercel CLI:

```bash
npm i -g vercel
vercel
```

## Notes
This is a frontend assessment demo. It does not process real payments, authenticate accounts, place real orders or subscribe newsletter addresses. Cart contents are stored in the visitor's browser. Product catalogue and prices are demo content.
