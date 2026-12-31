# Real-Time Expense Tracker

A full-stack personal finance application built with Next.js. It combines account and transaction management with budget insights, scheduled/background workflows, email notifications, and AI-assisted features.

## Technology

- Next.js 15 and React 19
- Clerk authentication
- Prisma ORM and a PostgreSQL-compatible database
- Google Generative AI
- Inngest background workflows
- Arcjet request protection
- Resend and React Email
- Tailwind CSS, Radix UI, Recharts

## Features represented in the codebase

- User authentication and account management.
- Dashboard and account-level financial views.
- Transaction creation and receipt-scanning UI.
- Budget and transaction summaries.
- Background job integration through Inngest.
- Email notifications using Resend.
- AI integration through the Google Generative AI SDK.

## Setup

Requirements: Node.js 20+ and npm.

```bash
git clone https://github.com/pratyush-1235/Real-Time-Expense-Tracker.git
cd Real-Time-Expense-Tracker/ai-finance-platform-main
npm install
```

Create a local `.env` file from `.env.example` and configure your own service credentials. The template lists the expected variable names; obtain each credential from its respective provider.

Run the development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
npm start
```

## Environment variables

- `DATABASE_URL` and `DIRECT_URL` — database connections.
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` — Clerk authentication.
- `NEXT_PUBLIC_CLERK_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, and `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL` — auth routing.
- `GEMINI_API_KEY` — Google Generative AI.
- `RESEND_API_KEY` — email delivery.
- `ARCJET_KEY` — Arcjet protection.

Never commit a real `.env` file. Keep server secrets out of `NEXT_PUBLIC_` variables.

## Security and deployment

Use your own database and provider credentials. Review authorization on all account and transaction operations, configure production URLs and Clerk redirects, and verify email, AI, background-job, and Arcjet settings before deployment. Do not use real financial data until access controls and data handling have been reviewed.

## License

No explicit license file is currently included. All rights remain with the repository owner unless a license is added.
