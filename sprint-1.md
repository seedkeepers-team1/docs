# Sprint I review and retrospective

## Sprint review video
Video: https://youtu.be/WC63AIiMdrE
Recorded by Athena Yan, December 4, 2026, following docs/demo.md.

## Retrospective
### Logan Reddell
(Logan's answers)

### Athena Yan

**What went well.** Most of the sprint went well. The template, both service skeletons, the Catalog reservation API with its tests, and the Transaction event consumer were all merged with green checks, and the independent fresh-clone run of demo.md passed without changes. Reviewing each other's pull requests caught problems before they reached main.

**What did not go well.** We were very short on time, and most of my work landed in the last two days. Gradle and Testcontainers problems cost time early on: builds failed until we pinned the Testcontainers version, and later a commit went up with empty files and failed CI. Losing a team member made the scope much harder to keep up with, because work planned for three people had to be split between two.

**What I will change in Sprint II.** Start implementation earlier so the last day is for review and the demo, not coding. Run the build locally before every push. Re-plan the scope at the start of the sprint for two people instead of carrying over a three-person plan.

**Estimate vs. actual.** Our sprint estimate was about 20–30 hours of work for the team. My logged time is 9 h 19 min, mostly on the template, Catalog reservation and tests, and the event consumer. The gap is mainly because the original plan assumed three people; with two of us, the work was split between us, and Logan logged the platform, Edge and integration work. Some time spent on setup and troubleshooting was not logged, which is something to fix in Sprint II.


## Burndown
![burndown](burndown.png)
