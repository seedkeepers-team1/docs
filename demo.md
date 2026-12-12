# Seedkeepers Sprint I demo

Goal: an authenticated member reserves seed packets without overselling stock, and Transaction receives the reservation event and ignores duplicates.

GitHub: https://github.com/seedkeepers-team1  
Jira: https://loganreddell.atlassian.net/browse/SK  
Initial verification: Logan Reddell, December 4, 2026, on synchronized local clones.  
Independent fresh-clone runner (Athena Yan): Passed, December 4, 2026. 

## 1. Start the system

Install JDK 21, Git, HTTPie and Docker Desktop (Linux containers, at least 4 CPUs and 6 GB RAM). Start Docker Desktop. Stop conflicting Polar containers or other services occupying the required ports. In an administrator PowerShell, add `127.0.0.1 keycloak` to `C:\Windows\System32\drivers\etc\hosts` only if absent; resolve any conflicting entry first.

In ordinary PowerShell, clone into a new directory:

```powershell
$root = Join-Path $HOME ('Seedkeepers-demo-' + (Get-Date -Format yyyyMMddHHmmss))
New-Item -ItemType Directory $root
Set-Location $root
foreach ($repo in @('docs','seedkeepers-deployment','catalog-service','transaction-service','germination-service','edge-service')) {
    git clone "https://github.com/seedkeepers-team1/$repo.git"
    if ($LASTEXITCODE -ne 0) { throw "Clone failed: $repo" }
    git -C $repo rev-parse HEAD
}
$root
Set-Location "$root\seedkeepers-deployment\docker"
docker compose up -d
docker compose ps
docker exec postgres psql -U user -c '\l'
docker exec redis redis-cli ping
Invoke-RestMethod 'http://keycloak:8080/realms/Seedkeepers/.well-known/openid-configuration' | Select-Object issuer
```

Expect four running containers, databases `catalog`, `transaction`, `germination`, Redis `PONG` and issuer `http://keycloak:8080/realms/Seedkeepers`. If Keycloak is still starting, retry discovery. The demo requires fresh fixtures. If reusing old disposable Seedkeepers data, stop the apps, verify the Compose project, and run `docker compose down -v` then `docker compose up -d` in its docker directory **only if its data can safely be deleted**.

Open four PowerShell terminals. In each, set `$root` to the path printed above. Run the following block separately with one of `catalog-service`, `transaction-service`, `germination-service`, `edge-service` as `$repo`:

```powershell
$root = Read-Host 'Fresh clone root path'
$repo = Read-Host 'Service repository name'
Set-Location "$root\$repo"
$env:JAVA_TOOL_OPTIONS = '-Duser.timezone=UTC'
.\gradlew.bat bootRun
```

The UTC option avoids a Windows/PostgreSQL timezone compatibility issue. Leave the applications running. In a fifth terminal:

```powershell
foreach ($port in @(9000,9001,9002,9003)) {
    http GET ":$port/actuator/health/readiness"
}
```

Expect HTTP 200 and `UP` on every port (Edge 9000, Catalog 9001, Transaction 9002, Germination 9003).

## 2. Login through Edge

In a private browser window, visit http://localhost:9000/user (expect 401). Visit http://localhost:9000/oauth2/authorization/keycloak and log in as `maya` / `password`. Open these URLs:

- http://localhost:9000/user
- http://localhost:9000/catalog/whoami
- http://localhost:9000/transaction/whoami
- http://localhost:9000/germination/whoami

Expect 200 and the correct username and member role for every response. Repeat in an independent browser profile or different browser as `lena` / `password`, expecting the librarian role. The credentials are development-only.

## 3. Browse lots through Edge

In both authenticated sessions, open http://localhost:9000/catalog/lots. Expect 200, Black Krim tomato (ID 2, one packet) followed by Cherokee Purple tomato (ID 1, five packets). The empty Moon and Stars watermelon lot (ID 3) is excluded. Without authentication, expect 401.

## 4. Reserve packets and check errors

In the test terminal, obtain development tokens (repeat when they expire after five minutes):

```powershell
$tokenUri = 'http://keycloak:8080/realms/Seedkeepers/protocol/openid-connect/token'
$MEMBER_TOKEN = (Invoke-RestMethod -Method Post -Uri $tokenUri -ContentType 'application/x-www-form-urlencoded' -Body @{grant_type='password';client_id='seedkeepers-test';username='maya';password='password'}).access_token
$LIBRARIAN_TOKEN = (Invoke-RestMethod -Method Post -Uri $tokenUri -ContentType 'application/x-www-form-urlencoded' -Body @{grant_type='password';client_id='seedkeepers-test';username='lena';password='password'}).access_token
```

Use direct bearer-token requests for writes so Edge's browser CSRF protection stays enabled. Before reserving, open http://localhost:15672 (user/password), select Queues and Streams and verify that `seed-packets-reserved.transaction-service` exists. Check stock and reservations:

```powershell
docker exec postgres psql -U user -d catalog -c 'SELECT * FROM lot ORDER BY id;'
docker exec postgres psql -U user -d catalog -c 'SELECT * FROM reservation;'
```

Initial stock is 5, 1, 0 by lot ID; reservations are empty. Run the following in order:

```powershell
# 201: reserve two packets; lot 1 now has three
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=2 growingPlan="Home garden"
# 409: insufficient stock
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=4 growingPlan="Home garden"
# 409: empty lot
http POST :9001/lots/3/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=1 growingPlan="Home garden"
# 404: unknown lot
http POST :9001/lots/999/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=1 growingPlan="Home garden"
# 400: zero, negative, fractional or missing quantity; missing growing plan
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=0 growingPlan="Home garden"
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=-1 growingPlan="Home garden"
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=1.5 growingPlan="Home garden"
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" growingPlan="Home garden"
http POST :9001/lots/1/reservations "Authorization: Bearer $MEMBER_TOKEN" packets:=1
# 401: anonymous; 403: wrong role
http POST :9001/lots/1/reservations packets:=1 growingPlan="Home garden"
http POST :9001/lots/1/reservations "Authorization: Bearer $LIBRARIAN_TOKEN" packets:=1 growingPlan="Home garden"
```

The successful response contains the token subject as member ID. Expect `application/problem+json` for 400, 404 and 409. Repeat the SQL queries above; stock must be 3, 1, 0 and exactly one reservation must exist. No rejected request changes inventory or creates a reservation.

## 5. Event and duplicate handling

Catalog logs `Published SeedPacketsReserved` and Transaction logs `SeedPacketsReserved received` for the successful reservation. Inspect the processed-event marker:

```powershell
docker exec postgres psql -U user -d transaction -c 'SELECT * FROM processed_event;'
```

Expect one row. Copy the actual values from the received event log into this JSON shape (replace every example value with the current run's values):

```json
{"eventId":"<actual UUID>","reservationId":1,"lotId":1,"memberId":"<actual subject>","packets":2,"reservedAt":"<actual ISO timestamp>"}
```

In RabbitMQ management, choose Queues and Streams > `seed-packets-reserved.transaction-service` > Publish message. Set `content_type` to `application/json`, paste the identical event JSON into Payload and publish. Transaction must log `Duplicate event <UUID>: ignored`. Repeat the SQL query: the same single row and timestamp remain. See [contracts.md](contracts.md) for the dual-write limitation.

## 6. Redis, rate limiting and logout

While authenticated, visit a routed endpoint and run:

```powershell
docker exec redis redis-cli keys '*'
```

Expect session keys under `seedkeepers:edge` and rate-limit keys. Stop only Edge with Ctrl+C and restart it with `.\gradlew.bat bootRun` (run `./gradlew` on Unix). Revisit `/user` and `/catalog/whoami` in the same browser before the session expires: authentication and token relay must persist.

Open browser DevTools Console on the authenticated localhost:9000 origin and execute:

```javascript
Promise.all(Array.from({length: 40}, () => fetch('/catalog/whoami').then(r => r.status))).then(console.log)
```

Expect some 200 and some 429 responses. Repeat for the other role using its own browser session; Redis shows distinct principal buckets. If necessary allow the bucket to refill and retry. Visit http://localhost:9000/logout and submit the logout form; `/user` returns 401, and visiting the login URL again requires Keycloak authentication. Keep CSRF enabled.

## 7. Builds and sprint review

Stop all four applications (Ctrl+C) but leave Docker running. Set `$root` to the printed clone path in the test terminal:

```powershell
$root = Read-Host 'Fresh clone root path'
$env:JAVA_TOOL_OPTIONS = '-Duser.timezone=UTC'
foreach ($repo in @('catalog-service','transaction-service','germination-service','edge-service')) {
    Set-Location "$root\$repo"
    .\gradlew.bat clean build
    if ($LASTEXITCODE -ne 0) { throw "Build failed: $repo" }
}
```

Expect all four builds to succeed, including PostgreSQL rule tests, API slice tests, rollback and concurrent reservation tests. Confirm green Commit Stage / Build and Test checks in GitHub Actions.

Initial December 4 verification: all integration checks and four builds passed. Removing `AND packets >= :n` from the Catalog `LotRepository.java` conditional update caused three of six `LotRepositoryTests` to fail as expected (`rejectEmptyLot`, `rejectInsufficientStock`, `rejectSecondAttemptForLastPacket`). The guard was restored, the full build passed, and the temporary mutation branch was deleted. An additional offline-consumer test confirmed that RabbitMQ retained a queued event and delivered it after Transaction restarted. Full evidence is retained separately.

Open the Jira Sprint I board, show the sprint goal and final issue status, then open Reports > Burndown chart and select Sprint I. Capture the actual chart for `sprint-1.md` before closing the sprint. Record the review video (at most five minutes), including success and failure cases.

Independent fresh-clone result (Athena Yan): Passed, December 4, 2026. Followed this script on Windows from new clones with no extra steps. Tested revisions: docs e467eb1c5ee551a1c7ecd104a5522dce129c18b4,
seedkeepers-deployment a7a0038eb02ec64ea116bc5fe152f737a7f659b8, catalog-service b442bb861efe9dc9fdad52c97a818d8c5d94be4b, transaction-service dfe2c7dabfb20f7196c02dbc36907cd8a424a096, germination-service e25b266a742920e265c6d648fde2be828c4cb946, edge-service aa66a0bb85dead768b89a4946dedd0e5e1c0dd00. Results: four containers and readiness UP on 9000–9003; both roles through Edge; browse order correct; 201, 409 ×2, 404, 400 ×5, 401, 403 as listed, stock 3, 1, 0 with one reservation; event received once, RabbitMQ replay logged as duplicate and ignored, one processed_event row; Redis keys, session kept after Edge restart, 429s, logout; four clean builds passed. Corrections: none needed.

When finished, stop the platform from the deployment docker directory using `docker compose down`.

# Seedkeepers Sprint II demo

Goal: the whole system runs in Docker Compose behind Edge; a librarian registers a seed lot, and a member buys packets. Transaction saves the order and publishes an `OrderPlaced` event through RabbitMQ; Catalog consumes it, takes the stock and answers with `StockAllocated` or `StockRejected`. Stock is never oversold, and a repeated message never takes it twice.

GitHub: https://github.com/seedkeepers-team1  
Jira: https://loganreddell.atlassian.net/browse/SK  
Architecture: Catalog owns seed lots and stock; Transaction owns purchases; they talk only through RabbitMQ events; Germination is a skeleton. See [contracts.md](contracts.md).  
Independent fresh-clone runner (Athena Yan): Passed, December 11, 2026.

## 1. Start the system

Install Git and Docker Desktop (Linux containers, at least 4 CPUs and 6 GB RAM). No JDK, HTTPie or Gradle run is needed for the demo itself. Start Docker Desktop and stop any other Seedkeepers or Polar project using ports 5432, 6379, 5672, 8080 or 9000. In an administrator PowerShell, add `127.0.0.1 keycloak` to `C:\Windows\System32\drivers\etc\hosts` only if absent.

In ordinary PowerShell, clone into a new directory and start everything with one command:

```powershell
$root = Join-Path $HOME ('Seedkeepers-demo-' + (Get-Date -Format yyyyMMddHHmmss))
New-Item -ItemType Directory $root
Set-Location $root
foreach ($repo in @('docs','seedkeepers-deployment','catalog-service','transaction-service','germination-service','edge-service')) {
    git clone "https://github.com/seedkeepers-team1/$repo.git"
    if ($LASTEXITCODE -ne 0) { throw "Clone failed: $repo" }
    git -C $repo rev-parse HEAD
}
Set-Location "$root\seedkeepers-deployment\docker"
docker compose up -d --build
docker compose ps
```

The first build takes several minutes. Expect eight running services: `postgres`, `redis`, `rabbitmq`, `keycloak`, `catalog-service`, `transaction-service`, `germination-service`, `edge-service`. Only Edge (9000), Keycloak (8080) and the RabbitMQ management page (15672) publish host ports; PostgreSQL, Redis and the three business services are reachable only inside the Compose network. Edge can show `health: starting` for a few seconds after the others are healthy; run `docker compose ps` again until it is healthy. Then check readiness:

```powershell
docker compose exec -T postgres psql -U user -c '\l'
docker compose exec -T redis redis-cli ping
Invoke-RestMethod 'http://keycloak:8080/realms/Seedkeepers/.well-known/openid-configuration' | Select-Object issuer
Invoke-RestMethod 'http://localhost:9000/actuator/health/readiness'
```

Expect databases `catalog`, `transaction`, `germination`, Redis `PONG`, issuer `http://keycloak:8080/realms/Seedkeepers` and Edge `UP`. Open http://localhost:15672 (user / password) and choose Queues: expect `order-placed.catalog-service`, `stock-allocated.transaction-service` and `stock-rejected.transaction-service`. If Keycloak or an application is still starting, wait and retry; check `docker compose logs --tail 80 <service>` rather than recreating containers.

## 2. Login through Edge

Use two independent browser profiles (for example Chrome and Edge); two private windows of the same browser can share a session. In the first, visit http://localhost:9000/user (expect 401), then http://localhost:9000/oauth2/authorization/keycloak and log in as `lena` / `password`. Open these URLs:

- http://localhost:9000/user
- http://localhost:9000/catalog/whoami
- http://localhost:9000/transaction/whoami
- http://localhost:9000/germination/whoami

Expect 200 and the librarian role for every response. In the second profile, do the same as `maya` / `password`, expecting the member role. The credentials are development-only.

## 3. Load the write helper

Writes go through Edge with CSRF protection on. In each profile, open http://localhost:9000/user, press F12, open Console and paste the helper below. Paste it again in every new window, and again after reloading the page or logging in again, because the console forgets it (otherwise you get `post is not defined`):

```javascript
var post = async (path, body) => {
   const m = document.cookie.match(/XSRF-TOKEN=([^;]+)/);
   const r = await fetch(path, {method:'POST', headers:{
     'Content-Type':'application/json', 'X-XSRF-TOKEN': m ? decodeURIComponent(m[1]) : ''
   }, body:JSON.stringify(body)});
   const text = await r.text();
   let data; try {data=JSON.parse(text)} catch {data=text}
   console.log(r.status, data); return {status:r.status,data};
};
var wait = () => new Promise(r => setTimeout(r, 2000));
```

Edge keeps the CSRF token in the XSRF-TOKEN cookie; the helper sends its value back in the X-XSRF-TOKEN header, as a browser front end would. `wait()` pauses two seconds so the events have time to arrive. It is a test aid, not application code.

## 4. Librarian registers a lot

In Lena's console:

```javascript
var lot = await post('/catalog/lots', {variety:'Demo tomato',packets:5});
await post('/transaction/orders', {orderId:crypto.randomUUID(),lotId:lot.data.id,packets:1,growingPlan:'Home garden'});
```

Expect 201 with a new lot ID and 5 packets, then 403 (librarians cannot buy). Note the lot ID (4 on a fresh database). Open http://localhost:9000/catalog/lots in both profiles; Demo tomato appears with 5 packets.

## 5. Member buys packets and check errors

In Maya's console (helper already pasted), run this once and enter Lena's lot ID when prompted. Running it again would create a second order:

```javascript
var lotId = Number(prompt('Lot ID created by Lena'));
var order = {orderId:crypto.randomUUID(),lotId,packets:2,growingPlan:'Home garden'};
await post('/transaction/orders', order);
await wait();
await fetch('/transaction/orders').then(r=>r.json())
await fetch('/catalog/lots').then(r=>r.json())
```

Expect 202 with status `PENDING` and Maya's token subject as `memberId`. After the wait, her order is `CONFIRMED` and Demo tomato is at 3 packets. Then run, in order:

```javascript
await post('/transaction/orders', order)                                                   // 200 CONFIRMED: same order again, no stock taken
await post('/transaction/orders', {...order,packets:1})                                    // 409: same order id, different details
var low = await post('/transaction/orders', {...order,orderId:crypto.randomUUID(),packets:4})        // 202 PENDING
var lost = await post('/transaction/orders', {...order,orderId:crypto.randomUUID(),lotId:999999})    // 202 PENDING
await post('/transaction/orders', {...order,orderId:crypto.randomUUID(),packets:0})         // 400: invalid quantity
await post('/catalog/lots',{variety:'Unauthorized',packets:1})                             // 403: member cannot register lots
await post('/catalog/internal/lots/'+lotId+'/allocations',{orderId:crypto.randomUUID(),packets:1}) // 403 or 404: no HTTP route between the services
await fetch('/transaction/orders',{method:'POST',headers:{'Content-Type':'application/json'},
  body:JSON.stringify({...order,orderId:crypto.randomUUID()})}).then(r=>r.status)        // 403: no CSRF token
await wait();
await fetch('/transaction/orders/'+low.data.orderId).then(r=>r.json())    // REJECTED, INSUFFICIENT_STOCK
await fetch('/transaction/orders/'+lost.data.orderId).then(r=>r.json())   // REJECTED, LOT_NOT_FOUND
```

Expect `application/problem+json` for the 400 and 409 responses. Not enough stock and an unknown lot are decided by Catalog after the order is accepted, so they appear as `REJECTED` orders with the reason in `failureCode`. Stock stays at 3 throughout. Run `order.orderId` in Maya's console and copy the id. Log in as `milo` in a third profile, open `/user`, and in its console run `await fetch('/transaction/orders/' + prompt("Maya's order id")).then(r=>r.status)`, pasting the id when asked: expect 404, because members see only their own orders. If a response is 429, wait a few seconds for the rate-limit bucket to refill.

Check the databases and the event log:

```powershell
docker compose exec -T postgres psql -U user -d catalog -c 'SELECT id,variety,packets,version FROM lot ORDER BY id;'
docker compose exec -T postgres psql -U user -d catalog -c 'SELECT * FROM inventory_allocation ORDER BY allocated_at;'
docker compose exec -T postgres psql -U user -d transaction -c 'SELECT order_id,member_id,lot_id,packets,status,failure_code FROM purchase_order ORDER BY created_at;'
docker compose logs catalog-service transaction-service | Select-String 'OrderPlaced|Published|CONFIRMED|REJECTED|Duplicate'
```

Expect Demo tomato at 3, exactly one allocation receipt for Maya's order ID, one `CONFIRMED` purchase, `REJECTED` rows with `INSUFFICIENT_STOCK` and `LOT_NOT_FOUND`, and no row for the invalid request. The logs show each `OrderPlaced` received by Catalog and each answer published. No rejected order changes stock.

## 6. Catalog unavailable and duplicate messages

If a write now returns 401, that login has expired: log in again, open `/user` and paste the helper again. In Lena's console create a second lot (5 on a fresh database): `var lot2 = await post('/catalog/lots', {variety:'Retry bean',packets:5});`. In Maya's console:

```javascript
var lotId2 = Number(prompt('Retry bean lot ID'));
var retry = {orderId:crypto.randomUUID(),lotId:lotId2,packets:1,growingPlan:'Home garden'};
```

Stop only Catalog:

```powershell
docker compose stop catalog-service
```

In Maya's console run `await post('/transaction/orders', retry)` twice. Expect 202 `PENDING`, then 200 `PENDING`: Transaction still accepts orders while Catalog is down, and the second send puts a second `OrderPlaced` message for the same order in the queue. In the RabbitMQ management page, `order-placed.catalog-service` shows 2 messages waiting. Start Catalog again and wait until `ps` shows it healthy (about 20 to 30 seconds):

```powershell
docker compose start catalog-service
docker compose ps catalog-service
```

Without sending anything, run `await fetch('/transaction/orders/' + retry.orderId).then(r=>r.json())` and `await fetch('/catalog/lots').then(r=>r.json())`. Expect `CONFIRMED`, Retry bean at 4 packets, exactly one receipt for that order ID and an empty queue: Catalog processed both waiting messages, and the receipt keyed by order ID meant the second one took nothing. A message delivered twice with the same event ID is skipped through the `processed_event` table and logged as `Duplicate event ... ignored`.

## 7. Redis, rate limiting and logout

While authenticated, run `docker compose exec -T redis redis-cli keys '*'` and expect session keys under `seedkeepers:edge` and rate-limit keys. Restart only Edge with `docker compose restart edge-service`, wait for readiness, then revisit `/user` and `/catalog/whoami`: authentication and token relay persist.

In a console on the authenticated localhost:9000 origin, run:

```javascript
Promise.all(Array.from({length: 40}, () => fetch('/catalog/whoami').then(r => r.status))).then(console.log)
```

Expect some 200 and some 429 responses. Visit http://localhost:9000/logout and submit the logout form; `/user` returns 401, and the login URL again requires Keycloak authentication.

## 8. Builds and known limitations

With Docker running, the automated tests can be run from the clone:

```powershell
$env:JAVA_TOOL_OPTIONS = '-Duser.timezone=UTC'
foreach ($repo in @('catalog-service','transaction-service','germination-service','edge-service')) {
    Set-Location "$root\$repo"
    .\gradlew.bat clean build
    if ($LASTEXITCODE -ne 0) { throw "Build failed: $repo" }
}
```

Expect all four builds to succeed, including the PostgreSQL allocation tests (one decrement per order ID, concurrent buyers for the last packet), the Catalog event tests (a message delivered twice is ignored, two messages for one order take stock once, not enough stock and unknown lot publish `StockRejected`) and the Transaction tests (publish only after commit, confirm, reject with reason, duplicate events ignored). Confirm green Commit Stage / Build and Test checks in GitHub Actions.

Known limitations: there is no outbox table, so if Transaction commits an order but RabbitMQ is unreachable at that moment, the event is not sent; the order stays `PENDING` until the member sends the same request again, which publishes it again safely. Results are seen by checking `GET /transaction/orders`; there is no push notification. Not in this sprint: UI, Kubernetes, lineage, returns, germination tests, donor portal, dead-letter queues and circuit breaker.

Independent fresh-clone result (Athena Yan): Passed, December 11, 2026. Followed this script on Windows from new clones with no extra steps. Tested revisions: docs 833a496bde6b295a8e07e20d3e16afa7bab15fce, seedkeepers-deployment 3b189201fc19119959fe1e3d71d89ad9ab348ea9, catalog-service 9b8b96ad95a36a50708fae2cf8b72ce0dbb992fe, transaction-service 12f83fcdf6c96d0a7cc8f823faa38d5222fc24f3, germination-service 61c4e2e9b25467700783043a0cf7175190d6e411, edge-service 1f82e534ce008b337bdd4456d6a81569cce44397. Results: eight containers healthy, Edge readiness UP and the three RabbitMQ queues present; both roles through Edge; Lena's lot 201 (ID 4), Lena's order 403; Maya's order 202 PENDING, then CONFIRMED with stock 5 to 3; repeat 200, conflict 409, not enough 202 then REJECTED INSUFFICIENT_STOCK, unknown lot 202 then REJECTED LOT_NOT_FOUND, zero packets 400, member lot registration 403, internal route blocked, no CSRF 403; Milo 404 for Maya's order; database rows and event logs as expected; with Catalog stopped the same order sent twice gave 202 and 200 PENDING with 2 messages queued, and after restart it was CONFIRMED with stock taken once and the queue empty; session kept after Edge restart, 429s, logout. Corrections: none.

When finished, stop the system from the deployment docker directory using `docker compose stop`.

Logan Reddell: final demo checks reported successful on December 11, 2026.
