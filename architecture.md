# Seedkeepers Sprint II architecture

Edge accepts browser traffic on port 9000. Keycloak supplies identity.
A Redis-backed WebSession retains the authorized client. The gateway routes
catalog, purchase, and identity requests and relays the access token.

Catalog owns lot intake, stock, and allocation receipts in catalog.
Transaction owns member orders in transaction. An order calls Catalog's
private allocation endpoint synchronously and confirms after the receipt.
The transaction UUID makes stock allocation repeatable across a network
failure without a second decrement. The order can remain PENDING when
the upstream result is ambiguous.

Germination retains its service skeleton and germination database. RabbitMQ
retains the existing Sprint I consumer. The new purchase path confirms
synchronously and does not publish the previous SeedPacketsReserved event.

The Compose deployment starts the four Java services, PostgreSQL, Redis,
RabbitMQ, and Keycloak. Edge, Keycloak, and RabbitMQ management bind to
loopback. The business services are accessible inside the Compose network.
