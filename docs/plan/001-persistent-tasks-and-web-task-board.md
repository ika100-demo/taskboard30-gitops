---
plan_id: 001-persistent-tasks-and-web-task-board
spec: 001-persistent-tasks-and-web-task-board
feature: Keep tasks in Postgres and give the web UI a task board that lists and creates tasks
gitops_app: ika100-demo/taskboard30-gitops
status: draft
repos:
  - id: taskboard30-gitops
    shape: gitops-app
    summary: Postgres for the Task API and the Task API's address for the board
    acs: [AC-001.1, AC-001.3]
    order: before-merge
    gitops:
      - {resource: postgres, type: database}
      - {uses: postgres, component: taskboard30-api}
      - {env: {API_URL: 'http://taskboard30-api'}, component: taskboard30-web}
    depends_on: []
    done: false
  - id: taskboard30-api
    shape: service-python
    summary: Persist tasks in Postgres
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.6, AC-001.8]
    criteria:
      - "Given tasks A, B and C were created through `POST /tasks` on one app instance, when the app restarts or a second app instance connected to the same database sends `GET /tasks`, then the response is `200` with all three, each with the `id`, `title` and `due_date` returned on creation, oldest first (system AC-001.1, AC-001.3) (replaces AC-001.7)"
      - "Given the service is running, when a client sends `POST /tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` or only `{\"title\": \"Buy milk\"}`, then the response is `201` with the stored task (`due_date` `\"2026-12-24\"` or `null`) and a following `GET /tasks` from any instance lists it last (system AC-001.5)"
      - "Given the database cannot be reached, when a client sends `POST /tasks` or `GET /tasks`, then within 5 seconds the response is `503` with `{\"detail\": \"Task storage is unavailable\"}` while `/health` and `/ready` keep answering `200`, and once the database is reachable again `GET /tasks` lists every task created before and none of the failed requests (system AC-001.2)"
      - "Given the service is running, when a client sends `POST /tasks` with `title` missing, `null`, empty or only whitespace, then the response is `422` whose `detail` list holds an item with `loc` `[\"body\", \"title\"]`, `type` `title-required` and `msg` `Title is required`, and no task is stored (system AC-001.6)"
      - "Given the service is running, when a client sends `POST /tasks` with a `title` of 201 characters, then the response is `422` whose `detail` list holds an item with `loc` `[\"body\", \"title\"]`, `type` `title-max` and `msg` `Title can have at most 200 characters`, a title of exactly 200 characters is accepted, and no task is stored for the rejected one (system AC-001.6)"
      - "Given 999 tasks are stored, when two app instances on the same database each receive a valid `POST /tasks` at the same time, then exactly one answers `201`, the other `507` with `{\"detail\": \"Task limit of 1000 reached\"}`, and `GET /tasks` returns exactly 1000 tasks (system AC-001.8)"
    arguments: |
      Connection settings come only from the platform's DATABASE_URL (PG* also set); no credentials in the repo.
      The app starts and stays ready while the database is down (schema created idempotently on first use or at start with retry),
      so that clients get the contract's 503 and not a gateway error. Creation order is a database sequence, not a timestamp.
      The limit check and the insert run in one transaction under a lock shared by all instances.
    depends_on: []
    done: false
  - id: taskboard30-web
    shape: web-nextjs
    summary: Task board start page that lists and creates tasks
    acs: [AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given `GET {API_URL}/tasks` answers `200` with tasks, when a person opens the start page, then the page lists every task in the API's order with its title and its due date as `YYYY-MM-DD`, or `No due date` when `due_date` is `null` (system AC-001.3)"
      - "Given `GET {API_URL}/tasks` answers `200` with `[]`, when a person opens the start page, then the page shows `No tasks yet` and the create form with a title field, a date field and a submit button (system AC-001.4)"
      - "Given the board is open, when a person enters `Buy milk`, picks 2026-12-24 (or leaves the date empty) and submits, then the board sends `POST {API_URL}/tasks` with `{\"title\": \"Buy milk\", \"due_date\": \"2026-12-24\"}` (or `\"due_date\": null`), and on `201` the returned task appears last in the list without leaving the page and both fields are empty again (system AC-001.5)"
      - "Given the board is open, when a person submits an empty title, a title of only spaces or one longer than 200 characters, then no request is sent, the title field shows `Title is required` or `Title can have at most 200 characters`, and the entered values stay (system AC-001.6)"
      - "Given the board is open, when the API answers `POST /tasks` with `422`, then each `detail` item's `msg` is shown next to the field its `loc` ends with (`title` or `due_date`), the entered values stay and the list is unchanged (system AC-001.6)"
      - "Given `GET {API_URL}/tasks` fails (no connection, no answer within 5 seconds, or any status but `200`), when a person opens the start page, then the page shows `Tasks could not be loaded. Please try again later.` instead of the list (system AC-001.7)"
      - "Given the board is open, when `POST {API_URL}/tasks` fails (no connection, no answer within 5 seconds, `503` or any status the contract does not list), then the page shows `The task could not be saved. Please try again later.` and keeps the entered values (system AC-001.7)"
      - "Given the board is open, when `POST {API_URL}/tasks` answers `507`, then the page shows `The task limit of 1000 is reached.`, keeps the entered values and the list is unchanged (system AC-001.8)"
    arguments: |
      API_URL is a server-side setting (cluster-internal address): the page loads the list on the server and the form submits
      through a server action or route handler; never a NEXT_PUBLIC_ variable. Document API_URL in docs/env-vars.md.
      Keep a read-only @smoke test (the start page loads and shows the list or "No tasks yet").
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard30-api
    overlay: dev
    apply_after: taskboard30-api
    note: the persistent API goes to dev as soon as it merges; Postgres and its DATABASE_URL are already there from the gitops entry
  - service: taskboard30-web
    overlay: dev
    apply_after: merge_of_all
    note: the board's error and 503 handling is verified against the persistent API, so it lands after both merged
---

## Decomposition

Three entries, all at level 0: the gitops-app entry (applied first by `/system:ship`, `before-merge`), the Task API and the
board. The board needs no `depends_on` on the API: the API already serves `GET /tasks` and `POST /tasks`, and the contract
below fixes every field, status and message both sides build and test against. No shared library: the two repos share only
the HTTP contract, in different languages. Both components run in `dev` only today (`instances: {dev: {}}`), so the pins
are for `dev`; staging follows by `/instance:promote` once the components get a staging instance.

## taskboard30-gitops — Postgres for the Task API and the Task API's address for the board

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.3 · **Depends on:** []

A new `postgres` resource of type `database`, used by `taskboard30-api`: the platform creates the database and hands the API
`DATABASE_URL` (and `PG*`) from the connection Secret, so no credentials go into this repo (AC-001.1). The board gets
`API_URL: http://taskboard30-api`, the API's in-cluster Service (port 80 to the container's 8080), so that it can load and
create the tasks `GET /tasks` returns (AC-001.3). No replica or resource change: AC-001.1's "more than one instance" is
proven by the API's tests with two app instances on one database, and the spec sets no replica count.

## taskboard30-api — Persist tasks in Postgres

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.6, AC-001.8 · **Depends on:** []

The in-memory store is replaced by Postgres; the resource, fields, validation and 1000-task limit stay (spec A1, A2). It owns
persistence and shared order across instances (AC-001.1, AC-001.3, AC-001.5), the `503` when storage is down with no
half-created task (AC-001.2), the limit counted in the database and safe under concurrent instances (AC-001.8), and the
title errors of the contract, whose `msg` is the text the board shows (AC-001.6). Its spec 001 AC-001.7 ("`GET /tasks`
returns `[]` after a restart") is superseded by the first criterion. Tasks in memory at the switch-over are not carried over
(spec A8). Readiness does not depend on the database, so that a client gets the contract's `503` body instead of a gateway
error.

## taskboard30-web — Task board start page that lists and creates tasks

**Shape:** `web-nextjs` · **Criteria:** AC-001.3, AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The start page becomes the board: list and create form on one page (spec A4), due dates as `YYYY-MM-DD` (A6), a date field
for the due date (A5), English texts as worded in the criteria (A7). It checks the title before sending with the shared rules
and shows the API's `msg` at the field when the API answers `422` (A5). Every other failure maps to the two fixed messages of
AC-001.7, and `507` to the limit message of AC-001.8.

## Contract

Provider: `taskboard30-api`. Consumer: `taskboard30-web`, server side, at `API_URL` (`http://taskboard30-api` in the
cluster). JSON over HTTP, no authentication in any environment (spec A9). No events.

**Task** — `{"id": string (UUID, server-generated), "title": string (1 to 200 characters, stored as sent), "due_date": "YYYY-MM-DD" | null}`

**`GET /tasks`**

| Status | Body | When |
|---|---|---|
| `200` | JSON array of Task, every stored task, oldest first (creation order), no paging | storage reachable |
| `503` | `{"detail": "Task storage is unavailable"}` | the database cannot be reached or does not answer in time |

**`POST /tasks`** — body `{"title": string, "due_date": "YYYY-MM-DD" | null}`; `due_date` may be omitted (same as `null`);
past dates are accepted; unknown fields are ignored.

| Status | Body | When |
|---|---|---|
| `201` | the created Task | valid body, fewer than 1000 tasks stored |
| `422` | `{"detail": [{"loc": ["body", "<field>"], "type": "<rule id>", "msg": "<text to show>"}]}` | invalid body (see Rules) |
| `507` | `{"detail": "Task limit of 1000 reached"}` | 1000 tasks already stored; nothing is stored |
| `503` | `{"detail": "Task storage is unavailable"}` | the database cannot be reached or does not answer in time; nothing is stored |

A failed `POST` never leaves a partial task: the task is stored in one transaction or not at all.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    provider: taskboard30-api
    consumers: [taskboard30-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    provider: taskboard30-api
    consumers: [taskboard30-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    provider: taskboard30-api
    consumers: [taskboard30-web]
```

Rules no tool checks:

- `title-required` and `title-min` carry the `msg` `Title is required`; a title of only whitespace (`"   "`) or `null` is
  rejected the same way, with `type` `title-required`. `title-max` carries `Title can have at most 200 characters`.
- A `title` that is not a string answers `422` with `loc` `["body", "title"]`, `type` `title-type`, `msg` `Title must be text`
  (the board always sends a string).
- A `due_date` that is not a calendar date in `YYYY-MM-DD` form answers `422` with `loc` `["body", "due_date"]`, `type`
  `due-date-format`, `msg` `Due date must be a date in the form YYYY-MM-DD` (a date field cannot produce one; should it arrive, the board shows its `msg` at the date field like every `422` item).
- The board checks `title-required`, `title-min` (after trimming, so only spaces counts as empty) and `title-max` before
  sending, with the same texts.

### Errors

```yaml
errors:
  status: 422
  body:
    list: detail
    field: loc
    rule: type
    message: msg
  unlisted:
    message: "The task could not be saved. Please try again later."
```

The `422` body keeps the Task API's FastAPI shape (spec A1): `detail` is a list, `loc` is a path whose last element is the
field name, `type` is the rule id, `msg` is the text. The board shows each item's `msg` at the field the `loc` path ends with
(a plain string `loc` names the field directly). On `POST /tasks` the board shows `The task limit of 1000 is reached.` for `507`;
`503`, any other status, a body it cannot read, no connection or a timeout are unlisted and show
`The task could not be saved. Please try again later.` with the entered values kept. On `GET /tasks` anything but `200` with
a JSON array shows `Tasks could not be loaded. Please try again later.` instead of the list.

### Timeouts

- Board to API, `GET /tasks` (on page load) and `POST /tasks` (on submit): 5 seconds each, no retry. A timeout or refused
  connection counts as the failure of AC-001.7: the page still renders, with the load message instead of the list, or the save
  message next to the form with the values kept.
- API to Postgres: connect timeout 3 seconds, statement timeout 3 seconds, so that the API answers `503` within 5 seconds and
  before the board gives up. No request waits for the database to come back; the next request tries again.
- The API starts, and `/health` and `/ready` answer `200`, while the database is down; requests to `/tasks` answer `503` until it
  is back.

## gitops-app PR

The entry PR adds the `postgres` database resource, `uses: [postgres]` on `taskboard30-api` and `API_URL` on `taskboard30-web`,
rendered with `devbox run render`; it lands before the components merge. After Argo reconciles in `dev`: the Postgres cluster
is healthy, the API pod has `DATABASE_URL` from `taskboard30-postgres-app` and the web pod has `API_URL=http://taskboard30-api`.
Then `taskboard30-api` is pinned in `dev` after its merge (verify: create a task, restart the pod, `GET /tasks` still lists it),
and `taskboard30-web` after both merged (verify: the board at `taskboard30-web.taskboard30-dev.localhost` lists the API's
tasks and creates one).
