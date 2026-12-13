# A readable red for text in light mode

- **Date:** 2026-12-13
- **Status:** Accepted

## Context

Tinta's light mode uses the same pastel accents as dark mode ([Tinta as the PLUNZ theme](2026-11-21-tinta-theme.md)). Red (`#F38BA8`) reaches about 2.2:1 against white, below the 4.5:1 WCAG AA asks for text and the 3:1 it asks for icons and field borders. In `lib.storybook` that red colors error messages, invalid field borders, the error alert's edge and the Sign out icon in the Menu.

## Decision

- Tinta gains a **Red text** value (`red_text`): `#F38BA8` in dark mode (unchanged) and `#D20F39` in light mode (Catppuccin Latte red, about 5.4:1 on `#FFFFFF` and 5.1:1 on `#F7F7F9`). It is added in `src/palette.js` of `plu-nz/web.tinta` first, as the Tinta decision requires.
- `plu-nz/lib.storybook` exposes it as `--plz-red-text` and uses it for red text, icons and borders: field errors, invalid field borders, the error alert's edge and destructive menu icons.
- `--plz-red` and the red accent fills, such as the destructive button with dark `--plz-on-accent` text, stay pastel. Dark mode does not change.

## Consequences

- Products pick up the change by bumping their `@plunz/storybook` pin; products that only use dark mode see no difference.
- The Omarchy and GTK Tinta themes in the Dotfiles keep their palette; this value is for product interfaces.
- Other pastel accents used as text in light mode keep their low contrast; a similar text value for them is a separate decision.
