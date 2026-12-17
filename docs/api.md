# Heimdall API

Heimdall's JSON API lives under `/api`. The browser app uses it with a session cookie; scripts and
agents use it with a personal API token. The full route list is generated from the code and served
to authenticated callers at `GET /api/openapi.json` (OpenAPI 3.1). A test fails when a route is
served but not documented, or documented but not served. The cutover, cutover list, row, site and
switch reads have typed response schemas (`components.schemas`), built from the same types the server
writes and checked against real responses by a test; the other routes are described as objects.

## Authentication

| Caller | How | Notes |
|---|---|---|
| Browser | `heimdall_session` cookie | State-changing requests must carry the configured `Origin`. |
| Script or agent | `Authorization: Bearer hmd_...` | `X-Api-Key: hmd_...` is accepted as an alias. |

- Sending a token and a session cookie together, or two different tokens, answers 400
  `conflicting_credentials`.
- Any token that is unknown, expired, revoked, or whose owner is disabled answers 401
  `invalid_token` (the reason is not revealed).
- Repeated bad tokens from one client address answer 429 `rate_limited` with `Retry-After`. While an
  address is throttled every token request from it is refused before the token is looked up, valid
  tokens included, until the budget refills (about 3 seconds per failure). Clients behind one shared
  address (NAT, proxy) share that budget, so one client sending bad tokens can hold the others back
  for a while; session sign-ins are not affected. Each token also has a request budget (about 10
  requests per second, bursts of 120).

## API tokens

Tokens belong to the account that created them and act as that account, narrowed by their
capabilities. Manage your own tokens from a signed-in session (these routes never accept a token):

| Route | What it does |
|---|---|
| `GET /api/tokens` | Your tokens (live, or ended in the last 30 days). Never includes a secret. |
| `POST /api/tokens` | `{"name","capabilities":[...],"expires_in_days"}` (default 90, at most 365). Answers 201 with `token` and `secret`. The secret is shown this once. |
| `POST /api/tokens/{id}/rotate` | Issues a successor with the same name and capabilities and a fresh 90-day life. The old token keeps working for `grace_hours` (default 24, at most 168), so two are live while a client switches. A token whose successor is still live cannot be rotated again (409 `already_rotated`); revoke the successor first. |
| `DELETE /api/tokens/{id}` | Revokes the token now. |

An account may hold at most 10 live tokens (409 `too_many_tokens`). Only the SHA-256 of a secret is
stored. Creating, rotating and revoking are audited.

## Capabilities

A capability is named `domain.action` and says what is allowed. Every route that accepts a token
declares one (`x-capability` in the OpenAPI document). A token on a route without one answers 403
`token_not_accepted`; a token without the route's capability answers 403 `insufficient_scope`. On
every request the owner's current role is checked as well, through the same role checks a session
goes through, so a token can never do more than its owner can do now. That includes cutover
membership: a token reaches a cutover when its owner may open it, through the global role or as a
member or operator of that cutover. A token of a `schedule` user gets the schedule fields from
`GET /api/cutovers` and 403 everywhere inside a cutover unless its owner is a member of it.

| Capability | Allows |
|---|---|
| `account.read` | `GET /api/auth/me` |
| `api.read` | `GET /api/openapi.json`, `GET /api/integrations` (discovery) |
| `cutovers.read` | Cutovers, phases, cables, events, contacts, links, meetings, summary |
| `rows.read` | Rows of a cutover and their observations |
| `live.read` | Live watch state, thresholds, receive-power history |
| `precheck.read` | Pre-check results |
| `reports.read` | Reports (JSON, XLSX, PDF) |
| `sites.read` | Sites and switches |
| `mcp.invoke` | `POST /mcp` (see [mcp.md](mcp.md)) |

All capabilities are reads in this release. Changes to the plan are made in the web app. Heimdall
never writes to network devices; any future write through the API will go plan, approve, apply.

## Discovery

`GET /api/integrations` (any signed-in role, the `schedule` role included, or a token with `api.read`)
describes this app:

```json
{
  "app": {"id": "heimdall", "name": "Heimdall", "version": "0.8.0"},
  "contract": {"name": "app-contract", "version": "1-draft"},
  "links": {"openapi": "/api/openapi.json", "mcp": "/mcp", "docs": "/llms.txt"},
  "capabilities": [{"name": "cutovers.read", "description": "..."}],
  "contracts": []
}
```

An administrator signed in to the web app also gets the integration settings (`seshat`, `netbox`,
`acs`, `m365`) in the same body, as before. Every other caller, a `schedule` user included, gets
the discovery keys only.

## Errors

```json
{"error": {"code": "validation_failed", "message": "Check the highlighted fields.", "fields": {"name": "..."}}}
```

`code` is snake_case; `fields` appears on validation failures. Rate limits answer 429 with
`Retry-After` (seconds).

## Pagination

List routes take `limit` (default 100, at most 1000) and `offset`, and answer
`{<items>, "total", "limit", "offset"}`.
