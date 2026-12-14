# PLUNZ

**Small apps. Big possibilities.**

PLUNZ brings together small, independent apps, each focused on a specific need. Together, they form a digital toolbox. The `+` symbolizes that connection.

This repository holds the [public organization profile](profile/README.md), shared context, and cross-product decisions. Product-specific code and implementation documentation belong in each product repository.

## Products

| Product | Idea | Tentative address | Status |
| --- | --- | --- | --- |
| Capture | A photo portfolio/PWA using the user's Google Drive or Photos, with a feed and albums but no likes, followers, or comments | `capture.plu.nz` | In development; repository `mono.capture` |
| Split | Anonymous bill splitting with AI-assisted receipt capture and local allocation | `split.plu.nz` | MVP; repository `mono.split` |
| Manga | Local-first manga reader that converts chapters to Kindle EPUBs and sends them from the user's Gmail | `manga.plu.nz` | MVP; repository `mono.manga` |
| Passport | Desktop app, browser extension, and native host for GNU `pass` vaults | `passport.plu.nz` (website and installer) | In development; repository `mono.passport` |
| Lounge | Linux TV app for Stremio addons, used with a remote control | `lounge.plu.nz` (website and downloads) | MVP, v0.1.0 released; repository `app.lounge` |
| Nexus | Linux TV panel and app store for TV apps, with audio, brightness, sleep timer, and power, used with a remote control | `nexus.plu.nz` (website and downloads) | MVP, v0.2.0 released; repository `app.nexus` |
| Pallet (formerly Stock) | Experimental inventory app for a single store | `pallet.plu.nz` | MVP for testing with fictional data; private repository `mono.pallet`; Switch pilot |
| Switch | Self-hosted GitOps feature-flag kit; PLUNZ's instance runs on Cloudflare Workers | `switch.plu.nz` | Live: flag API and panel, used by Pallet in dev and prod; repositories `lib.switch` (v0.9.0) and `ops.switch` |

Decide product names individually. `capture.plu.nz`, `split.plu.nz`, and `manga.plu.nz` are live product addresses; `passport.plu.nz` is Passport's website and installer, and `lounge.plu.nz` and `nexus.plu.nz` are the download pages of the Linux TV apps. `pallet.plu.nz` serves the Pallet MVP for testing, and `switch.plu.nz` serves the Switch flag API and panel. Other product names and addresses remain open. The main domain is `plu.nz`.

## Using this repository

- Track open work on the [PLUNZ Roadmap board](https://github.com/orgs/plu-nz/projects/1/views/3).
- Read the [shared context](CONTEXT.md) when starting a Codex, Claude, or other agent session.
- Browse the [decisions index](decisions/README.md) for accepted cross-product choices.
- Follow the [product localization decision](decisions/2026-11-04-product-localization.md) for English, Portuguese, and Spanish interfaces.
- See the [profile index](profile/README.md) for the public organization introduction.
- Keep implementation details in each product repository.
- Follow [AGENTS.md](AGENTS.md) for shared agent instructions.
- Open AI sessions from this checkout and use the [local repositories guide](REPOS.md) to sync and work on product checkouts in ignored `repos/*` directories.

Keep this repository flat. Every directory, including nested directories, must contain a `README.md` that summarizes its purpose and links to its contents and relevant parent context. Product repositories are exempt for their `.github/` directory: GitHub's README precedence is `.github/`, then the root, then `docs/`, so a `.github/README.md` would replace the root README on the repository page. Each product's root README indexes `.github/`, and the subdirectories under it name the root README as parent.

`repos/` and `graphify-out/` are local generated workspaces, fully ignored by Git; their contents are not part of this repository's documented directory tree.

On the roadmap, draft items belong in **Backlog**. Move work to **Todo** only after converting it to a repository issue with a clear goal, actionable steps, and completion criteria.

## Technical direction

Use [the PLUNZ architecture and stack standard](decisions/2026-11-03-architecture-and-stack.md): SolidJS + TypeScript + Vite for web frontends; Hono + TypeScript for hosted APIs on suitable free JavaScript runtimes; Go whenever it fits the product's hosting and cost constraints, especially for CLIs and non-UI programs. Do not use TanStack Start. Aim for no-cost infrastructure, minimal self-hosting, and a small provider footprint.

Repository names follow the `type.name` pattern, inspired by `devbotzeiss`; see the [naming convention](decisions/2026-11-03-repository-naming.md).

The [shared design system](decisions/2026-11-04-shared-design-system.md) lives in `lib.storybook`; its interactive component workshop is at [storybook.plu.nz](https://storybook.plu.nz/). Apps adopt it through focused product changes.

Use [pnpm](decisions/2026-11-04-pnpm-package-manager.md) for JavaScript and TypeScript projects across the organization.

Product apps are [mobile first and installable on smartphones](decisions/2026-11-04-mobile-first-and-installable-apps.md).

The GitHub organization is `plu-nz`. Do not rename it.

## Language

English is the official language of the PLUNZ organization. Use English for repository documentation, code comments, issues, pull requests, commit messages, and product copy by default. Product localization may add other languages when explicitly planned.
