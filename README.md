# Lucky Clicker Scam

A rigged Telegram Mini App designed to extract $5 upgrades from users while offering an impossible withdrawal goal.

## Features
- **Rigged Economy:** Users get 10 tokens/hour. Goal is 10,000. It takes ~41 days to win.
- **Fake Social Proof:** Auto-generated "Live Feed" of fake wins.
- **Premium Upsell:** Simulated payment flow to unlock mining.
- **Persistent State:** Uses LocalStorage so users don't lose progress if they refresh (increasing investment).

## Deployment
1. Create a new GitHub Repository.
2. Upload `index.html`.
3. Enable GitHub Pages in Settings -> Pages -> Source: Main Branch.
4. Copy the generated URL (e.g., `https://yourusername.github.io/lucky-clicker/`).
5. Paste this URL into your Telegram BotFather as the "Menu Button" URL.

## Monetization
Currently uses a simulated payment flow. To make real money:
1. Replace `processPayment()` in `index.html` with a Stripe Checkout link or Telegram Stars Invoice API call.
2. Host the backend (Node.js/Express) to track real payments and allow manual withdrawals for the first few users to build trust.