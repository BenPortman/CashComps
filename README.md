# CashComps — Starter

## Local dev

1. Copy files into a new folder.
2. Install dependencies: `npm install`
3. Create `.env` from `.env.example` and add Stripe keys.
4. Generate Prisma client: `npx prisma generate`
5. Run migrations: `npx prisma migrate dev --name init`
6. Seed sample data: `node prisma/seed.js`
7. Start dev server: `npm run dev`

Open http://localhost:3000

## Webhooks

Use Stripe CLI for local webhook testing:

```bash
stripe listen --forward-to localhost:3000/api/webhook
```

## Deploy

- Push to GitHub and connect to Vercel.
- Set environment variables in Vercel (DATABASE_URL pointing to Postgres, STRIPE keys, NEXT_PUBLIC_BASE_URL).
- Run `npx prisma migrate deploy` on your server (or use Vercel's "Post Build" step).
