# Architecture

LMS Lemes follows the **Next.js App Router** architecture with Server Components for data loading, Server Actions for mutations, and Route Handlers for auth, file uploads, and payment webhooks.

## Project Structure

```text
lms-lemes/
├── app/
│   ├── (auth)/                  # Login & email OTP verification pages
│   ├── (public)/                # Landing page, course catalog & course detail
│   │   └── courses/[slug]/      # Course preview & Midtrans enroll action
│   ├── api/
│   │   ├── auth/[...all]/       # Better Auth catch-all handler
│   │   ├── s3/upload/           # Presigned PUT URL generator (admin only)
│   │   ├── s3/delete/           # S3 object deletion endpoint
│   │   └── webhook/midtrans/    # Midtrans payment notification webhook
│   ├── customer/                # Student portal (enrolled courses & lesson player)
│   │   └── [slug]/[lessonId]/   # Video/content viewer & completion action
│   ├── dashboard/               # Admin portal (protected by middleware + requireAdmin)
│   │   ├── courses/             # CRUD, chapter/lesson builder & DnD structure
│   │   └── users/               # User list & role management
│   ├── data/                    # Server-only data access helpers & auth guards
│   │   ├── admin/               # require-admin & admin query helpers
│   │   ├── course/              # Public & sidebar course queries
│   │   └── user/                # require-user & enrollment queries
│   ├── not-admin/               # Unauthorized role redirect page
│   ├── payment/                 # Midtrans finish & error callback pages
│   ├── globals.css
│   └── layout.tsx
├── components/
│   ├── file-uploader/           # Dropzone + presigned S3 upload UI
│   ├── general/                 # Shared EmptyState component
│   ├── rich-text-editor/        # Tiptap editor, toolbar & HTML renderer
│   ├── sidebar/                 # Admin dashboard sidebar, cards & Recharts graph
│   └── ui/                      # Radix / shadcn/ui primitives
├── hooks/                       # useConstruct, useCourseProgress, useSignOut, tryCatch
├── lib/
│   ├── auth.ts                  # Better Auth server instance
│   ├── auth-client.ts           # Better Auth React client (emailOTP + admin plugins)
│   ├── db.ts                    # PrismaClient singleton with @prisma/adapter-pg
│   ├── resend.ts                # Resend client
│   ├── S3Client.ts              # AWS SDK v3 S3 client (server-only)
│   ├── stripe.ts                # Stripe helper (unused / future option)
│   ├── types.ts                 # Shared APIResponse type
│   ├── utils.ts                 # Tailwind class merge helper
│   └── zod-schema.ts            # courseSchema, chapterSchema, lessonSchema
├── prisma/
│   ├── migrations/              # SQL migration history
│   └── schema.prisma            # PostgreSQL schema definition
├── public/                      # Static assets (logo.png, zie-academy-logo.png)
├── middleware.ts                # Node.js middleware protecting /dashboard/:path*
├── next.config.ts               # Remote image domain config for Tigris
└── prisma.config.ts             # Prisma 7 CLI configuration
```

## Authentication & Authorization

Authentication is handled by **Better Auth** (`lib/auth.ts`) backed by PostgreSQL via `prismaAdapter(prisma, { provider: "postgresql" })`:

- **GitHub OAuth** using `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`.
- **Email OTP** (`emailOTP` plugin) sending 10-minute verification codes through **Resend** using `EMAIL_FROM` (defaults to `LMS <no-reply@rech-it.com>`).
- **Admin plugin** (`admin()` / `adminClient()`) exposing role & ban fields on the `user` table.

### Route Protection Layers

1. **Middleware (`middleware.ts`)** — Runs on `runtime: "nodejs"` for `/dashboard/:path*`. Redirects unauthenticated visitors to `/login`.
2. **`requireUser()` (`app/data/user/require-user.ts`)** — React `cache()` helper used in student routes and Server Actions. Redirects to `/login` when no session exists.
3. **`requireAdmin()` (`app/data/admin/require-admin.ts`)** — React `cache()` helper used in admin pages, admin Server Actions, and `/api/s3/upload`. Redirects unauthenticated users to `/login` and non-admin users (`role !== "admin"`) to `/not-admin`.

## Media Storage Flow (Tigris S3)

Course thumbnails, lesson thumbnails, and lesson videos are uploaded directly from the browser to S3-compatible storage (Tigris) using presigned URLs:

```mermaid
sequenceDiagram
  participant Admin as Admin Browser
  participant API as POST /api/s3/upload
  participant S3 as Tigris S3 Bucket

  Admin->>API: { fileName, contentType, size, isImage }
  API->>API: requireAdmin() + Zod validation
  API->>API: Generate UUID key & PutObjectCommand presigned URL (3600s)
  API-->>Admin: { presignedUrl, key }
  Admin->>S3: PUT file directly to presignedUrl
  Admin->>Admin: Save `key` on Course / Lesson record
```

To render stored media, `useConstruct(key)` (`hooks/use-construct.ts`) builds the public URL:

```text
https://${NEXT_PUBLIC_AWS_S3_BUCKET_NAME_IMAGES}.t3.tigrisfiles.io/${key}
```

The matching hostname is allow-listed in `next.config.ts` under `images.remotePatterns`.

## Course Enrollment & Payment Flow (Midtrans Snap)

Course checkout is handled by the `enrollInCourse(courseId)` Server Action in `app/(public)/courses/[slug]/action.ts`, and payment confirmation arrives asynchronously via `POST /api/webhook/midtrans`.

```mermaid
sequenceDiagram
  participant Student as Student Browser
  participant Action as enrollInCourse()
  participant DB as PostgreSQL
  participant Midtrans as Midtrans Snap
  participant Webhook as POST /api/webhook/midtrans

  Student->>Action: Click Enroll
  Action->>Action: requireUser()
  Action->>DB: Find or create Enrollment (status: PENDING)
  Action->>Midtrans: snap.createTransaction(orderId, gross_amount, callbacks)
  Midtrans-->>Action: { token, redirect_url, transaction_id }
  Action->>DB: Create CheckoutSession
  Action-->>Student: redirect(redirect_url)
  Student->>Midtrans: Complete payment
  Midtrans->>Webhook: Notification JSON + signature_key
  Webhook->>Webhook: Verify SHA-512 signature
  Webhook->>DB: Update midtransTransactionId & Enrollment status
  Midtrans-->>Student: Redirect to /payment/finish or /payment/error
```

### Webhook Status Mapping

| Midtrans `transaction_status` | `EnrollmentStatus` |
| --- | --- |
| `settlement`, `capture` | `COMPLETED` |
| `pending` | `PENDING` |
| `expire`, `cancel`, `deny` | `CANCELLED` |

Signature verification computes:

```text
SHA-512(order_id + status_code + gross_amount + MIDTRANS_SECRET_KEY)
```

Requests with a mismatched `signature_key` receive HTTP `403`.
