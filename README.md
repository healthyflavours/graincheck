# GrainCheck

A coeliac-focused food storefront: certified-product catalog, filters, cart, and a checkout stub ready to wire up to Stripe.

## Run it locally

```bash
npm install
npm run dev
```

Then open the local URL it prints (usually http://localhost:5173).

## Deploy for free

1. Push this folder to a new GitHub repository.
2. Go to [vercel.com](https://vercel.com) (or [netlify.com](https://netlify.com)) and sign in with GitHub.
3. Click "New Project" / "Add new site" and select this repo.
4. Framework preset: **Vite** (auto-detected). Leave build settings as default (`npm run build`, output `dist`).
5. Deploy — you'll get a free `.vercel.app` / `.netlify.app` URL immediately.

## Add a custom domain (optional, ~£8–12/year)

Buy a domain from Namecheap or Cloudflare, then in your Vercel/Netlify project settings add it under "Domains" and follow the DNS instructions. Hosting stays free.

## Next step: real payments

`src/App.jsx` has a `checkoutStep` state that currently just simulates payment. To take real orders, replace the "Simulate payment" button's `onClick` with a call to a Stripe Checkout Session created by a small serverless function (Vercel/Netlify both support these for free within limits).
