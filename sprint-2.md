# Sprint II review and retrospective

## Sprint review

Sprint dates: December 8-11, 2026. The original goal was to run the complete system in Docker Compose, demonstrate seed-lot intake and member purchases, and keep Germination as a skeleton. The December 10 demonstration used synchronous allocation. Following the professor's feedback, the team revised purchase communication to RabbitMQ: Transaction submits an order, Catalog allocates stock, and Transaction processes the result. The professor accepted the local shared PostgreSQL container with separate databases and discussed a follow-up demonstration with both members.

Catalog PR #5 and Transaction PR #5 were merged on December 11. Their Commit Stage workflows passed on the reviewed branch heads. Athena recorded her independent fresh-clone results in [demo.md](demo.md); Logan subsequently reported that all demo checks worked. The team completed the reduced-scope workflow, Compose integration, security checks and async revision. Remaining domain flows, Kubernetes, the signature challenge and UI are deferred.

## Retrospective

### Athena Yan

**What went well.** Logan's guide gave us one set of names for endpoints, tables and branches, so my Catalog and Transaction code fit his Docker and Edge work. When the purchase had to become asynchronous, most of my code carried over: the receipt table keyed by order id and the conditional stock update from SK-56 became the duplicate protection for RabbitMQ messages, and the Sprint I publisher and consumer patterns gave me the rest. The tests cover the hard cases: one decrement per order, concurrent buyers for the last packet, a message delivered twice, two messages for the same order, and not enough stock.

**What did not go well.** The design changed twice. First the architecture changed partway through, and after the December 10 demo the purchase had to move from a direct call to RabbitMQ, so I replaced the Catalog client and the internal endpoint I had just finished. The Windows timezone problem came back and made all the database tests fail until I set UTC and restarted Gradle, and Testcontainers failed once because Docker Desktop wasn't running. I also committed once before checking `git status` and had to undo it.

**Did the Sprint I changes help?** Partly. Re-planning for two people at the start (action 1) helped: each of us had clear tickets from the first day, and I logged time as I finished each task instead of at the end. Running the build before every push (action 2) caught the timezone failures before they reached CI. The midpoint integration check was harder to keep because the professor's feedback changed the plan on December 8.

**What I will change.** Agree on the interface (endpoint names, fields, error codes) before writing code, check `git status` before every commit, and set the UTC option once in my PowerShell profile instead of in every window.

**Estimate vs. actual.** My estimate for Sprint II was 7h 30m. I logged a total of about 7h 15m. mostly on the Catalog allocation, the Transaction order flow, their tests and the RabbitMQ change (SK-65, 2h). I finished 15 minutes under even though the asynchronous change was not in the original estimate, because the receipt table and the Sprint I event patterns could be reused, so the change took two hours instead of a rewrite.

### Logan Reddell

The following is a factual review of Logan's work and reported verification, with proposed follow-up actions.

**What went well.** The Java 21 Dockerfiles, Docker Compose integration and Edge configuration were completed and merged. All eight containers were reported healthy in the deployment demonstration. Logan reported that the final demo checks worked.

**What did not go well.** The purchase communication changed after the initial demonstration, requiring another round of integration and documentation. Actual logged time exceeded the original estimate by 45 minutes.

**Did the Sprint I changes help?** Separate Jira assignments made deployment and business logic responsibilities traceable. Athena's independent fresh-clone verification provided a reproducible test procedure. The mid-sprint architecture change still required rework.

**Proposed changes.** Agree on the communication contract before implementation; run a clean Compose integration check before the demonstration; reserve time to review and explain the framework configuration together.

**Estimate vs. actual.** Jira records 5h of work against the original 4h 15m estimate: architecture 1h, Dockerfiles 1h 15m, Compose 1h 15m, Edge security 1h, final review 30m.

## Estimated vs. actual hours

| Team member | Original estimate | Logged time | Difference |
|---|---:|---:|---:|
| Logan Reddell | 4h 15m | 5h | +45m |
| Athena Yan | 7h 30m | 7h 15m | -15m |
| Total | 11h 45m | 12h 15m | +30m |

The additional asynchronous story SK-65 accounted for 2h of Athena's logged time and was not in the original plan. The team finished 30 minutes over the original aggregate estimate.

## Lessons for the next project

1. Agree on interface names, event fields and error behavior before implementing service integration.
2. Keep retry effects idempotent using a client-generated order ID and a database allocation receipt.
3. Record a clean integration run before the demonstration and resolve environment problems in the setup instructions.

## Burndown

![Sprint II burndown](burndown-sprint-2.png)

The Jira chart shows 20 original story points and zero remaining at the end of December 11. All seven sprint stories are marked Done; SK-65 was added without a story-point estimate. The chart reflects work being closed in batches near the end rather than a steady daily decrease. The original sprint goal still refers to synchronous communication because it predates the December 10 feedback.

Project: https://github.com/seedkeepers-team1

Jira: https://loganreddell.atlassian.net/browse/SK
