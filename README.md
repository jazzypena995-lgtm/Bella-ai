# Bella — AI companion subscription website

This is a starter project, not a deployed business. It includes:
- Responsive landing page and chat UI
- Email/password registration and sign-in
- 18+ age confirmation during registration
- AI replies through the OpenAI API (server-side key)
- Saved chat history in SQLite
- Free-message allowance
- Stripe subscription checkout and customer billing portal
- Stripe webhook to activate/deactivate memberships

## Before you start

You need:
1. A computer (the easiest setup is on a laptop/desktop).
2. Node.js 20 or newer.
3. An OpenAI API key and billing configured with OpenAI.
4. A Stripe account. Use Stripe test mode while testing.
5. A domain and HTTPS hosting before accepting real customers.

## Run locally

1. Unzip the project.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Add your `OPENAI_API_KEY` and a long random `SESSION_SECRET`.
6. Run `npm run dev`.
7. Open `http://localhost:3000`.

The chat will not work until the OpenAI key is set. Never put API keys in `public/app.js` or any browser code.

## Set up subscriptions in Stripe

1. In Stripe, create two recurring monthly prices: $9.99 for VIP and $19.99 for Premium.
2. Copy each Price ID into `STRIPE_MONTHLY_PRICE_ID` and `STRIPE_PREMIUM_PRICE_ID`.
3. Add your Stripe secret key to `STRIPE_SECRET_KEY` (start with a test key).
4. Configure a Stripe webhook endpoint at `https://YOUR-DOMAIN/stripe/webhook`.
5. Subscribe to these events: `checkout.session.completed`, `customer.subscription.updated`, and `customer.subscription.deleted`.
6. Copy the webhook signing secret into `STRIPE_WEBHOOK_SECRET`.
7. Set `BASE_URL` to your actual HTTPS domain.

Test a successful checkout and cancellation using Stripe test cards before switching to live mode. Stripe's customer portal must also be enabled in your Stripe dashboard.

## Important launch work still required

This starter is a foundation, not a production-ready service. Before charging customers:
- Add CSRF protection, stronger account recovery, email verification, and account deletion.
- Add a privacy policy, terms, refund/cancellation policy, and clear recurring billing disclosures.
- Set up backups, monitoring, HTTPS, secure secrets, and database persistence on your host.
- Add moderation, abuse reporting, and rate/cost limits for AI usage.
- Review applicable laws and platform/payment-provider rules for AI companions and adult-only services.
- Make the character's AI identity clear. Bella is fictional and should never claim to be a real human.
- Review OpenAI and Stripe terms and current pricing; API usage and payment processing are not free.

## Character

Bella is configured as a fictional adult Mexican-American AI companion with a warm, playful, lightly flirty personality. Her chat is non-explicit and can respond in English or Spanish. Edit the `systemPrompt` in `server.js` to tune her personality.
