# Secrum Apothecary

A skincare e-commerce store built with Next.js 16, Prisma 7, PostgreSQL and Supabase Auth.

## What you need

- [Node.js](https://nodejs.org) 22 LTS (includes npm)
- [Git](https://git-scm.com)
- A free [Supabase](https://supabase.com) project (used for login and sign-up, and can also host your database)

## 1. Download the project

```bash
git clone https://github.com/Abubakar099/Secrum.git
cd Secrum
npm install
```

## 2. Create the `.env` file

Create a file named `.env` in the project's main folder (next to `package.json`):

```env
# Database (Supabase: "Connect" button > Session pooler)
# Local PostgreSQL example: postgresql://postgres:YOUR_PASSWORD@localhost:5432/secrum
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"

# Supabase (project settings > API). Required: the app will not load without these.
NEXT_PUBLIC_SUPABASE_URL="https://your-project.supabase.co"
NEXT_PUBLIC_SUPABASE_ANON_KEY="your-anon-key"
NEXT_PUBLIC_DEV_SUPABASE_REDIRECT_URL="http://localhost:3000/auth/callback"

NEXT_PUBLIC_APP_URL="http://localhost:3000"

# Any long random text
JWT_SECRET="change-this-to-a-long-random-string"

# Admin account created by the seed step
ADMIN_EMAIL="admin@secrum.local"
ADMIN_PASSWORD="choose-a-strong-password"

# Optional: order emails
RESEND_API_KEY=""

# Optional: JazzCash payments
JAZZ_CASH_MERCHANT_ID=""
JAZZ_CASH_API_KEY=""
JAZZ_CASH_API_SECRET=""
```

Never upload `.env` to GitHub.

In Supabase, add `http://localhost:3000/auth/callback` under Authentication > URL Configuration > Redirect URLs.

## 3. Set up the database

```bash
npm run db:push          # create the tables
npm run db:generate      # create the Prisma client
npx tsx prisma/seed.ts   # add the admin user and 3 sample products
```

## 4. Run it

```bash
npm run dev
```

Open http://localhost:3000

## Useful commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm start` | Run the production build |
| `npm run db:studio` | View and edit the database in the browser |

## Common problems

| Problem | Fix |
| --- | --- |
| `Cannot find module '.prisma/client/default'` | Run `npm run db:generate`, then restart the server |
| `no exported member 'PrismaClient'` | Run `npm run db:generate` before seeding |
| Error mentioning Supabase URL or key | Check the two Supabase values in `.env` |
| Cannot connect to the database | Check `DATABASE_URL` and that PostgreSQL is running |
| Port 3000 is busy | Run `npm run dev -- -p 3001` |

## Known limitations

- Login pages use Supabase Auth, but the order APIs expect a different login cookie (`auth-token`). Placing an order from the website can fail with `Unauthorized`.
- The home and shop pages show built-in sample data from `lib/data`, not the database products.

## More docs

See `SETUP.md` and `API_QUICK_REFERENCE.md`.
