# fenbs-mcp

Shared AI memory for your work, across ChatGPT, Claude, Cursor and all your AI agents.

**Switch AI models. Keep all your work.** [fenbs](https://fenbs.ai) keeps your projects, tasks,
decisions and history in one place that every AI you use can read and add to. When you switch AI
models, the next one picks up where the last one stopped, without losing context.

People decide the rules and assistants follow them; every change is signed by who made it, person
or assistant. Free for up to 5 people and 50 open tasks: <https://fenbs.ai>

## You probably do not need this package

fenbs speaks MCP over HTTP with a browser sign-in. Most clients connect to it directly, with no
token to copy:

| Client | How |
|---|---|
| Claude Code | `claude mcp add --transport http fenbs https://fenbs.ai/api/mcp` then `/mcp` |
| Claude (desktop / web) | Customize → Connectors → + → Add custom connector with `https://fenbs.ai/api/mcp` (every plan; one on Free) |
| Cursor | `mcp.json`: `{"mcpServers":{"fenbs":{"url":"https://fenbs.ai/api/mcp"}}}` |
| VS Code (Copilot) | `.vscode/mcp.json`: `{"servers":{"fenbs":{"type":"http","url":"https://fenbs.ai/api/mcp"}}}` |
| ChatGPT (web) | Settings → Security and login → Developer mode; then Plugins → + → a developer-mode app with the URL, and pick it from Developer mode in the chat's + menu (Pro, Plus, Business, Enterprise, Education) |

Step-by-step pages: <https://fenbs.ai/integrations>

## When you do

Use `fenbs-mcp` when the client only speaks **stdio**, or the machine cannot open a browser (CI, a
server, a container). It bridges stdin/stdout to the remote server with a token you issue by hand.

1. In fenbs: Settings → **Connect an AI assistant** → name it, tick read / write / comment → copy the
   token. It is shown once.
2. Run:

```sh
FENBS_TOKEN=your-token npx -y fenbs-mcp
```

Or in a client config that wants a command:

```json
{
  "mcpServers": {
    "fenbs": {
      "command": "npx",
      "args": ["-y", "fenbs-mcp"],
      "env": { "FENBS_TOKEN": "your-token" }
    }
  }
}
```

## What the assistant can then do

Tasks: `fenbs_whoami` · `fenbs_list_boards` · `fenbs_list_items` · `fenbs_get_item` · `fenbs_create_item` ·
`fenbs_update_item` · `fenbs_flag_item` · `fenbs_comment` · `fenbs_search` · `fenbs_delete_item` · `fenbs_restore_item`

Pre-approved for AI: `fenbs_next_approved_task` · `fenbs_release_task`

Decisions and rules: `fenbs_list_decisions` · `fenbs_get_decision` · `fenbs_add_decision` · `fenbs_update_decision` ·
`fenbs_request_signoff` · `fenbs_delete_decision` · `fenbs_restore_decision`

Lessons learned: `fenbs_list_lessons` · `fenbs_get_lesson` · `fenbs_add_lesson` · `fenbs_update_lesson` ·
`fenbs_apply_lesson` · `fenbs_delete_lesson` · `fenbs_restore_lesson`

AI context: `fenbs_get_context` · `fenbs_add_context_note` · `fenbs_list_context_notes` ·
`fenbs_update_context_note` · `fenbs_delete_context_note`

**Rules are decisions.** A rule is a decision that holds from now on (`standingRule: true`). When a
person says how something must always, or never, be done, the assistant records it with
`fenbs_add_decision` (status `decided`, deciders `[{ "me": true }]` for the person it works for, their words quoted), never as a context
note. `fenbs_get_context` shows the rules first and in full; assistants follow every one. Context notes
are only for facts nobody chose: how the code works, a trap, where something lives.

Projects: `fenbs_list_projects` · `fenbs_add_project` · `fenbs_rename_project` · `fenbs_delete_project` ·
`fenbs_restore_project`

Save progress and project: `fenbs_save_progress` · `fenbs_update_project`

Glossary, listings and processes: `fenbs_glossary` · `fenbs_listings` · `fenbs_routines` · `fenbs_groups`

Files, jobs and releases: `fenbs_get_file` · `fenbs_job` · `fenbs_deployed` · `fenbs_archive_completed`

Notepad and prompts: `fenbs_notepad` · `fenbs_prompts`

**Save progress before a window is cleared.** Say "save progress" or "hand off" and the assistant calls
`fenbs_save_progress`: where each task stands, and where the project was left off. The next assistant
reads it first in `fenbs_get_context`. Lists and searches answer with short summary rows; pass
`full: true` for whole tasks.

The list comes from fenbs itself, so a new tool arrives without updating this package.

It acts as the person who issued the token and holds their role on the board, narrowed by the
scopes they ticked. A refusal is a sentence it can repeat to you: *"You are a Viewer on Kitchen
Refit, which cannot move tasks between lanes."* Revoke the token in Settings and it stops at once.

The whole guide, written for people and assistants alike: <https://fenbs.ai/llms.txt>

## Options

```
FENBS_TOKEN      the token (or --token <token>)
FENBS_MCP_URL    the endpoint (or --url <url>); default https://fenbs.ai/api/mcp
--version, --help
```

No dependencies. Node 20 or newer. MIT.

Routine processes have permanent `RTN-001` references, saved links `LNK-001`, and each execution `RUN-001`. Numbers are separate per board and never reused (gaps are possible). Use `ref` with `fenbs_routines`/`fenbs_listings` (read) and `fenbs_change_routines`/`fenbs_change_listings` (write); numeric `id` remains supported. `log_run` returns the exact `runRef` and `routineRef` (`logged.id` still means routine id). `get_run` takes `runRef`; `list_runs` accepts a routine ref/id and pages using `beforeId` from `nextBeforeId`. Search includes typed routine/link/run results; check `entityType` before using task tools.

Groups: `fenbs_groups` lists them and `fenbs_change_groups` changes them; both take `area` (`routines`, `links` or `lessons`) and `action` (`list`; or `add`, `rename`, `delete`). Add/rename takes `name`; rename/delete also takes `id`. Move a record with `fenbs_change_routines`/`fenbs_change_listings` update or `fenbs_update_lesson` and `groupId`; `0` means No group. References, task links, run history and schedules stay unchanged. `everyDays` sets a schedule independently of the group (1-366; 0 clears).

Delete a group without a choice first. A nonempty group returns `deleted: false`, `itemCount` (including deleted items), and the other groups. Suggest a destination: `moveToGroupId` moves its items there before deleting the group; `0` moves them to No group. `deleteItems: true` deletes the group and its items and requires the person's clear confirmation of that count. An empty group deletes immediately.

Put each lesson in Process, Technical, Testing, Deploy, or a new group. `fenbs_add_lesson`/`fenbs_update_lesson` accept `group` by name (trimmed, matched ignoring case, created if absent) or `groupId` (takes precedence; `0` means No group). New lessons with no selection have No group; omitted on update keeps their group. `fenbs_list_lessons` accepts `group` as name, id, or `"none"`, including with `deleted: true`. Lesson output includes `groupId` and `group`. The existing `category` and apply's `noteCategory` keep their separate meanings.
