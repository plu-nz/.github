# Shared context

## Brand

- **Name:** PLUNZ
- **Domain:** `plu.nz` (purchased)
- **Tagline:** “Small apps. Big possibilities.”
- **Concept:** A digital toolbox of simple, modular, independent apps. The `+` symbolizes the tools coming together.

## Visual identity

- Square logo (1:1), with a full background and no rounded corners.
- Symbol inspired by the four arrows of a game controller D-pad.
- Colors exclusively from the Tinta palette (`plu-nz/web.tinta`, `src/palette.js`), as recorded in the [Tinta theme decision](decisions/2026-11-21-tinta-theme.md). It replaces Darkppuccin.
- Arrows: orange at the top, blue at the bottom, green on the left, and red on the right.
- Retrieve exact color values from the palette source before producing final assets.

## Products

### Capture

A photo portfolio/PWA using the user's own Google Drive or Photos. It includes a feed and albums, without likes, followers, or comments. Live at `capture.plu.nz`, with a viewfinder mark and highlights in the Tinta white. Repository: `plu-nz/mono.capture`. Persisted data and current production resources still use legacy Capturar identifiers until a validated migration.

### Split

An anonymous, mobile-first bill splitter at `split.plu.nz` in `plu-nz/mono.split`. Visitors can enter bill items, add people, assign items, and copy exact per-person totals without accounts. A receipt photo can be sent to Cloudflare Workers AI for suggested line items; every suggestion must be reviewed. Bill drafts remain on the visitor's device. No payment or restaurant management is included.

### Manga

A local-first manga reader PWA at `manga.plu.nz` in `plu-nz/mono.manga`. It searches MangaDex through a small Cloudflare Worker relay (catalog and images, no storage), imports the user's own CBZ/ZIP files, keeps library, progress, and offline chapters in IndexedDB, and reads right-to-left, left-to-right, or vertically. Chapters convert in the browser to fixed-layout EPUBs sized for the chosen Kindle and can be emailed to a `@kindle.com` address with the Gmail API (`gmail.send`) or downloaded. Optional sync uses the Google Drive `appDataFolder`. Google features require an OAuth client that is not configured yet.

### Lounge

A Linux TV app in `plu-nz/app.lounge`, built with Go, Wails 3, and SolidJS, for watching content from Stremio addons with a remote control. It takes its features and UX from Lumera, an Android TV client, but contains none of Lumera's code. Video plays through libmpv inside the app window, under the HTML interface. Torrents stream through an embedded `anacrolix/torrent` engine, so Stremio Service is not needed. It is tested on Omarchy; packaging for Bazzite is pending. Its website and x86_64 release archive are at `lounge.plu.nz`, following the [desktop app distribution decision](decisions/2026-11-20-desktop-app-sites-and-releases.md). See the [decision](decisions/2026-11-19-lounge-tv-client.md).

### Nexus

Nexus is a Linux TV panel in `plu-nz/app.nexus`, driven with a remote. It opens the TV apps of a fixed catalog (Lounge, VacuumTube, Kodi, Jellyfin, Moonlight, Steam, and RetroArch) and holds the couch controls: volume and audio output (PipeWire), brightness (backlight or DDC/CI), a sleep timer, and power. On layer-shell compositors it is a full-screen overlay above fullscreen video, toggled by the remote's Power button. It follows the desktop's GTK theme. It is built with Go, Wails 3, and SolidJS. Its catalog holds only apps that run natively on Linux: no Android apps through Waydroid or another Android layer. Since v0.2.0, its store installs, updates, and removes the catalog's Flathub apps in the user's own Flatpak installation, without root; Lounge, with its own installer, links to its site. Its website and x86_64 release archive are at `nexus.plu.nz`.

### Pallet (formerly Stock)

An experimental inventory app for a single store, in the private repository `plu-nz/mono.pallet`. It is an unfinished first slice and not ready for store use. It has a SolidJS + TypeScript mobile-first PWA frontend (deployed with Cloudflare, configured in `wrangler.jsonc`) and a Hono API on Supabase Edge Functions that forwards the user's bearer token to PostgreSQL. Authorization uses RLS and privileged RPCs in Supabase migrations, and accounts come from Supabase Auth. Product registration and lookup support barcode and SKU scanning through a Bluetooth HID reader. The interface is localized in English, Portuguese, and Spanish. An MVP for testing with fictional data, not for real inventory, is live at `pallet.plu.nz`. CI deploys it from `main` to Cloudflare Workers, and it uses a dedicated Supabase project. Sign-in uses Google or email and password through Supabase Auth; public signup is off and access requires a membership row. Pallet is the pilot for [Switch](#switch). See the [name decision](decisions/2026-12-12-pallet-name.md).

### Switch

The PLUNZ feature-flag service, live at `switch.plu.nz`. Flags are YAML in a private repository, compiled on merge into a snapshot bundled in a read-only Cloudflare Worker that returns only evaluated booleans per project and environment. It adds no server and no provider beyond GitHub and Cloudflare. It started as an MVP with on/off flags and percentage rollouts piloted in Pallet's frontend; Pallet now reads its `dev` and `prod` flags from it. Repositories: `plu-nz/lib.switch` (public engine, v0.9.0, MIT) and `plu-nz/ops.switch` (private flags and deployment). See the [decision](decisions/2026-12-07-switch-feature-flags.md). Switch is a self-hosted GitOps kit: each organization or team runs its own instance with its own flag repository, a panel for flag CRUD on the same address, TypeScript and Python SDKs, and Cloudflare Workers as the default runtime; see the [kit decision](decisions/2026-12-11-switch-gitops-kit.md). The panel (0.3) runs at `switch.plu.nz`, and 0.4 adds key lists, the `switch-snapshot` branch, `/v1/rules`, server SDKs for TypeScript and Python, and a Node runtime with a container image. 0.5 redesigns the panel, and 0.6 lets it accept, discard, and update its pull requests, resolving text conflicts between them by replaying flag changes on `main`; 0.7 generates the toggle workflow with dropdowns, kept current by the panel; 0.8 adds flag lifecycle (`lifetime`, `expires`, stale-flag warnings) and named key segments, and 0.9 adds multivariate flags (string, number and JSON variants served fixed, by split or by target).

## Repositories and infrastructure

- GitHub organization: `plu-nz`. Do not rename it.
- Keep PLUNZ products in this organization, including the photo app in `mono.capture`.
- Name repositories with a type prefix and a dot, following `decisions/2026-11-03-repository-naming.md`. Use `mono.` for monorepos.
- Prefer suitable free tiers, especially Cloudflare where appropriate; minimize self-hosted services and the number of providers.
- This `.github` repository holds the public organization profile and shared documentation.

## Architecture and stack

The [architecture and stack decision](decisions/2026-11-03-architecture-and-stack.md) sets SolidJS + TypeScript + Vite for web frontends. Hono + TypeScript is an expected choice for hosted APIs on suitable free JavaScript runtimes. Prefer Go for its efficiency whenever hosting it fits the no-cost and low-operations goals, especially for CLIs and non-UI software. TanStack Start is excluded. Apply the standard to new work without rewriting existing applications solely for consistency.

Use [pnpm](decisions/2026-11-04-pnpm-package-manager.md) for JavaScript and TypeScript projects.

Design product apps mobile first and make web product apps installable on smartphones, following the [mobile-first and installability decision](decisions/2026-11-04-mobile-first-and-installable-apps.md).

## Language

English is the official language across the PLUNZ organization. Repository documentation, code comments, issues, pull requests, commit messages, and product copy are written in English by default. Additional product languages require an explicit localization plan.

The [product localization decision](decisions/2026-11-04-product-localization.md) approves English, Portuguese, and Spanish interfaces for all apps. Apps follow the device language by default, fall back to English, and share an explicit language choice across PLUNZ web apps on the same browser through a `plu.nz` cookie.

## Shared design system

The shared library in `plu-nz/lib.storybook` contains Tinta tokens (dark and light) and reusable SolidJS components. Its interactive Storybook is live at `storybook.plu.nz`. Its first components are `Theme`, `Button`, `LinkButton`, `TextField`, and `Card`. The home and Split use pinned revisions in their live apps. Capture's profile-creation form adopts the library on its open refactor PR #55; that change is not deployed. The Passport desktop app uses it at the same revision, with colors still taken from the GTK theme and Tinta with the red accent as the fallback. Product-specific controls remain local, and the library does not replace existing styles automatically. See the [shared design system decision](decisions/2026-11-04-shared-design-system.md).

## Open questions

- Revisit a shared interface for manually editing product translations if maintaining in-repository catalogs becomes cumbersome.
- Refine product names and subdomains.
- Define each product's architecture and deployment in its own repository.
- Decide which design-system elements should be shared once concrete product needs are known.
