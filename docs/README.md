# LMS Lemes

**LMS Lemes** is a full-stack Learning Management System built with **Next.js 16 (App Router)**, **React 19**, **Prisma 7**, **PostgreSQL**, **Better Auth**, **Tigris S3-compatible object storage**, and **Midtrans Snap** payments.

> This documentation site is powered by [Docsify](https://docsify.js.org/) and deployed via GitHub Pages from the `docs/` directory.

## Key Features

- **Public Course Catalog** — Browse published courses, view structured syllabi (chapters & lessons), and enroll via Midtrans Snap checkout. Authenticated visitors on `/` are automatically redirected to `/courses`.
- **Authentication & Access Control** — Passwordless **Email OTP** (via Resend) and **GitHub OAuth** powered by Better Auth with role-based access (`user` / `admin`).
- **Student Portal (`/customer`)** — View enrolled courses, watch lesson videos, read rich-text lesson descriptions, and track lesson completion progress.
- **Admin Dashboard (`/dashboard`)** — View enrollment stats & analytics charts, create/edit/delete courses, drag-and-drop reorder chapters and lessons (`@dnd-kit`), upload thumbnails and videos directly to S3 via presigned URLs, and manage user roles.
- **Payments & Webhooks** — Creates Midtrans Snap transactions, persists `CheckoutSession` records, and verifies incoming Midtrans webhook notifications with SHA-512 signatures.
- **Configurable Branding** — Customize the app logo via `NEXT_PUBLIC_LOGO_URL` (falls back to `/logo.png`; `public/zie-academy-logo.png` is also bundled).

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js `16.2.4` (App Router, Server Actions, Node.js Middleware) |
| UI & Styling | React `19.2.4`, Tailwind CSS v4, Radix UI / shadcn/ui, Lucide Icons, Recharts |
| Forms & Validation | React Hook Form, Zod v4 |
| Rich Text & Drag-and-Drop | Tiptap v3, `@dnd-kit` |
| Database & ORM | PostgreSQL (`pg`), Prisma `7.8.0` with `@prisma/adapter-pg` |
| Authentication | Better Auth `1.6.9` (`emailOTP` + `admin` plugins, GitHub OAuth) |
| Email | Resend `6.12.3` |
| Object Storage | AWS SDK v3 (`@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner`) with Tigris (`*.t3.tigrisfiles.io`) |
| Payments | Midtrans Snap (`midtrans-client`) — `stripe` is installed as a placeholder/future option |
| Package Manager | pnpm |

## High-Level System Overview

```mermaid
flowchart LR
  User["Browser (Student / Admin)"]
  Next["Next.js App Router\nPages, Server Actions & API Routes"]
  Auth["Better Auth\n(GitHub OAuth + Email OTP)"]
  DB[("PostgreSQL\nvia Prisma 7")]
  S3["Tigris S3 Bucket\n(Thumbnails & Videos)"]
  Resend["Resend API\n(OTP Emails)"]
  Midtrans["Midtrans Snap\n(Checkout & Webhooks)"]

  User --> Next
  User -- "PUT presigned URL" --> S3
  Next --> Auth
  Auth --> DB
  Auth --> Resend
  Next --> DB
  Next -- "Presign / Delete" --> S3
  Next -- "Create transaction" --> Midtrans
  Midtrans -- "POST /api/webhook/midtrans" --> Next
```

## Quick Links

- [Getting Started](getting-started.md) — Set up and run LMS Lemes locally.
- [Architecture](architecture.md) — Folder layout, auth boundaries, storage, and payment flow.
- [Database Schema](database.md) — Entity-relationship diagram and Prisma model reference.
- [Routes, API & Actions](routes-and-actions.md) — Complete reference of pages, endpoints, and Server Actions.
- [Configuration & Deployment](configuration-and-deployment.md) — Environment variables, branding, production caveats, and GitHub Pages hosting.
