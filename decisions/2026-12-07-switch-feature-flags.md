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

**Switch** is the PLUNZ feature-flag service. Its address is `switch.plu.nz`. The [Switch GitOps kit decision](2026-12-11-switch-gitops-kit.md) extends it into a kit that other organizations run themselves, and adds a panel, a server SDK, and a Python SDK.

### Architecture (GitOps)

- Flag definitions live as YAML in a private repository. A JSON Schema validates them in pull request CI.
- On merge, a GitHub Action compiles the YAML into a JSON snapshot embedded as a module in a Cloudflare Worker (Hono + TypeScript) and deploys it. The snapshot is bundled at deploy time; KV, D1, and other writable Worker storage are not used.
- Edits happen through GitHub (web or mobile), or through a `workflow_dispatch` workflow that edits, commits, and triggers the deploy.
- Rollback is a `git revert` plus merge, which redeploys in about one minute. For emergencies, use `wrangler rollback`.

### Worker API

The Worker is read-only.

- `GET /v1/flags` with `Authorization: Bearer <token>`.
- One token per project and environment, stored as a Worker secret named `SWITCH_TOKEN_<PROJECT>_<ENV>` that holds the token's SHA-256 hash. The raw token is never stored.
- Evaluation happens on the server. The response contains only the evaluated boolean values for that project and environment, never rules, segments, or other projects' flags.
- Responses carry an `ETag` and `Cache-Control: private, no-cache`; `If-None-Match` returns `304`.
- CORS allows `Access-Control-Allow-Origin: *`. The token is the real control, so the origin is not restricted.
- `GET /healthz` needs no token and returns the deployed revision.
- The `workers.dev` hostname is disabled, so only `switch.plu.nz` serves the Worker.
- Worker observability is disabled.

### MVP scope

- Boolean `enabled` plus a percentage rollout (0–100) per flag per environment (for example `dev` and `prod`).
- The rollout bucket is a stable `hash(flag + key) % 100`.

### Rollout key and privacy

- The key is optional per app.
- By default the SDK generates a random local UUID per installation (localStorage for PWAs, a config file for desktop apps), unrelated to any account.
- Apps may pass their own key. Stock has no store ID, and each store runs its own Supabase project, so Stock's key is a salted SHA-256 hash of its Supabase project host (salt prefix `plunz-stock-switch-v1:`). All staff of a store then see the same variant, and Switch never receives raw Supabase identifiers.
- The key is sent in a header (for example `X-Switch-Key`), is never stored, and is never logged.
- Apps that use Switch must mention it in their privacy copy.
- The SDK sends no identifiers beyond this key.

### Client SDK

- TypeScript. It polls about every 30 seconds, refreshes on focus, pauses while the page is hidden, uses `ETag`/`304`, and keeps a local cache.
- Every flag has a mandatory local default, used on network failure.
- The rollout key option accepts a string or a function returning a string or a promise; it is resolved before every request.
- A `401` reverts to the local defaults and retries at the maximum backoff (about five minutes) instead of stopping.
- The local cache is scoped by a fingerprint of the service URL and token, so projects and environments on one origin do not share cached flags.
- A Go client for Lounge and Nexus is out of the MVP.

### Repositories

Names follow the [repository naming convention](2026-11-03-repository-naming.md). Both repositories were created on 2026-12-07; `lib.switch` v0.1.0 and the `ops.switch` instance went live on 2026-12-08.

- `plu-nz/lib.switch` (public, MIT, "PLUNZ contributors"): the reusable engine only. It holds the SDK, the schema, the YAML-to-snapshot compiler, a Hono Worker factory (for example `createSwitchWorker(snapshot)`), and, once the personal instance exists, the reusable workflows. It contains no flags and deploys nothing, which keeps the `lib` type accurate. Consumers pin it by Git tag through pnpm (`github:plu-nz/lib.switch#vX.Y.Z`); there is no npm publishing in the MVP.
- `plu-nz/ops.switch` (private): PLUNZ product flags, the wrangler configuration, a thin entry file that imports the engine, the deploy workflow, and the reusable workflows for the MVP.
- Because the organization is on GitHub Free, `ops.switch` uses repository-level secrets and its own deploy workflow rather than organization-level ones.
- The owner's personal-project flags live in a separate private repository in the owner's personal account. It uses the same engine, has its own Worker, and uses a non-`plu.nz` domain. The reusable workflows move to `lib.switch` when that instance exists.
- Commits in PLUNZ repositories use the owner's GitHub noreply address.

### Cloudflare

All instances use the same Cloudflare account. The Workers free plan request quota (100,000 per day) is per account and shared with Capture, Split, Manga, and others. A `304` still counts as one request, so `ETag` saves bandwidth but not quota; the polling interval and pausing while the page is hidden are what limit requests. Both must be measured during the pilot.

### Pilot

The pilot is Stock (`plu-nz/mono.stock`), frontend only. Flags control the UI, never authorization; business rules stay enforced by RLS and the API. Reading flags from Stock's Supabase Edge Function is out of the MVP.

- It runs on Stock's `dev` environment until Stock passes its own release gates.
- The pilot flag is `opening_csv`, which hides the CSV import that has not yet passed QA.
- Targets: propagation median under 60 seconds and p95 under 120 seconds, and Switch under 10% of the daily account quota.
- Stock's privacy disclosure says the code identifies the store, not the person, and that Cloudflare sees IP addresses and standard browser information.

### Out of the MVP

- Attribute segmentation.
- An admin UI (planned in the [kit decision](2026-12-11-switch-gitops-kit.md)).
- A Go client.
- Usage metrics.
- String, number, and JSON flags.
- Third-party multi-tenancy.
- Token rotation without an app redeploy.
- A sub-minute kill switch.
- An OpenFeature adapter, deferred to a later minor release.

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

## Pilot results

- `switch.plu.nz` went live on 2026-12-08 from `plu-nz/ops.switch`, using `plu-nz/lib.switch` v0.1.0.
- Eight toggles of `opening_csv` in Stock's `dev` environment through the `workflow_dispatch` toggle measured these times, taken from the GitHub Actions job timestamps (the deploy job ends after `/healthz` reports the new revision):
  - Commit to live: median 30 seconds, p95 39 seconds.
  - Dispatch to live: median 49 seconds, p95 68 seconds; the slowest run waited for an overlapping toggle.
  - Queue time before the first job: about 4 seconds.
- Both targets are met. A client sees the change at its next poll, up to 30 seconds later, or immediately when the page regains focus.

## Pending

- None for the MVP.
