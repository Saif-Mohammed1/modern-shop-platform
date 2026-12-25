# Modern Shop Platform

An open-source e-commerce platform built with Next.js 15, Apollo GraphQL and PostgreSQL:
product catalogue, cart, orders, refunds, reviews, an admin dashboard, and an
authentication stack with JWT rotation and TOTP two-factor authentication.

MIT licensed. 316 commits over ten months.

> **Screenshot:** [PASTE `docs/storefront.png` AND `docs/admin.png` HERE]
> **Live demo:** [PASTE A WORKING URL. The current Vercel deployment needs the locale
> fix first: it loads in Ukrainian with a maintenance banner.]

## Stack

Next.js 15 (App Router) · React 19 · TypeScript (strict) · Apollo Server 4 and Apollo
Client · PostgreSQL · Knex (38 migrations) · Redis/Upstash · Stripe · Cloudinary ·
Tailwind CSS · Docker

## Features

- **Layered backend:** controllers, services and 13 repositories over a shared
  transactional base class, with 17 service modules and Zod-validated DTOs.
- **GraphQL API:** 13 type definitions and 12 resolvers over the existing 49-route REST
  API (12 of 15 controllers covered), with pagination metadata and centralised error
  formatting.
- **Authentication:** JWT access and refresh tokens with hashed refresh-token storage,
  TOTP 2FA with QR enrolment and backup codes, device fingerprinting, multi-session
  tracking.
- **Rate limiting:** Redis with atomic Lua scripts, applied in middleware across auth,
  API and GraphQL traffic.
- **Store:** catalogue with filtering and search, cart, wishlist, orders, refunds,
  reviews, multi-address support, admin analytics dashboard.
- **i18n:** English and Ukrainian locales.

## Quickstart

Requirements: Node.js 20+, PostgreSQL 15, a Redis instance (Upstash or local).

```bash
# 1. Install
npm install

# 2. Environment
cp .env.example .env      # create .env.example first, see below
# Fill in the database, JWT and hashing secrets, Redis, Cloudinary and mail values

# 3. Database
npm run migrate:latest
npm run seed:run

# 4. Run
npm run dev
```

The app runs on `https://localhost:3000` (the dev script uses `--experimental-https`).

## Environment variables

There is no `.env.example` in the repo yet. Create one with these keys, which the code
reads:

```
# Database
DB_HOST= DB_PORT= DB_USER= DB_PASSWORD= DB_NAME=

# App
APP_NAME= APP_URL= COMPANY_MAIL=
NEXT_PUBLIC_API_URL= NEXT_PUBLIC_API_ENDPOINT= NEXT_PUBLIC_FEES_PERCENTAGE=

# Auth
JWT_ACCESS_TOKEN_SECRET= JWT_REFRESH_TOKEN_SECRET=
JWT_ACCESS_TOKEN_EXPIRES_IN= JWT_REFRESH_TOKEN_EXPIRES_IN=
JWT_ACCESS_TOKEN_COOKIE_EXPIRES_IN= JWT_REFRESH_TOKEN_COOKIE_EXPIRES_IN=
NEXTAUTH_SECRET= NEXTAUTH_URL= NEXTAUTH_SESSION_MAX_AGE=

# Hashing and encryption
HASHED_REFRESH_TOKEN_SECRET= HASHED_RESET_PASSWORD_SECRET=
HASHED_VERIFICATION_SECRET= HASHED_CHANGE_EMAIL_SECRET= HASHED_IP_ADDRESS_SECRET=
ENCRYPTION_KEY=

# Services
CLOUDINARY_CLOUD_NAME= CLOUDINARY_API_KEY= CLOUDINARY_API_SECRET=
LOGTAIL_SOURCE_TOKEN= LOGTAIL_INGESTING_HOST=
EMAIL= GMAIL=
```

For the complete list, run:
`grep -rhoE 'process\.env\.[A-Z0-9_]+' app components middleware.ts server.ts | sort -u`

## Testing

Not yet. Test suites with Vitest and Supertest are the next milestone; the roadmap below
tracks it. Until then, `npm run check-types` and `npm run lint` are the gates that exist.

## Docker

The `docker-compose.yml` in the repo does not start correctly yet (the `postgres`
service is nested under the app service). Use the local quickstart above until it is
fixed.

## Roadmap

- [ ] Vitest unit tests for services and repositories, Supertest for the GraphQL layer
- [ ] GitHub Actions: lint, type-check, tests
- [ ] Fix `docker-compose.yml` and add a `.env.example`
- [ ] Replace the two auth mechanisms (NextAuth middleware and the custom JWT service)
      with one
- [ ] Retire the REST routes that the GraphQL layer replaced
- [ ] Multi-tenant storefront isolation

## License

MIT. See [LICENSE](LICENSE).

## Contact

Saif Mohammed · saiff.mohammed1@gmail.com · github.com/Saif-Mohammed1
