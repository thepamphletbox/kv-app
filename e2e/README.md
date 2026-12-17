# Playwright E2E gate (D-36)
Runs the expo web export and the admin console against the real API on :3200.
1. API up (in `../kv-api`): `pnpm seed:ref && pnpm seed:admin && PORT=3200 pnpm start:dev`
2. From `e2e/`: `pnpm build:mobile` and `pnpm build:admin`
3. From `e2e/`: `pnpm exec playwright test` (projects: `mobile`, `admin`, `journey`)
Specs: student onboarding (flow 1, first half), coach journey (flow 3 end to end incl. admin approval and batch), admin login/queue.
Notes: the admin session reuses a cached refresh token (`.admin-session.json`, gitignored) because the API limits OTP sends to 3 per 15 min per number.
Flows 2, 4, 5 and the enrol/pay half of flow 1 land with their screens (M2+). Device flows: `apps/mobile/.maestro`.
