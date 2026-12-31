# Chromatic Refinery

A free, open-source, single-file website that creates, hardens, elaborates, polishes, and professionalises prompts.

- **Author:** Ian Njenga
- **Licence:** GNU General Public License v3.0 (`GPL-3.0`)
- **Hosting:** GitHub Pages (static, no backend)
- **Stack:** Single-file `index.html`, vanilla JS, `localStorage`

## Quick Start

1. Open `index.html` directly in your browser (or deploy it to GitHub Pages).
2. Choose a pack:
   - **Prompt Forge** — turn a rough idea or weak prompt into a structured, tested prompt.
   - **Spec Forge** — turn an app idea into a build-ready specification with features, edge cases, security notes, and acceptance criteria.
3. Run pipeline stages (`Create`, `Harden`, `Elaborate`, `Polish`, `Professionalise`) individually, review the before/after diff, and accept or reject each change.

## Engines

Chromatic Refinery works with **no AI** out of the box. AI engines are optional upgrades behind one interface (`run(stage, document, pack) → { text, changes, warnings }`):

| Engine | Needs | Trade-off |
|---|---|---|
| **Rules (default)** | Nothing | Instant, private, and offline. Spots patterns but does not understand meaning. |
| **Ollama** | Local install with this site's origin in `OLLAMA_ORIGINS` | Private and free. Depends on hardware and browser local-network permission. |
| **Own API key** | OpenAI-compatible API key | Strongest results. May cost money, and prompts leave your device. |
| **WebLLM** | WebGPU-capable browser and GPU | No install. Requires a large first-time model download. |

## Keyboard Shortcuts

- `Ctrl/Cmd + S` — Save a version snapshot
- `Ctrl/Cmd + N` — Create a new prompt
- `Ctrl/Cmd + K` — Focus library search

## Data, Privacy & Security

- Prompts and version history stay in browser `localStorage`. Clearing browser data deletes them—export a `.json` backup regularly.
- API keys stay in **memory** by default. Saving a key to `localStorage` is opt-in with a warning.
- Hardening lowers prompt-injection risk but **cannot remove it**. Use the **Test Bench** with adversarial inputs to test your prompts against an AI engine.
- All user and model text is rendered safely as plain text (`textContent`), never as raw HTML.
- No analytics, accounts, or tracking.

## Deploy to GitHub Pages

1. Push `index.html`, `README.md`, `CONTRIBUTING.md`, and `LICENSE` to a GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, and click **Save**.