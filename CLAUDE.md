# Shox-mini-app
Demo store name: Shox Store. Product: electronics. Languages: Uzbek, Russian, English. Payment: cash at pickup. This is a static prototype, not production-ready.

## Run locally
Open index.html in a browser. Data is stored in the current browser's localStorage. No backend, shared database, bot notifications, authentication or secure admin is implemented. Telegram SDK is included for preview only.

## Production deployment
1. Create a Vercel project and deploy this directory as a static site (no build step).
2. Set VERCEL_TOKEN securely in the shell; never commit it.
3. Run: npx vercel deploy --prod --yes --token "$VERCEL_TOKEN"
4. Record the deployment URL and configure the bot's Mini App URL using BotFather. Use the production HTTPS URL.

## Before public use
Replace localStorage with a server-side database and authenticated admin. Verify Telegram initData on the server, add server-side order validation, shared inventory, image storage, notification delivery, translations for product content, and access control. Never expose bot tokens to client-side code. Do not use demo admin publicly.
