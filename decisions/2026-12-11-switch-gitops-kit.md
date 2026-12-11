# Switch as a GitOps kit

- **Date:** 2026-12-11
- **Status:** Proposed. Not approved.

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

Switch becomes a self-hosted GitOps kit. Each organization or team runs its own **instance**: its own Git repository, its own Cloudflare account and domain, its own tokens. PLUNZ ships only the reusable engine, and runs its own instance like any other adopter.

### Parts

| Part | Where | Holds |
| --- | --- | --- |
| Engine | `plu-nz/lib.switch` (public, MIT) | SDKs, schema, compiler and CLI, flag Worker factory, panel, reusable workflows, `switch init`, documentation for adopters |
| Instance repository | Each adopter's GitHub organization (PLUNZ: `plu-nz/ops.switch`) | `switch.config.yaml`, `flags/*.yaml`, two thin Worker entries, wrangler configuration, thin workflows that call the engine's reusable workflows, `CODEOWNERS` |
| Flag Worker | Adopter's Cloudflare account | Read-only flag API, as today |
| Panel Worker | Adopter's Cloudflare account | Management interface and its API |

The panel ships in `lib.switch` with the rest of the engine, so the schema, the validator, and the interface always share one version.

### Starting an instance

- `switch init` scaffolds an instance repository: configuration, an example flags file, Worker entries, wrangler files, workflows pinned to an engine release, and setup steps.
- `switch.config.yaml` holds what is PLUNZ-specific today: the flag API origin, the panel origin, the GitHub repository, environments and their change policy (below), and the Cloudflare account settings.
- The reusable workflows (validate, compile, deploy, health check) move into `lib.switch`. Instance workflows only call them with a pinned tag.
- Adopters' secrets stay in their own repository and Cloudflare account. PLUNZ never sees them.

### Panel

**Sign-in and permissions.** Each adopter creates its own GitHub App. `switch init` provides the manifest, so creating it is a few clicks. Users sign in with GitHub, and the panel acts with that user's token, so:

- Only people with access to the instance repository can use the panel. Read access is enough to view; write access is needed to change.
- Commits and pull requests are authored by the person who made the change. Git history is the audit log.
- Branch protection and `CODEOWNERS` apply exactly as they do outside the panel.

The session is an encrypted, HttpOnly cookie whose key is a Worker secret. There is no database or other writable storage. Cloudflare Access in front of the panel, with the company's identity provider, is optional.

**Operations.** All changes are Git commits to the instance repository:

- Create a flag with a name, a description, and a state per environment that starts off.
- Edit a flag's description, `enabled`, `rollout`, and targeting once it exists.
- Archive or delete a flag. Deletion requires the flag to be off in every environment and warns that application code still holds a local default.
- Create projects and add environments. These changes always go through a pull request.
- See the deployed revision of each environment next to `main`, open pull requests, and the deploy status of each change.

**Change policy per environment** (`switch.config.yaml`):

- `direct`: the panel commits to `main`, and the deploy follows. The default for `dev`.
- `pull_request`: the panel opens a pull request, and GitHub's review rules decide when it merges. The default for `prod`.
- An optional `emergency_off` lets users with write access turn a flag off directly even in a `pull_request` environment, as a kill switch. Turning a flag on is never an emergency.

**Correctness.** The panel validates with the engine's validator before every commit. Edits preserve YAML comments and formatting, as `switch set` already does, and CI validates again. Commits pass the file's blob SHA, so two editors cannot overwrite each other; on a conflict the panel reloads.

The interface is mobile first and in English at first. It needs a confirmation step that names the environment, with an extra warning for production.

### SDKs and evaluation

- **Client SDK (browser, unchanged in principle).** Evaluation happens on the server, the response holds only booleans, and a public token can be extracted without revealing rules.
- **Server SDK (new).** A server token reads the rules of one project and environment (`GET /v1/rules`). The SDK evaluates locally with the same bucket function, so every request can use its own key without a network call. Backends are trusted, so they may see rules. Rules are cached and polled with an `ETag`, like the client.
- **Languages.** TypeScript (browser and Node) and Python. Python is an exception to the [architecture and stack](2026-11-03-architecture-and-stack.md) defaults, justified by adopters' backends. The Python SDK provides the server mode (local evaluation from rules) and the client mode (evaluated booleans), uses only the standard library at runtime, and supports Python versions still in upstream support. Further languages follow adopters' needs. Every SDK passes the shared test vectors, so all evaluate identically.
- **One repository.** The Python SDK lives in `lib.switch` (for example under `python/`), next to the contract and the test vectors, so a contract change and every SDK change land in the same pull request and release.
- **OpenFeature.** Provide providers so adopters that standardize on OpenFeature can use Switch without lock-in.

### Targeting

- Add allow and deny lists of keys per flag and environment, evaluated before the percentage rollout.
- Keys are opaque strings. The documentation requires a hash, never personal data such as a tax ID or an email address. The flag Worker still never logs keys.
- Attribute rules beyond key lists stay out until an adopter needs them.

### Distribution and compatibility

- Distribution uses GitHub only, with no npm or PyPI account, which keeps the provider count unchanged. Each release tag `vX.Y.Z` of `lib.switch` publishes a GitHub Release whose assets are built by its CI:
  - **TypeScript:** the packed `@plunz/switch` tarball, installed by URL without a token or a Git clone (`pnpm add https://github.com/plu-nz/lib.switch/releases/download/vX.Y.Z/plunz-switch-X.Y.Z.tgz`). The lockfile records its integrity hash.
  - **Python:** one pure-Python wheel and an sdist. A static package index that follows the standard simple repository API is published to `lib.switch`'s GitHub Pages site (free for public repositories) and points to the release assets, so `pip`, `uv`, and Poetry install it by name and version, and company mirrors can proxy it.
  - Every asset carries a GitHub artifact attestation (`actions/attest-build-provenance`), verifiable with `gh attestation verify`.
- GitHub Packages is not used. Its npm registry requires a personal access token (classic) even for public packages, and it has no Python registry.
- To prevent dependency confusion with a same-named package on PyPI, the adopter documentation tells Python users never to add the Switch index with `--extra-index-url`. With `uv` or Poetry, they declare it as an explicit index used only for this package. With `pip`, which cannot pin an index per package, they reference the release wheel by URL with its hash.
- Known trade-offs: Dependabot does not update URL dependencies, and npm mirrors cannot proxy a tarball URL, so TypeScript adopters update the version by hand or allow GitHub downloads in their mirror. Publishing to npm or PyPI later remains possible without breaking adopters, if a company's CI requires it.
- Versions follow semantic versioning from 1.0. The `/v1` API, the YAML format, and `schemaVersion` keep their own compatibility rules, documented for adopters.
- Hosting stays on Cloudflare Workers. Hono keeps the flag and panel Workers portable to other runtimes later.

### Phases

1. **Kit (0.2).** Configurable origins, `switch.config.yaml`, reusable workflows in `lib.switch`, `switch init`, release assets with attestations, and adopter documentation. PLUNZ's `ops.switch` migrates to the kit first.
2. **Panel (0.3).** GitHub App sign-in, flag CRUD, change policies, and deploy status.
3. **Backends (0.4).** The rules endpoint, key lists, and the server SDK in TypeScript and Python, with the Python client mode, the Python wheel, and the package index on GitHub Pages.
4. **Later.** OpenFeature providers, SDKs in languages beyond TypeScript and Python, token rotation without redeploying apps, usage metrics, and stale-flag reports.

Each phase is validated on PLUNZ's instance, then on a second, independent instance (the owner's personal one), before being offered to a company or team.

## Consequences

- Adopters keep their flags, users, and audit trail in their own GitHub and Cloudflare accounts. PLUNZ runs no service for them.
- GitHub permissions and review rules are the only access model. No separate user management.
- Every change is still a deploy. Propagation stays around the measured 30 to 70 seconds, plus the client poll, and a `pull_request` change also waits for review.
- Adopters need GitHub and Cloudflare. Other Git hosts and runtimes are out of scope for now.
- `lib.switch` grows a user interface, a Python SDK, a release process with attested assets and a Python package index, and a compatibility promise, which means more maintenance for PLUNZ.
- The [Switch decision](2026-12-07-switch-feature-flags.md) lists an admin UI and the Go client as out of its MVP, and its PLUNZ instance becomes the first adopter of this kit.

## Risks

- Each adopter must create a GitHub App and Cloudflare resources. `switch init` and the documentation must make this short, or adoption stalls.
- The GitHub API rate limits apply per user, which may constrain a busy panel.
- Server tokens reveal rules, so leaking one exposes targeting lists for that project and environment.
- Companies may require approval of a third-party dependency and of GitHub and Cloudflare as vendors before adopting the kit.

## Pending

- Approve this direction and its phases.
- Choose the Python package name.
- Decide whether the Python SDK offers an `asyncio` interface next to the threaded one.
- Decide whether the panel stays English only or follows the product localization rule.
- Decide whether `switch init` also creates the Cloudflare resources through its API or only documents them.
- Choose PLUNZ's panel address. A first-level subdomain of `plu.nz` is preferred because the free Universal SSL certificate does not cover deeper names.
