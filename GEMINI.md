# AI Agent Console (`ai-santiago-jv`) — Gemini Context

This repository is the Astro 7 interactive Web AI Agent Console (`https://ai.santiago-jv.tech`) backed by `api-santiago-jv` (`https://api.santiago-jv.tech`). Read [AGENTS.md](./AGENTS.md) as the canonical UI & security handbook.

@AGENTS.md

## Quick Rules for Gemini

1. **Security & gateway contract**:
   - Route ALL LLM requests exclusively through `POST /api/chat` (`src/pages/api/chat.ts`).
   - Preserve Cloudflare Origin verification, strict browser Origin allowlist, dual-window per-IP rate limiting, edge prompt-injection detection, and HMAC-SHA256 v2 request signing in `src/services/chat-gatekeeper.ts`.
   - Escape untrusted text via `escapeHtml` and restrict rendered links to `https://` with `rel="noopener noreferrer"`.
2. **Dynamic config**: Route ecosystem URLs (`portfolioUrl`, `mcpDocsUrl`, `allowedOrigins`) through `src/services/remote-config.ts`.
3. **Copy & accessibility**: Zero AI em-dash (`—`) artifacts in `UI_CONFIG` (`src/data/ui-copy.ts`), keep `#chat-stream` annotated with `role="log" aria-live="polite"`, and avoid deprecated DOM APIs (e.g., `KeyboardEvent.keyCode`).
4. **Mandatory verification before finishing any code change**:
   ```bash
   npm run check
   npm test
   npm run build
   ```
5. **Git signing & releases**: Always use `git commit -S` and `git tag -s`; never use `--no-gpg-sign`.

## Modular Rules & Runbooks

- [.agents/rules/architecture-and-solid.md](./.agents/rules/architecture-and-solid.md)
- [.agents/rules/git-signing-and-release.md](./.agents/rules/git-signing-and-release.md)
- [docs/RUNBOOKS.md](./docs/RUNBOOKS.md)
- CI Workflows: [.github/workflows/ci.yml](./.github/workflows/ci.yml), [.github/workflows/release.yml](./.github/workflows/release.yml)
