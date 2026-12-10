# Sprint II review and retrospective

## Sprint review

Sprint goal: the whole system runs in Docker Compose behind Edge, and a member can buy seed packets through Transaction while Catalog's stock updates immediately.

Demo: shown live on December 10, 2026, following `docs/demo.md` (Sprint II section). Professor feedback: .

Completed: lot registration (SK-55), per-order stock allocation (SK-56), purchase orders (SK-57), the synchronous Catalog call (SK-58), business tests (SK-59), containers and Docker Compose (SK-53, SK-54), Edge CSRF writes and route rules (SK-60), contracts (SK-52), fresh-clone verification (SK-61) and demo instructions (SK-62).

Not started this sprint, left in the backlog: lineage, returns, germination testing and donations (SK-14 to SK-19), Kubernetes, the signature challenge and a UI.

## Retrospective

### Athena Yan

**What went well.** The architecture change was clear once the professor explained it, and Logan's guide gave us one set of names for endpoints, tables and branches, so my Catalog and Transaction code fit his Docker and Edge work without rework. Both of my pull requests were merged with green builds. The stock rule from Sprint I carried over unchanged, and the new tests cover the hard cases: one decrement per order id, concurrent buyers for the last packet, and retries after Catalog is down.

**What did not go well.** The architecture changed partway through, so I had to redo part of my finished Catalog work to match the agreed contract. The Windows timezone problem came back twice and made all the database tests fail until I set UTC and restarted Gradle. I also committed once before checking `git status` and had to undo it.

**Did the Sprint I changes help?** Partly. Re-planning for two people at the start (action 1) helped: each of us had clear tickets from the first day, and I logged time as I finished each task instead of at the end. Running the build before every push (action 2) caught the timezone failures before they reached CI. The midpoint integration check was harder to keep because the professor's feedback changed the plan on December 8.

**What I will change.** Agree on the interface (endpoint names, fields, error codes) before writing code, check `git status` before every commit, and set the UTC option once in my PowerShell profile instead of in every window.

**Estimate vs. actual.** My estimate for Sprint II was 7h 30m. I logged a total of about 5 hours. There is a difference in the time spent working on parts of this project because the scope of the project was reduced a lot during the first demo in class.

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
| Athena Yan | 7h 30m |      5h 15m |      -1h 45m |
| Total | 11h 45m |     <total> | <difference> |

<Two or three sentences on why the actual hours differed, for example the December 8 architecture change and environment troubleshooting.>

## Lessons for the next project

1. Agree on the contract first. Writing the endpoint names, request fields and error codes into `contracts.md` before coding would have saved the rework when Catalog and Transaction were connected.
2. Make retries safe by design. A client-chosen order id plus a receipt in the database is what let us retry a failed purchase without taking stock twice.
3. Fix the environment once. Putting the timezone setting and the Docker checks into the setup steps would have saved repeated failed builds in both sprints.

## Burndown

![Sprint II burndown](burndown-sprint-2.png)