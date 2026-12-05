# Sprint I review and retrospective

## Sprint review video

Video: https://youtu.be/WC63AIiMdrE

Recorded by Athena Yan, December 4, 2026, following `docs/demo.md`.

## Retrospective

### Athena Yan

**What went well.** Most of the sprint went well. The template, both service skeletons, the Catalog reservation API with its tests, and the Transaction event consumer were all merged with green checks, and the independent fresh-clone run of demo.md passed without changes. Reviewing each other's pull requests caught problems before they reached main.

**What did not go well.** We were very short on time, and most of my work landed in the last two days. Gradle and Testcontainers problems cost time early on: builds failed until we pinned the Testcontainers version, and later a commit went up with empty files and failed CI. Losing a team member made the scope much harder to keep up with, because work planned for three people had to be split between two.

**What I will change in Sprint II.** Start implementation earlier so the last day is for review and the demo, not coding. Run the build locally before every push. Re-plan the scope at the start of the sprint for two people instead of carrying over a three-person plan.

**Estimate vs. actual.** Our sprint estimate was about 20ΓÇô30 hours of work for the team. My logged time is 9 h 19 min, mostly on the template, Catalog reservation and tests, and the event consumer. The gap is mainly because the original plan assumed three people; with two of us, the work was split between us, and Logan logged the platform, Edge and integration work. 

### Logan Reddell

**What went well.** We successfully built and integrated the walking skeleton despite losing a team member and having a limited amount of time. I worked primarily on the shared infrastructure, Keycloak configuration, service template, Edge Service, contracts and Jira management. Athena and I were able to divide the implementation work and integrate our services without major changes to the original contracts. The final integration testing went well, including authentication, session persistence, rate limiting, stock reservation, event delivery and duplicate handling. All four services passed their builds, and removing the stock protection condition caused three automated tests to fail as expected. The independent fresh-clone verification also passed without requiring changes to the demo instructions.

**What did not go well.** We underestimated the amount of time needed for environment configuration and final integration. I encountered issues with PostgreSQL, Windows timezone configuration and service startup that took additional troubleshooting. Losing a team member also required us to redistribute responsibilities. A significant amount of testing, documentation and Jira reconciliation happened near the end of the sprint, which delayed the final review and submission.

**What I will change in Sprint II.** I want to establish clearer responsibilities at the beginning of the sprint based on our two-person team. We should integrate and test changes throughout the sprint rather than leaving most of the end-to-end verification until the end. We should also keep Jira worklogs and documentation updated as we finish tasks so that closing the sprint requires less administrative work.

**Estimate vs. actual.** My original estimated workload was 12 hours, and I logged 12 hours and 16 minutes before the retrospective. Although my total was close to the estimate, the distribution of work changed as I took on additional integration testing and documentation. We need to account for integration, troubleshooting and changes in team responsibilities when planning Sprint II.

## Estimated vs. actual hours

| Team member | Original estimate | Logged time | Difference |
|---|---:|---:|---:|
| Logan Reddell | 12h | 12h 16m | +16m |
| Athena Yan | 15h | 9h 29m | -5h 31m |
| Total | 27h | 21h 45m | -5h 15m |

The team completed the walking skeleton with two members instead of three. The distribution of responsibilities changed during the sprint, and the shortened development schedule concentrated much of the integration and review work near the end.

## Sprint II improvement actions

1. Both members will re-estimate and assign all Sprint II subtasks before implementation begins. At the end of each working day, each member will update their Jira task statuses and log their actual hours.
2. Both members will complete an end-to-end integration check by the midpoint of Sprint II and run local builds before pushing changes. The final day will be reserved for independent verification, documentation, review and submission.

## Burndown

![burndown](burndown.png)
