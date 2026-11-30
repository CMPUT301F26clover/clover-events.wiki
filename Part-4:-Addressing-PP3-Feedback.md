This page lists each point raised in the TA's feedback on Project Part 3 (halfway checkpoint) and how we addressed it for Project Part 4.

## Backlog and halfway checkpoint

| Feedback | How we addressed it |
|---|---|
| Implement the solutions to the issues still included in the halfway checkpoint as soon as possible. | Every open issue in the halfway-checkpoint milestone was implemented, tested and merged into `main` early in the final sprint, before any new Part 4 work started. |
| Not all issues included in the milestone were closed out / implemented. | All halfway-checkpoint issues are now closed. |
| The halfway checkpoint does not represent roughly half of the user stories. | We reviewed the milestone against the full backlog and moved user stories into it until it covered roughly 50% of all stories, spread across entrant, campsite owner and admin. The backlog marks which stories were part of the halfway checkpoint and which are done at the final checkpoint. |

## Code documentation

| Feedback | How we addressed it |
|---|---|
| `Lottery.kt`, `LotteryResult.kt`, `WaitingList.kt`, `UserRole.kt` and `Owner.kt` are missing KDoc interface documentation. | Added KDoc to each of these model classes and all of their public properties and methods, including parameters, return values and exceptions thrown. |
| Some files were missing a brief comment describing their purpose; every file/class needs one, however small. | Every source file, including tests, small helpers and UI files, now starts with a short introductory comment describing its purpose and any outstanding issues. We checked every file in the repository before submitting. |

## UML class diagram

| Feedback | How we addressed it |
|---|---|
| The UML is not legible inside GitHub; it has a lot of empty space and should be reorganized so it can be read from the wiki page. | Reorganized the diagram to remove the empty space and grouped classes by package (models, repositories, services). |
| Add multiplicities to the UML diagram where necessary. | Added multiplicities to every association, for example one campsite owner to many campsites. |

## Demo

| Feedback | How we addressed it |
|---|---|
| The demo did not highlight a minimum viable product / did not reflect the proposed halfway checkpoint. | The final demo walks through the completed user stories in the order a real user would meet them, so each closed issue can be seen working. |
| Multiple versions of the application were shown, each with different requirements met and behavior. | Only one version of the app was demonstrated: a build of `main`, which contains everyone's merged work. No separate local or branch builds were used. |
| Some requirements were not verifiable in the demo, namely navigation between main screens. | Navigation between all main screens is now available and shown in the demo, through each role's navigation bar and buttons. Navigation is also covered by intent tests. |

## Tool use and version control

| Feedback | How we addressed it |
|---|---|
| Local and remote work on separate branches needs to be merged into the main version of the application. | All finished work is merged into `main` through pull requests. Each team member keeps their branch up to date with `main` and resolves conflicts locally, keeping both sides, before opening a pull request. |
| Group has not demonstrated proper version control practices. | Issues are done on a branch and submitted as their own pull request, with a description of what changed. Pull requests are reviewed by another team member before merging, and nobody pushes directly to `main`. |

## Communication and time management

| Feedback | How we addressed it |
|---|---|
| Many issues arose from inadequate communication. | Changes that affect shared files are announced in the team chat before work starts, and agreed with whoever owns that code. Sprint meetings record who is working on which files, to avoid overlapping changes. |
| Work should not be completed at the last minute, nor accepted into `main` without being properly vetted. | We tried to complete our assigned issues before a last-minute rush. Every pull request is built and run, and its tests are passed, by a reviewer before merging. |
| Leave yourselves and teammates enough time to merge, resolve conflicts and test behavior that unit and intent tests can't verify. | The final days before submission were also reserved for merging, resolving conflicts and manual testing of the full app on separate devices. The demo was rehearsed on the final build. |
