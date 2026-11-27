# /todo — HighLevel task manager for Claude Code

Manage the tasks and subtasks of your HighLevel (GoHighLevel / LeadConnector) task manager —
"Projects" / Tasks V2 — by talking to Claude, in your own language.

**Languages**: replies follow the language you write in (EN, FR, NL, DE, ES, IT, PT tested
labels; any other language works, statuses then use the API labels). Your task titles are
never translated.

## Requirements

- Claude Code (CLI, desktop or web).
- The **LeadConnector MCP** connected to your HighLevel account (tools `mcp__leadconnector__*`),
  with access to the sub-account whose tasks you want to manage.
- The sub-account must have the new task manager (Tasks V2 / Projects) enabled.

## Install

```sh
git clone https://github.com/CedricHalenria/claude-todo-highlevel.git ~/.claude/skills/todo
```

(or into `<project>/.claude/skills/todo/` for a single project), then open a new Claude Code
session. Update later with `git -C ~/.claude/skills/todo pull`.

## First run

```
/todo setup
```

Claude asks, one question at a time: which sub-account, which space, which list new tasks go
to, who you are (default assignee), your timezone and language. The answers are saved in
`~/.config/ghl-todo/config.json` (IDs only, no secret). Run `/todo setup` again at any time
to change them.

## Use

| You say | What happens |
|---|---|
| `/todo` | open tasks with their subtasks, sorted by due date |
| `/todo add Call the accountant friday, high` | new task, due Friday, priority high |
| `/todo add Send the quote under 2` | subtask of task n° 2 of the last list |
| `/todo done 3` / « valide la 3 » | marks it complete |
| `/todo move 1 to <list>` | moves it to another list |
| `/todo late` / « en retard » | overdue tasks only |
| « supprime la tâche test » | asks for confirmation, then deletes |

Plain sentences work too: « ajoute une tâche pour demain : relancer Marie », "what's due
today?", « mijn taken van deze week ».

## Safety

- Deletions always need your confirmation.
- Updates only send the fields that change (PATCH): nothing else on the task is touched.
- The skill only works on the sub-account chosen in setup.

## Français

`/todo setup` pour choisir le compte, l'espace et la liste, puis `/todo` pour voir vos tâches.
Parlez naturellement : « ajoute », « valide », « déplace », « supprime ». Claude répond dans
votre langue.
