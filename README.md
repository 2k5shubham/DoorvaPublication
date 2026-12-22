<div align="center">

# Doorva Publication

**Academic Research Paper Submission, Peer-Review & Open-Access Publishing Platform**

[![Live Website](https://img.shields.io/badge/Live%20Site-doorvapublication.com-1D68FE?style=for-the-badge)](https://doorvapublication.com)
[![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?style=for-the-badge&logo=nextdotjs)](https://nextjs.org/)
[![Express](https://img.shields.io/badge/Express-4.18-111827?style=for-the-badge&logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%208-0D7C66?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)
[![Redis](https://img.shields.io/badge/Redis-7%20Alpine-DC2626?style=for-the-badge&logo=redis)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2563EB?style=for-the-badge&logo=docker)](https://www.docker.com/)

[Live Platform](https://doorvapublication.com) • [Browse Journals](https://doorvapublication.com/browse) • [Submit Paper](https://doorvapublication.com/submit) • [Author Guidelines](https://doorvapublication.com/publish-guidelines) • [Publication Ethics](https://doorvapublication.com/declaration)

</div>

---

## Live URLs

| Service / Endpoint | URL |
| :--- | :--- |
| **Production Website** | https://doorvapublication.com |
| **Journals & Papers** | https://doorvapublication.com/browse |
| **Manuscript Submission** | https://doorvapublication.com/submit |
| **Membership Plans** | https://doorvapublication.com/membership |
| **Sitemap & Robots** | https://doorvapublication.com/sitemap.xml • https://doorvapublication.com/robots.txt |
| **Local Frontend (Dev / Docker)** | http://localhost:3000 |
| **Local Backend API (Dev / Docker)** | http://localhost:5000 |
| **API Health Check** | http://localhost:5000/health |

---

## Overview

**Doorva Publication** is a full-stack academic publishing platform enabling researchers and academicians to submit manuscripts, track peer-review stages, manage revisions/proofs, purchase memberships or publication payments, and publish open-access research papers across multidisciplinary journals.

### Key Capabilities

- **5-Step Manuscript Submission (`/submit`):**
  - **Paper Details:** Corresponding author email, title, abstract (enforced max 250 words with live counter), highlights, keywords (minimum 6), and journal selection.
  - **Authors & Suggested Reviewers:** Dynamic multi-author forms (name, email, contact, designation, affiliation) and 1–5 suggested peer reviewers.
  - **Document Uploads:** Required Manuscript & Cover Letter (`.doc` / `.docx`) plus optional **Supplementary File** (`.doc` / `.docx`), stored in AWS S3.
  - **PDF Preview & Validation:** Dedicated **Preview** step that validates all required fields and uploads before generating and downloading a complete PDF summary (`jspdf`) prior to final submission.
- **Full Editorial Workflow:** Supports `submitted`, `under_review`, `accepted`, `pre_proof`, `awaiting_author_response`, `correction_requested`, `final_approval`, `payment_pending`, `payment_completed`, and `published` states.
- **Authentication & Security:** Email/password + OTP verification, Google OAuth 2.0 (`passport-google-oauth20`), JWT bearer auth, Helmet, CORS, and Redis-backed rate limiting.
- **Author Dashboard (`/dashboard`):** Track paper statuses, respond to proof/correction requests, manage bookmarks, update academic profile (ORCID, Google Scholar, LinkedIn), and view payment receipts (`/dashboard/receipt/[id]`).
- **Admin CMS (`/admin`):** Manage users & roles (with Root Admin safeguards), papers & publication stages, journals/subjects (including paper reassignment or cascade deletion), Razorpay payments, homepage CMS settings, inquiries, subscribers, feedback, and certificates.
- **Technical SEO & Google Scholar Metadata:** Server-rendered public pages (`/`, `/browse`, `/paper/[slug]`, `/membership`, `/submit`), dynamic `/sitemap.xml` and `/robots.txt`, canonical tags, JSON-LD (`Organization`, `WebSite`, `BreadcrumbList`, `ScholarlyArticle`), and Highwire Press `citation_*` tags.

---

## Tech Stack

### Frontend (`frontend/`)
- **Framework:** Next.js `14.2.3` (App Router, SSR + Client Hydration) with React `18.3` & TypeScript `5.4`
- **Styling & UI:** Tailwind CSS `3.4`, Radix UI (`dialog`, `dropdown-menu`, `select`, `tabs`, `toast`, `avatar`, `label`, `separator`), Lucide Icons
- **State & Data:** TanStack React Query `v5`, Zustand `v4`, Axios, React Hook Form + Zod
- **Documents & Visuals:** `jspdf` (submission preview PDF), `react-pdf`, Three.js / `@react-three/fiber` / `@react-three/drei`, Framer Motion, GSAP

### Backend (`backend/`)
- **Runtime & API:** Node.js, Express `4.18`, TypeScript `5.4`, Zod validation
- **Database & Cache:** MongoDB (`mongoose` `8.3`), Redis (`ioredis` + `rate-limit-redis`)
- **Auth & Security:** JWT (`jsonwebtoken`), `bcryptjs`, Passport Google OAuth 2.0, `helmet`, `cors`, `compression`, `express-rate-limit`
- **Storage, Payments & Documents:** AWS S3 (`@aws-sdk/client-s3`), `multer`, Razorpay (`razorpay`), Nodemailer, `pdf-lib`, `sharp`, `slugify`

### Infrastructure & Deployment
- **Containers:** Docker & Docker Compose (`frontend`, `backend`, `redis:7-alpine`)
- **Registry & Hosting:** Docker Hub (`swapan2k6/swapan-frontend:latest`, `swapan2k6/swapan-backend:latest`) deployed on AWS EC2 behind Nginx HTTPS reverse proxy

---

## Architecture & Project Structure

```text
orchids-swarn-publication-main/
├── docker-compose.yml            # Local full-stack Docker build & run
├── docker-compose.prod.yml       # Production EC2 compose (pulls Docker Hub images)
├── README.md
├── frontend/                     # Next.js 14 App Router application
│   ├── Dockerfile
│   ├── next.config.js
│   ├── app/                      # Public, Auth, Dashboard & Admin pages + sitemap.ts / robots.ts
│   ├── components/               # Navbar, Footer, AdminSidebar, BrowseClient, PaperDetailClient, etc.
│   ├── lib/                      # Axios client (api.ts), SEO helpers (seo.ts), utils
│   ├── store/                    # Zustand auth store (authStore.ts)
│   └── public/                   # Static assets, favicons, hero/journal images
└── backend/                      # Express + TypeScript REST API
    ├── Dockerfile
    └── src/
        ├── app.ts                # Express middleware, CORS, Helmet, rate limits, route mounting
        ├── server.ts             # MongoDB & Redis bootstrap
        ├── middleware/           # JWT auth, role guards, Redis rate limiters
        ├── models/               # Mongoose schemas (10 collections)
        ├── routes/               # 12 REST API route modules
        └── utils/                # S3, Redis cache, Email, Notifications, Certificates, Slugify
```

### Data Models (`backend/src/models/`)

`User` • `Paper` • `Subject` • `Bookmark` • `Payment` • `Notification` • `CMSConfig` • `Inquiry` • `Subscriber` • `Feedback`

---

## Application Routes

### Frontend Pages (`frontend/app/`)
- **Public:** `/` (Home), `/about`, `/browse`, `/paper/[slug]`, `/publish-guidelines`, `/declaration`, `/membership`, `/contact`, `/privacy`, `/terms`, `/open-access`, `/reviewer`, `/institutional`, `/help`, `/accessibility`, `/cookies`, `/alerts`, `/careers`, `/connect`, `/press`, `/space`, `/syndication`, `/tutorials`
- **Auth & Account:** `/login`, `/signup`, `/forgot-password`, `/reset-password`, `/auth/callback`, `/submit`, `/dashboard`, `/dashboard/receipt/[id]`
- **Admin CMS:** `/admin`, `/admin/papers`, `/admin/users`, `/admin/subjects`, `/admin/payments`, `/admin/cms`, `/admin/inquiries`, `/admin/subscribers`, `/admin/feedback`, `/admin/verify-certificate`

### Backend API Endpoints (`backend/src/routes/`)
| Base Path | Module | Purpose |
| :--- | :--- | :--- |
| `/api/auth` | `auth.ts` | Register, OTP verification, login, password reset, Google OAuth, `/me` |
| `/api/papers` | `papers.ts` | Public published papers, author `/me` papers, submit/update/publish, S3 upload |
| `/api/subjects` | `subjects.ts` | Journals CRUD + paper reassignment / cascade delete (`HAS_PAPERS`) |
| `/api/bookmarks` | `bookmarks.ts` | User paper bookmarks |
| `/api/users` | `users.ts` | Profile settings, avatar & academic details |
| `/api/admin` | `admin.ts` | Admin stats, paper review workflow, user/role management, certificates |
| `/api/cms` | `cms.ts` | Homepage & featured journal configuration |
| `/api/payments` | `payments.ts` | Razorpay orders, verification, receipts, membership activation |
| `/api/notifications` | `notifications.ts` | User & admin notification feed + read state |
| `/api/inquiries` | `inquiries.ts` | Contact form submissions & admin management |
| `/api/subscribers` | `subscribers.ts` | Newsletter subscriptions |
| `/api/feedback` | `feedback.ts` | User feedback collection |
| `/health` | `app.ts` | Service health check (`{ status: "ok" }`) |

---

## Environment Variables

Copy the example files before running locally (never commit real `.env` files):

- **Backend** (`backend/.env` from `backend/.env.example`):
  - `NODE_ENV`, `PORT` (`5000`), `FRONTEND_URL` (`http://localhost:3000` or `https://doorvapublication.com`)
  - `MONGODB_URI`, `REDIS_URL` (`redis://localhost:6379` or `redis://redis:6379` in Docker)
  - `JWT_SECRET`, `JWT_EXPIRY`
  - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`
  - `AWS_REGION`, `AWS_S3_BUCKET`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_PUBLIC_URL`
  - *(Additional runtime integrations configured in backend `.env`: Razorpay & SMTP mail credentials)*
- **Frontend** (`frontend/.env.local` from `frontend/.env.example`):
  - `NEXT_PUBLIC_API_URL` (`http://localhost:5000` locally, `https://doorvapublication.com` in production builds)

---

## Running Locally

### Option 1: Docker Compose (Recommended)

```bash
docker compose up -d --build
```

- Frontend runs at `http://localhost:3000`
- Backend runs at `http://localhost:5000`
- Redis runs internally on port `6379`

### Option 2: Manual Node.js Development

```bash
# Terminal 1 — Backend
cd backend
npm install --legacy-peer-deps
npm run dev

# Terminal 2 — Frontend
cd frontend
npm install --legacy-peer-deps
npm run dev
```

---

## Production Deployment (Docker Hub + AWS EC2)

Next.js embeds `NEXT_PUBLIC_API_URL` at build time, so production images are built for `linux/amd64` with the live domain and pushed to Docker Hub:

```powershell
# 1. Build & push backend image
docker buildx build --platform linux/amd64 -t swapan2k6/swapan-backend:latest --push ./backend

# 2. Build & push frontend image
docker buildx build --platform linux/amd64 --build-arg NEXT_PUBLIC_API_URL=https://doorvapublication.com -t swapan2k6/swapan-frontend:latest --push ./frontend
```

On the **EC2** host:

```bash
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d --force-recreate
```
