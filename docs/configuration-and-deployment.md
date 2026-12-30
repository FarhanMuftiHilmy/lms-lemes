# Configuration & Deployment

## Environment Variables

| Variable | Required | Used In | Description |
| --- | --- | --- | --- |
| `BETTER_AUTH_URL` | Yes | Better Auth, `enrollInCourse` | Base URL of the app (e.g. `http://localhost:3000` or your production domain). Also builds Midtrans callback URLs. |
| `DATABASE_URL` | Yes | `lib/db.ts`, `prisma.config.ts` | PostgreSQL connection string. |
| `GITHUB_CLIENT_ID` | For GitHub login | `lib/auth.ts` | GitHub OAuth App Client ID. |
| `GITHUB_CLIENT_SECRET` | For GitHub login | `lib/auth.ts` | GitHub OAuth App Client Secret. |
| `RESEND_API_KEY` | For Email OTP | `lib/resend.ts` | Resend API key for sending verification OTPs. |
| `EMAIL_FROM` | Optional | `lib/auth.ts` | Sender header for OTP emails. Defaults to `LMS <no-reply@rech-it.com>`. |
| `AWS_REGION` | Yes | `lib/S3Client.ts` | S3 region (e.g. `auto` for Tigris). |
| `AWS_ENDPOINT_URL_S3` | Yes | `lib/S3Client.ts` | S3-compatible endpoint URL. |
| `AWS_ENDPOINT_URL_IAM` | Optional | Provider SDK/config | IAM endpoint for Tigris environments. |
| `AWS_ACCESS_KEY_ID` | Yes | AWS SDK default chain | S3 access key ID. |
| `AWS_SECRET_ACCESS_KEY` | Yes | AWS SDK default chain | S3 secret access key. |
| `NEXT_PUBLIC_AWS_S3_BUCKET_NAME_IMAGES` | Yes | `next.config.ts`, `hooks/use-construct.ts`, S3 API routes | Bucket name used for uploads, deletes, and public URLs (`<bucket>.t3.tigrisfiles.io`). |
| `MIDTRANS_SECRET_KEY` | Yes | `enrollInCourse`, webhook route | Midtrans **Server Key** (used for Snap API and SHA-512 webhook verification). |
| `MIDTRANS_CLIENT_KEY` | Yes | `enrollInCourse` | Midtrans **Client Key**. |
| `NEXT_PUBLIC_LOGO_URL` | Optional | Navbar, Auth layout, Sidebars | Overrides the app logo path/URL. Falls back to `/logo.png` (see also `/zie-academy-logo.png`). |

## Branding Customization

The logo rendered across the Navbar, Auth layout, Admin sidebar, and Student sidebar reads:

```tsx
src={process.env.NEXT_PUBLIC_LOGO_URL || "/logo.png"}
```

To swap logos without changing code:
- Set `NEXT_PUBLIC_LOGO_URL=/zie-academy-logo.png` to use the bundled alternate logo in `public/`, or
- Point `NEXT_PUBLIC_LOGO_URL` to another asset in `public/` (or an allowed remote image URL).

## Deploying the Next.js App

When deploying (for example on **Vercel**):

1. Configure all required environment variables listed above (including `NEXT_PUBLIC_*` build-time variables).
2. Ensure `pnpm install` runs `prisma generate` (already configured via `"postinstall": "prisma generate"` in `package.json`).
3. Apply database migrations against your production PostgreSQL instance:
   ```bash
   pnpm exec prisma migrate deploy
   ```
4. Configure your **Midtrans Payment Notification URL** to:
   ```text
   https://<your-domain>/api/webhook/midtrans
   ```
5. Configure your **GitHub OAuth Callback URL** to:
   ```text
   https://<your-domain>/api/auth/callback/github
   ```

## Known Caveats in the Current Codebase

Keep these items in mind before going live in production:

- **Midtrans mode** — `app/(public)/courses/[slug]/action.ts` currently hardcodes `isProduction: false` (sandbox mode).
- **Pending callback route** — `enrollInCourse` registers `/payment/pending` as the Midtrans `pending` callback, though currently only `/payment/finish` and `/payment/error` exist in `app/payment/`.
- **Delete endpoint auth** — `DELETE /api/s3/delete` checks the session without rejecting unauthenticated or non-admin requests.
- **Lesson `content` field** — `UpdateLesson` updates `title`, `description`, `videoKey`, and `thumbnailKey` (it does not currently persist edits to `content`).
- **Stripe package** — `stripe` and `lib/stripe.ts` are present in the repo for potential future use, while active checkout uses Midtrans.

## Deploying This Documentation on GitHub Pages

This repository includes a Docsify site in `docs/` and a GitHub Actions workflow at `.github/workflows/docs.yml`.

### Enable GitHub Pages (one-time setup)

1. Push `docs/` and `.github/workflows/docs.yml` to `main`.
2. Open your repository on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions**.
   *(Alternatively, choose **Deploy from a branch** → `main` → `/docs` — it works too thanks to `docs/.nojekyll`.)*
4. Every push to `main` touching `docs/**` or `.github/workflows/docs.yml` publishes the site to:
   ```text
   https://farhanmuftihilmy.github.io/lms-lemes/
   ```

### Preview Docs Locally

No build step is needed. Serve the `docs/` folder with any static HTTP server:

```bash
npx --yes serve docs
```
