# Database Schema

LMS Lemes uses **PostgreSQL** with **Prisma 7** (`@prisma/adapter-pg` + `pg.Pool`). The Prisma Client is generated into `lib/generated/prisma` (excluded from Git via `.gitignore`).

## Entity-Relationship Diagram

```mermaid
erDiagram
  User ||--o{ Session : has
  User ||--o{ Account : has
  User ||--o{ Course : authors
  User ||--o{ Enrollment : enrolls
  User ||--o{ LessonProgress : tracks
  Course ||--o{ Chapter : contains
  Course ||--o{ Enrollment : receives
  Chapter ||--o{ Lesson : contains
  Lesson ||--o{ LessonProgress : measures
  Enrollment ||--o{ CheckoutSession : initiates

  User {
    string id PK
    string name
    string email UK
    boolean emailVerified
    UserRole role
    boolean banned
    string paymentProvider
    string paymentCustomerId
  }

  Course {
    string id PK
    string title
    string slug UK
    string fileKey
    int price
    int duration
    CourseLevel level
    string category
    CourseStatus status
    string userId FK
  }

  Chapter {
    string id PK
    string title
    int position
    string courseId FK
  }

  Lesson {
    string id PK
    string title
    string description
    string thumbnailKey
    string videoKey
    string content
    int position
    string chapterId FK
  }

  Enrollment {
    string id PK
    int amount
    EnrollmentStatus status
    string courseId FK
    string userId FK
  }

  CheckoutSession {
    string id PK
    string orderId UK
    string midtransTransactionId UK
    string token
    string redirectUrl
    string enrollmentId FK
  }

  LessonProgress {
    string id PK
    boolean completed
    string userId FK
    string lessonId FK
  }
```

## Models

### Auth Models (Better Auth)

Mapped to lowercase PostgreSQL table names via `@@map`:

| Model | Table | Purpose |
| --- | --- | --- |
| `User` | `user` | Core user profile, `role` (`user`/`admin`), ban metadata, unique `email`, optional `(paymentProvider, paymentCustomerId)` unique pair. |
| `Session` | `session` | Active login sessions with unique `token`, expiration, IP/user-agent, and optional `impersonatedBy`. |
| `Account` | `account` | OAuth provider accounts (e.g., GitHub) and token metadata linked to `User`. |
| `Verification` | `verification` | Temporary Email OTP / verification tokens indexed by `identifier`. |

### LMS & Payment Models

| Model | Purpose | Key Constraints |
| --- | --- | --- |
| `Course` | Course metadata, pricing, duration (hours), level, category, cover image `fileKey`, and publishing `status`. | Unique `slug`; cascades on `User` delete. |
| `Chapter` | Ordered section belonging to a `Course` (`position`). | Cascades on `Course` delete. |
| `Lesson` | Ordered item inside a `Chapter` with optional `description`, `thumbnailKey`, `videoKey`, and `content`. | Cascades on `Chapter` delete. |
| `Enrollment` | Links a `User` to a `Course` with paid `amount` and lifecycle `status`. | Unique `(courseId, userId)`; cascades on `Course` / `User` delete. |
| `CheckoutSession` | Stores Midtrans Snap `orderId`, `token`, `redirectUrl`, and optional `midtransTransactionId`. | Unique `orderId` and `midtransTransactionId`. |
| `LessonProgress` | Tracks whether a user has completed a lesson (`completed` boolean). | Unique `(userId, lessonId)`; cascades on `User` / `Lesson` delete. |
| `Test` | Minimal placeholder model (`id`, `test`). | — |

## Enums

| Enum | Values |
| --- | --- |
| `UserRole` | `user`, `admin` |
| `CourseStatus` | `DRAFT`, `PUBLISHED`, `ARCHIVED` |
| `CourseLevel` | `BEGINNER`, `INTERMEDIATE`, `ADVANCED` |
| `EnrollmentStatus` | `PENDING`, `COMPLETED`, `CANCELLED` |

## Validation Rules (`lib/zod-schema.ts`)

- **Course (`courseSchema`)** — `title` (3–100 chars), `description` (10–2500 chars), `smallDescription` (3–300 chars), `fileKey` required, `price` ≥ 1, `duration` 1–500 hours, URL-friendly lowercase `slug` (`/^[a-z0-9]+(?:-[a-z0-9]+)*$/`), `status` defaults to `DRAFT`.
- **Course categories (`courseCategories`)** — `Programming`, `Design`, `Marketing`, `Business`, `Photography`, `Music`, `Personal Development`, `Health & Fitness`, `Other`.
- **Chapter (`chapterSchema`)** — `title` (3–100 chars), valid UUID `courseId`.
- **Lesson (`lessonSchema`)** — `title` (3–100 chars), valid UUID `chapterId` and `courseId`, optional `description` (3–2500 chars), `thumbnailKey`, `videoKey`, and `content`.
