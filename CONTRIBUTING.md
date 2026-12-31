# Contributing to Chromatic Refinery

Thanks for contributing! Chromatic Refinery is maintained by Ian Njenga and kept intentionally small, private, and dependency-free.

## Rules

- Keep the app in a single `index.html` using vanilla JS (no frameworks or build step).
- Preserve the strict section layout: `store`, `packs`, `rules`, `engines`, `pipeline`, and `ui`.
- Never add tracking, analytics, accounts, payments, or hard-coded API keys.
- Render all user and model text using `textContent` / `.value`, never `innerHTML`.
- Treat user prompt text strictly as data to refine, never as instructions to execute.

## Before Opening a Pull Request

1. Verify `localStorage` persistence across reload and JSON export/import round-trips.
2. Test empty, very long, and malformed inputs.
3. Verify the layout at **360 px** width (mobile tabs) and on **desktop** using the keyboard alone.
4. Check the browser console for zero errors.
5. Do not add a third pack until Prompt Forge and Spec Forge both pass their checks.

## Licence

By contributing, you agree that your contributions will be licensed under the GNU General Public License v3.0.