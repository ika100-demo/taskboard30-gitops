---
spec_id: 001-persistent-tasks-and-web-task-board
title: Persistent tasks and web task board
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks and web task board

## Problem

The Task API keeps tasks in memory only: every restart or redeploy loses all of them, and with more than one instance each instance shows different tasks. People also have no way to use the taskboard except by calling the API directly, because the Task board web UI has no features yet. Keeping tasks in a Postgres database and giving the web UI a board that lists and creates tasks makes the taskboard usable by people and keeps their tasks.

## Stories

As a taskboard user, I want my tasks to still be there after the Task API restarts or is redeployed, so that I never have to record them again.
**Repos:** taskboard30-api, taskboard30-gitops

As a taskboard user, I want to open the task board in my browser and see every task with its due date, so that I know what I have to do without calling the API.
**Repos:** taskboard30-web, taskboard30-api, taskboard30-gitops

As a taskboard user, I want to create a task with a title and an optional due date on the board, so that I can record what I have to do from the browser.
**Repos:** taskboard30-web, taskboard30-api

## Acceptance criteria

- **AC-001.1** Given tasks were created through `POST /tasks`, when the Task API restarts or is redeployed (also when it runs as more than one instance), then `GET /tasks` from any instance returns every one of them with the same `id`, `title` and `due_date` as on creation, oldest first.
- **AC-001.2** Given the Task API cannot reach its database, when a client sends `POST /tasks` or `GET /tasks`, then the response is `503` with an error message saying the task storage is unavailable, and once the database is reachable again no task was half-created and all tasks created before are listed.
- **AC-001.3** Given tasks exist, when a person opens the task board (the web UI's start page), then the page shows every task with its title and its due date (or "No due date" when it has none), oldest first, the same tasks `GET /tasks` returns.
- **AC-001.4** Given no task exists, when a person opens the task board, then the page shows "No tasks yet" and the form to create a task.
- **AC-001.5** Given the task board is open, when a person enters the title "Buy milk", picks the due date 2026-12-24 (or leaves the due date empty) and submits the form, then without leaving the page the task appears last in the list with that title and due date, the form is empty again, and `GET /tasks` returns the task too.
- **AC-001.6** Given the task board is open, when a person submits the form with an empty title, a title of only spaces or a title longer than 200 characters, then a message next to the title field says what is wrong ("Title is required" or "Title can have at most 200 characters"), the entered values stay in the form and no task is created.
- **AC-001.7** Given the Task API is unreachable or answers an error, when a person opens the task board, then the page shows "Tasks could not be loaded. Please try again later." instead of the list, and when a person submits the form, then the page shows "The task could not be saved. Please try again later." and keeps the entered values.
- **AC-001.8** Given 1000 tasks exist, when a person submits a valid task on the board, then the page shows "The task limit of 1000 is reached." and the list still holds exactly 1000 tasks.

## Non-goals

- Updating, completing, deleting or reading a single task, in the API or on the board.
- Filtering, sorting options or paging of the list.
- Users, login or ownership of tasks: anyone who can open the task board or reach the Task API may see and create tasks, in dev, staging and prod; login is a later spec.
- Moving tasks that exist in memory at the switch-over into the database (they are lost on every restart today anyway).
- Live updates of the board when someone else creates a task; a page reload shows them.
- Backups and restore of the task database.

## Assumptions

- **A1** The task resource, its fields (`id`, `title`, `due_date`), its validation rules (title 1 to 200 characters, not only whitespace; due date `YYYY-MM-DD`, past dates accepted), the `422` errors and the creation order stay as the Task API defines them today; only the storage changes (other option: change the API contract together with the storage; affects AC-001.1, AC-001.5, AC-001.6).
- **A2** The limit of 1000 tasks and the `507` answer stay, now counted in the database, so that the unpaged list stays small (other option: no limit, or a higher one; affects AC-001.8).
- **A3** A database that is unreachable answers `503` with a message, not a hang or a `500` (other option: `500`; affects AC-001.2).
- **A4** The board is the web UI's start page and shows the list and the create form on one page (other option: a separate page for creating; affects AC-001.3, AC-001.4, AC-001.5).
- **A5** The due date is picked with a date field, so a person cannot enter a malformed date; the board checks the title before sending and also shows the Task API's own validation answer (other option: free-text date with its own error message; affects AC-001.5, AC-001.6).
- **A6** The board shows due dates as `YYYY-MM-DD`, the form the API uses (other option: a localised date like "24 Dec 2026"; affects AC-001.3, AC-001.5).
- **A7** User-facing texts on the board are in English, worded as in the criteria (other option: other wording or language; affects AC-001.4, AC-001.6, AC-001.7, AC-001.8).
- **A8** Tasks in memory at the moment of the switch-over are not carried over (other option: a one-off copy; affects AC-001.1).
- **A9** Seeing and creating persisted tasks, on the board and through the Task API, needs no login in any environment (dev, staging, prod); login is a later spec (affects AC-001.1, AC-001.3, AC-001.5) (decided by the user 2026-11-30).

## Notes for the architect

- The system declares no database yet: a Postgres resource has to be added and used by the Task API, so that its connection settings come from the platform and no credentials go into this repo.
- The board needs the Task API's address as wiring of the system (for example an `API_URL` setting of the web component pointing at the Task API inside the environment).
- AC-001.1 contradicts the Task API's own spec 001 (AC-001.7: `GET /tasks` returns `[]` after a restart; A8: one instance only; Non-goal: persisting tasks). The Task API's component spec derived from this plan must mark AC-001.7 as superseded and replace it.

## Open questions

- ~~Persisted tasks become visible to and creatable by anyone who can open the task board or reach the Task API, without login, in every environment (dev, staging, prod). Is that acceptable? The Task API's spec 001 already decided "no authentication in any environment" for in-memory tasks. (suggested: yes, no login in any environment for now; a login is a later spec; affects AC-001.1, AC-001.3, AC-001.5)~~ Answered 2026-11-30: yes, no login in any environment for now; login is a later spec. Folded into Non-goals and A9.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-11-30 created
- 2026-11-30 priority P1 proposed: P1: normal bug or feature
- 2026-11-30 amended: open question on login answered (no login in any environment for now; login is a later spec); recorded as A9 and in Non-goals
- 2026-11-30 approved
- 2026-11-30 building
- 2026-11-30 done
