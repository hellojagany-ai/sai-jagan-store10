# SAI JAGAN STORE

Premium Indian multi-vendor marketplace starter built with Next.js, TypeScript, Prisma, PostgreSQL and Razorpay integration scaffolding.

## Important production status

This ZIP is a runnable application foundation, **not a finished production marketplace**. Registration/login, database models, product browsing, seller application intake, admin overview and security-oriented payment/webhook scaffolds are present. Checkout deliberately returns `501` until stock reservation, order splitting, commission, tax/shipping and idempotent payment reconciliation are completed. No fake payment success is used. Seller approval workflows, full seller product CRUD, returns/refunds, shipping integrations, email/SMS, image upload, payout automation and complete admin operations still require implementation and testing. Do not accept real customer payments until these are complete and independently reviewed.

## Requirements

- Node.js 20+
- PostgreSQL 15+
- npm

## Run locally

1. Extract the ZIP and open the project folder in a terminal.
2. Install dependencies: `npm install`
3. Copy `.env.example` to `.env` and fill in `DATABASE_URL` and a random `AUTH_SECRET` (32+ characters).
4. Generate Prisma client and create tables:
   `npx prisma generate`
   `npx prisma migrate dev --name init`
5. Set `ADMIN_EMAIL` and a strong `ADMIN_PASSWORD` in your shell, then run:
   `npm run db:seed`
6. Start: `npm run dev`
7. Open `http://localhost:3000`.

Admin seed example (macOS/Linux):
`ADMIN_EMAIL=admin@example.com ADMIN_PASSWORD='use-a-long-unique-password' npm run db:seed`

PowerShell:
`$env:ADMIN_EMAIL="admin@example.com"; $env:ADMIN_PASSWORD="use-a-long-unique-password"; npm run db:seed`

## Razorpay sandbox

1. Create/use an eligible Razorpay merchant account and obtain TEST credentials.
2. Put the test Key ID in `NEXT_PUBLIC_RAZORPAY_KEY_ID` and `RAZORPAY_KEY_ID`; put the secret only in `RAZORPAY_KEY_SECRET`.
3. Configure the webhook URL as `https://YOUR_DOMAIN/api/webhooks/razorpay` and set the matching webhook secret in `RAZORPAY_WEBHOOK_SECRET`.
4. Keep live credentials out of source control and frontend bundles.
5. The current create-order route intentionally refuses checkout. Implement the full order transaction and signature verification before testing end-to-end. Never mark an order paid based only on the browser callback.

For marketplace settlements, evaluate Razorpay Route or another currently approved marketplace product with Razorpay directly. Seller KYC, platform eligibility, settlement timing, refund responsibility and regulatory/tax obligations must be confirmed with Razorpay and qualified professionals. A customer payment is not a seller payout.

## Deployment outline

- Deploy the Next.js app to Vercel or a Node-compatible host.
- Provision managed PostgreSQL with SSL and automated backups.
- Set all environment variables in the host's secret manager.
- Run `npx prisma migrate deploy` as a controlled release step.
- Configure HTTPS, domain, webhook endpoint and monitoring.
- Use private object storage (e.g. S3-compatible) with signed uploads for product images.
- Configure rate limiting at the edge/API layer and transactional email provider.
- Test restore procedures and payment reconciliation before launch.

## Security checklist before production

- Add email verification and secure password reset.
- Add rate limiting for auth, seller application and checkout endpoints.
- Add CSRF/origin protections to cookie-authenticated mutations.
- Add audit logs for every admin/financial action.
- Enforce ownership checks on all seller/customer resources.
- Validate image MIME type, size and content; store outside app filesystem.
- Implement database transactions and idempotency keys for checkout/webhooks.
- Reconcile Razorpay events and refunds against internal ledger.
- Add tax invoices, GST treatment, privacy/terms/returns policies and support workflows.
- Have the application and payment flow security-reviewed.

## Main routes

- `/` homepage
- `/products` approved product listing and search
- `/products/[slug]` product details
- `/register`, `/login`
- `/seller/register` seller application
- `/admin` admin-only overview
- `/api/auth/*` registration/login
- `/api/seller/register` seller application endpoint
- `/api/payments/*` deliberately disabled checkout scaffolds
- `/api/webhooks/razorpay` signature-validation scaffold

## Database

See `prisma/schema.prisma` for users, sellers, documents, categories, products, images, addresses, carts, wishlists, orders, order items, payments, refunds, commissions, settlements, coupons, reviews, notifications and audit logs.
