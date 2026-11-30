# Basketna — GitHub Project Management

Reference: supplied *Basketna — Project Management Plan* (30 Nov 2026).

Repository: [Budy2007/basketna](https://github.com/Budy2007/basketna)

## Project board configuration

Create/maintain one GitHub Project named **Basketna Project Board** and link this repository.

Required fields:
- **Status:** Todo, In Progress, Done
- **Priority:** P0 (must have), P1 (should have), P2 (nice to have)
- **Estimate (h):** estimated effort in hours
- **Start date** and **Due date**
- Built-in fields: Assignees, Labels, Milestone, linked pull request

Recommended views:
1. **Board** — grouped by Status.
2. **Team** — grouped by Assignee.
3. **Table** — grouped by Milestone; show priority, estimate and dates.
4. **Roadmap** — Start date through Due date.

Labels from the reference plan: `feature`, `platform`, `data`, `test`, `security`, `ui`, `docs`, `ci`, `bug`.

## Team responsibilities

| GitHub member | Responsibility | Development tasks | Backlog | Total estimate |
|---|---|---:|---:|---:|
| @Budy2007 | Project lead; setup, configuration and CI (Part 1) | 1.1–1.3 | B1, B2 | 5 h |
| @PROBELAL | Data layer and content (Part 2) | 2.1–2.2 | B3 | 4 h |
| @jana72006 | Business logic and state (Part 3) | 3.1–3.3 | B4 | 9 h |
| @FARAH56109 | API and security (Part 4) | 4.1–4.3 | B5 | 8 h |
| @infamousomar | User interface and documentation (Part 5) | 5.1–5.2 | B6 | 6 h |

## Milestones

| Milestone | Owner | Due date | Tasks |
|---|---|---|---|
| M1 — Setup & config | @Budy2007 | 24 Nov 2026 | 1.1–1.3 |
| M2 — Data & content | @PROBELAL | 25 Nov 2026 | 2.1–2.2 |
| M3 — Logic & state | @jana72006 | 25 Nov 2026 | 3.1–3.3 |
| M4 — API & security | @FARAH56109 | 26 Nov 2026 | 4.1–4.3 |
| M5 — UI & docs | @infamousomar | 27 Nov 2026 | 5.1–5.2 |
| M6 — Release & demo | Whole team | 3 Dec 2026 | B1–B6 |

## Development task register

The reference plan reports all 13 development tasks as Done (27 estimated hours), with merged pull requests. Each task has a corresponding GitHub issue assigned to its owner.

| Task | Description | Assignee | Labels | Milestone | Priority | Estimate | Start → due | PR | Issue |
|---|---|---|---|---|---:|---:|---|---:|---:|
| 1.1 | Backend setup and Atlas connection | @Budy2007 | feature, platform | M1 | P0 | 2 h | 24 Nov → 24 Nov | #2 | [#1](https://github.com/Budy2007/basketna/issues/1) |
| 1.2 | Frontend setup with React and Vite | @Budy2007 | feature, platform | M1 | P0 | 1 h | 24 Nov → 24 Nov | #4 | [#3](https://github.com/Budy2007/basketna/issues/3) |
| 1.3 | CI and GitHub templates | @Budy2007 | ci, platform | M1 | P0 | 1 h | 24 Nov → 24 Nov | #6 | [#5](https://github.com/Budy2007/basketna/issues/5) |
| 2.1 | Mongoose models and Cairo seed data | @PROBELAL | feature, data | M2 | P0 | 2 h | 25 Nov → 25 Nov | #7 | [#18](https://github.com/Budy2007/basketna/issues/18) |
| 2.2 | Arabic/English text, dates and icons | @PROBELAL | feature, data | M2 | P1 | 1 h | 25 Nov → 25 Nov | #7 | [#19](https://github.com/Budy2007/basketna/issues/19) |
| 3.1 | Price and basket engine with tests | @jana72006 | feature, test | M3 | P0 | 2 h | 25 Nov → 25 Nov | #8 | [#20](https://github.com/Budy2007/basketna/issues/20) |
| 3.2 | Feature services and seed command | @jana72006 | feature | M3 | P0 | 3 h | 25 Nov → 25 Nov | #8 | [#21](https://github.com/Budy2007/basketna/issues/21) |
| 3.3 | Redux store and client logic with tests | @jana72006 | feature, test | M3 | P1 | 3 h | 25 Nov → 25 Nov | #8 | [#22](https://github.com/Budy2007/basketna/issues/22) |
| 4.1 | Security middleware and validation | @FARAH56109 | feature, security | M4 | P0 | 2 h | 26 Nov → 26 Nov | #9 | [#23](https://github.com/Budy2007/basketna/issues/23) |
| 4.2 | Controllers, routes, app and API tests | @FARAH56109 | feature, test | M4 | P0 | 3 h | 26 Nov → 26 Nov | #9 | [#24](https://github.com/Budy2007/basketna/issues/24) |
| 4.3 | MealCard and Analysis components | @FARAH56109 | feature, ui | M4 | P1 | 2 h | 26 Nov → 26 Nov | #9 | [#25](https://github.com/Budy2007/basketna/issues/25) |
| 5.1 | Pages, navigation and styles | @infamousomar | feature, ui | M5 | P0 | 3 h | 27 Nov → 27 Nov | #11 | [#26](https://github.com/Budy2007/basketna/issues/26) |
| 5.2 | API contracts, demo script and README | @infamousomar | docs | M5 | P1 | 2 h | 27 Nov → 27 Nov | #11 | [#27](https://github.com/Budy2007/basketna/issues/27) |

## Open backlog — M6 Release & demo

| Task | Description | Assignee | Labels | Priority | Estimate | Start → due | Status | Issue |
|---|---|---|---|---:|---:|---|---|---|
| B1 | Set TEST_MONGO_URI in CI so service tests run | @Budy2007 | bug, ci | P1 | 0.5 h | 30 Nov → 1 Dec | In Progress | [#12](https://github.com/Budy2007/basketna/issues/12) |
| B2 | Delete merged feature branches | @Budy2007 | platform | P2 | 0.5 h | 2 Dec → 2 Dec | Todo | [#13](https://github.com/Budy2007/basketna/issues/13) |
| B3 | Restore database on a second PC and verify data | @PROBELAL | data | P1 | 1 h | 1 Dec → 2 Dec | Todo | [#14](https://github.com/Budy2007/basketna/issues/14) |
| B4 | Run full test suite and production build before demo | @jana72006 | test | P1 | 1 h | 2 Dec → 3 Dec | Todo | [#15](https://github.com/Budy2007/basketna/issues/15) |
| B5 | Verify API_CONTRACTS.md against every endpoint | @FARAH56109 | docs | P2 | 1 h | 1 Dec → 2 Dec | Todo | [#16](https://github.com/Budy2007/basketna/issues/16) |
| B6 | Capture screenshots of every page as demo fallback | @infamousomar | ui, docs | P1 | 1 h | 2 Dec → 3 Dec | Todo | [#17](https://github.com/Budy2007/basketna/issues/17) |

## Workflow rules

1. Every work item must be represented by an issue with one owner, labels, milestone, priority, estimate and due date.
2. Use one branch per task. The pull request body must include `Closes #<issue-number>`.
3. Merge only after backend tests, client tests and client build pass in CI.
4. Move active work to **In Progress** when its assignee starts the task.
5. Move work to **Done** only after the pull request is merged and verified.
6. Review the backlog and roadmap at each team check-in.

## Current GitHub setup note

The task issues and assignees are created in this repository. The project board itself, custom Project fields/views, repository labels and milestone objects still need to be configured in GitHub Projects. The connected GitHub actions available in this session do not expose Project-board, milestone-creation or label-creation operations, so this document does not claim those objects were created.
