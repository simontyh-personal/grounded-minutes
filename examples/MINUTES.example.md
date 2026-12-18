# Session Minutes
> Last updated: 2026-12-18 — Auth middleware refactor (pre-compaction checkpoint)

## 1. Settled Decisions & Constraints
- **JWT validation library:** Use `jose` instead of `jsonwebtoken` — native Web Crypto support and Edge-runtime compatible.
- **Token expiry policy:** Access tokens expire in 15m; refresh tokens rotate on every use.
- **Do Not Retry (Rejected):** Storing refresh tokens in `localStorage` — rejected due to XSS exposure; must use `HttpOnly; Secure; SameSite=Lax` cookies.
- **Do Not Retry (Rejected):** Running DB migrations inside the Next.js API route — caused cold-start timeouts in staging; migrations stay in CI.

## 2. Completed State (Closed Actions)
- **Token signing helper:** Implemented and unit-tested (`12/12` passing) (Evidence/Path: `src/lib/auth/tokens.ts`, `tests/auth/tokens.test.ts`)
- **Cookie middleware:** Added refresh rotation and revocation check (Evidence/Path: `src/middleware.ts`)

## 3. Waiting on User (Open Blockers)
- Confirm whether staging should enforce `SameSite=Strict` or keep `SameSite=Lax` for the OAuth callback redirect.

## 4. Active Assumptions & Caveats
- Local dev currently uses a mocked Redis store (`src/lib/cache/mock.ts`) until staging credentials are provisioned.
- Rate-limit thresholds (`100 req/min` per IP) are provisional and have not been load-tested yet.
