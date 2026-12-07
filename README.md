# L-Y-F-T

**What it is.** A complete ridehail (Uber-style) platform written as an npm-workspaces TypeScript monorepo (`lift-platform` 1.0.0, Node 20+): a rider app, a driver app, a Fastify dispatch backend, an operations console and a fleet simulator. It is a standalone product experiment. It is not part of the A NEXT GENT stack.

**What it does.** The backend (`services/api`) handles sign-in by one-time code, quotes, dispatch, the ride lifecycle, payments, payouts, ratings, chat, support tickets, promo codes and realtime updates. The Expo React Native apps and the Vite ops console talk to it through a shared SDK. It runs with no keys or database (in-memory store, mock maps, console SMS, fake payments), and has optional PostgreSQL, Google/Mapbox/OSRM, Stripe, Twilio and Expo push adapters.

**Status.** Substantial working prototype, built in one day (2026-08-30, 18 commits on the default branch). The old README reports 308 tests. I did not install dependencies or run the tests here. No commits since 2026-08-30. Last push to GitHub: 2026-09-30.

## Where it fits

Standalone. It has no link to Ghost, approvals, Paperclip or the warehouse. At most it is a "vertical app" experiment in the same owner's portfolio. Nothing in the files ties it to a customer or product line.

## How it works

1. `packages/core` is the pure domain with no I/O and no clock: the ride state machine (`ride/stateMachine.ts`, the only place a ride's status changes: draft, requested, accepted, arrived, in_progress, completed, cancelled or expired), the pricing engine (phase-ordered rules, surge providers), the matching/dispatch code (`matching/`, a pure dispatcher driven by commands and timestamps), classes of service (`catalog/`), promos, support tickets and a help center.
2. `packages/geo` is the `GeoProvider` port with `mock`, `google`, `mapbox` and `osrm` providers, composition, cache and fallback wrappers, and pluggable `PlaceSource`s for the rider's search.
3. `services/api` has one composition root, `container.ts`, that picks every implementation from a `PlatformConfig` (the only environment reader is the config loader). `http/routes/` has the Fastify routes (auth, riders, drivers, rides, places, support, admin, realtime). `services/` holds the orchestration (`rideService`, `dispatchRuntime`, `driverService`, `paymentService`, `payoutService`, `pricingService`, `promoService`, `notificationService`, `authService`, `chatService`, `supportService`, `riderService`). `repositories/` has the ports with in-memory and PostgreSQL stores (`postgres/schema.sql` is applied at startup) and one conformance suite for both. `integrations/` has `stripeGateway.ts`, `twilioSender.ts` and `expoPush.ts`. `seed.ts` creates a demo market.
4. `packages/sdk` is the typed HTTP and realtime client every consumer shares. `packages/ui` is the cross-platform design system and an SVG map renderer (no map key needed).
5. `apps/rider` and `apps/driver` are Expo Router apps (Android, iOS, web). `apps/admin` is the ops console (`App.tsx`, `FleetMap.tsx`, `RideInspector.tsx`). `tools/simulator` runs virtual drivers and riders through the same SDK. `tools/brand/src/generate.py` generates every icon and store graphic.

## What's inside

| Path | Contents |
|---|---|
| `packages/core` | domain: `ride`, `pricing`, `matching`, `catalog`, `config`, `domain`, `driver`, `promos`, `support`, `util`, `testing` (with unit tests) |
| `packages/geo` | `providers/` (mock, google, mapbox, osrm, composite, plus vendor tests), `sources/`, `types.ts` |
| `packages/sdk` | `client.ts`, `types.ts`, realtime client and test |
| `packages/ui` | components, hooks, theme, `map/` (MapCanvas and renderer abstraction) |
| `services/api` | backend (see above) plus `api.test.ts` (54 end-to-end tests), `driver`, `promos`, `push`, `support` tests |
| `apps/rider` | 13 rider screens (home, search, confirm, live ride, safety, activity, receipt, wallet, add card, saved places, settings, help, sign in) and Android config |
| `apps/driver` | driver screens (drive, navigate, earnings, trip, payouts, rating, preferences, vehicles, demand, rate rider, onboarding, help) |
| `apps/admin` | Vite + React ops console |
| `tools/simulator`, `tools/brand` | fleet simulator; Python brand/icon generator |
| `docs/` | `ARCHITECTURE.md`, `EXTENDING.md`, `PRIVACY.md`, `RELEASING.md` (Google Play process, permissions, Data safety), `store/` listings and Play graphics for each app |
| `Dockerfile`, `docker-compose.yml` | API image (runs TypeScript with `tsx`) and Postgres 16 + API |
| `.github/workflows/` | CI: typecheck every package and app, then run tests against a Postgres 16 service |
| `.env.example`, `metro.workspace.js`, `package-lock.json` | config names, a Metro workspace resolver, lockfile (about 490 KB) |

## Run / deploy

```bash
npm install
npm run api            # backend on :4000, seeded demo market (in-memory)
npm run rider          # or: npm run driver, npm run admin (ops console on :5173)
npm run api:clean && npm run sim -- --drivers 12 --riders 6 --speed 10
npm test               # vitest; npm run typecheck
docker compose up      # Postgres + API on :4000
STORE=postgres DATABASE_URL=... npm run api
```

Env var names (all optional): `PORT`, `NODE_ENV`, `LOG_LEVEL`, `CORS_ORIGINS`, `STORE`, `DATABASE_URL`, `TEST_DATABASE_URL`, `GEO_PROVIDER`, `GEO_API_KEY`, `GEO_MOCK_SPEED_KPH`, `DISPATCH_STRATEGY`, `DISPATCH_OFFER_TIMEOUT_MS`, `DISPATCH_SEARCH_TIMEOUT_MS`, `DISPATCH_OFFER_BATCH_SIZE`, `SURGE_PROVIDER`, `SURGE_FLAT_MULTIPLIER`, `CANCELLATION_POLICY`, `PAYMENT_GATEWAY`, `PAYMENT_DECLINE_RATE`, `BRAND_NAME`, `MARKET_NAME`, `MARKET_CENTER_LAT`, `MARKET_CENTER_LNG`, `CURRENCY`, `DEV_AUTH_CODE`, `AUTO_APPROVE_DRIVERS`, `SEED_ON_BOOT`, `EXPO_PUBLIC_API_URL`, and for the optional vendor adapters `PAYMENT_API_KEY` (Stripe), `SMS_PROVIDER`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM`, `EXPO_ACCESS_TOKEN`. Android builds: `npx expo run:android`, `npx eas build -p android`, or `npx expo prebuild` then `./gradlew assembleDebug` (the generated `android/` folder is not committed).

## Last month

No commits since 2026-11-07. The entire default-branch history is 18 commits on 2026-08-30, in this order: `@lift/core`, `@lift/geo`, `@lift/api`, `@lift/sdk` and `@lift/ui`, the rider app, the driver app, the ops console and simulator, then CI/Docker/docs, a currency fix, a support subsystem, promo codes, scheduling and multi-stop, a complete driver app, Google Play readiness, end-to-end push notifications, geo vendor adapter tests, permission blocking, and a Metro resolver fix. One other branch exists, `claude/repo-code-analysis-y4n1k7` (not read).

## Gaps and risks

- Real payment, SMS, push and map vendors are written but untested against live accounts. The defaults are fakes.
- Dev sign-in with a fixed code is on outside production (`DEV_AUTH_CODE`); the code refuses it in production per its docs. Demo accounts with fictional phone numbers are seeded.
- `docker-compose.yml` and CI use throwaway database passwords for local development only. No real secrets found.
- The `android/` folders are generated, not committed, so nothing here proves a Play build succeeds.
- No license file.
- The Postgres store keeps data as JSONB documents with generated columns, which is simple but untested at scale.
