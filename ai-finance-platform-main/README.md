# Real-Time Expense Tracker

This folder contains the Next.js application for the full-stack personal finance platform.

## Stack

Next.js 15, React 19, Clerk, Prisma, PostgreSQL, Google Generative AI, Inngest, Arcjet, Resend, Tailwind CSS, Radix UI, and Recharts.

## Setup

Use Node.js 20+ and npm.

```bash
npm install
cp .env.example .env
npm run dev
```

Configure your own provider credentials in `.env`. The required variable names are documented in the template. Do not commit secrets or put server-side credentials in `NEXT_PUBLIC_` variables.

Build and run:

```bash
npm run build
npm start
```

## Security

Before production use, verify per-user authorization for every account and transaction operation, secure database access, configure production Clerk URLs, and test all third-party integrations. Do not use real financial data until those controls have been reviewed.
