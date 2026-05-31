# Yupoo Style Albums

A production-oriented Next.js album site inspired by Yupoo: public album browsing, multi-level product categories, admin management, S3-compatible object storage, CDN settings, Cloudflare cache purge, and 30-day trash recovery.

## Stack

- Next.js App Router + TypeScript
- PostgreSQL + Prisma
- Single-admin cookie authentication
- S3-compatible uploads with presigned URLs
- Optional CDN URL rewriting and Cloudflare purge

## Quick Start

1. Copy `.env.example` to `.env` and update the values.
2. Install dependencies with `npm install`.
3. Start PostgreSQL. For Docker Desktop users, run `docker compose up -d`.
4. Run `npm run prisma:migrate -- --name init`.
5. Seed the admin and demo data with `npm run db:seed`.
6. Start development with `npm run dev`.

Default seeded admin credentials come from `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

## Notes

- Hidden albums are only visible through authenticated admin routes.
- Deleting an album soft-deletes the album and its photos. Both can be restored from the trash until the 30-day retention expires.
- Storage secrets are stored in the database for the first implementation. In production, pair this with database encryption, KMS, or a secret manager.
