# Amesio Postman collection

A [Postman](https://www.postman.com) collection (format v2.1) with one request
per operation of the public Amesio API, converted from the Amesio OpenAPI
document (https://github.com/amesio/amesio-openapi). Use it to try the API by
hand before writing code, or to reproduce a call you are debugging.

- API reference and guides: https://amesio.com/business/docs/api
- Server: `https://api.amesio.com`
- API version: `1`

## Files

| File | What it is |
|---|---|
| `collection.json` | The collection, named "Amesio - REST API", under a top-level `collection` key. |
| `LICENSE` | The licence the collection is published under. |

## Import

- **Postman**: Import, then pick `collection.json`.
- **Insomnia**: Import, then pick `collection.json` (Insomnia reads Postman
  v2.1 collections).
- **Newman** (command line):
  `npx newman run collection.json --env-var apiKey=$AMESIO_API_KEY`

## Variables

| Variable | Value |
|---|---|
| `baseUrl` | `https://api.amesio.com`. Every request is sent to `{{baseUrl}}`. |
| `apiKey` | Your workspace API key. Empty in the collection. |
| `clientId` | Your Amesio app's client id, for OAuth 2.0. Empty in the collection. |

Set `apiKey` in a Postman environment (as a secret) or as the variable's
current value, never as its initial value: a collection you share or export
carries the initial values of its variables.

## Authentication

### API key (the default)

The collection's authorization is an API key, sent in the `X-API-Key`
header from `{{apiKey}}`, and every request that accepts a key inherits it.
Create a key in the Amesio console, under Integrations, then Developers, with
only the scopes you want to try, then send `GET /v1/auth/whoami`: it answers
the key's id, its workspace and its scopes.

### OAuth 2.0 (optional)

An API key cannot call an elevated or critical operation, nor one on a
person's own data. These requests take an app's access token instead, and
carry their own OAuth 2.0 authorization:

- `DELETE /v1/apps/added-events/{externalRef}`
- `PATCH /v1/apps/added-events/{externalRef}`
- `POST /v1/events/{eventId}/invites`
- `POST /v1/events`
- `POST /v1/workspaces/{workspaceId}/bookings/{bookingId}/approve`
- `POST /v1/workspaces/{workspaceId}/bookings/{bookingId}/cancel`
- `POST /v1/workspaces/{workspaceId}/bookings/{bookingId}/check-in`
- `POST /v1/workspaces/{workspaceId}/bookings/{bookingId}/no-show`
- `POST /v1/workspaces/{workspaceId}/bookings/{bookingId}/reject`
- `POST /v1/workspaces/{workspaceId}/bookings/{bookingId}/reschedule`
- `POST /v1/workspaces/{workspaceId}/bookings`
- `POST /v1/workspaces/{workspaceId}/clients/upsert`
- `POST /v1/workspaces/{workspaceId}/clients`

To use an app's token on every request, set the collection's authorization
to OAuth 2.0 with:

| Field | Value |
|---|---|
| Grant type | Authorization Code (With PKCE) |
| Code challenge method | SHA-256 |
| Auth URL | `https://amesio.com/connect/install` |
| Access token URL | `https://identity.amesio.com/v1/apps/token` |
| Client ID | `{{clientId}}` |
| Scope | The scopes you need, space-separated (`bookings.read clients.read`, ...) |

Add Postman's callback URL to your app's redirect URIs first.

## Support

- Reference: https://amesio.com/business/docs/api
- Email: support@amesio.com
