# /todo — HighLevel task manager for Claude Code

Manage the tasks and subtasks of your HighLevel (GoHighLevel / LeadConnector) task manager —
"Projects" / Tasks V2 — by talking to Claude, in your own language.

**Languages**: replies follow the language you write in (EN, FR, NL, DE, ES, IT, PT tested
labels; any other language works, statuses then use the API labels). Your task titles are
never translated.

## Requirements

- **Claude Code** (terminal, desktop app or web), recent version. Any current Claude model
  works; Sonnet is enough.
- The **official HighLevel MCP connector, signed in with OAuth** (see below), with access to
  the sub-account whose tasks you want to manage.
- The sub-account must have the new task manager (Tasks V2 / Projects) enabled.

## Connect HighLevel (OAuth — required)

The skill calls the tools of HighLevel's Claude endpoint
`https://services.leadconnectorhq.com/mcp/anthropic/v2`. It must be registered under the
name **`leadconnector`** (the skill looks for tools named `mcp__leadconnector__*`):

```sh
claude mcp add --transport http leadconnector https://services.leadconnectorhq.com/mcp/anthropic/v2
```

Then, in Claude Code, run `/mcp`, pick `leadconnector`, sign in to HighLevel and select the
sub-accounts Claude may use. No key is stored on your machine.

**Private Integration Token (PIT): not supported.** The PIT endpoint (`/mcp/` + token +
location id) exposes a different, scope-limited tool set; the skill does not work with it as
is. A PIT is also a bearer secret: anyone who sees it can use it.

## Compatibility

| Client | Status |
|---|---|
| **Claude Code** (CLI, desktop, web) | ✅ Tested |
| **claude.ai / Claude app** (chat) | ⚠️ Not tested. Skills and custom connectors exist there, but the config is saved in a local file (`~/.config/ghl-todo/`), which a chat does not keep between conversations; connector tool names may also differ. Needs adapting. |
| **ChatGPT** | ❌ Not as is. ChatGPT reads the same `SKILL.md` format (OpenAI: Business, Enterprise, Edu, and Codex) and HighLevel offers a ChatGPT connector (OAuth), but the skill refers to Claude Code tool names and loading mechanism. A client-neutral version would be needed — untested. |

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

Prérequis : Claude Code et le connecteur MCP officiel de HighLevel, nommé `leadconnector`,
connecté **en OAuth** (commande `claude mcp add` ci-dessus, puis `/mcp` pour vous identifier).
Les jetons d'intégration privée (PIT) ne sont pas pris en charge. ChatGPT et claude.ai : pas
encore (voir le tableau de compatibilité).

`/todo setup` pour choisir le compte, l'espace et la liste, puis `/todo` pour voir vos tâches.
Parlez naturellement : « ajoute », « valide », « déplace », « supprime ». Claude répond dans
votre langue.
