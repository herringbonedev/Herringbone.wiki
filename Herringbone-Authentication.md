# Herringbone Auth

Herringbone Auth is the authentication, authorization, service account, and ingestion-key control plane for Herringbone.

It is responsible for:

- registering and authenticating users
- issuing user JWTs
- issuing short-lived context tokens
- managing user scopes
- managing customer service accounts
- managing internal/platform service accounts
- issuing service JWTs
- creating and revoking ingestion keys
- enforcing context-aware access controls
- writing audit events for security-sensitive actions

The service is a FastAPI application mounted under:

```text
/herringbone/auth
```

## Components

The Auth service is split into four core routers:

| Router | Purpose |
|---|---|
| `auth` | Login, context-token creation, and scope listing. |
| `users` | User registration, login, context-token creation, user listing, user scope updates, and user deletion. |
| `services` | Customer and internal service account registration, service token creation, service scope updates, and service deletion. |
| `ingestion` | Ingestion key creation, listing, revocation, and health checks. |

Core routers are always loaded. Enterprise extensions are loaded only if `app.enterprise.register_enterprise` can be imported.

```python
try:
    from app.enterprise import register_enterprise
    register_enterprise(app)
except ImportError:
    print("Core Mode.")
```

## Core vs Enterprise Behavior

Auth supports both Core and Enterprise behavior.

| Mode | Behavior |
|---|---|
| Core / Free | Uses the default context: `default`. Customer service accounts can exist in `default`. |
| Enterprise | Customer-owned service accounts require a non-default organization context. Platform/internal service accounts still live in `default`. |

Enterprise mode is controlled by:

```bash
HB_ENTERPRISE=true
```

When `HB_ENTERPRISE=true` and a requested context is not `default`, Auth attempts to resolve organization membership through the enterprise module before issuing context tokens.

## MongoDB Collections

Auth uses MongoDB as its control-plane database.

| Collection | Purpose |
|---|---|
| `users` | Stores user accounts, password hashes, and global scopes. |
| `scopes` | Stores known scope metadata for UI/API display. |
| `service_accounts` | Stores internal and customer service account definitions. |
| `ingestion_keys` | Stores hashed ingestion keys by context. |
| `organization_members` | Used in Enterprise mode to resolve organization users, roles, and org scopes. |
| `audit_log` | Written through `AuditLogger` for security-sensitive activity. |

## Environment Settings

```bash
MONGO_HOST=
MONGO_PORT=
MONGO_USER=
MONGO_PASS=
DB_NAME=
AUTH_DB=
HB_ENTERPRISE=false
BOOTSTRAP_TOKEN=
BOOTSTRAP_TOKEN_FILE=
```

Auth also reads runtime secret files for JWT signing:

| Secret path | Purpose |
|---|---|
| `/run/secrets/jwt_secret` | HS256 secret used for user and context JWTs. |
| `/run/secrets/service_jwt_private_key` | RS256 private key used for service JWTs. |

## Password Hashing

User passwords are stored using PBKDF2-HMAC-SHA256.

| Setting | Value |
|---|---|
| Algorithm | `PBKDF2-HMAC-SHA256` |
| Iterations | `310000` |
| Salt size | `16` bytes |
| Compare method | `secrets.compare_digest` |

The stored password hash is base64-encoded and contains the salt followed by the derived key.

## Token Types

Auth issues three major token types.

| Token type | JWT `typ` | Algorithm | Lifetime | Purpose |
|---|---|---|---|---|
| User token | `user` | `HS256` | 24 hours | Base user authentication token. |
| Context token | `context` | `HS256` | 5 minutes | Short-lived token for a selected context/org. |
| Service token | `service` | `RS256` | 365 days | Token for service-to-service authentication. |

### User Token Claims

User tokens are created on login.

```json
{
  "sub": "<user_id>",
  "email": "admin@herringbone.dev",
  "scope": ["*"],
  "typ": "user",
  "context_id": "default",
  "iat": 1710000000,
  "exp": 1710086400
}
```

### Context Token Claims

Context tokens are short-lived and include context-specific information.

```json
{
  "sub": "<user_id>",
  "email": "admin@herringbone.dev",
  "scope": ["logs:read", "search:query"],
  "typ": "context",
  "context_id": "default",
  "role": null,
  "global_scopes": ["logs:read"],
  "org_scopes": [],
  "iat": 1710000000,
  "exp": 1710000300
}
```

In Enterprise mode, context tokens can include organization role and organization-specific scopes.

### Service Token Claims

Service tokens are signed with RS256 and include an audience of `herringbone-services`.

```json
{
  "iss": "herringbone-auth",
  "sub": "<service_account_id>",
  "service": "parser-enrichment",
  "scope": ["parser:results:write"],
  "typ": "service",
  "aud": "herringbone-services",
  "context_id": "default",
  "iat": 1710000000,
  "exp": 1741536000
}
```

Auth refuses to mint service tokens if the service-token creation function does not support `context_id`.

## User Bootstrap and Registration

### First User Bootstrap

When no users exist in the `default` context, Auth requires a bootstrap token to create the first user.

The bootstrap token is read from:

1. `BOOTSTRAP_TOKEN_FILE`, if set and the file exists
2. `BOOTSTRAP_TOKEN`, otherwise

The first user receives wildcard scope:

```json
["*"]
```

### Register User

```http
POST /herringbone/auth/register
```

Creates a user in the `default` context.

Request:

```json
{
  "email": "admin@herringbone.dev",
  "password": "minimum-8-chars",
  "scopes": ["logs:read", "search:query"]
}
```

Behavior:

- If this is the first user, `x-bootstrap-token` is required.
- If users already exist, the caller must be authenticated and have `*` or `platform:admin`.
- Passwords must be 8 to 72 characters.
- Duplicate emails are rejected.
- If no scopes are provided for non-first users, Auth assigns a default read-oriented scope set.

Default non-first-user scopes:

```json
[
  "detections:rules:read",
  "parser:cards:read",
  "dashboard:read",
  "logs:read",
  "search:query",
  "incidents:read"
]
```

## Login

```http
POST /herringbone/auth/login
```

Authenticates a user from the `users` collection in the `default` context.

Request:

```json
{
  "email": "admin@herringbone.dev",
  "password": "minimum-8-chars"
}
```

Response:

```json
{
  "token": "<user_jwt>",
  "access_token": "<user_jwt>",
  "context_token": "<default_context_jwt>",
  "token_type": "bearer"
}
```

On successful login, Auth returns both a user token and a default context token.

## Context Tokens

```http
POST /herringbone/auth/context-token
```

Creates a short-lived context token for the authenticated user.

The requested context can come from the JSON body or headers:

1. `context_id` in the JSON body
2. `X-Context-Id`
3. `X-Herringbone-Org`
4. `X-Herringbone-Context`
5. fallback to `default`

Request:

```json
{
  "context_id": "default"
}
```

Response:

```json
{
  "token": "<context_jwt>",
  "access_token": "<context_jwt>",
  "token_type": "bearer",
  "context_id": "default",
  "scopes": ["logs:read", "search:query"],
  "role": null
}
```

In Enterprise mode, non-default contexts are resolved through the enterprise organization context module. Global scopes and organization scopes are merged and de-duplicated for the context token.

## Scopes API

```http
GET /herringbone/auth/scopes
```

Returns known scopes from the `scopes` collection.

Response shape:

```json
{
  "count": 1,
  "scopes": [
    {
      "scope": "logs:read",
      "category": "logs",
      "action": "read",
      "description": "Read logs",
      "tier": "free",
      "ui_group": "Logs",
      "order": 10
    }
  ]
}
```

## User Management

### List Users

```http
GET /herringbone/auth/users
```

Lists users visible in the current context.

Behavior:

- In Core or `default`, Auth lists all users from the `users` collection in the `default` context.
- In Enterprise non-default contexts, Auth lists active organization members from `organization_members`, then loads matching users from `users`.
- The response includes global scopes, org scopes, role, and effective scopes.

Response:

```json
{
  "count": 1,
  "users": [
    {
      "email": "admin@herringbone.dev",
      "scopes": ["logs:read"],
      "global_scopes": ["*"],
      "org_scopes": ["logs:read"],
      "role": "member"
    }
  ]
}
```

### Update User Scopes

```http
POST /herringbone/auth/users/scopes
```

Updates a user's scopes.

Request:

```json
{
  "email": "user@example.com",
  "scopes": ["logs:read", "search:query"]
}
```

Behavior:

- In Core or `default`, updates the user's global `users.scopes` field.
- In Enterprise non-default contexts, updates the member's `organization_members.scopes` field.
- Assigning `*` or `platform:admin` requires the caller to already have `*` or `platform:admin`.
- Assigning `org:admin` requires `*`, `platform:admin`, or `org:admin`.

### Delete User

```http
DELETE /herringbone/auth/users
```

Deletes a user from the `users` collection in the `default` context.

Request:

```json
{
  "email": "user@example.com"
}
```

This route requires `platform:admin`.

## Service Accounts

Auth supports two service account classes:

| Type | Stored context | Purpose |
|---|---|---|
| Internal/platform service account | `default` | Herringbone platform services. |
| Customer service account | Current customer/org context | User-created service accounts. |

All service accounts are stored in the `service_accounts` collection.

### Internal Service Registration

```http
POST /herringbone/auth/services/internal/register
```

Registers a platform/internal service account in the `default` context.

Requires wildcard scope `*`.

Request:

```json
{
  "service_name": "parser-enrichment",
  "scopes": ["parser:results:read", "parser:results:write"]
}
```

Stored document shape:

```json
{
  "service_name": "parser-enrichment",
  "service_id": "parser-enrichment",
  "owner_type": "platform",
  "internal": true,
  "context_id": "default",
  "scopes": ["parser:results:read", "parser:results:write"],
  "enabled": true,
  "created_at": "<datetime>"
}
```

### Internal Service Token

```http
POST /herringbone/auth/services/internal/token
```

Mints an RS256 service JWT for an enabled internal service account.

Requires wildcard scope `*`.

Request:

```json
{
  "service": "parser-enrichment",
  "scopes": ["parser:results:write"]
}
```

The requested token scopes must be within the scopes granted to the service account unless the service account has `*`.

### Customer Service Registration

```http
POST /herringbone/auth/services/register
```

Registers a customer/user-created service account.

Request:

```json
{
  "service_name": "customer-forwarder",
  "scopes": ["logs:ingest"]
}
```

Behavior:

- Requires `orgs:keys:write`.
- Requires a user identity.
- Core allows the service account in `default`.
- Enterprise requires a non-default organization context.
- Duplicate service names within the same context are rejected.

Stored document shape:

```json
{
  "service_name": "customer-forwarder",
  "service_id": "customer-forwarder",
  "owner_type": "customer",
  "internal": false,
  "context_id": "<context_id>",
  "scopes": ["logs:ingest"],
  "enabled": true,
  "created_at": "<datetime>",
  "created_by": "admin@herringbone.dev"
}
```

### List Customer Services

```http
GET /herringbone/auth/services
```

Lists customer service accounts in the current context.

Requires `orgs:keys:read`.

Internal/platform service accounts are excluded.

### Set Customer Service Scopes

```http
POST /herringbone/auth/services/scopes/set
```

Updates the granted scopes on a customer service account.

Requires `orgs:keys:write`.

Request:

```json
{
  "service_name": "customer-forwarder",
  "scopes": ["logs:ingest", "logs:read"]
}
```

The same admin-scope assignment protection applies here:

- assigning `*` or `platform:admin` requires `*` or `platform:admin`
- assigning `org:admin` requires `*`, `platform:admin`, or `org:admin`

### Customer Service Token

```http
POST /herringbone/auth/service-token
```

Mints an RS256 service JWT for a customer service account in the current context.

Requires `orgs:keys:write`.

Request:

```json
{
  "service": "customer-forwarder",
  "scopes": ["logs:ingest"]
}
```

The requested scopes must be within the scopes granted to the service account unless the service account has `*`.

Response:

```json
{
  "access_token": "<service_jwt>",
  "token_type": "bearer",
  "context_id": "<context_id>"
}
```

### Delete Customer Service

```http
DELETE /herringbone/auth/services/{service_name}
```

Deletes a customer service account from the current context.

Requires `orgs:keys:write`.

Internal/platform service accounts are not deleted through this route.

## Ingestion Keys

Ingestion keys are high-entropy API keys used by receivers or clients to associate incoming logs with an organization context.

Raw keys are only returned once at creation time. Auth stores only the SHA-256 hash.

| Setting | Value |
|---|---|
| Prefix | `hb_ingest_` |
| Random bytes | `32` |
| Stored value | SHA-256 hash |
| Collection | `ingestion_keys` |

### List Ingestion Keys

```http
GET /herringbone/auth/ingestion-keys
```

Lists ingestion keys for the current organization context.

Requires:

- user identity
- `orgs:keys:read`
- non-default context

Response:

```json
{
  "count": 1,
  "keys": [
    {
      "id": "<key_id>",
      "enabled": true,
      "created_at": "2026-01-01T00:00:00+00:00",
      "created_by": "admin@herringbone.dev"
    }
  ]
}
```

### Create Ingestion Key

```http
POST /herringbone/auth/ingestion-keys
```

Creates an ingestion key for the current organization context.

Requires:

- user identity
- `orgs:keys:write`
- non-default context

Response:

```json
{
  "ok": true,
  "key": "hb_ingest_<secret>"
}
```

Stored document shape:

```json
{
  "key_hash": "<sha256>",
  "context_id": "<context_id>",
  "enabled": true,
  "created_at": "<datetime>",
  "created_by": "admin@herringbone.dev"
}
```

### Revoke Ingestion Key

```http
DELETE /herringbone/auth/ingestion-keys/{key_id}
```

Revokes an ingestion key by setting:

```json
{
  "enabled": false
}
```

The document is not deleted.

Requires:

- user identity
- `orgs:keys:write`
- non-default context

## Health Checks

### Health

```http
GET /herringbone/auth/healthz
```

Response:

```json
{
  "ok": true,
  "service": "herringbone-auth"
}
```

### Readiness

```http
GET /herringbone/auth/readyz
```

Opens a MongoDB connection and returns collection names.

Response:

```json
{
  "ok": true,
  "collections": ["users", "service_accounts", "ingestion_keys"]
}
```

## Scope Assignment Guardrails

Auth prevents lower-privileged callers from assigning high-privilege scopes.

| Requested scope | Required caller scope |
|---|---|
| `*` | `*` or `platform:admin` |
| `platform:admin` | `*` or `platform:admin` |
| `org:admin` | `*`, `platform:admin`, or `org:admin` |

These checks are used when assigning user scopes and service account scopes.

## Audit Events

Auth writes audit events for important security actions.

Examples include:

| Event | Trigger |
|---|---|
| `user_register_success` | User successfully registered. |
| `user_register_denied` | User registration denied. |
| `user_login_success` | User successfully logged in. |
| `user_login_failed` | Login failed. |
| `context_token_created` | Context token issued. |
| `context_token_denied` | Context token denied. |
| `scopes_list` | Scopes listed. |
| `users_list` | Users listed. |
| `user_scopes_updated` | User scopes changed. |
| `user_deleted` | User deleted. |
| `internal_service_registered` | Internal service account registered. |
| `internal_service_token_created` | Internal service token issued. |
| `customer_service_registered` | Customer service account registered. |
| `customer_services_listed` | Customer service accounts listed. |
| `customer_service_scopes_updated` | Customer service scopes updated. |
| `customer_service_token_created` | Customer service token issued. |
| `customer_service_deleted` | Customer service account deleted. |
| `ingestion_key_created` | Ingestion key created. |
| `ingestion_key_revoked` | Ingestion key revoked. |
| `ingestion_key_denied` | Ingestion key action denied. |

Some routes explicitly set `request.state.context_id` so audit logs stay context-aware even when platform/root dependencies are used instead of normal context resolution.

## Architecture Diagram

```mermaid
flowchart LR

subgraph API[Herringbone Auth API]
  AUTH[auth router]
  USERS[users router]
  SVC[services router]
  ING[ingestion router]
end

subgraph SEC[Security]
  PW[PBKDF2 password hashing]
  UJWT[HS256 user JWT]
  CJWT[HS256 context JWT]
  SJWT[RS256 service JWT]
  IKEY[SHA-256 ingestion key hash]
end

subgraph DB[MongoDB]
  U[(users)]
  SC[(scopes)]
  SA[(service_accounts)]
  IK[(ingestion_keys)]
  OM[(organization_members)]
  AUD[(audit_log)]
end

AUTH --> UJWT
AUTH --> CJWT
AUTH --> U
AUTH --> SC

USERS --> PW
USERS --> U
USERS --> OM

SVC --> SJWT
SVC --> SA

ING --> IKEY
ING --> IK

AUTH --> AUD
USERS --> AUD
SVC --> AUD
ING --> AUD
```

## Operational Notes

- User and context JWTs require `/run/secrets/jwt_secret`.
- Service JWTs require `/run/secrets/service_jwt_private_key`.
- First-user bootstrap requires `x-bootstrap-token` when no users exist.
- User accounts are stored in the `default` context.
- Core/free deployments use `context_id="default"`.
- Enterprise deployments use non-default organization contexts for customer-owned service accounts and ingestion keys.
- Ingestion keys are never stored in plaintext.
- Ingestion key revoke disables the key instead of deleting it.
- Customer service token requests cannot exceed the scopes granted to that service account.
- Internal service accounts and customer service accounts are intentionally separate.

## Current Code Notes

- `auth.py` and `users.py` both define `POST /login` and `POST /context-token`. They currently implement the same behavior. The wiki documents the route behavior once to avoid duplicate user-facing documentation.
- The ingestion-key routes require a non-default context. In Core/free mode, customer-owned service accounts can exist in `default`, but ingestion key creation still requires an organization context.
- Enterprise organization routes are not included in this archive. The core app only loads them when the optional enterprise module is present.