# Routes, API & Actions

Reference for all App Router pages, HTTP API endpoints, and Server Actions in LMS Lemes.

## App Router Pages

### Public & Auth

| Route | File | Access | Description |
| --- | --- | --- | --- |
| `/` | `app/(public)/page.tsx` | Public | Landing page; redirects signed-in users to `/courses`. |
| `/courses` | `app/(public)/courses/page.tsx` | Public | Published course catalog. |
| `/courses/[slug]` | `app/(public)/courses/[slug]/page.tsx` | Public | Course details, curriculum overview, and enroll button. |
| `/login` | `app/(auth)/login/page.tsx` | Public | GitHub OAuth & Email OTP login form. |
| `/verify-email` | `app/(auth)/verify-email/page.tsx` | Public | 6-digit OTP verification step (`input-otp`). |
| `/not-admin` | `app/not-admin/page.tsx` | Public | Shown when a non-admin visits an admin route. |

### Student & Payment

| Route | File | Access | Description |
| --- | --- | --- | --- |
| `/customer` | `app/customer/page.tsx` | Authenticated | Student dashboard listing enrolled courses and progress. |
| `/customer/[slug]` | `app/customer/[slug]/page.tsx` | Authenticated | Course player entry page with course sidebar. |
| `/customer/[slug]/[lessonId]` | `app/customer/[slug]/[lessonId]/page.tsx` | Authenticated | Lesson viewer with video/content and completion toggle. |
| `/payment/finish` | `app/payment/finish/page.tsx` | Public | Reads `?enrollmentId=` (and optional `transaction_status` / `action`) to show success, pending (with retry link), or failure state. |
| `/payment/error` | `app/payment/error/page.tsx` | Public | Payment error fallback page. |

### Admin Dashboard

All `/dashboard/*` routes are guarded by both `middleware.ts` (session check) and `requireAdmin()` (role check).

| Route | File | Description |
| --- | --- | --- |
| `/dashboard` | `app/dashboard/page.tsx` | Summary metric cards, enrollment chart, and recent courses. |
| `/dashboard/courses` | `app/dashboard/courses/page.tsx` | List of all courses with edit/delete actions. |
| `/dashboard/courses/create` | `app/dashboard/courses/create/page.tsx` | Create a new course. |
| `/dashboard/courses/[courseId]/edit` | `app/dashboard/courses/[courseId]/edit/page.tsx` | Edit course details and reorder/manage chapters & lessons. |
| `/dashboard/courses/[courseId]/delete` | `app/dashboard/courses/[courseId]/delete/page.tsx` | Confirmation page to delete a course. |
| `/dashboard/courses/[courseId]/[chapterId]/[lessonId]` | `app/dashboard/courses/[courseId]/[chapterId]/[lessonId]/page.tsx` | Edit a lesson's metadata, thumbnail, and video. |
| `/dashboard/users` | `app/dashboard/users/page.tsx` | View users and update `user` / `admin` roles. |

## API Endpoints

### `GET / POST /api/auth/[...all]`

Handled by Better Auth (`toNextJsHandler(auth)` in `app/api/auth/[...all]/route.ts`). Exposes OAuth callbacks, session lookup, sign-out, Email OTP send/verify, and admin plugin endpoints.

### `POST /api/s3/upload`

**Auth:** `requireAdmin()`

Generates a presigned S3 `PUT` URL (valid for `3600` seconds) with a UUID-prefixed object key (`${uuidv4()}-${fileName}`).

Request body:

```json
{
  "fileName": "cover.png",
  "contentType": "image/png",
  "size": 245120,
  "isImage": true
}
```

Response (`200`):

```json
{
  "presignedUrl": "https://...",
  "key": "550e8400-e29b-41d4-a716-446655440000-cover.png"
}
```

### `DELETE /api/s3/delete`

Deletes an object from `NEXT_PUBLIC_AWS_S3_BUCKET_NAME_IMAGES`.

Request body:

```json
{
  "key": "550e8400-e29b-41d4-a716-446655440000-cover.png"
}
```

Response (`200`): `{ "message": "File deleted successfully" }`.

> **Security Note:** This route currently retrieves the session with `auth.api.getSession()` but does **not** return `401`/`403` when the session is missing or non-admin. Harden this check before production use.

### `POST /api/webhook/midtrans`

Receives Midtrans payment notifications, verifies `signature_key` using SHA-512 (`order_id + status_code + gross_amount + MIDTRANS_SECRET_KEY`), records `midtransTransactionId`, and updates the associated `Enrollment.status`.

Responses:
- `200` — `{ "success": true }`
- `403` — `{ "message": "Invalid signature" }`
- `404` — `{ "message": "Checkout session not found" }`
- `500` — `{ "message": "Internal server error" }`

## Server Actions

| Action | File | Auth Guard | Purpose |
| --- | --- | --- | --- |
| `enrollInCourse(courseId)` | `app/(public)/courses/[slug]/action.ts` | `requireUser()` | Creates/updates a `PENDING` enrollment, creates a Midtrans Snap transaction & `CheckoutSession`, then redirects to `redirect_url`. |
| `MarkLessonCompletedAction(lessonId, slug)` | `app/customer/[slug]/[lessonId]/action.ts` | `requireUser()` | Upserts `LessonProgress` with `completed: true` and revalidates `/customer/${slug}`. |
| `CreateCourse(input)` | `app/dashboard/courses/create/action.ts` | `requireAdmin()` | Validates with `courseSchema` and creates a `Course`. |
| `editCourse(data, courseId)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Updates a course owned by the current admin (`userId`). |
| `deleteCourse(courseId)` | `app/dashboard/courses/[courseId]/delete/action.ts` | `requireAdmin()` | Deletes a course and revalidates `/dashboard/courses`. |
| `createChapter(data)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Appends a chapter at `maxPosition + 1`. |
| `deleteChapter(chapterId, courseId)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Deletes a chapter and compacts remaining positions in a transaction. |
| `reorderChapters(courseId, chapters)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Batch-updates chapter `position` values inside a transaction. |
| `createLesson(data)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Appends a lesson at `maxPosition + 1`. |
| `deleteLesson(chapterId, courseId, lessonId)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Deletes a lesson and compacts remaining positions in a transaction. |
| `reorderLessons(courseId, chapterId, lessons)` | `app/dashboard/courses/[courseId]/edit/actions.ts` | `requireAdmin()` | Batch-updates lesson `position` values inside a transaction. |
| `UpdateLesson(values, lessonId)` | `app/dashboard/courses/[courseId]/[chapterId]/[lessonId]/action.ts` | `requireAdmin()` | Updates `title`, `description`, `videoKey`, and `thumbnailKey`. |
| `updateUserRole(userId, role)` | `app/dashboard/users/actions.ts` | `requireUser()` + `role === "admin"` | Updates a user's `UserRole` and revalidates `/dashboard/users`. |
