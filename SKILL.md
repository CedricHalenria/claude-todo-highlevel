---
name: todo
description: >-
  Manage tasks and subtasks in the HighLevel / GoHighLevel / LeadConnector task manager
  ("Projects" / Tasks V2 / Kanban) of one sub-account and space: list, add, edit, move,
  complete, reopen, comment and delete tasks and subtasks. `/todo setup` picks the account,
  space, list and default assignee and saves them. Use for "/todo", "/todo setup", "my tasks",
  "add a task", "mark it done"; FR « mes tâches », « ajoute une tâche », « valide la tâche »;
  NL « mijn taken », « taak toevoegen »; DE « meine Aufgaben », « Aufgabe erledigt »;
  ES « mis tareas », « añade una tarea »; IT « le mie attività »; PT « minhas tarefas ».
---

# /todo — HighLevel task manager

Manages the tasks of **one** HighLevel sub-account and space, chosen once with `/todo setup`.
Works for anyone who has the **LeadConnector MCP** connected (tools `mcp__leadconnector__*`).

## 0. Language — answer in the user's language

- Reply in the language the user writes in. If unclear, use `language` from the config,
  then English.
- Task titles and descriptions are the user's data: **never translate them**. Write new tasks
  in the language the user dictated them in.
- Show statuses with the labels from the table in §5, in the reply language.
- Dates: format in the user's locale (`28/11/2026` in FR/NL/DE/ES/IT/PT, `11/28/2026` in en-US).
  Interpret relative dates (« demain », "next Monday", « vrijdag ») in the config `timezone`.

## 1. Config

File: `~/.config/ghl-todo/config.json` (IDs only, no secret — the MCP holds the credentials).

```json
{
  "version": 1,
  "locationId": "…", "locationName": "…",
  "companyId": "…",
  "spaceId": "…", "spaceName": "…",
  "listId": "…", "listName": "…",
  "defaultAssignee": "<userId or null>", "defaultAssigneeName": "…",
  "timezone": "Europe/Brussels",
  "language": "fr",
  "uiUrl": "https://app.gohighlevel.com/v2/location/<locationId>/tasks"
}
```

- Before any command except `setup`: read it. **Missing or unreadable → run setup first**
  (say so in one line), then carry on with the user's original request.
- Never write the file outside of `setup` or an explicit "change my default …" request.

## 2. Calling the API

All calls go through `mcp__leadconnector__execute_operation` with `locationId` = config
`locationId`. Load the tools with ToolSearch
(`select:mcp__leadconnector__list_locations,mcp__leadconnector__execute_operation,mcp__leadconnector__describe_operation`)
if they are deferred. If the LeadConnector MCP is absent or fails: stop and say the
connector must be connected — do not improvise another route.

| Need | operationId | Params (shape) |
|---|---|---|
| Search / list tasks | `search-projects-tasks` | `body: {limit, listIds:[listId], subtaskViewMode:"expanded", query?, filters?, sort?, searchAfter?}` |
| One task | `get-projects-task` | `path: {taskId}` |
| Create task / subtask | `create-projects-list-task` | `path: {listId}`, `body: {title, dueDate, body?, priority?, status?, startDate?, assignees?, parentTaskId?}` |
| Edit / complete / reopen | `update-projects-task` (**PATCH**) | `path: {taskId}`, `body: {only the fields that change}` |
| Move to another list | `set-projects-task-home-list` | `path: {taskId}`, `body: {listId}` |
| Delete task / subtask | `delete-projects-task` | `path: {taskId}` |
| Comments | `list-projects-task-comments`, `create-projects-task-comment` | `path: {taskId}`, `body: {body}` |
| Spaces / folders / lists | `get-projects-spaces`, `get-projects-space-folders`, `get-projects-space-lists`, `get-projects-folder-lists` | `path: {spaceId}` / `{folderId}` |
| Statuses of the space | `get-projects-space-statuses` | `path: {spaceId}` |
| Users | `get-location` (gives `companyId`), then `search-users` | `query: {companyId, limit:"100"}` |

Rules learned the hard way:
- **Every write needs an `idempotencyKey`**: `todo-<action>-<taskId or slug>-<YYYYMMDDHHmm>`.
  Reuse the same key only to retry the *same* request.
- `create` **requires `title` and `dueDate`** (ISO 8601). No date given → use **tomorrow 17:00**
  in the config timezone and say so in the reply.
- `update` is a PATCH: send **only** the fields that change. Never resend the whole task.
- **One assignee at most** (`assignees: ["<userId>"]`); more → 422. Default = config
  `defaultAssignee`.
- `priority`: 1 = urgent, 2 = high, 3 = normal, 4 = low.
- Search is scoped with `listIds` (max 10); never combine it with a `graph` filter.
- Paginate with `searchAfter` until it is null when the user asks for "all".
- After a delete, `get-projects-task` answers **403** (not 404) and search may still show the
  task for a few seconds: confirm with a `query` search, not with `get`.
- Errors: show the upstream `message` in one line, fix the params, retry once. 401/403 on every
  call → the connector has no access to this sub-account: suggest `/todo setup`.

## 3. Resolving "which task?"

Users name tasks loosely ("the mail one", « la deuxième », a few words of the title).
1. Search the configured list with `subtaskViewMode: "expanded"` (and `query` when the user
   gave words of the title).
2. Exactly one match → act. Several → show a short numbered list (title, parent, due date) and
   ask which one. None → say so; offer to create it.
3. Numbers ("2", « la 3 ») refer to the **last list you displayed** in this conversation.

## 4. Commands

`/todo` with no argument = list. Natural-language requests map to the same actions.

**List** — open tasks of the configured list (`statusGroup` ≠ `closed`), parents with their
subtasks indented, sorted by due date. Each line: number, status label, title, due date
(flag overdue ones), priority if 1–2. Footer: count + `uiUrl`. "all" / « tout » includes
completed ones; "late" / « en retard » = overdue only; "today" = due today.

**Add** — `/todo add <title> [due date] [priority] [under <parent>]`. Subtask = `parentTaskId`
of the resolved parent, same `listId`. Confirm with the created title, due date, parent.

**Done / reopen** — PATCH `{"status":"completed"}` / `{"status":"to_do"}`. Completing a parent
whose subtasks are still open: ask whether to complete them too (never silently).

**Edit** — PATCH the changed fields only: title, `body` (simple HTML `<p>…</p>`), `dueDate`,
`startDate`, `priority`, `status`, `assignees`, `parentTaskId` (turn into a subtask).

**Move** — another list: `set-projects-task-home-list`. A 409 means it is already on that list
(or as an additional list): say so. "Move under X" = PATCH `parentTaskId`.

**Comment** — `create-projects-task-comment` with `body: "<p>…</p>"`.

**Delete** — **always ask for confirmation first**, naming the task and how many subtasks it
has. Never delete in bulk without listing what will go.

After every write, show the result from the API response (not from what you sent).

## 5. Statuses

Read the real keys once per session with `get-projects-space-statuses` (spaces can be
customised). Default HighLevel keys and their labels:

| key | group | en | fr | nl | de | es | it | pt |
|---|---|---|---|---|---|---|---|---|
| `to_do` | to_do | To do | À faire | Te doen | Zu erledigen | Por hacer | Da fare | A fazer |
| `doing` | to_do | Doing | En cours | Bezig | In Arbeit | Haciendo | In corso | Fazendo |
| `in_progress` | doing | In progress | En avancement | In uitvoering | In Bearbeitung | En progreso | In lavorazione | Em andamento |
| `blocked` | doing | Blocked | Bloqué | Geblokkeerd | Blockiert | Bloqueado | Bloccato | Bloqueado |
| `in_review` | done | In review | En relecture | Ter review | In Prüfung | En revisión | In revisione | Em revisão |
| `completed` | closed | Complete | Terminé | Voltooid | Erledigt | Completado | Completato | Concluído |

A custom status not in this table: show its `label` as returned by the API.

## 6. `/todo setup`

Interactive, one question at a time, in the user's language. Re-running it shows the current
values and lets the user change only what they want.

1. **Account** — `mcp__leadconnector__list_locations` (paginate with `pageToken`; if the user
   gives a name, pass `query`). The user may also paste a HighLevel URL: the sub-account id is
   the segment after `/location/`. Single-location connection → take it, just confirm.
2. **Space** — `get-projects-spaces`. Show the spaces; one only → confirm it. A 422 / feature
   error here means the sub-account has no Tasks V2 / Projects: say so and stop.
3. **List** — `get-projects-space-lists` plus, for each folder from `get-projects-space-folders`,
   `get-projects-folder-lists`. One list → take it. Several → ask which one new tasks go to.
4. **Default assignee** — `get-location` → `companyId`, then `search-users`. Ask "who are you?"
   (or "nobody"). Store the userId.
5. **Timezone** — `timezone` of `get-location`, confirm or let the user change it.
6. **Language** — the language of the conversation; confirm.
7. Write the config (`mkdir -p ~/.config/ghl-todo`), then do a **read test**:
   `search-projects-tasks` with `limit: 5`. Report "configured: <account> › <space> › <list>,
   N open tasks" and show them.

Do not create spaces, lists or statuses during setup unless the user asks.

## 7. Guardrails

- Only touch the configured location. A request about another account → ask to run
  `/todo setup` again (or confirm a one-off with the user).
- Never delete without explicit confirmation; never "clean up" tasks on your own initiative.
- Test data you create must be deleted afterwards and use an obvious title ("TEST …").
- Keep replies short: the list, or one line per change. No raw JSON.
