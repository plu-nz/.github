# Switch feature flags

- **Date:** 2026-12-07
- **Status:** Accepted

## Context

PLUNZ products need feature flags to ship changes dark, roll them out gradually, and turn them off quickly. The requirements are:

- Flag definitions must not leak. They stay private.
- Propagation and rollback target about one minute.
- No self-hosted server.
- No new provider: only GitHub and Cloudflare.

Alternatives considered and rejected:

- **GitHub Pages or raw files only.** Free Pages serves only public repositories, so the flags would be public. Evaluating in the client also exposes the rules.
- **A Worker with D1/KV and an admin service.** It adds writable storage and an admin surface to build and secure.
- **Durable Objects.** More machinery than the need justifies.
- **Self-hosted Unleash, Flagsmith, or GrowthBook.** They require self-hosting.

## Decision

**Switch** is the PLUNZ feature-flag service. Its proposed address is `switch.plu.nz`.

### Architecture (GitOps)

- Flag definitions live as YAML in a private repository. A JSON Schema validates them in pull request CI.
- On merge, a GitHub Action compiles the YAML into a JSON snapshot embedded as a module in a Cloudflare Worker (Hono + TypeScript) and deploys it. The snapshot is bundled at deploy time; KV, D1, and other writable Worker storage are not used.
- Edits happen through GitHub (web or mobile), or through a `workflow_dispatch` workflow that edits, commits, and triggers the deploy.
- Rollback is a `git revert` plus merge, which redeploys in about one minute. For emergencies, use `wrangler rollback`.

### Worker API

The Worker is read-only.

- `GET /v1/flags` with `Authorization: Bearer <token>`.
- One token per project and environment, stored as a Worker secret (hashed).
- Evaluation happens on the server. The response contains only the evaluated boolean values for that project and environment, never rules, segments, or other projects' flags.
- Responses carry an `ETag` and a short `Cache-Control`; `If-None-Match` returns `304`.

### MVP scope

- Boolean on/off plus a percentage rollout (0–100) per flag per environment (for example `dev` and `prod`).
- The rollout bucket is a stable `hash(flag + key) % 100`.

### Rollout key and privacy

- The key is optional per app.
- By default the SDK generates a random local UUID per installation (localStorage for PWAs, a config file for desktop apps), unrelated to any account.
- Apps may pass their own key. Stock passes a salted hash of its store ID so all staff of a store see the same variant, and Switch never receives raw Supabase identifiers.
- The key is sent in a header (for example `X-Switch-Key`), is never stored, and is never logged. Worker observability must not log headers.
- Apps that use Switch must mention it in their privacy copy.
- The SDK sends no identifiers beyond this key.

### Client SDK

- TypeScript. It polls about every 30 seconds, refreshes on focus, uses `ETag`/`304`, and keeps a local cache.
- Every flag has a mandatory local default, used on network failure.
- An optional OpenFeature adapter is provided.
- A Go client for Lounge and Nexus is out of the MVP.

### Repositories

Names follow the [repository naming convention](2026-11-03-repository-naming.md). Neither repository exists yet.

- `plu-nz/lib.switch` (public): the reusable engine only. It holds the SDK, the schema, the YAML-to-snapshot compiler, a Hono Worker factory (for example `createSwitchWorker(snapshot)`), and reusable workflows. It contains no flags and deploys nothing, which keeps the `lib` type accurate. Consumers pin it by Git tag through pnpm (`github:plu-nz/lib.switch#vX.Y.Z`); there is no npm publishing in the MVP.
- `plu-nz/ops.switch` (private): PLUNZ product flags, the wrangler configuration, a thin entry file that imports the engine, and the deploy workflow.
- The owner's personal-project flags live in a separate private repository in the owner's personal account. It uses the same engine, has its own Worker, and uses a non-`plu.nz` domain.

### Cloudflare

All instances use the same Cloudflare account. The Workers free plan request quota (100,000 per day) is per account and shared with Capture, Split, Manga, and others, so `ETag`/`304` behavior and the polling rate must be measured during the pilot.

### Pilot

The pilot is Stock (`plu-nz/mono.stock`), frontend only. Flags control the UI, never authorization; business rules stay enforced by RLS and the API. Reading flags from Stock's Supabase Edge Function is out of the MVP.

### Out of the MVP

- Attribute segmentation.
- An admin UI.
- A Go client.
- Usage metrics.
- String, number, and JSON flags.
- Third-party multi-tenancy.
- Token rotation without an app redeploy.
- A sub-minute kill switch.

## Consequences

- Flags are private, versioned, reviewed in pull requests, and need no server or new provider.
- Every change is a deploy, so propagation depends on GitHub Actions and Cloudflare deployment time.
- Tokens embedded in public clients can be extracted. They only scope reads to one project and environment, and reveal only evaluated booleans.
- Rotating a token requires redeploying the apps that embed it.
- The shared Cloudflare free quota may constrain polling.

## Risks

- The GitHub Actions queue may exceed the one-minute target.
- Extractable tokens in public clients (limited as above).
- Shared Cloudflare quota.

## Pending

- Measure real propagation time during the Stock pilot and tune the polling interval.
- Create `lib.switch` and `ops.switch`, and confirm `switch.plu.nz`.
