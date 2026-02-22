Responsibilities

Detect Next.js project

Inject files into /app/formdork-dashboard

Generate auth credentials

Ask for Postgres URL

Update .env.local

Setup DB schema (Prisma or SQL)

Print dashboard URL + creds

CLI Flow
npx formdork init


Step-by-step:

Prompt admin email (default: admin@formdork.local
)

Generate random password

Hash password (bcrypt)

Prompt DATABASE_URL

Write .env.local

Copy dashboard template into Next.js app

Run DB migration (optional auto)
