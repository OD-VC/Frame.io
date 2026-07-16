# Frame.io Python SDK — Authentication Guide

**Source:** https://next.developer.frame.io/platform/docs/guides/authentication/python-sdk
**Captured:** 16 July 2026

This guide explains how to authenticate with the Frame.io API using the **Frame.io Python SDK** (`frameio`). The Frame.io V4 API uses [Adobe Identity Management Service (IMS)](https://developer.adobe.com/developer-console/docs/guides/authentication/), Adobe's OAuth 2.0 identity platform.

This is a standalone reference for Python developers. All code examples and flows below are for the `frameio` package only.

---

## Authentication Types in the Python SDK

The Python SDK supports four authentication options:

| Method | Use case | User interaction? | Requires client secret? |
|---|---|---|---|
| **Static token** | Quick scripts, testing, or you already have a token | No | No |
| **Server-to-Server** | Backend services, cron jobs, automation | No | Yes |
| **Web App** | Server-side apps (Flask, Django, FastAPI) | Yes | Yes |
| **SPA (PKCE)** | Browser apps, CLIs, or any app that can't store a secret | Yes | No |

**Server-to-Server** lets your app act as a service account with no user interaction. It's only available to Frame.io V4 accounts administered via the [Adobe Admin Console](https://adminconsole.adobe.com/).

**Web App** and **SPA** let your app act as a specific user. Both use Adobe IMS under the hood: the user authorizes your app, and the SDK exchanges the resulting code for tokens. The Python SDK handles the IMS `/authorize/v2` and `/token/v3` flow for you. For Web App you need a client secret; for SPA you use [PKCE](https://datatracker.ietf.org/doc/html/rfc7636) instead.

Adobe's Native App credential requires custom URI scheme handlers (e.g. `adobe+<hash>://…`) that intercept redirects at the OS level. Python has no standard way to register such handlers, so the Python SDK does not offer a `NativeAppAuth` class. For user-interactive Python apps, use `WebAppAuth` with a local callback server (e.g. Flask or FastAPI). For non-interactive workloads, use `ServerToServerAuth`.

---

## Service Account Users

When you use Server-to-Server authentication, your application acts as a **service account user**, a distinct account type that can perform actions on behalf of the service. These are visible to other users in Frame.io: when a service account takes an action, its name is displayed in the UI.

You can grant and revoke service account access through the [Adobe Admin Console](https://adminconsole.adobe.com/) and [Developer Console](https://developer.adobe.com/console). Service account names are managed from the Frame.io UI. By default, your first S2S connection is named **Service Account User**, the second **Service Account User 2**, and so on.

See [Automate your setup using Frame.io server to server support](https://helpx.adobe.com/enterprise/using/automate-using-frame-io.html) for more information.

---

## Quick Start

### Prerequisites

1. **Credentials** from the [Adobe Developer Console](https://developer.adobe.com/console):
   - **Client ID** — required for all OAuth flows
   - **Client Secret** — required for Server-to-Server and Web App flows
   - **Redirect URI** — required for Web App and SPA flows; must be registered in your Adobe project

2. **Install the SDK:**

```bash
pip install frameio
```

### Choosing a method

- **No user involved?** Use **Server-to-Server** (`ServerToServerAuth`).
- **User involved and you can store a secret?** Use **Web App** (`WebAppAuth`).
- **User involved but you can't store a secret?** Use **SPA** (`SPAAuth`).

---

## Access Token

If you already have an access token (from another OAuth system or a prior exchange, e.g. via the API Explorer) you can pass it directly:

```python
from frameio import Frameio

client = Frameio(token="YOUR_ACCESS_TOKEN")
```

This is the simplest approach, but the token will eventually expire and the SDK won't refresh it for you.

### Legacy Developer Tokens

For V4-migrated accounts not yet administered via the Adobe Admin Console, you can continue to use Legacy Developer Tokens from the [Frame.io developer site](https://developer.frame.io/app/tokens). You must include the `x-frameio-legacy-token-auth` header and set it to `true`:

```python
from frameio import Frameio

client = Frameio(
    token="YOUR_LEGACY_DEVELOPER_TOKEN",
    headers={"x-frameio-legacy-token-auth": "true"},
)
```

Legacy developer tokens do not expire, but they are a transitional mechanism. For new integrations and production workloads, use one of the OAuth 2.0 flows below.

---

## Server-to-Server (Client Credentials)

Use this for backend services and scripts that need Frame.io access without user interaction. Only available to Frame.io V4 accounts administered via the Adobe Admin Console. Your application authenticates as a service account user with no human in the loop.

**Sync:**

```python
from frameio import Frameio
from frameio.auth import ServerToServerAuth

auth = ServerToServerAuth(
    client_id="YOUR_CLIENT_ID",
    client_secret="YOUR_CLIENT_SECRET",
)

client = Frameio(token=auth.get_token)
```

**Async:**

```python
from frameio import AsyncFrameio
from frameio.auth import AsyncServerToServerAuth

auth = AsyncServerToServerAuth(
    client_id="YOUR_CLIENT_ID",
    client_secret="YOUR_CLIENT_SECRET",
)

client = AsyncFrameio(token=auth.get_token)
```

`auth.get_token` is a callable that the SDK invokes on every request. If the current token is still valid, it returns immediately. If it's about to expire, it fetches a new one first, completely transparently.

### How it works

Your client credentials (client ID + secret) **never expire**. You only rotate them manually for security hygiene. S2S gives you effectively permanent, uninterrupted API access with zero manual intervention.

Under the hood:

1. On the first API call, `get_token` requests a new access token from Adobe IMS using the `client_credentials` grant.
2. The token is cached in memory. Individual access tokens expire (typically 24 hours), but this is handled for you.
3. When a cached token is within the refresh buffer (default: 60 seconds before expiry), the SDK fetches a fresh one automatically using the same client credentials.
4. No refresh tokens are involved. The client credentials themselves are the long-lived secret, and they can always be used to mint a new access token.

### Explicit authentication

To fetch the token eagerly (e.g. to fail fast on bad credentials at startup):

```python
auth = ServerToServerAuth(client_id="...", client_secret="...")
auth.authenticate()  # raises AuthenticationError if credentials are invalid
client = Frameio(token=auth.get_token)
```

---

## Web App (Authorization Code)

Use this for server-side applications where users sign in with their Adobe ID. Requires a client secret, stored securely on your server.

```python
from frameio.auth import WebAppAuth

auth = WebAppAuth(
    client_id="YOUR_CLIENT_ID",
    client_secret="YOUR_CLIENT_SECRET",
    redirect_uri="https://yourapp.com/callback",
)

# Generate a cryptographically random state value to prevent CSRF attacks
import secrets
state = secrets.token_urlsafe(32)

authorization_url = auth.get_authorization_url(state=state)
# Store `state` in the user's session, then redirect them to `authorization_url`
```

Async variant: `AsyncWebAppAuth` (note: `get_authorization_url` is synchronous — no I/O needed).

When Adobe IMS redirects the user back to your `redirect_uri`, extract the `code` and `state` parameters. Verify the state matches what you stored, then exchange the code for tokens:

```python
# In your callback handler (e.g. a Flask/FastAPI route):
auth.exchange_code(code=request.args["code"])
# Async: await auth.exchange_code(code=request.query_params["code"])
```

This exchanges the authorization code for an access token and a refresh token, storing both internally.

```python
from frameio import Frameio
client = Frameio(token=auth.get_token)
```

From this point on, `get_token` manages the token lifecycle automatically. When the access token approaches expiry, the SDK uses the refresh token to obtain a new one. No user interaction required.

### Full Flask example

```python
import secrets
from flask import Flask, redirect, request, session
from frameio import Frameio
from frameio.auth import WebAppAuth

app = Flask(__name__)
app.secret_key = secrets.token_bytes(32)

auth = WebAppAuth(
    client_id="YOUR_CLIENT_ID",
    client_secret="YOUR_CLIENT_SECRET",
    redirect_uri="http://localhost:5000/callback",
)

@app.route("/login")
def login():
    state = secrets.token_urlsafe(32)
    session["oauth_state"] = state
    return redirect(auth.get_authorization_url(state=state))

@app.route("/callback")
def callback():
    if request.args.get("state") != session.pop("oauth_state", None):
        return "Invalid state parameter", 403

    auth.exchange_code(code=request.args["code"])

    client = Frameio(token=auth.get_token)
    accounts = client.accounts.index()
    return f"Authenticated — {len(accounts.data)} account(s) accessible."
```

---

## Single Page App / PKCE (Authorization Code + PKCE)

Use this for browser-based applications, desktop apps, or CLI tools that cannot securely store a client secret. Uses [PKCE (RFC 7636)](https://datatracker.ietf.org/doc/html/rfc7636) to protect the authorization code exchange.

```python
from frameio.auth import SPAAuth

auth = SPAAuth(
    client_id="YOUR_CLIENT_ID",
    redirect_uri="https://yourapp.com/callback",
)

import secrets
state = secrets.token_urlsafe(32)

result = auth.get_authorization_url(state=state)
# result.url            -> redirect the user here
# result.code_verifier  -> store this securely until the callback
```

`get_authorization_url` returns an `AuthorizationUrlResult` containing the full URL (with the PKCE `code_challenge` embedded) and the `code_verifier` you'll need in the next step.

When the user is redirected back:

```python
auth.exchange_code(
    code="CODE_FROM_CALLBACK",
    code_verifier=result.code_verifier,
)
```

```python
from frameio import Frameio
client = Frameio(token=auth.get_token)
```

Refresh works the same as Web App — the SDK uses the refresh token automatically. The difference is that no client secret is sent during refresh, since the SPA flow is designed for public clients.

---

## Async Usage

Every auth class has an async counterpart prefixed with `Async`:

| Sync | Async |
|---|---|
| `ServerToServerAuth` | `AsyncServerToServerAuth` |
| `WebAppAuth` | `AsyncWebAppAuth` |
| `SPAAuth` | `AsyncSPAAuth` |

The API is identical. `get_authorization_url` remains synchronous (no I/O), while `exchange_code`, `refresh`, `revoke`, and `get_token` are all `async`. Use the async classes with `AsyncFrameio`.

### Manual token refresh

For Web App and SPA flows, the SDK refreshes tokens automatically via `get_token`. For explicit control:

```python
auth.refresh()  # fetches a new access token using the refresh token
# Async: await auth.refresh()
```

Useful to force a refresh ahead of a critical operation rather than relying on the automatic refresh buffer.

---

## Token Persistence

All auth classes support `export_tokens()` and `import_tokens()` for persisting token state across restarts. For Web App and SPA flows this is especially important, since the access and refresh tokens live in memory by default — if your application restarts, users would need to re-authenticate unless you persist them. For Server-to-Server, persistence is optional (the client credentials can always mint a new token), but importing a cached token avoids an extra round-trip on startup.

### Export and import

```python
# After exchange_code(), save the token state
token_data = auth.export_tokens()
# token_data is a dict: {"access_token": "...", "refresh_token": "...", "expires_at": 1234567890.0}
# Save it to your database, file, or secret store

# On next startup, restore it
auth.import_tokens(token_data)
client = Frameio(token=auth.get_token)
# The SDK will automatically refresh if the token is near expiry
```

### Automatic persistence with `on_token_refreshed`

```python
import json
from pathlib import Path

TOKEN_FILE = Path("tokens.json")

def save_tokens(tokens: dict):
    TOKEN_FILE.write_text(json.dumps(tokens))

auth = WebAppAuth(
    client_id="...",
    client_secret="...",
    redirect_uri="...",
    on_token_refreshed=save_tokens,
)

# On startup, restore if available
if TOKEN_FILE.exists():
    auth.import_tokens(json.loads(TOKEN_FILE.read_text()))
```

The callback receives the same dict shape as `export_tokens()` and fires after every successful token refresh. For the async classes, `on_token_refreshed` can be either a regular function or an `async` function.

---

## Revoking Tokens

```python
auth.revoke()
# Async: await auth.revoke()
```

Makes a best-effort revocation request to Adobe IMS for both the access token and the refresh token, then clears all local token state. After revoking, the user must re-authenticate.

---

## Error Handling

All auth errors inherit from `FrameioAuthError`:

```python
from frameio.auth import (
    FrameioAuthError,
    AuthenticationError,
    TokenExpiredError,
    ConfigurationError,
    NetworkError,
    RateLimitError,
)

try:
    auth.exchange_code(code="...")
except TokenExpiredError:
    # The refresh token has expired; redirect the user to sign in again
    pass
except AuthenticationError as e:
    # Token exchange failed
    print(f"Error: {e.error_code} - {e.error_description}")
except NetworkError:
    # Timeout or connection failure (after retries)
    pass
except RateLimitError as e:
    # 429 from Adobe IMS; retry after e.retry_after seconds
    pass
except FrameioAuthError:
    # Catch-all for any other auth error
    pass
```

### Error reference

| Exception | When it's raised |
|---|---|
| `ConfigurationError` | Missing or invalid configuration (e.g. empty `client_id`, non-HTTPS redirect URI) |
| `AuthenticationError` | Token exchange or refresh rejected by Adobe IMS (has `.error_code` and `.error_description`) |
| `TokenExpiredError` | Refresh token itself is expired; user must re-authenticate |
| `NetworkError` | HTTP timeout or connection failure after all retries |
| `RateLimitError` | Adobe IMS returned 429; check `.retry_after` for backoff guidance |
| `PKCEError` | PKCE verification failed (SPA flow) |

### Handling expired refresh tokens in production

For Web App and SPA flows, the refresh token will eventually expire. When that happens, `get_token` raises `TokenExpiredError`:

```python
from frameio.auth import TokenExpiredError

try:
    client = Frameio(token=auth.get_token)
    assets = client.files.list(project_id="...")
except TokenExpiredError:
    # Clear persisted tokens and redirect user to login
    auth.revoke()
    return redirect("/login")
```

---

## Configuration Reference

All auth classes accept these optional parameters:

| Parameter | Default | Description |
|---|---|---|
| `scopes` | Flow-specific defaults | Space-separated OAuth scopes. S2S defaults to `openid AdobeID frame.s2s.all`; user-facing flows default to `openid email profile offline_access additional_info.roles`. |
| `ims_base_url` | `https://ims-na1.adobelogin.com` | Adobe IMS base URL. Override for staging or non-production environments. |
| `http_client` | `None` | Custom `httpx.Client` (or `httpx.AsyncClient`) for proxy, mTLS, or connection pooling. |
| `timeout` | `30` | HTTP request timeout in seconds for token endpoint calls. |
| `max_retries` | `2` | Maximum retries for transient failures (5xx, timeouts). Rate-limit retries (429) are tracked separately. |
| `refresh_buffer` | `60` | Seconds before token expiry to trigger proactive refresh. |
| `on_token_refreshed` | `None` | Callback fired after every successful token refresh. Receives a dict with `access_token`, `refresh_token`, and `expires_at`. |

### Staging environments

```python
auth = ServerToServerAuth(
    client_id="...",
    client_secret="...",
    ims_base_url="https://ims-na1-stg1.adobelogin.com",
)
```

The SDK also exports `DEFAULT_IMS_BASE_URL` (`https://ims-na1.adobelogin.com`).

### Custom HTTP client

```python
import httpx

http_client = httpx.Client(
    proxy="http://corporate-proxy:8080",
    verify="/path/to/custom-ca-bundle.pem",
)

auth = ServerToServerAuth(
    client_id="...",
    client_secret="...",
    http_client=http_client,
)
```

---

## Thread Safety

The sync auth classes are fully thread-safe. When multiple threads call `get_token` simultaneously and a refresh is needed, only one thread performs the refresh. The others wait and receive the same result. No external locking is required.

The async classes provide the same guarantee using `asyncio.Lock`, safe for concurrent coroutines within a single event loop.
