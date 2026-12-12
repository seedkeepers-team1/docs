# Seedkeepers Sprint II architecture

## Services and deployment

All eight containers run on the Docker Compose network. The browser enters through Edge on port 9000.

| Container | Port | Responsibility |
|---|---:|---|
| Edge | 9000 | OIDC login, routing, JWT relay, CSRF, rate limiting |
| Catalog | 9001 | Seed lots, stock and allocation receipts |
| Transaction | 9002 | Member purchase orders and order status |
| Germination | 9003 | Service skeleton |
| Keycloak | 8080 | Authentication and roles |
| Redis | 6379 | Web sessions and rate limiting |
| RabbitMQ | 5672 | Asynchronous messages (management: 15672) |
| PostgreSQL | 5432 | Three separate logical databases |

```mermaid
flowchart TD
  Browser --> Edge
  subgraph Docker Compose
    Edge --- Keycloak
    Edge --- Redis
    Edge -->|/catalog| Catalog
    Edge -->|/transaction| Transaction
    Edge -->|/germination| Germination
    Transaction -->|OrderPlaced| RabbitMQ
    RabbitMQ -->|OrderPlaced| Catalog
    Catalog -->|StockAllocated or StockRejected| RabbitMQ
    RabbitMQ -->|Allocation result| Transaction
    subgraph PostgreSQL
      CDB[(catalog)]
      TDB[(transaction)]
      GDB[(germination)]
    end
    Catalog --> CDB
    Transaction --> TDB
    Germination --> GDB
  end
```

Edge relays the access token to each business service. Its authorized client is stored in a Redis-backed WebSession. Business services validate JWTs and enforce roles. Edge retains CSRF protection for browser writes.

Transaction records a PENDING order and publishes OrderPlaced after committing. Catalog consumes it, allocates stock atomically, and publishes StockAllocated or StockRejected. Transaction consumes the result and changes the order status. Catalog uses a receipt keyed by order ID and a conditional stock update to prevent duplicate decrements and overselling. Consumers track processed event IDs.

Each business service owns its own database and migrations. PostgreSQL, Redis and Keycloak have named persistent volumes. Edge, Keycloak and RabbitMQ management publish loopback host ports; the business services are internal to Compose.

## Deviations and limitations

- The original Sprint II synchronous call was replaced by asynchronous RabbitMQ communication after the December 10 demonstration and professor feedback.
- One PostgreSQL container hosts three separate databases locally, following Assignment 1, Step C.1.
- Java services are built from source using Java 21 Dockerfiles and start together in Compose.
- Germination remains a skeleton. Kubernetes, the signature challenge, remaining domain flows and a UI are deferred under the reduced scope.
- There is no transactional outbox. A failed broker publish after the order commits can leave it pending until the same request is retried. RabbitMQ uses durable consumer groups; a named RabbitMQ data volume is not configured.

See [contracts.md](contracts.md) and [demo.md](demo.md) for interfaces and verification.
