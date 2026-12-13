# Shared decisions

This directory records choices that affect the PLUNZ brand or multiple products. Use one file per decision, including its date, context, decision, and consequences. Clearly label proposals that have not been approved.

## Decision index

- [Architecture and technology stack](2026-11-03-architecture-and-stack.md) — frontend, backend, hosting, and agent-readiness defaults.
- [Repository naming convention](2026-11-03-repository-naming.md) — the `type.name` pattern.
- [English as the official language](2026-11-03-english-as-official-language.md) — language for repositories and product copy.
- [pnpm package manager](2026-11-04-pnpm-package-manager.md) — package management for JavaScript and TypeScript projects.
- [Mobile-first and installable product apps](2026-11-04-mobile-first-and-installable-apps.md) — smartphone layout, navigation, PWA installation, and device checks.
- [Product localization](2026-11-04-product-localization.md) — English, Portuguese, and Spanish interfaces and device language preferences.
- [Shared design system and component workshop](2026-11-04-shared-design-system.md) — reusable SolidJS primitives, tokens, and Storybook controls (colors superseded by the Tinta theme).
- [Lounge TV client](2026-11-19-lounge-tv-client.md) — Go + Wails 3 Linux TV app for Stremio addons with in-window libmpv and embedded torrent streaming.
- [Desktop app sites and releases](2026-11-20-desktop-app-sites-and-releases.md) — landing pages in each desktop app's repository and x86_64 release archives built on tags.
- [Tinta as the PLUNZ theme](2026-11-21-tinta-theme.md) — Tinta replaces Darkppuccin in the design system, products, and Omarchy.
- [Metrolist fork redirect](2026-12-04-metrolist-fork-redirect.md) — `metrolist.plu.nz` redirects to a personal, non-PLUNZ fork's installer and repository using Cloudflare redirect rules.
- [Switch feature flags](2026-12-07-switch-feature-flags.md) — private GitOps feature-flag service on a read-only Cloudflare Worker, piloted in Stock.
- [Switch as a GitOps kit](2026-12-11-switch-gitops-kit.md) — each organization runs its own Switch instance with its own flag repository and a GitHub-authenticated panel for flag CRUD.
- [Pallet as the name of the inventory app](2026-12-12-pallet-name.md) — Stock becomes Pallet at `pallet.plu.nz` and `plu-nz/mono.pallet`; the stock entity keeps its name, and `stock.plu.nz` is turned off.
- [A readable red for text in light mode](2026-12-13-tinta-red-text.md) — Tinta adds a darker light-mode red for text, icons and borders, used by `lib.storybook` as `--plz-red-text`; red fills stay pastel.

Current preferences and facts are in the [shared context](../CONTEXT.md); do not present them as final decisions without validation. Return to the [repository index](../README.md) for the full map.
