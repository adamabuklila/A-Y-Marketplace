# Premium Marketplace

Next.js + Supabase Auth + Supabase Postgres + Stripe Checkout starter.

## Quick start
1. Copy the files into a new Next.js repo.
2. Run `npm install`.
3. Create a Supabase project, create `products` and `profiles` tables, and a storage bucket `product-images`.
4. Add environment variables from `.env.example`.
5. Run `npm run dev`.
6. Set up Stripe webhook (or use Stripe CLI) forwarding `checkout.session.completed` to `/api/webhook` and add `STRIPE_WEBHOOK_SECRET`.

## Deploy
Push to GitHub and import into Vercel. Add environment variables on Vercel settings.