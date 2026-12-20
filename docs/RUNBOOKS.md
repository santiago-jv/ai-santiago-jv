# AI Console (`ai-santiago-jv`) — Operational Runbooks

## 1. Local Setup & Quality Gate

```bash
npm ci
npm run dev          # http://localhost:4321
npm run check        # Astro + TypeScript diagnostics (0 errors, 0 warnings, 0 hints)
npm test             # tsx --test test/*.test.ts
npm run build        # Production build
```

## 2. Signed Commit & Deploy Workflow

```bash
git status -s
git add <explicit-paths>
git commit -S -m "fix(scope): summary"
git log -1 --show-signature
git push origin main
```

Vercel deploys `main` automatically to `https://ai.santiago-jv.tech`.

## 3. Troubleshooting

- **CSP blocking Cloudflare Web Analytics or config**: Check `vercel.json` `Content-Security-Policy` directives.
- **Chat returns 401 from backend**: Verify `CHAT_HMAC_SECRET` matches `api-santiago-jv` and clock drift is under 60 seconds.
- **CORS / Origin rejected**: Confirm allowed origins in `remote-config.ts` and `ALLOWED_ORIGINS` env var.
