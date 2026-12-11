# Sprint II review and retrospective

## Sprint review

Sprint goal: the whole system runs in Docker Compose behind Edge, and a member can buy seed packets through Transaction. Transaction saves the order and publishes an event through RabbitMQ, and Catalog consumes it and updates the stock without ever overselling or taking stock twice.

Demo: shown live on December 10, 2026 with the synchronous version. After the professor's feedback that day, the purchase was changed to asynchronous messaging, and `docs/demo.md` (Sprint II section) now follows the asynchronous version. Professor feedback: <what the professor said on Thursday>.

Completed: lot registration (SK-55), per-order stock allocation (SK-56), purchase orders (SK-57), business tests (SK-59), containers and Docker Compose (SK-53, SK-54), Edge CSRF writes and route rules (SK-60), contracts (SK-52), fresh-clone verification (SK-61), demo instructions (SK-62), and the asynchronous purchase through RabbitMQ (SK-65), which replaced the synchronous Catalog call from SK-58.

Not started this sprint, left in the backlog: lineage, returns, germination testing and donations (SK-14 to SK-19), Kubernetes, the signature challenge and a UI.

## Retrospective

### Athena Yan

**What went well.** Logan's guide gave us one set of names for endpoints, tables and branches, so my Catalog and Transaction code fit his Docker and Edge work. When the purchase had to become asynchronous, most of my code carried over: the receipt table keyed by order id and the conditional stock update from SK-56 became the duplicate protection for RabbitMQ messages, and the Sprint I publisher and consumer patterns gave me the rest. The tests cover the hard cases: one decrement per order, concurrent buyers for the last packet, a message delivered twice, two messages for the same order, and not enough stock.

**What did not go well.** The design changed twice. First the architecture changed partway through, and after the December 10 demo the purchase had to move from a direct call to RabbitMQ, so I replaced the Catalog client and the internal endpoint I had just finished. The Windows timezone problem came back and made all the database tests fail until I set UTC and restarted Gradle, and Testcontainers failed once because Docker Desktop wasn't running. I also committed once before checking `git status` and had to undo it.

**Did the Sprint I changes help?** Partly. Re-planning for two people at the start (action 1) helped: each of us had clear tickets from the first day, and I logged time as I finished each task instead of at the end. Running the build before every push (action 2) caught the timezone failures before they reached CI. The midpoint integration check was harder to keep because the professor's feedback changed the plan on December 8.

**What I will change.** Agree on the interface (endpoint names, fields, error codes) before writing code, check `git status` before every commit, and set the UTC option once in my PowerShell profile instead of in every window.

**Estimate vs. actual.** My estimate for Sprint II was 7h 30m. I logged a total of about 7h 15m. mostly on the Catalog allocation, the Transaction order flow, their tests and the RabbitMQ change (SK-65, 2h). I finished 15 minutes under even though the asynchronous change was not in the original estimate, because the receipt table and the Sprint I event patterns could be reused, so the change took two hours instead of a rewrite.

### Logan Reddell

**What went well.** <Logan>

**What did not go well.** <Logan>

**Did the Sprint I changes help?** <Logan>

**What I will change.** <Logan>

**Estimate vs. actual.** <Logan>

## Estimated vs. actual hours

| Team member | Original estimate | Logged time |   Difference |
|---|---:|------------:|-------------:|
| Logan Reddell | 4h 15m | <from Jira> | <difference> |
| Athena Yan | 7h 30m |      7h 15m |         -15m |
| Total | 11h 45m |     <total> | <difference> |

<Two or three sentences on why the actual hours differed, for example the December 8 architecture change and environment troubleshooting.>

## Lessons for the next project

1. Agree on the contract first. Writing the endpoint names, request fields and error codes into `contracts.md` before coding would have saved the rework when Catalog and Transaction were connected.
2. Make retries safe by design. A client-chosen order id plus a receipt in the database is what let us retry a failed purchase without taking stock twice.
3. Fix the environment once. Putting the timezone setting and the Docker checks into the setup steps would have saved repeated failed builds in both sprints.

## Burndown

![Sprint II burndown](burndown-sprint-2.png)