# Authentication — Overview

**Source:** https://next.developer.frame.io/platform/docs/guides/authentication/overview
**Captured:** 16 July 2026

The Frame.io V4 API uses [Adobe Identity Management Service (IMS)](https://developer.adobe.com/developer-console/docs/guides/authentication/), Adobe's OAuth 2.0 identity platform. There are two categories of authentication:

- **Server-to-Server**: Lets technical or service account users take action without user interaction. Only available to Frame.io V4 accounts administered via the [Adobe Admin Console](https://adminconsole.adobe.com).
- **User Authentication**: Acts as the user whose token it is. Available to all Frame.io V4 accounts administered via the Adobe Admin Console, as well as Frame-managed accounts that have [switched to Adobe Authentication](https://help.frame.io/en/articles/11758018-connecting-to-adobe-authentication).

---

## SDK Authentication Guides

The Frame.io SDKs handle the full OAuth lifecycle — authorization URLs, token exchange, automatic refresh, and revocation.

- **Python SDK**: `ServerToServerAuth`, `WebAppAuth`, and `SPAAuth` with sync and async support.
- **TypeScript SDK**: `ServerToServerAuth`, `WebAppAuth`, `SPAAuth`, and `NativeApp` authentication for Node.js and browser environments.

If you're building a backend service or automation, start with **Server-to-Server**. If your app has users who sign in, choose **Web App** (if you can store a client secret) or **SPA** (if you can't).

---

## User Authentication

User authentication credentials are created in the [Adobe Developer Console](https://developer.adobe.com/console). Adobe supports three credential types:

- **Web App**: For server-side applications that can securely store a client secret (Flask, Django, FastAPI, Express, etc.).
- **SPA**: For browser-based applications, CLIs, or desktop apps that cannot store a client secret. Uses PKCE.
- **Native App**: For native mobile or desktop apps that use custom URI scheme redirects.

The Frame.io Python SDK does not include a Native App credential class, since Python has no standard way to register custom URI scheme handlers. Use **Web App** with a local callback server instead. The TypeScript SDK supports all three credential types.

---

## Server-to-Server Authentication

Server-to-server authentication lets your application act as a **service account user** — no human in the loop. Your app authenticates with client credentials and receives an access token directly. Service account actions are visible in Frame.io under the service account's name.

Service account access is managed through the [Adobe Admin Console](https://adminconsole.adobe.com/) and [Developer Console](https://developer.adobe.com/console). The service account name is currently not able to be adjusted.

See [Automate your setup using Frame.io server to server support](https://helpx.adobe.com/enterprise/using/automate-using-frame-io.html) for more on service account setup.

---

## How Adobe IMS Authentication Works

Adobe IMS is Adobe's OAuth 2.0-based identity management feature. Two steps are required to generate the access token:

1. **Authorize**: the user authorizes the application before a token is generated. Details [here](https://developer.adobe.com/developer-console/docs/guides/authentication/UserAuthentication/ims/#authorize-request).
2. **Fetch the access token**: the authorize step returns a code in the response body needed in this step. Endpoints and parameters [here](https://developer.adobe.com/developer-console/docs/guides/authentication/UserAuthentication/ims/#fetching-access-tokens).

These steps are required for all three types of app credentials, with differences in how the IMS endpoints `/authorize/v2` and `/token/v3` are accessed.

For **Server-to-Server** authentication, there is no user authorization step — the application uses client credentials directly to obtain an access token via the `client_credentials` grant.

### Using the Access Token

Include the token in the `Authorization` header of every API request:

```
Authorization: Bearer <ACCESS_TOKEN>
```

The Frame.io SDKs handle this for you — pass the token (or a token-supplying callable) when creating the client.

### Token TTL

- Access tokens are **short-lived** — typically expire in 1 hour.
- User authentication flows (Web App, SPA, Native App) also return a **refresh token** to obtain a new access token without re-sign-in. Refresh tokens are longer-lived but eventually expire.
- **Server-to-Server has no refresh tokens.** The client credentials themselves never expire (unless manually rotated), so the application can always request a new access token.
- The Frame.io SDKs handle token refresh automatically.

### Scopes

Default scopes used by the Frame.io SDKs:

| Flow | Default Scopes |
|---|---|
| **Server-to-Server** | `openid AdobeID frame.s2s.all` |
| **User Authentication** (Web App, SPA, Native App) | `openid email profile offline_access additional_info.roles` |

The `offline_access` scope is required for user authentication flows to receive a refresh token. Without it, you'll only get an access token and users will need to re-authenticate when it expires.

---

## Legacy Developer Tokens

For V4-migrated accounts that are **not yet administered via the Adobe Admin Console**, you can continue to use Legacy Developer Tokens managed in the [Frame.io developer site](https://developer.frame.io/app/tokens). Pass the token directly to the SDK:

```python
from frameio import Frameio

client = Frameio(
    token="YOUR_LEGACY_DEVELOPER_TOKEN",
    headers={"x-frameio-legacy-token-auth": "true"},
)
```

When using a legacy developer token with the V4 API, you must add the `x-frameio-legacy-token-auth` header with a value of `true` to all API requests. If using the SDK, set it via the client's request options.

Legacy developer tokens do not expire, but they are a transitional mechanism. For new integrations and production workloads, use one of the OAuth 2.0 flows. Enterprise customers migrating from Frame.io Legacy to V4 should contact their CSM for help getting set up with the legacy developer token and V4.

See the [Migration Guide](https://next.developer.frame.io/platform/docs/resources/migration#authentication) for details on transitioning from legacy tokens to Adobe IMS authentication.
