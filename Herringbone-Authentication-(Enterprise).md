# Herringbone Auth (Enterprise)

Herringbone Enterprise Auth is an extension of the Core / Free Auth service.

Enterprise does not replace the Core Auth routers. The Core Auth application loads the normal Core routers first, then attempts to import an Enterprise registration function. When the Enterprise package is present, it appends Enterprise organization routes to the same FastAPI app.

This means Enterprise Auth keeps the Core behavior for:

- user registration and login
- user JWTs and short-lived context JWTs
- scope listing and user administration
- robot service accounts
- service JWTs
- ingestion key management
- health checks

Enterprise adds organization-aware authentication and context management on top of that Core base.

## How the Extension Works

The Core Auth application starts by loading the Core routers:

```python
app.include_router(auth.router)
app.include_router(users.router)
app.include_router(services.router)
app.include_router(ingestion.router)
```

After the Core routers are loaded, the app tries to load the Enterprise package:

```python
try:
    from app.enterprise import register_enterprise
    register_enterprise(app)
except ImportError:
    print("Core Mode.")
```

The Enterprise image is built from the Core Auth image and copies the Enterprise package into the application:

```dockerfile
FROM quay.io/herringbone/herringbone-auth:<core-image>

ENV HB_ENTERPRISE=true

COPY herringbone/auth/app/ /app-root/app/enterprise/
```

The Enterprise package exposes `register_enterprise`:

```python
from .register import register_enterprise
```

And `register_enterprise` attaches the Enterprise organization router:

```python
from fastapi import FastAPI
from .orgs.orgs import router as orgs_router

print("Enterprise enabled.")

def register_enterprise(app: FastAPI):
    app.include_router(orgs_router)
```

## Mode Behavior

| Mode | Enterprise package present | `HB_ENTERPRISE` | Behavior |
|---|---:|---:|---|
| Core / Free | No | `false` | Only Core Auth routes are loaded. Default context is allowed. |
| Enterprise | Yes | `true` | Core Auth routes are loaded, then Enterprise organization routes are added. Non-default organization contexts are enforced where required. |

## Core Routes That Still Exist in Enterprise

Enterprise Auth keeps the Core routes because it extends the same application.

| Area | Routes | Purpose |
|---|---|---|
| Login / tokens | `/herringbone/auth/login`, `/herringbone/auth/context-token` | User login and context-token creation. |
| Users | `/herringbone/auth/register`, `/herringbone/auth/users`, `/herringbone/auth/users/scopes`, `/herringbone/auth/users` delete | User lifecycle and scope management. |
| Scopes | `/herringbone/auth/scopes` | Lists available scopes from MongoDB. |
| Robot service accounts | `/herringbone/auth/services/internal/register`, `/herringbone/auth/services/register`, `/herringbone/auth/services`, `/herringbone/auth/services/scopes/set`, `/herringbone/auth/service-token`, `/herringbone/auth/services/internal/token`, `/herringbone/auth/services/{service_name}` | Registers robot identities and mints service JWTs. |
| Ingestion keys | `/herringbone/auth/ingestion-keys` get/post/delete | Creates, lists, and revokes ingestion keys. |
| Health | `/herringbone/auth/healthz`, `/herringbone/auth/readyz` | Health and readiness checks. |

## Enterprise Routes Added

Enterprise adds routes under:

```text
/herringbone/auth/enterprise
```

| Route | Method | Purpose |
|---|---:|---|
| `/platform/claim` | `POST` | Claims the seeded `platform` organization owner using the bootstrap token. |
| `/orgs` | `POST` | Creates a new organization. Must be performed from the platform organization context. |
| `/orgs` | `GET` | Lists organization contexts available to the authenticated user. |
| `/orgs/{org_id}` | `GET` | Reads the current organization context. The selected context must match `org_id`. |
| `/members` | `POST` | Adds or reactivates a user as a member of the current organization. |
| `/members` | `GET` | Lists active members of the current organization. |
| `/members/{user_id}` | `DELETE` | Removes a member from the current organization. |
| `/me` | `GET` | Returns the authenticated user and the organization contexts they can access. |

## Enterprise Context Model

Core Auth uses the default context:

```text
default
```

Enterprise Auth uses MongoDB organization IDs as context IDs. Each active organization becomes a selectable context.

Enterprise routes reject the default context for organization operations. The Enterprise route dependency requires:

- an authenticated user identity
- a non-default `context_id`
- a valid organization document
- an active membership for the user in that organization

When those checks pass, the request receives:

```python
request.state.context_id = context_id
request.state.org_role = member.role
```

The Enterprise context resolver returns:

```json
{
  "context_id": "<organization object id>",
  "slug": "acme",
  "role": "owner",
  "identity": "<user identity>",
  "org_scopes": ["orgs:read", "orgs:members:read"]
}
```

## Context Token Flow

Enterprise uses the Core `/herringbone/auth/context-token` route, but Core changes behavior when `HB_ENTERPRISE=true` and the requested context is not `default`.

The user flow is:

1. Log in through the normal Core login route.
2. Call `/herringbone/auth/enterprise/me` to discover available organization contexts.
3. Pick an organization context.
4. Request a context token for that `context_id`.
5. Use the context token when calling Herringbone services.

A context can be requested in the request body:

```json
{
  "context_id": "<organization object id>"
}
```

Or through one of these headers:

```text
X-Context-Id
X-Herringbone-Org
X-Herringbone-Context
```

When Enterprise context validation succeeds, the context token includes:

```json
{
  "typ": "context",
  "context_id": "<organization object id>",
  "role": "owner",
  "global_scopes": ["..."],
  "org_scopes": ["..."],
  "scope": ["merged", "effective", "scopes"]
}
```

The context token is short-lived and is the token downstream services should use for context-scoped requests.

## Platform Organization

Enterprise expects a seeded organization with:

```json
{
  "slug": "platform",
  "status": "active"
}
```

The platform organization is special. It is used to administer other organizations.

The `/platform/claim` route lets the first platform owner claim the platform organization by sending:

```text
x-bootstrap-token: <bootstrap token>
```

The bootstrap token is loaded from either:

```text
BOOTSTRAP_TOKEN_FILE
```

or:

```text
BOOTSTRAP_TOKEN
```

If the platform organization does not exist, platform claim and organization creation fail with a platform initialization error.

## Organization Creation

New organizations are created through:

```text
POST /herringbone/auth/enterprise/orgs
```

Example request:

```json
{
  "name": "Acme Security",
  "slug": "acme"
}
```

Creation rules:

- the caller must be operating inside the `platform` organization context
- the caller must be a user identity
- the caller must have `*`, `platform:admin`, or `orgs:create`
- the organization slug is normalized to lowercase and spaces become dashes
- duplicate organization slugs are rejected

When an organization is created:

- a document is written to `organizations`
- the new organization `_id` becomes the `context_id`
- the creating user is added to `organization_members` as `owner`
- the membership document is written under the new organization context

## Organization Membership

Membership is stored in `organization_members`.

A membership connects a global user account to one organization context.

Important fields:

| Field | Purpose |
|---|---|
| `org_id` | The organization ObjectId. |
| `user_id` | The global user ObjectId from `users`. |
| `role` | `owner`, `admin`, or `member`. |
| `scopes` | Organization-level scopes for this membership. |
| `status` | Usually `active` or `removed`. |
| `context_id` | The organization context where the membership belongs. |

Default organization scopes are role-based:

| Role | Default org scopes |
|---|---|
| `owner` | `orgs:read`, `orgs:members:read`, `orgs:members:write` |
| `admin` | `orgs:read`, `orgs:members:read`, `orgs:members:write` |
| `member` | `orgs:read` |

Custom membership scopes are merged with the defaults and de-duplicated.

## Member Management

Members are managed inside the currently selected organization context.

### Add or reactivate a member

```text
POST /herringbone/auth/enterprise/members
```

Example:

```json
{
  "email": "user@example.com",
  "role": "member",
  "scopes": ["logs:read", "search:query"]
}
```

Rules:

- caller must be `owner` or `admin`
- caller must have `orgs:members:write`
- target user must already exist in the global `users` collection
- role must be `owner`, `admin`, or `member`
- removed memberships can be reactivated

### List members

```text
GET /herringbone/auth/enterprise/members
```

Rules:

- caller must be in the organization context
- caller must have `orgs:members:read`

### Remove a member

```text
DELETE /herringbone/auth/enterprise/members/{user_id}
```

Rules:

- caller must be `owner` or `admin`
- caller must have `orgs:members:write`
- the last active owner cannot be removed
- an owner cannot remove themselves as owner through this route

Removal marks the membership as removed instead of deleting the user account.

## Users in Enterprise

Users still live in the Core `users` collection under the default context.

Enterprise does not create separate user records per organization. Instead:

- users are global
- organizations are contexts
- `organization_members` links users to contexts
- org roles and org scopes are stored on the membership

When listing users in Enterprise mode with a non-default context, the Core users route changes behavior:

- it reads active members from `organization_members`
- it loads the matching users from the global `users` collection
- it returns global scopes, org scopes, and role

When updating user scopes in Enterprise mode with a non-default context, the route updates the member scopes in `organization_members` instead of replacing the global user scopes.

## Robot Service Accounts in Enterprise

Service accounts are robot identities for services, automations, integrations, and machine-to-machine access.

There are two practical categories:

| Type | Context | Purpose |
|---|---|---|
| Platform/internal robot service accounts | `default` | Internal Herringbone services. |
| Context-scoped robot service accounts | organization context | Automation or service access scoped to one organization. |

In Core / Free mode, context-scoped robot service accounts may live in `default`.

In Enterprise mode, `HB_ENTERPRISE=true` changes the Core service-account behavior:

- internal platform service accounts still live in `default`
- non-internal robot service accounts require a non-default organization context
- listing robot service accounts only returns accounts in the active context
- service JWTs are minted with the selected `context_id`

The current implementation uses internal field names such as `owner_type: "customer"` for non-internal service accounts. In user-facing documentation, these should be described as context-scoped robot service accounts.

## Ingestion Keys in Enterprise

The Core ingestion-key routes remain active in Enterprise.

Ingestion keys are used by receivers and forwarders to map incoming events to a context.

The key itself is only returned once at creation time. The stored database record contains a SHA-256 hash of the key.

A receiver can use the key to resolve the correct `context_id` before writing events.

## Database Collections

| Collection | Purpose |
|---|---|
| `users` | Global user accounts. Stored under the default context. |
| `organizations` | Enterprise organization records. |
| `organization_members` | Links users to organization contexts with role and org scopes. |
| `service_accounts` | Robot service account records. Internal accounts use `default`; context-scoped accounts use an org context in Enterprise. |
| `ingestion_keys` | Hashed ingestion keys mapped to contexts. |
| `scopes` | Scope catalog used by the UI and Auth APIs. |
| `audit_log` | Auth and organization audit events. |

## Environment Settings

| Setting | Purpose |
|---|---|
| `HB_ENTERPRISE=true` | Enables Enterprise context behavior in Core Auth routes. |
| `MONGO_HOST` | MongoDB host. |
| `MONGO_PORT` | MongoDB port. |
| `MONGO_USER` | MongoDB username. |
| `MONGO_PASS` | MongoDB password. |
| `DB_NAME` | Main Herringbone database. |
| `AUTH_DB` | MongoDB auth source. |
| `BOOTSTRAP_TOKEN_FILE` | File containing the bootstrap token. Preferred for deployments. |
| `BOOTSTRAP_TOKEN` | Bootstrap token value. Useful for local development. |

The Enterprise compose file also mounts JWT and service-token secrets. Runtime code should use mounted secret files instead of embedding secrets directly in compose or source code.

## Architecture

```mermaid
flowchart LR

subgraph Core[Core Auth]
  AUTH[auth router]
  USERS[users router]
  SVC[services router]
  ING[ingestion router]
end

subgraph Enterprise[Enterprise Extension]
  REG[register_enterprise]
  ORGS[enterprise orgs router]
end

subgraph DB[MongoDB]
  U[(users)]
  O[(organizations)]
  M[(organization_members)]
  SA[(service_accounts)]
  IK[(ingestion_keys)]
  A[(audit_log)]
end

APP[FastAPI app]

AUTH --> APP
USERS --> APP
SVC --> APP
ING --> APP
REG --> ORGS
ORGS --> APP

AUTH --> U
USERS --> U
SVC --> SA
ING --> IK
ORGS --> O
ORGS --> M
AUTH --> A
USERS --> A
SVC --> A
ING --> A
ORGS --> A
```

## Important Operational Notes

- Enterprise Auth is still the same Core Auth app at runtime.
- Enterprise only works when the Enterprise package is present at `app.enterprise`.
- `HB_ENTERPRISE=true` is what tells Core routes to enforce Enterprise context behavior.
- Enterprise organization routes reject the `default` context.
- Organization context IDs are MongoDB ObjectIds from the `organizations` collection.
- Users remain global; memberships make users available inside organization contexts.
- Context tokens are the bridge between global login and organization-scoped access.
- Robot service accounts should be described as machine identities, not customer accounts.
- Platform organization seeding is required before `/platform/claim` and `/orgs` can work.