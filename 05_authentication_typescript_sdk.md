# Frame.io TypeScript SDK — Authentication Guide

**Source:** https://next.developer.frame.io/platform/docs/guides/authentication/typescript-sdk
**Captured:** 16 July 2026

This guide explains how to authenticate with the Frame.io API using the **Frame.io TypeScript SDK** (`frameio`). The Frame.io V4 API uses Adobe Identity Management Service (IMS), Adobe's OAuth 2.0 identity platform.

Standalone reference for TypeScript/JavaScript developers; all examples are for the `frameio` npm package.

---

## Authentication Types in the TypeScript SDK

| Method | Use case | User interaction? | Requires client secret? |
|---|---|---|---|
| **Static token** | Quick scripts, testing, or you already have a token | No | No |
| **Server-to-Server** | Backend services, cron jobs, automation | No | Yes |
| **Web App** | Server-side apps (Express, Fastify, Next.js) | Yes | Yes |
| **SPA (PKCE)** | Browser apps that can't store a secret | Yes | No |
| **Native App (PKCE)** | Desktop/mobile apps with custom URI scheme redirects | Yes | No |

**Server-to-Server** lets your app act as a service account with no user interaction. Only available to Frame.io V4 accounts administered via the Adobe Admin Console.

**Web App** and **SPA** let your app act as a specific user via Adobe IMS `/authorize/v2` and `/token/v3`. Web App needs a client secret; SPA uses PKCE (RFC 7636).

**Native App** follows the same PKCE flow as SPA but uses the `adobe+<hash>://callback` redirect URI assigned to your Native App credential, intercepting the redirect at OS level.

---

## Service Account Users

With Server-to-Server auth your app acts as a **service account user**, visible in the Frame.io UI under the service account's name. Access is granted/revoked through the Adobe Admin Console and Developer Console. Names are managed from the Frame.io UI; by default the first S2S connection is named **Service Account User**, the second **Service Account User 2**, etc.

---

## Quick Start

### Prerequisites

1. **Credentials** from the Adobe Developer Console: Client ID (all flows), Client Secret (S2S, Web App), Redirect URI (Web App, SPA, Native App; must be registered in your Adobe project).
2. **Install:** `npm install frameio`

### Choosing a method

- No user involved → **Server-to-Server** (`ServerToServerAuth`)
- User involved, can store a secret → **Web App** (`WebAppAuth`)
- User involved, can't store a secret → **SPA** (`SPAAuth`) for browsers, **Native App** (`NativeAppAuth`) for desktop/mobile

---

## Access Token

```typescript
import { FrameioClient } from "frameio";

const client = new FrameioClient({ token: "YOUR_ACCESS_TOKEN" });
```

Simplest approach, but the token expires and the SDK won't refresh it.

### Legacy Developer Tokens

```typescript
import { FrameioClient } from "frameio";

const client = new FrameioClient({
    token: "YOUR_LEGACY_DEVELOPER_TOKEN",
    headers: { "x-frameio-legacy-token-auth": "true" },
});
```

Legacy tokens don't expire but are transitional; use OAuth 2.0 flows for production.

---

## Server-to-Server (Client Credentials)

```typescript
import { FrameioClient, ServerToServerAuth } from "frameio";

const auth = new ServerToServerAuth({
    clientId: "YOUR_CLIENT_ID",
    clientSecret: "YOUR_CLIENT_SECRET",
});

const client = new FrameioClient({ token: () => auth.getToken() });
```

`auth.getToken()` is invoked on every request; valid tokens return immediately, near-expiry tokens are refreshed transparently.

### How it works

1. First API call: `getToken()` requests an access token from Adobe IMS via the `client_credentials` grant.
2. Token cached in memory. Access tokens typically expire in 24 hours; handled for you.
3. Within the refresh buffer (default 60s before expiry), a fresh token is fetched automatically.
4. No refresh tokens; the client credentials are the long-lived secret and never expire unless rotated.

### Explicit authentication

```typescript
const auth = new ServerToServerAuth({ clientId: "...", clientSecret: "..." });
await auth.authenticate(); // throws AuthenticationError if credentials are invalid
const client = new FrameioClient({ token: () => auth.getToken() });
```

---

## Web App (Authorization Code)

```typescript
import { WebAppAuth } from "frameio";
import crypto from "crypto";

const auth = new WebAppAuth({
    clientId: "YOUR_CLIENT_ID",
    clientSecret: "YOUR_CLIENT_SECRET",
    redirectUri: "https://yourapp.com/callback",
});

const state = crypto.randomBytes(32).toString("hex");
const authorizationUrl = auth.getAuthorizationUrl({ state });
// Store `state` in the user's session, then redirect them to `authorizationUrl`
```

In your callback handler, verify the state, then:

```typescript
await auth.exchangeCode(req.query.code as string);

import { FrameioClient } from "frameio";
const client = new FrameioClient({ token: () => auth.getToken() });
```

### Full Express example

```typescript
import crypto from "crypto";
import express from "express";
import session from "express-session";
import { FrameioClient, WebAppAuth } from "frameio";

const auth = new WebAppAuth({
    clientId: "YOUR_CLIENT_ID",
    clientSecret: "YOUR_CLIENT_SECRET",
    redirectUri: "http://localhost:3000/callback",
});

const app = express();
app.use(session({ secret: crypto.randomBytes(32).toString("hex"), resave: false, saveUninitialized: false }));

app.get("/login", (req, res) => {
    const state = crypto.randomBytes(32).toString("hex");
    (req.session as any).oauthState = state;
    res.redirect(auth.getAuthorizationUrl({ state }));
});

app.get("/callback", async (req, res) => {
    if (req.query.state !== (req.session as any).oauthState) {
        return res.status(403).send("Invalid state parameter");
    }

    await auth.exchangeCode(req.query.code as string);

    const client = new FrameioClient({ token: () => auth.getToken() });
    const accounts = await client.accounts.index();
    res.json(accounts);
});

app.listen(3000);
```

---

## Single Page App / PKCE

```typescript
import { SPAAuth } from "frameio";

const auth = new SPAAuth({
    clientId: "YOUR_CLIENT_ID",
    redirectUri: "https://yourapp.com/callback",
});

const state = crypto.randomUUID();
const result = await auth.getAuthorizationUrl({ state });
// result.url            -> redirect the user here
// result.codeVerifier   -> store this securely until the callback
```

On redirect back:

```typescript
await auth.exchangeCode({
    code: "CODE_FROM_CALLBACK",
    codeVerifier: result.codeVerifier,
});

const client = new FrameioClient({ token: () => auth.getToken() });
```

Refresh works as with Web App, but no client secret is sent (public client). Store the `codeVerifier` securely between authorization request and code exchange — `sessionStorage` or equivalent in browser apps.

---

## Native App (Authorization Code + PKCE)

Adobe assigns Native App credentials a redirect URI of the form `adobe+<hash>://callback`, registered as a custom URI scheme handler at OS level. Loopback redirects (`http://127.0.0.1:<port>/callback`) are also supported for local development. Flow is identical to SPA (PKCE, no client secret).

```typescript
import { NativeAppAuth } from "frameio";

const auth = new NativeAppAuth({
    clientId: "YOUR_CLIENT_ID",
    redirectUri: "adobe+abc123def456://callback", // from your Adobe Developer Console Native App credential
    // Also supports loopback: "http://127.0.0.1:8080/callback"
});

const { url, codeVerifier } = await auth.getAuthorizationUrl({
    state: crypto.randomUUID(),
});

// Open system browser to `url`
// Listen for redirect on your custom URI scheme or loopback server

await auth.exchangeCode({ code: "CODE_FROM_REDIRECT", codeVerifier });
const client = new FrameioClient({ token: () => auth.getToken() });
```

### Redirect URI rules

Adobe enforces rules when you register the credential and when `redirect_uri` hits `/authorize/v2`. The `redirectUri` value must match one of the registered "Redirect URI patterns", otherwise Adobe redirects to the Default Redirect URI on the credential.

- **Web App** and **SPA** credentials require HTTPS.
- **Native App** credentials use a non-HTTPS redirect, typically the `adobe+<hash>://callback` URI from the Developer Console.

The Python SDK does not include a Native App class; the TypeScript SDK supports all four credential types.

---

## Manual Token Refresh

```typescript
await auth.refresh(); // fetches a new access token using the refresh token
```

Available on `WebAppAuth`, `SPAAuth`, and `NativeAppAuth`; throws `ConfigurationError` if no refresh token exists (call `exchangeCode()` first). `ServerToServerAuth` has no `refresh()` — use `authenticate()` instead.

---

## Token Persistence

All auth classes support `exportTokens()` and `importTokens()`.

```typescript
// After exchangeCode(), save the token state
const tokenData = auth.exportTokens();
// { access_token: "...", refresh_token: "...", expires_at: 1234567890.0 }

// On next startup, restore it
auth.importTokens(tokenData);
const client = new FrameioClient({ token: () => auth.getToken() });
```

Store exported tokens securely; avoid plaintext files in production.

### Automatic persistence with `onTokenRefreshed`

```typescript
import fs from "fs/promises";

const TOKEN_FILE = "tokens.json";

const auth = new WebAppAuth({
    clientId: "...",
    clientSecret: "...",
    redirectUri: "...",
    onTokenRefreshed: (tokens) => {
        fs.writeFile(TOKEN_FILE, JSON.stringify(tokens));
    },
});

// On startup, restore if available
try {
    const saved = JSON.parse(await fs.readFile(TOKEN_FILE, "utf-8"));
    auth.importTokens(saved);
} catch {
    // No saved tokens — user will need to authenticate
}
```

---

## Revoking Tokens

```typescript
await auth.revoke();
```

Two best-effort revocation requests to Adobe IMS (access + refresh token, in parallel), then all local token state is cleared. Confidential clients (`WebAppAuth`) use HTTP Basic Auth; public clients (`SPAAuth`, `NativeAppAuth`) send `client_id` as a query parameter. Revocation errors are logged, not thrown.

---

## Error Handling

```typescript
import {
    FrameioAuthError,
    AuthenticationError,
    TokenExpiredError,
    ConfigurationError,
    NetworkError,
    RateLimitError,
} from "frameio";

try {
    await auth.exchangeCode("...");
} catch (error) {
    if (error instanceof TokenExpiredError) {
        // Refresh token expired; redirect user to sign in again
    } else if (error instanceof AuthenticationError) {
        console.error(`Error: ${error.errorCode} - ${error.errorDescription}`);
    } else if (error instanceof NetworkError) {
        // Timeout or connection failure (after retries)
    } else if (error instanceof RateLimitError) {
        // 429 from Adobe IMS; retry after error.retryAfter seconds
    } else if (error instanceof FrameioAuthError) {
        // Catch-all
    }
}
```

### Error reference

| Exception | When it's raised |
|---|---|
| `ConfigurationError` | Missing or invalid configuration (e.g. empty `clientId`, non-HTTPS redirect URI, non-HTTPS `imsBaseUrl`) |
| `AuthenticationError` | Token exchange or refresh rejected by Adobe IMS (has `.errorCode` and `.errorDescription`) |
| `TokenExpiredError` | Refresh token itself is expired; user must re-authenticate |
| `NetworkError` | HTTP timeout or connection failure after all retries |
| `RateLimitError` | Adobe IMS returned 429; check `.retryAfter` |
| `PKCEError` | Available for consumer use in PKCE flows; not thrown internally by the SDK |

### Handling expired refresh tokens in production

```typescript
import { TokenExpiredError } from "frameio";

try {
    const client = new FrameioClient({ token: () => auth.getToken() });
    const assets = await client.files.list({ projectId: "..." });
} catch (error) {
    if (error instanceof TokenExpiredError) {
        await auth.revoke();
        return res.redirect("/login");
    }
}
```

---

## Configuration Reference

| Parameter | Default | Description |
|---|---|---|
| `scopes` | Flow-specific defaults | S2S: `openid AdobeID frame.s2s.all`; user flows: `openid email profile offline_access additional_info.roles` |
| `imsBaseUrl` | `https://ims-na1.adobelogin.com` | Adobe IMS base URL; override for staging. Must be HTTPS |
| `fetch` | `globalThis.fetch` | Custom `fetch` for proxy, mTLS, or custom HTTP handling |
| `timeout` | `30000` | Token endpoint timeout, milliseconds |
| `maxRetries` | `2` | Retries for transient failures (5xx, timeouts); 429 retries tracked separately |
| `refreshBuffer` | `60` | Seconds before expiry to trigger proactive refresh |
| `onTokenRefreshed` | `undefined` | Callback after every successful refresh (`access_token`, `refresh_token`, `expires_at`) |
| `logger` | No-op (silent) | Logger with `debug`, `info`, `warn`, `error` (e.g. `console`, `pino`, `winston`) |

### Staging environments

```typescript
const auth = new ServerToServerAuth({
    clientId: "...",
    clientSecret: "...",
    imsBaseUrl: "https://ims-na1-stg1.adobelogin.com",
});
```

`DEFAULT_IMS_BASE_URL` is exported (`https://ims-na1.adobelogin.com`).

### Custom fetch

```typescript
import { ProxyAgent } from "undici";

const proxyAgent = new ProxyAgent("http://corporate-proxy:8080");

const auth = new ServerToServerAuth({
    clientId: "...",
    clientSecret: "...",
    fetch: (url, init) => fetch(url, { ...init, dispatcher: proxyAgent }),
});
```

---

## Concurrency Safety

Safe for concurrent use: simultaneous `getToken()` calls needing a refresh share one in-flight request via a shared Promise. If `revoke()` is called while a refresh is in flight, the refresh is rejected with `AuthenticationError` and tokens remain cleared — revocation always wins.
