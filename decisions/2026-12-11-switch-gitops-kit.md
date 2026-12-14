# Switch as a GitOps kit

- **Date:** 2026-12-11
- **Status:** Accepted on 2026-12-11.

## Context

[Switch](2026-12-07-switch-feature-flags.md) was built as PLUNZ's own feature-flag service: one private repository (`plu-nz/ops.switch`), one Worker at `switch.plu.nz`, a browser SDK, and flag edits through YAML or a `workflow_dispatch` toggle. Its pilot met the propagation targets.

The goal is now a usable product: a company or team adopts the SDK, keeps its own Git repository of flags, deploys its own instance, and maintains flags (create, read, update, delete) through its own interface. Git stays the source of truth.

Most of the engine already fits. `plu-nz/ops.switch` is a two-line entry (`createSwitchWorker(snapshot)`) plus YAML and workflows, and the SDK accepts any `url`. These are missing:

- A way to start an instance without copying PLUNZ's repository by hand.
- A management interface with CRUD, multiple users, and per-environment approval rules.
- Flags in backends, where every request may need a different rollout key.
- Distribution that company CI accepts. Git dependencies are often blocked, and Python needs installable packages.

Alternatives considered and rejected:

- **A hosted, multi-tenant Switch run by PLUNZ.** PLUNZ would hold other organizations' flags, tokens, and traffic, and would need billing, support, and tenant isolation. That contradicts the no-server, low-operations goal.
- **A panel that writes to Worker storage (KV or D1).** Switch already rejected this. It breaks Git as the source of truth and puts a write surface next to the read API.
- **A panel that drives the `toggle.yml` workflow with a shared token.** Every change would be attributed to the token's owner, it bypasses pull request review, and the workflow cannot create or delete flags.

## Decision

Switch becomes a self-hosted GitOps kit. Each organization or team runs its own **instance**: its own Git repository, its own hosting and domain, its own tokens. PLUNZ ships only the reusable engine, and runs its own instance like any other adopter.

GitHub is required. Cloudflare Workers is the default runtime, not a requirement: the flag server and the panel are Hono apps that adopters may host elsewhere, and backends do not need either server.

### Why a server, and why Cloudflare by default

- Browsers need a server between them and the repository. Flags stay private, and a browser cannot read a private repository without exposing a GitHub token. The server also evaluates flags, so browsers receive only evaluated values and never rules, segments, or other projects' flags.
- Backends are trusted. They may read compiled rules straight from the instance repository and evaluate locally, so they need no Switch server.
- The panel needs a server to keep the GitHub App's secret and to run sessions.
- Cloudflare Workers is the default because it needs no machine to maintain, bundles the snapshot at deploy without a database, costs nothing on the free plan, and PLUNZ already uses Cloudflare. Companies that do not use Cloudflare choose another runtime instead of adding a vendor.

### Parts

| Part | Where | Holds |
| --- | --- | --- |
| Engine | `plu-nz/lib.switch` (public, MIT) | SDKs, schema, compiler and CLI, flag server and panel (Hono apps with runtime adapters), reusable workflows, `switch init`, documentation for adopters |
| Instance repository | Each adopter's GitHub organization (PLUNZ: `plu-nz/ops.switch`) | `switch.config.yaml`, `flags/*.yaml`, thin entries for the chosen runtime, thin workflows that call the engine's reusable workflows, `CODEOWNERS` |
| Snapshot branch | The instance repository, branch `switch-snapshot` | The compiled snapshot, one file per project and environment (`<project>/<env>.json`), written by CI on every merge and read by server SDKs, so each backend downloads only what it uses |
| Switch server | Adopter's runtime (default: Cloudflare Workers) | The read-only flag API for browsers, as today, and the panel, on one address |

The panel ships in `lib.switch` with the rest of the engine, so the schema, the validator, and the interface always share one version.

### Runtimes

- The engine provides the flag server and the panel as Hono apps with adapters. **Cloudflare Workers** is the default and the first adapter. **Node** is the second, also published as a container image on GitHub Container Registry, whose public images pull without authentication. Other runtimes Hono supports are added when an adopter needs them.
- On Cloudflare, the snapshot is bundled at deploy, as today. On Node, the flag server loads the snapshot from a file in the image, or polls the snapshot branch, which removes the redeploy from each change.
- A team that only uses flags in backends runs no server. It may still run the panel, or edit YAML through pull requests.
- The panel's session handling and the flag API behave the same on every runtime, verified by one shared test suite.

### One address

The flag API and the panel are one app on one address. The panel is served at `/`, the flag API stays at `/v1/flags` and `/healthz`, and the panel's own API and sign-in live under `/panel/`. One address means one deploy, one certificate, and one DNS record, and opening the address in a browser shows the panel instead of a `404`.

The two parts stay separated inside the app:

- The flag API keeps its contract: bearer tokens, `Access-Control-Allow-Origin: *`, no cookies read, no logging. Browsers call it with `credentials: "omit"`, and a wildcard origin never allows credentials, so the panel's session cannot be used through it.
- The panel's session cookie is `Secure`, `HttpOnly`, `SameSite=Strict`, and scoped to `Path=/panel/`, so it is never sent to the flag API. Panel pages get a strict Content Security Policy.
- Panel routes are covered by the same tests as the flag API, so a panel change cannot break flag delivery unnoticed.
- `switch.config.yaml` can split them onto two addresses, for adopters that keep the panel on an internal network while the flag API stays public.

### Starting an instance

- On Cloudflare, `switch init` also creates the resources through the Cloudflare API: the Worker, its custom domain and DNS record, and the secrets, using an API token the adopter provides for that run and does not store. On other runtimes it documents the steps.
- `switch init` scaffolds an instance repository for a chosen runtime: configuration, an example flags file, entries, runtime configuration (wrangler files for Cloudflare, a Dockerfile for Node), workflows pinned to an engine release, and setup steps.
- `switch.config.yaml` holds what is PLUNZ-specific today: the address (or two addresses, when split), the GitHub repository, environments and their change policy (below), and the runtime and its settings.
- The reusable workflows (validate, compile, publish the snapshot branch, deploy per runtime, health check) move into `lib.switch`. Instance workflows only call them with a pinned tag.
- Adopters' secrets stay in their own repository and hosting accounts. PLUNZ never sees them.

### Panel

**Sign-in and permissions.** Each adopter creates its own GitHub App. `switch init` provides the manifest, so creating it is a few clicks. Users sign in with GitHub, and the panel acts with that user's token, so:

- Only people with access to the instance repository can use the panel. Read access is enough to view; write access is needed to change.
- Commits and pull requests are authored by the person who made the change. Git history is the audit log.
- Branch protection and `CODEOWNERS` apply exactly as they do outside the panel.

The session is an encrypted, HttpOnly cookie whose key is a runtime secret. There is no database or other writable storage. An identity-aware proxy in front of the panel, such as Cloudflare Access with the company's identity provider, is optional.

**Operations.** All changes are Git commits to the instance repository:

- Create a flag with a name, a description, and a state per environment that starts off.
- Edit a flag's description, `enabled`, `rollout`, and targeting once it exists.
- Archive or delete a flag. Deletion requires the flag to be off in every environment and warns that application code still holds a local default.
- Create projects and add environments. These changes always go through a pull request.
- See the deployed revision of each environment next to `main`, open pull requests, and the deploy status of each change.

**Change policy per environment** (`switch.config.yaml`):

- `direct`: the panel commits to `main`, and the deploy follows. The default for `dev`.
- `pull_request`: the panel opens a pull request, and GitHub's review rules decide when it merges. The default for `prod`. From 0.6, users with write access can accept (merge) or discard such a pull request in the panel, with their own token, so branch protection and required reviews still apply.
- An optional `emergency_off` lets users with write access turn a flag off directly even in a `pull_request` environment, as a kill switch. Turning a flag on is never an emergency.

**Correctness.** The panel validates with the engine's validator before every commit. Edits preserve YAML comments and formatting, as `switch set` already does, and CI validates again. Commits pass the file's blob SHA, so two editors cannot overwrite each other; on a conflict the panel reloads. Panel pull requests opened from the same `main` that conflict as text are updated by replaying their flag-level changes on the current `main`. When `main` changed the same flag, environment, and field, the panel refuses and names it.

The interface is mobile first and localized per the [product localization decision](2026-11-04-product-localization.md): English by default, Portuguese, and Spanish. It needs a confirmation step that names the environment, with an extra warning for production.

### SDKs and evaluation

- **Client SDK (browser, unchanged in principle).** Evaluation happens on the server, the response holds only evaluated values (booleans, and from 0.9 strings, numbers and JSON), and a public token can be extracted without revealing rules.
- **Server SDK (new).** It evaluates locally with the same bucket function, so every request can use its own key without a network call. Backends are trusted, so they may see rules. Rules are cached and polled with an `ETag`, like the client. It reads rules from one of two sources:
  - **GitHub (default):** the compiled snapshot on the instance repository's snapshot branch, read with a GitHub App installation token that has read-only access to that repository. No Switch server is involved, and a change reaches backends as soon as CI updates the branch. GitHub access is per repository, so such a backend can read every project in the instance. Teams that must not see each other's rules use separate instance repositories.
  - **Flag server:** `GET /v1/rules` with a server token scoped to one project and environment, for adopters that need per-project isolation within one instance, or whose backends cannot reach GitHub.
- **Python package:** `plunz-switch`, imported as `plunz_switch`, mirroring `@plunz/switch`. A bare `switch` name is too generic and invites confusion with unrelated packages.
- **Languages.** TypeScript (browser and Node) and Python. Python is an exception to the [architecture and stack](2026-11-03-architecture-and-stack.md) defaults, justified by adopters' backends. The Python SDK provides the server mode (local evaluation from rules) and the client mode (evaluated values), offers both a threaded and an `asyncio` interface, uses only the standard library at runtime, and supports Python versions still in upstream support. Further languages follow adopters' needs. Every SDK passes the shared test vectors, so all evaluate identically.
- **One repository.** The Python SDK lives in `lib.switch` (for example under `python/`), next to the contract and the test vectors, so a contract change and every SDK change land in the same pull request and release.
- **OpenFeature.** Provide providers so adopters that standardize on OpenFeature can use Switch without lock-in.

### Targeting

- Add allow and deny lists of keys per flag and environment, evaluated before the percentage rollout.
- Keys are opaque strings. The documentation requires a hash, never personal data such as a tax ID or an email address. The flag server still never logs keys.
- Attribute rules beyond key lists stay out until an adopter needs them.

### Flag kinds, segments and lifecycle

Decided on 2026-12-13 after comparing Switch with hosted services such as LaunchDarkly. The plans are `docs/plan-0.8.md` and `docs/plan-0.9.md` in `lib.switch`.

- **Lifecycle (0.8).** A flag may declare `lifetime: temporary` or `permanent`, and a temporary one an `expires` date. Both are optional, so existing files stay valid. `switch check` and the panel point out expired flags and flags ready to remove, as warnings only.
- **Segments (0.8).** Named lists of rollout keys, declared per project because rollout keys are specific to each app, and referenced as `@name` in `allow` and `deny` (list keys cannot contain `@`). The compiler expands them, so the snapshot, the API and the SDKs do not change. These are key segments, not attribute rules.
- **Multivariate flags (0.9).** A flag may serve a string, a number or a JSON value from named variants: one fixed variant, a stable percentage split on the existing bucket function, or variants targeted at keys and segments. Without a key a split serves the `off` variant, as a boolean rollout is false without a key. Browsers still receive only evaluated values, never rules: the earlier "only booleans" becomes "only evaluated values". The change keeps compatibility, because 0.8 clients ignore non-boolean values and 0.8 backends ignore the new top-level member of the rules document. The panel edits string and number flags; JSON values are edited in YAML.
- Lifecycle and segments ship first because they touch no contract that apps depend on; multivariate flags change the contract and ship alone.

### More environments

Decided on 2026-12-14. The plan is `docs/plan-0.10.md` in `lib.switch`.

- **Adding environments (0.10).** The model already supports any number of named environments per instance, each with its own change policy. Each project uses a subset of them. 0.10 adds the missing operation: `switch env add` in the CLI and "New environment" in the panel.
  - **One reviewed change.** The operation updates `switch.config.yaml`, the selected flags files and the generated toggle workflow together, and the panel always opens it as a pull request.
  - **Initial states.** New states start off, or copy another environment.
  - **Tokens.** They stay with `switch provision`, which needs the Cloudflare credential. The panel only shows which pairs have no token yet.
  - **No contract change.** The snapshot, the API and the SDKs do not change.
- **Out of scope.** Changing an environment's policy, removing or renaming environments, and renaming or deleting projects. A project rename was considered and dropped: token secrets are named after the project and cannot be read back to copy, so a rename needs a design of its own.

### Distribution and compatibility

- Distribution uses GitHub only, with no npm or PyPI account, which keeps the provider count unchanged. Each release tag `vX.Y.Z` of `lib.switch` publishes a GitHub Release whose assets are built by its CI:
  - **TypeScript:** the packed `@plunz/switch` tarball, installed by URL without a token or a Git clone (`pnpm add https://github.com/plu-nz/lib.switch/releases/download/vX.Y.Z/plunz-switch-X.Y.Z.tgz`). The lockfile records its integrity hash.
  - **Python:** one pure-Python wheel and an sdist. A static package index that follows the standard simple repository API is published to `lib.switch`'s GitHub Pages site (free for public repositories) and points to the release assets, so `pip`, `uv`, and Poetry install it by name and version, and company mirrors can proxy it.
  - Every asset carries a GitHub artifact attestation (`actions/attest-build-provenance`), verifiable with `gh attestation verify`.
- GitHub Packages is not used. Its npm registry requires a personal access token (classic) even for public packages, and it has no Python registry.
- To prevent dependency confusion with a same-named package on PyPI, the adopter documentation tells Python users never to add the Switch index with `--extra-index-url`. With `uv` or Poetry, they declare it as an explicit index used only for this package. With `pip`, which cannot pin an index per package, they reference the release wheel by URL with its hash.
- Known trade-offs: Dependabot does not update URL dependencies, and npm mirrors cannot proxy a tarball URL, so TypeScript adopters update the version by hand or allow GitHub downloads in their mirror. Publishing to npm or PyPI later remains possible without breaking adopters, if a company's CI requires it.
- Versions follow semantic versioning from 1.0. The `/v1` API, the YAML format, and `schemaVersion` keep their own compatibility rules, documented for adopters.
### PLUNZ's instance

- `plu-nz/ops.switch` stays on Cloudflare Workers. The flag API stays at `switch.plu.nz`.
- The panel is served on the same address, at `https://switch.plu.nz/`.

### Phases

1. **Kit (0.2).** Configurable origins, `switch.config.yaml`, the runtime adapter layer with Cloudflare, reusable workflows in `lib.switch`, `switch init`, release assets with attestations, and adopter documentation. PLUNZ's `ops.switch` migrates to the kit first.
2. **Panel (0.3).** GitHub App sign-in, flag CRUD, change policies, and deploy status.
3. **Backends (0.4).** The snapshot branch, the rules endpoint, key lists, the server SDK in TypeScript and Python, the Python client mode, the Python wheel and the package index on GitHub Pages, and the Node runtime with its container image.
4. **Lifecycle and segments (0.8).** `lifetime` and `expires`, stale-flag warnings in `switch check` and the panel, and per-project key segments.
5. **Multivariate flags (0.9).** String, number and JSON variants with fixed, split and targeted serving, in every SDK.
6. **More environments (0.10).** `switch env add` and the panel's "New environment", in one pull request, with token status in the panel.
7. **Later.** OpenFeature providers, SDKs in languages beyond TypeScript and Python, token rotation without redeploying apps, usage metrics, and scheduled stale-flag reports.

Each phase is validated on PLUNZ's instance, then on a second, independent instance (the owner's personal one), before being offered to a company or team.

## Progress

- **Phase 1 (0.2) delivered on 2026-12-11.** `lib.switch` v0.2.0 is released with an attested tarball: runtime-neutral server and Cloudflare adapter, `switch.config.yaml`, reusable workflows, `switch init`, `switch provision`, and the adoption guide. `plu-nz/ops.switch` runs on it, and its compiled snapshot is byte-identical to 0.1.0's.
- Six `opening_csv` toggles in Stock's `dev` after the migration: commit to live median 29.5 seconds and maximum 33 seconds (deploy job end), dispatch to live median 53.5 seconds and maximum 61 seconds (observed from a client). The pilot targets still hold.
- `switch provision` has since run against the live PLUNZ Cloudflare account for the panel secrets and a server token.
- **Phase 2 (0.3) shipped as release candidates on 2026-12-11.** `v0.3.0-rc.2` adds the panel on the instance address: GitHub App sign-in with PKCE, a sealed session cookie, flag CRUD with direct commits in `dev` and pull requests labelled `switch` in `prod`, and deploy status. `switch.plu.nz` runs it with the `PLUNZ Switch` App. A permission bug (listing pull requests through `/issues`) was found live and fixed in rc.2. No 0.3.0 final was cut: 0.4.0 supersedes it, and the manual panel test was skipped.
- **Phase 3 (0.4) delivered on 2026-12-12.** `lib.switch` v0.4.0 is released with an attested tarball, Python wheel and sdist, the PEP 503 index at `https://plu-nz.github.io/lib.switch/simple/`, and the image `ghcr.io/plu-nz/switch:0.4.0`. It adds per-state `allow` and `deny` key lists, the `switch-snapshot` branch published by CI, `/v1/rules` with `sws_` server tokens, the TypeScript backend SDK, the Python SDK (`plunz-switch`, sync and asyncio, standard library only), and the Node runtime with `switch serve`. `plu-nz/ops.switch` publishes the snapshot branch and deploys on every change.
- Live 0.4 checks on Stock `dev` (two `opening_csv` toggles): the snapshot branch updated about 18 seconds after the commit on `main` (target under 30), `/v1/rules` showed the change about 48 seconds after the commit, and a TypeScript backend polling every 15 seconds saw it 70 seconds after dispatch. The TypeScript and Python SDKs, the latter installed from the Pages index, read the live rules with a server token.
- GitHub documents that a conditional request answered with `304` and sent with an `Authorization` header does not count against the primary rate limit, so backends poll the snapshot branch every 60 seconds by default.
- The read-only backend App is installed on `plu-nz/ops.switch` only. Live on Stock `dev` (three toggles, 15-second poll), the TypeScript and Python SDKs read the snapshot branch through it: the `switch-snapshot` commit came about 24 seconds after the commit on `main` and the backend served the change 56 seconds after dispatch. Unchanged refreshes answered `304` without using the rate limit, and the App could neither read another repository nor write.
- The image `ghcr.io/plu-nz/switch` is public. Stock runs the 0.4.0 client and its deployed build reads `stock/prod` flags with a new client token.
- `lib.switch` v0.4.1 (2026-12-12): the Node runtime and `switch serve` read the snapshot branch through the backend SDK reader, so they accept the read-only App and back off on errors and rate limits. Checked live: the 0.4.1 image read `plu-nz/ops.switch` through the backend App. `lib.switch` `main` has a ruleset requiring a pull request and green CI; the private repositories cannot have one on the free plan.
- `opening_csv` is on in Stock `prod` (100%) since 2026-12-12, committed directly to `main` of `ops.switch` by decision of the owner, without the panel pull request.
- Every deploy now runs the CI checks first and stops when they fail: in `ops.switch` (`deploy.yml` `check` job, after a push with failing tests had deployed) and, from `lib.switch` v0.4.2, in the `deploy.yml` that `switch init` writes.
- On 2026-12-12 `plu-nz/ops.switch` moved to `lib.switch` v0.4.2, and `opening_csv` was retired: Stock shows the CSV import to managers without a flag, and the `stock` project now has no flags. Stock keeps its Switch client for future flags.
- `lib.switch` v0.5.0 (2026-12-12) redesigns the panel: client-side search and filters, a flag table on desktop and cards on mobile, a side column with the revision and open pull requests, a Commit, Deploy and Live status card, and `--sw-*` tokens on the design system in light and dark. The panel also reads `/healthz` to show the live revision; the API and contract are unchanged. `plu-nz/ops.switch` runs 0.5.0, and the owner confirmed GitHub sign-in on the new panel at `switch.plu.nz`.
- `lib.switch` v0.6.0 (2026-12-13) lets the panel accept (merge), discard (close), and update the open `switch` pull requests with the user's token. Accept tries squash, then merge, then rebase, and deletes the `switch/` branch. Text conflicts between panel pull requests opened from the same `main`, as in `ops.switch` #8 and #9 (two new flags in `flags: {}`), are resolved by replaying the flag changes on the current `main`. A reusable `instance-cleanup.yml` and a generated `cleanup.yml` delete `switch/` branches when their pull request closes. The generated `deploy.yml` runs only on pushes to `main`: a manual dispatch could deploy any branch, unreviewed, and leave `switch-snapshot` ahead of `main`. Redeploy by re-running the last `main` run or pushing a commit. The checks workflow is now `integration.yml` (`name: Integration`). `plu-nz/ops.switch` runs 0.6.0.
- `lib.switch` v0.7.0 (2026-12-13) generates the instance's `toggle.yml` with dropdowns: a `<project>/<flag>` choice, an environment choice, and a number rollout. GitHub fixes choice options in the file and `GITHUB_TOKEN` cannot write workflows, so the panel App gains `workflows: write` and rewrites the generated file in the same commit as a flag change; without the permission the panel saves the flags alone and warns. `switch workflows toggle --write` regenerates it, and `switch check` only warns when it is stale. A probe on 2026-12-13 showed that a blank optional number input reaches the workflow as absent, not 0, so a blank rollout keeps the current one. The panel no longer shows the change-policy badge in each flag cell. `plu-nz/ops.switch` runs 0.7.0.
- `lib.switch` v0.8.0 (2026-12-14) adds the flag lifecycle (`lifetime`, `expires`) with stale-flag warnings in `switch check` and the panel, and per-project key segments referenced as `@name` in `allow` and `deny` and expanded by the compiler, so the snapshot, the API and the SDKs are unchanged. A flag is ready to remove only when it is fully on in every environment; one that is off everywhere cannot be told apart from a new flag. `lifetime`, `expires`, `type`, `variants` and `off` are now reserved environment names. The panel's flag actions button is centred in its row. `plu-nz/ops.switch` runs 0.8.0; its `switch check` reports `pallet/storefront` as ready to remove and two flags without a lifetime.
- `lib.switch` v0.9.0 (2026-12-14) adds multivariate flags: `type: string|number|json` with named variants and an `off` variant, served per environment by `serve`, a stable `split` or `targets`. Browsers receive only evaluated values. Instances without multivariate flags keep snapshot `schemaVersion` 2 and byte-identical API bodies, and 0.8 clients and backends read their defaults for the new flags. The TypeScript and Python SDKs gain `get`, and the panel edits string and number flags (JSON values in YAML only). The release's GitHub Pages deploy failed twice (the artifact was not found, then found twice after a re-run); deleting the run's `github-pages` artifacts and re-running fixed it. On 2026-12-14 Pallet dropped the `storefront` flag (`mono.pallet` #14) and `pallet/storefront` was deleted; `pallet/people` is temporary until 2026-12-31. `plu-nz/ops.switch` runs 0.9.0.
- On 2026-12-13 the Copilot coding agent was turned off for every `plu-nz` repository (organization setting, repository access "none").
- On 2026-12-13 every `plu-nz` repository got "Automatically delete head branches", and its checks workflow became `integration.yml`. The `lib.switch` ruleset now requires `integration / quality` and lets organization admins bypass it always, so the owner can commit directly to `main`.
- Workers quota, measured on 2026-12-12 from Cloudflare analytics: the Switch Worker peaked at 1,083 requests a day (about 1.1% of the 100,000 free daily requests, under the 10% target) and the whole account at 9,379. Most Switch error responses come from vulnerability scanners, which needs no action at this volume.

## Consequences

- Adopters keep their flags, users, and audit trail in their own GitHub organization and hosting. PLUNZ runs no service for them.
- GitHub permissions and review rules are the only access model. No separate user management.
- On Cloudflare, every change is still a deploy. Propagation stays around the measured 30 to 70 seconds, plus the client poll, and a `pull_request` change also waits for review. Backends reading the snapshot branch skip the deploy.
- Adopters need GitHub. Cloudflare is optional. Other Git hosts are out of scope.
- `lib.switch` grows a user interface, runtime adapters and a container image, a Python SDK, a release process with attested assets and a Python package index, and a compatibility promise, which means more maintenance for PLUNZ.
- The [Switch decision](2026-12-07-switch-feature-flags.md) lists an admin UI and the Go client as out of its MVP, and its PLUNZ instance becomes the first adopter of this kit.

## Risks

- Each adopter must create a GitHub App and hosting resources. `switch init` and the documentation must make this short, or adoption stalls.
- GitHub API rate limits apply per user to the panel and per App installation to backends reading the snapshot branch. Many backend processes polling one installation may hit the limit, so the GitHub source polls less often than the browser client and relies on conditional requests. A `304` to an authenticated conditional request does not count against the primary limit; secondary limits still apply.
- Server tokens and backend GitHub tokens reveal rules. Leaking one exposes the targeting lists it can read.
- Every runtime adapter must behave identically. The shared test suite is the guard.
- Companies may require approval of a third-party dependency and of their chosen hosting as a vendor before adopting the kit.

## Pending

- None.
