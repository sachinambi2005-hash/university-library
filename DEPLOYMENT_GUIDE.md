# Cloud Deployment Guide: University Library

## ⚠️ Stack Note
The provided repository `university-library-jsm` is a **Next.js** application using **PostgreSQL (Neon)** and **Drizzle ORM**. It is **not** a MERN (MongoDB, Express, React, Node) stack application. The deployment guide below is tailored to the *actual* architecture of this codebase to ensure a successful deployment.

---

## ☁️ Cloud Architecture Overview
The application follows a generic **Serverless / PaaS** architecture, leveraging managed services for scalability and zero-maintenance infrastructure.

- **Frontend**: **Next.js** (React) - Deployed on **Vercel**. Autoscaling Edge Network.
- **Backend**: **Next.js API Routes & Server Actions** - Deployed as **Serverless Functions** (AWS Lambda via Vercel).
- **Database**: **Neon** (Serverless PostgreSQL) - Scales compute to zero when unused.
- **Caching/Rate Limiting/Workflow**: **Upstash** (Serverless Redis & QStash).
- **Authentication**: **NextAuth.js** (v5) - Secure session management.
- **Asset Storage**: **ImageKit** - Cloud image optimization and storage.
- **Email Service**: **Resend** - Transactional emails.

## 🛠️ Deployment Configuration

### 1. Prerequisites (Cloud Accounts)
Ensure you have accounts for the following services:
- **Git Provider**: GitHub (to host the repo).
- **Hosting**: [Vercel](https://vercel.com).
- **Database**: [Neon](https://neon.tech).
- **Redis/Workflow**: [Upstash](https://upstash.com).
- **Media**: [ImageKit](https://imagekit.io).
- **Email**: [Resend](https://resend.com).

### 2. Environment Variables
Collect the following credentials. These must be set in your Vercel Project Settings for production.

| Variable Name | Description | Service |
|---|---|---|
| `NEXT_PUBLIC_API_ENDPOINT` | URL of your deployed app (e.g., `https://my-lib.vercel.app/api`) | Vercel |
| `NEXT_PUBLIC_PROD_API_ENDPOINT`| Same as above (for production) | Vercel |
| `DATABASE_URL` | Postgres Connection String | Neon |
| `UPSTASH_REDIS_URL` | Redis URL | Upstash |
| `UPSTASH_REDIS_TOKEN` | Redis Token | Upstash |
| `QSTASH_URL` | QStash URL | Upstash |
| `QSTASH_TOKEN` | QStash Token | Upstash |
| `NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY` | Public API Key | ImageKit |
| `NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT`| URL Endpoint | ImageKit |
| `IMAGEKIT_PRIVATE_KEY` | Private Key | ImageKit |
| `RESEND_TOKEN` | API Key | Resend |
| `AUTH_SECRET` | 32-char random string | `npx auth secret` |

---

## 🚀 Deployment Steps

### Step 1: Database Setup (Neon)
1. Log in to [Neon Console](https://console.neon.tech).
2. Create a new project (e.g., `university-library`).
3. Copy the **Connection String** (Postgres). It should look like `postgresql://user:pass@ep-xyz.aws.neon.tech/neondb?sslmode=require`.

### Step 2: Redis & QStash Setup (Upstash)
1. Log in to [Upstash Console](https://console.upstash.com).
2. Create a new **Redis** database. Copy `UPSTASH_REDIS_URL` and `UPSTASH_REDIS_TOKEN`.
3. Navigate to **QStash** and copy `QSTASH_URL` and `QSTASH_TOKEN`.

### Step 3: Deploy to Vercel
1. Push this repository to your **GitHub** account.
2. Log in to [Vercel](https://vercel.com) -> **Add New** -> **Project**.
3. Import the `university-library-jsm` repository.
4. **Build Settings**: Keep defaults (Framework: Next.js).
5. **Environment Variables**: Add all variables listed above.
   - For `NEXT_PUBLIC_API_ENDPOINT`, initially use default Vercel domain or update after first deploy.
6. Click **Deploy**.

> **Note**: The build might succeed, but the app will crash at runtime if the Database is empty. Proceed to Step 4.

### Step 4: Database Migration
You need to apply the schema to your fresh Neon database. You can do this from your local machine connecting to the remote DB.

1. On your local machine, create a `.env` file with the **Production** `DATABASE_URL`.
2. Run the migration command:
   ```bash
   npm run db:migrate
   ```
   *This uses `drizzle-kit` to push the schema in `database/schema.ts` to Neon.*

### Step 5: Seeding (Optional)
To populate the database with initial book data:
```bash
npm run seed
```

---

## ✅ Production Verification
1. Visit your Vercel URL (e.g., `https://university-library-xyz.vercel.app`).
2. **Auth**: Sign up/Login.
3. **DB**: Check if books are loaded (if seeded).
4. **Upload**: Try editing a profile or adding a book cover to test ImageKit.
5. **Workflow**: Borrow a book to trigger Upstash workflows (if implemented).

## Folder Structure Notes
The project uses the Next.js **App Router** structure:
- `app/`: Frontend pages and Backend API routes (`app/api/*`).
- `database/`: Drizzle schema and connection logic.
- `lib/`: Shared utilities.
- `components/`: React UI components.

No folder structure changes are needed for deployment as Vercel automatically detects and builds the Next.js app.
