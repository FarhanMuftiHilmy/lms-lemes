# Getting Started

This guide walks you through running **LMS Lemes** on your local machine.

## Prerequisites

- **Node.js** 20+ (matching `@types/node: ^20`)
- **pnpm** (the repository includes `pnpm-lock.yaml` and `pnpm-workspace.yaml`)
- **PostgreSQL** database
- External service accounts for full functionality:
  - **GitHub OAuth App** (optional if using Email OTP only)
  - **Resend** API key (for Email OTP verification codes)
  - **Tigris** (or S3-compatible bucket) for course thumbnails and lesson videos
  - **Midtrans** sandbox credentials (`serverKey` & `clientKey`) for course enrollment checkout

## 1. Clone & Install Dependencies

```bash
git clone https://github.com/FarhanMuftiHilmy/lms-lemes.git
cd lms-lemes
pnpm install
```

Running `pnpm install` automatically triggers the `postinstall` script (`prisma generate`), which generates the Prisma Client into `lib/generated/prisma/`.

## 2. Configure Environment Variables

Create a `.env` file in the project root (ignored by `.gitignore` via `.env*`).

```env
# App / Better Auth
BETTER_AUTH_URL=http://localhost:3000

# PostgreSQL
DATABASE_URL=postgresql://USER:PASSWORD@HOST:PORT/DATABASE

# GitHub OAuth (Better Auth)
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret

# Email (Resend)
RESEND_API_KEY=re_xxxxxxxxx
EMAIL_FROM="LMS <no-reply@your-domain.com>"

# Object Storage (Tigris / S3-compatible)
AWS_REGION=auto
AWS_ENDPOINT_URL_S3=https://fly.storage.tigris.dev
AWS_ENDPOINT_URL_IAM=https://iam.storage.tigris.dev
AWS_ACCESS_KEY_ID=your_access_key_id
AWS_SECRET_ACCESS_KEY=your_secret_access_key
NEXT_PUBLIC_AWS_S3_BUCKET_NAME_IMAGES=your_bucket_name

# Payments (Midtrans Sandbox)
MIDTRANS_SECRET_KEY=SB-Mid-server-xxxxxxxxx
MIDTRANS_CLIENT_KEY=SB-Mid-client-xxxxxxxxx

# Branding (optional)
NEXT_PUBLIC_LOGO_URL=/logo.png
```

See [Configuration & Deployment](configuration-and-deployment.md) for how each variable is used in code.

## 3. Set Up the Database

Apply the existing Prisma migration to your PostgreSQL database:

```bash
pnpm exec prisma migrate deploy
```

For schema changes during local development, use:

```bash
pnpm exec prisma migrate dev
```

To inspect or edit data visually:

```bash
pnpm exec prisma studio
```

> **Note:** `prisma.config.ts` loads `.env` via `dotenv/config` and points Prisma CLI directly to `DATABASE_URL` and `prisma/migrations`.

## 4. Run the Development Server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

## 5. Grant Admin Access

New users default to the `user` role (`UserRole.user`). To access `/dashboard`, promote your account to `admin` either via **Prisma Studio** or SQL:

```sql
UPDATE "user" SET role = 'admin' WHERE email = 'you@example.com';
```

Once at least one admin exists, additional user roles can be managed from `/dashboard/users`.

## Available Scripts

| Command | Script | Description |
| --- | --- | --- |
| `pnpm dev` | `next dev` | Start local development server |
| `pnpm build` | `next build` | Build production bundle |
| `pnpm start` | `next start` | Run production server |
| `pnpm lint` | `eslint` | Run ESLint checks |
| `pnpm postinstall` | `prisma generate` | Generate Prisma Client into `lib/generated/prisma` |
