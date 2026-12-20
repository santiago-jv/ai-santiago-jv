# Architecture & SOLID Rules (`ai-santiago-jv`)

1. **Clear separation of concerns**:
   - `src/pages/api/chat.ts`: Edge proxy enforcing gatekeeper checks and forwarding HMAC-SHA256 v2 signed payloads to `api-santiago-jv`.
   - `src/services/chat-gatekeeper.ts`: Pure security helpers (origin verification, IP extraction, HMAC v1/v2 signing, rate limit, edge prompt injection detection).
   - `src/services/remote-config.ts`: Dynamic configuration fetching with timeout and safe defaults.
   - `src/data/ui-copy.ts`: Centralized UI copy (`UI_CONFIG`), zero em-dashes.
   - `src/scripts/chat-client.ts`: Accessible progressive-enhancement chat client with strict XSS escaping.
   - `src/styles/console.css`: Apple Daylight & Space Black console design tokens.
2. **Compatibility with `api-santiago-jv`**:
   - Never alter HMAC-SHA256 v2 canonical payload format (`${timestamp}.${clientIp}.${rawBody}`) without updating `api-santiago-jv` simultaneously.
