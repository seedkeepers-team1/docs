# Seedkeepers Sprint I contracts

## Purpose and scope

The Sprint I walking skeleton demonstrates the reservation of seed packets.
An authenticated member browses available lots and reserves a quantity from
one lot. Catalog validates the request, reduces the available stock, stores
the reservation and publishes a reservation event after the database commits.
Transaction receives that event and records its identifier so repeated delivery
has no additional effect. Germination provides only the common service
infrastructure in this sprint. The order lifecycle, donor intake, lineage and
germination workflows belong to a later sprint. The three-business-service
baseline follows the printed assignment.

## Service boundaries

| Service | Port | Database | Edge prefix |
|---|---:|---|---|
| Edge | 9000 | Redis sessions | none |
| Catalog | 9001 | catalog | /catalog |
| Transaction | 9002 | transaction | /transaction |
| Germination | 9003 | germination | /germination |

Each business service owns its PostgreSQL database and Flyway migrations.
There are no cross-service database joins or shared domain-model libraries.
Edge is the reactive OAuth2 client and gateway. It removes the service prefix
before forwarding a request and relays the user's access token. Business
services are stateless OAuth2 resource servers; only their health endpoints
are public. Edge retains CSRF protection for browser-session writes.

## Identity and access

The Keycloak realm is Seedkeepers, and its issuer is
`http://keycloak:8080/realms/Seedkeepers`. Tokens include a `roles` claim mapped
to `ROLE_` authorities. The member role can browse and reserve lots. The
librarian role can browse lots, but cannot reserve on a member's behalf.
The diagnostic `/whoami` endpoint requires any authenticated principal.
The reservation owner is derived from the authenticated token's `sub` claim,
not from an identifier supplied in a request body. The username returned by
`/whoami` is the token's `preferred_username`, for display and diagnostics.

The local development users are `maya` and `milo` (member) and `lena`
(librarian). Their disposable development password is `password`.
`edge-service` is the confidential OIDC client; `seedkeepers-test` is the
public development client for obtaining direct test tokens. Never use these
accounts, credentials or the password grant in a deployed production system.

## HTTP interfaces

| Method and Edge path | Required role | Request body | Expected statuses |
|---|---|---|---|
| GET /user | authenticated | none | 200, 401 |
| GET /catalog/lots | member or librarian | none | 200, 401, 403 |
| POST /catalog/lots/{id}/reservations | member | packets, growingPlan | 201, 400, 401, 403, 404, 409 |
| GET /catalog/whoami | authenticated | none | 200, 401 |
| GET /transaction/whoami | authenticated | none | 200, 401 |
| GET /germination/whoami | authenticated | none | 200, 401 |
| GET /actuator/health/readiness (direct) | any | none | 200 ready; 503 not ready |
| GET /actuator/health/liveness (direct) | any | none | 200 live; 503 not live |

The direct Catalog paths are `/lots` and `/lots/{id}/reservations`. The
other services expose `/whoami` directly, as does Catalog. Use explicit
browser login at `/oauth2/authorization/keycloak`. Use the framework logout
form at `/logout`, which submits a CSRF-protected POST and initiates OIDC
logout. Edge can return 429 when an authenticated caller exceeds the
per-user rate limit. In the required Sprint I demo, reads use Edge and
state-changing requests use a direct bearer token against port 9001. This
avoids needing a browser CSRF token in the HTTPie write examples; it does not
disable CSRF at Edge. Writes through Edge are an optional bonus only.

### Browse available lots

`GET /catalog/lots` returns a JSON array of lot records with `id`, `variety`,
`packets` and `version`. Only lots with positive stock are returned, ordered
by variety. An empty result is a successful 200 response with an empty array.
The fixture migration creates three reproducible development lots: ID 1 has
five packets, ID 2 has one, and ID 3 has zero. There is no separate lot-creation
endpoint in the reference sprint. The fixtures are not production inventory.

### Reserve seed packets

The path parameter `id` is the Catalog lot identifier. The request is JSON.
`packets` must be a positive integer and `growingPlan` must be a nonblank
string of at most 1000 characters. Unknown request fields are ignored and
cannot replace the authenticated member identity.

```json
{
  "packets": 2,
  "growingPlan": "Home garden"
}
```

A successful reservation returns 201 and the persisted reservation record.
The response contains `id`, `lotId`, `memberId`, `packets`, `growingPlan` and
`reservedAt`. Identifiers for lots and reservations are JSON integers;
`memberId` is a string, and `reservedAt` is an ISO-8601 UTC instant.

The invariant is that stock cannot become negative. Catalog performs a
conditional SQL decrement and inserts the reservation in one local database
transaction. If no row changes, Catalog checks whether the lot exists and
returns 404 for an unknown lot or 409 for insufficient stock. Invalid input
returns 400, missing/invalid authentication returns 401, and an authenticated
principal without the required role receives 403. The 400, 404 and 409
business/validation errors use `application/problem+json` (RFC 9457).
Authentication and authorization failures use Spring Security's responses.
A rejected request must not change stock, insert a reservation or publish a
reservation event. Concurrent requests for the final packet cannot both
succeed, even if they originate from different service instances.

## Asynchronous event

Catalog publishes `SeedPacketsReserved` only after the successful reservation
transaction commits. The producer and consumer maintain independent Java
records that share this JSON contract, without a shared code library.

| Property | Value |
|---|---|
| Producer | catalog-service |
| Output binding | seedPacketsReserved-out-0 |
| RabbitMQ destination | seed-packets-reserved |
| Consumer | transaction-service |
| Input binding | seedPacketsReserved-in-0 |
| Consumer group | transaction-service |
| Durable queue | seed-packets-reserved.transaction-service |
| Content type | application/json |

The following payload illustrates the schema. Actual identifiers and timestamps
are generated at runtime; the example is not a recorded event.

```json
{
  "eventId": "e03b1d60-fd0e-4ed7-8a29-391b4d3c6d50",
  "reservationId": 1,
  "lotId": 1,
  "memberId": "example-subject",
  "packets": 2,
  "reservedAt": "2026-12-02T12:00:00Z"
}
```

`eventId` is a unique UUID string. `reservationId` and `lotId` are integer
identifiers owned by Catalog; `memberId` is the authenticated subject string;
`packets` is a positive integer; `reservedAt` is an ISO-8601 UTC instant.
Transaction inserts the event ID into `processed_event` using a primary key
and `ON CONFLICT DO NOTHING`. The first insertion logs receipt; a duplicate
logs that it was ignored. The consumer does not create an order in Sprint I.

## Known limitations and future changes

The database commit and RabbitMQ publish are separate operations. If Catalog
crashes after committing but before publishing, or the broker send fails,
the reservation remains committed and its event may be lost. After-commit
publication prevents notification of a rolled-back reservation, but does not
make delivery atomic. A transactional outbox is deferred. RabbitMQ can
redeliver a message; the consumer guarantees an idempotent database effect,
not exactly-once transport. The durable queue must have been declared before
an offline-consumer delivery can be retained. If Transaction later adds
business side effects, their persistence and the duplicate marker must share
a transaction. Both team members must review changes to this contract before
the producer, consumer or API implementations diverge.
