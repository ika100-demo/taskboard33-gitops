---
spec_id: 001-persistent-tasks-in-postgres-and-a-task
title: Persistent tasks in Postgres and a task web UI
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres and a task web UI

## Problem

The Task API keeps tasks only in the memory of its running process: every restart, redeploy or new image loses every task, and more than one instance would show different lists. The website has no features yet, so people can reach tasks only by calling the API directly. Users of the taskboard therefore cannot rely on it to remember anything, and cannot use it without technical tools. This feature keeps tasks in a Postgres database owned by the system and gives people a web page to see and create tasks.

## Stories

As a taskboard user, I want the tasks I created to still be there after the service was restarted or updated, so that I can rely on the taskboard to remember them.
**Repos:** taskboard33-api, taskboard33-gitops

As a taskboard user, I want to see all tasks on a web page, so that I know what is ahead of me without calling an API.
**Repos:** taskboard33-web, taskboard33-gitops

As a taskboard user, I want to create a task with a title and an optional due date on that web page, so that I can record work without technical tools.
**Repos:** taskboard33-web, taskboard33-api

## Acceptance criteria

- **AC-001.1** Given tasks "A", "B" and "C" were created through `POST /tasks` of the Task API, when every instance of the Task API is restarted or replaced by a new version, then `GET /tasks` returns `200` with exactly those three tasks, each with the same `id`, `title`, `due_date` and `created_at` as returned on creation, oldest first.
- **AC-001.2** Given the Task API runs with 2 instances, when a task is created through one instance, then a `GET /tasks` answered by any instance lists that task.
- **AC-001.3** Given the Task API cannot reach its database, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with a JSON body holding a `detail` message, no task is created, and the API's readiness endpoint `/ready` answers `503` until the database is reachable again; once it is, both endpoints work again without a restart.
- **AC-001.4** Given tasks exist, when a user opens the website's home page `/`, then the page lists every task with its title and its due date in the form `YYYY-MM-DD` (or "No due date" when it has none), oldest first, including tasks created directly through the API; given no tasks exist, the page shows "No tasks yet".
- **AC-001.5** Given the home page is open, when the user enters the title "Buy milk" and, optionally, a due date and submits the form, then within 2 seconds the new task appears at the end of the list without the user reloading the page, the form is cleared, and `GET /tasks` of the Task API contains the task with that title and due date.
- **AC-001.6** Given the home page is open, when the user submits a title that is empty, only whitespace or longer than 200 characters after trimming, then the page shows the message "Enter a title of 1 to 200 characters" at the title field, keeps the entered values, and no task is created.
- **AC-001.7** Given the Task API or its database is unavailable, when a user opens the home page, then the page shows "Tasks could not be loaded. Try again later." instead of the list (never "No tasks yet"); and when a user submits a valid task, then the page shows "The task could not be saved. Try again." and keeps the entered values.

## Non-goals

- Editing, completing or deleting a task, in the API or the web page.
- Filtering, search, sorting options and pagination of the list.
- Users, sign-in and per-user task lists: the API and the web page stay open to everyone who reaches them, as the API is today.
- Carrying over tasks held in the memory of the currently running API: they are test data and are lost once, when the database-backed version is deployed.
- Database backups and restore; they can be added with a later change to the system without a new feature spec.
- Changing the task fields, the validation rules or the endpoints of the Task API (`POST /tasks`, `GET /tasks`, 422 on invalid input) beyond the persistence and the `503` case above.

## Assumptions

- **A1** The system declares one Postgres database used only by the Task API; the website never reaches the database directly and gets and creates tasks only through the Task API (other option: the website reads the database itself; affects AC-001.4, AC-001.5).
- **A2** Tasks held in memory by the running API when the database version is deployed are dropped, not migrated, because they are lost on every restart already (other option: a one-off copy into the database; affects AC-001.1).
- **A3** The task page is the website's home page `/`; there is no separate task route (other option: `/tasks`; affects AC-001.4 to AC-001.7).
- **A4** The web form applies the same title rule as the API (trimmed, 1 to 200 characters) before sending, and due dates in the past are accepted, as the API accepts them (other option: only the API validates, the page shows its 422; affects AC-001.6, AC-001.5).
- **A5** The due date is entered with the browser's date picker and shown as `YYYY-MM-DD` (other option: a localized format such as `24.12.2026`; affects AC-001.4, AC-001.5).
- **A6** The list shows title and due date only, oldest first, as the API returns it; `created_at` and `id` are not shown (other option: show the creation time, or newest first; affects AC-001.4).
- **A7** A database outage is answered with `503` and a JSON `detail` message, and `/ready` reports not ready, so the platform stops routing to an instance that cannot serve tasks (other option: `500`, or `/ready` stays healthy; affects AC-001.3).
- **A8** The web page and the task endpoints stay open without sign-in in every environment, extending the access already decided for the Task API (other option: protect the web page with a login; affects AC-001.4, AC-001.5).
- **A9** The UI texts are English and exactly as quoted in the criteria (other option: other wording or German texts; affects AC-001.4, AC-001.6, AC-001.7).

## Notes for the architect

- AC-001.1 reverses AC-001.7 of the taskboard33-api spec `001-create-and-list-tasks-in-memory` ("restart returns `[]`"); the API's component spec derived from this plan must supersede it there.
- The API's earlier note limits it to one replica and one worker because tasks lived per process; with AC-001.2 that limit goes away.
- Smoke checks in the component specs: creating a task (web or API) writes data and runs only in dev; the home page loading and `GET /tasks` answering `200` are the read-only checks for staging and prod.

## Open questions

<!-- Only what may not be decided by default (spec 149): security or access, money, destroying or migrating data, or a request too ambiguous to build. Approval is refused while any is open. Strike answered ones (~~…~~) and fold the answer into the criteria. -->

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-03 created
- 2026-12-03 priority P1 proposed: P1: normal bug or feature
- 2026-12-03 approved
- 2026-12-03 building
- 2026-12-03 done
