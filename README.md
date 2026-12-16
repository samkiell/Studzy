# Studzy

A modern study companion built with Next.js, TypeScript, Tailwind CSS, and Neon PostgreSQL.

## Getting Started

### 1. Install dependencies

Use Node.js 20.9 or newer (Node.js 22 LTS or newer recommended) and npm.

```bash
npm ci
```

### 2. Configure a development database and authentication

Create a `.env.local` file in the repository root. The app uses Auth.js with
Drizzle and a Neon PostgreSQL connection. Use a development database with the
Studzy schema, not a production database.

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST/DATABASE?sslmode=require
AUTH_SECRET=replace-with-a-random-secret
```

Keep both values server-side and out of Git. Generate a local secret with
`openssl rand -base64 32`. Never add a `NEXT_PUBLIC_` prefix to your database
credentials.

For Google sign-in, also set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`, and
register `http://localhost:3000/api/auth/callback/google` as a redirect URI for
your development OAuth client. See [the auth provider configuration](src/auth.config.ts).

See [the Drizzle schema](src/lib/db/schema) and [migration files](drizzle) for
the database layout. The older Supabase migration script is not the local
setup path for Neon.

### 3. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
src/
├── app/
│   ├── auth/callback/      # OAuth callback handler
│   ├── dashboard/          # Protected dashboard pages
│   ├── login/              # Login page
│   ├── signup/             # Signup page
│   ├── globals.css         # Global styles
│   ├── layout.tsx          # Root layout
│   └── page.tsx            # Landing page
├── components/
│   ├── auth/               # Authentication components
│   ├── dashboard/          # Dashboard components
│   └── ui/                 # Reusable UI components
├── lib/
│   ├── db/                 # Neon client and Drizzle schema
│   └── utils.ts            # Utility functions
└── proxy.ts                # Auth route protection
```

## Deployment

Deploy to Vercel:

```bash
npx vercel
```

## Tech Stack

- [Next.js 16](https://nextjs.org/) - React framework
- [TypeScript](https://www.typescriptlang.org/) - Type safety
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [Auth.js](https://authjs.dev/) - Authentication
- [Neon](https://neon.com/) and [Drizzle ORM](https://orm.drizzle.team/) - PostgreSQL and data access
