# 🔌 Service Integration Guide

To make your application fully functional (upload images, send emails, manage workflows), you must configure the following 3 services.

---

## 1. ImageKit (File Storage)
**Why?** Used to store Book Covers and Videos.
1. Sign up at [imagekit.io](https://imagekit.io).
2. On the Dashboard, verify your email if needed.
3. Go to **Developer Options** (API Keys).
4. Copy:
   - `Public Key`
   - `Private Key`
   - `URL Endpoint`
5. **Action**: Paste these into your `.env.local` file.

## 2. Upstash (Redis & QStash)
**Why?** Used for enforcing rate limits (Redis) and scheduling background workflows (QStash).
1. Sign up at [upstash.com](https://upstash.com).
2. **Redis**:
   - Create a database named `university-library`.
   - Scroll down to "REST API" and copy the `UPSTASH_REDIS_URL` and `UPSTASH_REDIS_TOKEN`.
3. **QStash** (for workflows):
   - Go to the **QStash** tab in the top menu.
   - Copy the `QSTASH_URL` and `QSTASH_TOKEN`.
4. **Action**: Paste these into your `.env.local` file.

## 3. Resend (Emails)
**Why?** Used to send verification emails and borrow receipts.
1. Sign up at [resend.com](https://resend.com).
2. Use the free tier (testing).
3. Create an API Key.
4. Copy the `RESEND_TOKEN` (starts with `re_...`).
5. **Action**: Paste this into your `.env.local` file.

---

## 📝 Final Checklist
Once you have these keys, your `.env.local` should look like this (with your real values):

```env
DATABASE_URL="postgresql://neondb_owner:..."
NEXT_PUBLIC_API_ENDPOINT="http://localhost:3000/api"
NEXT_PUBLIC_PROD_API_ENDPOINT="https://your-vercel-app.vercel.app/api"

# ImageKit
NEXT_PUBLIC_IMAGEKIT_PUBLIC_KEY="public_..."
NEXT_PUBLIC_IMAGEKIT_URL_ENDPOINT="https://ik.imagekit.io/..."
IMAGEKIT_PRIVATE_KEY="private_..."

# Upstash
UPSTASH_REDIS_URL="https://..."
UPSTASH_REDIS_TOKEN="..."
QSTASH_URL="https://qstash..."
QSTASH_TOKEN="..."

# Resend
RESEND_TOKEN="re_..."

# Auth
AUTH_SECRET="your-random-secret"
```
