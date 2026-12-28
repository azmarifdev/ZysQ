# IPC Contract & Effective SQLite Data Model (`IPC_AND_DATA_MODEL.md`)

> **Scope**: Complete reference of the Tauri v2 IPC surface (direct commands + 183 `call` RPC commands + events) and the **effective v25 SQLite schema** (merging all `CREATE TABLE` and `ALTER TABLE` migrations 1→25) observed in `/usr/bin/openhq`.

---

## 1. Hybrid IPC Transport

| Channel | Mechanism | Direction | Purpose |
| :--- | :--- | :--- | :--- |
| **Domain RPC** | `invoke("call", { command: { cmd, ... } })` | UI → Rust | 183 domain commands serialized via `serde` `Command` enum |
| **State Invalidation** | `listen("changed", cb)` | Rust → UI | Lightweight invalidation signal after DB/state mutations |
| **PTY Streaming** | `term_open` (`Channel<Uint8Array>`), `term_write`, `term_seen`, `term_resize`, `term_close` | Bi-dir | High-throughput terminal I/O with explicit `term_seen(id, bytes)` backpressure |
| **PTY Bold Font** | `invoke("term_font", { bold })` | UI → Rust | Terminal font weight preference |
| **Child WebView** | `web_open`, `web_place`, `web_go`, `web_close` + `listen("web")` | Bi-dir | Native embedded preview WebView positioned over DOM bounds |
| **OS & Window** | `show_folder`, `open_terminal`, `open_editor`, `open_app`, `open_site`, `voice_typing`, `update`, `install_update`, `licence`, `enter_licence`, `ask_licence`, `go_on`, `open_facebook` | UI → Rust | Native file manager, editor, browser, dialogs (`plugin:dialog\|open/save`) |
| **Shortcuts** | `listen("open")` / `Ctrl+Shift+D/C/F`, `Ctrl+T`, `Ctrl+J` | Rust/UI | Toggle Changes, Board, Files, Web Preview, Terminal |

---

## 2. Complete 183-Command RPC Reference (Grouped by Domain)

| Domain | Observed `cmd` Values & Key Parameters |
| :--- | :--- |
| **Offices & Setup (7)** | `home`, `open_office` (`office`), `new_office`, `set_office` (`name, kind, about`), `delete_office`, `set_logo`, `set_photo` (`data`) |
| **Projects & Apps (16)** | `add_project`, `project` (`project`), `rename_project` (`project, name`), `remove_project` (`project`), `folder` (`folder`), `set_running` (`project, running`), `set_auto_approve` (`project, on`), `set_begins` (`project, on`), `set_budget`, `find_apps` (`project`), `look_for_apps` (`folder`), `keep_apps`, `save_app` (`project, app`), `remove_app` (`id`), `launch` (`project, app, commands`), `launched` (`project`), `pause_app` (`id, paused`) |
| **Epics, Features & Tasks (18)** | `add_task`, `edit_task` (`task, change`), `move_task` (`task, to, text`), `remove_task` (`task`), `approve` (`project`), `approve_task` (`task`), `skip_task` (`task`), `undo_task` (`task`), `comment`, `steps` (`project, task`), `save_epic` (`project, epic`), `remove_epic` (`epic`), `save_story` (`project, story`), `remove_story` (`story`), `save_flow` (`flow`), `set_work` (`work, does`), `shut` (`project`), `keep_working` |
| **Talks & Chats (12)** | `new_talk` (`project`), `rename_talk` (`talk, name`), `remove_talk` (`talk`), `say` (`project, role, text, files, app, talk?`), `attach`, `new_chat`, `chat`, `rename_chat` (`chat, name`), `remove_chat` (`chat`), `ask` (`chat, role, text, files`), `ask_inline` (`project, task`), `ask_thread`, `save_answer` (`chat, message, to`), `attach_to_chat`, `hand_over` (`chat, project`) |
| **Plans & Plan Marks (9)** | `plan` (`plan`), `rule_plan`, `set_by_plan` (`project, by`), `save_plan_mark` (`plan, mark`), `set_plan_mark` (`mark, state`), `remove_plan_mark` (`mark`), `set_plan_readers` |
| **Pulls & Diff Marks (16)** | `pull` (`pull, since`), `pull_comments` (`pull`), `changes`, `merge_pull` (`pull`), `close_pull` (`pull`), `send_review` (`pull, ruling, text`), `ask_pull`, `set_by_pull` (`project, by`), `set_pull_readers` (`pull, readers`), `set_file_read` (`pull, file, read`), `save_mark` (`pull, mark`), `set_mark` (`mark, state`), `send_mark` (`mark`), `remove_mark` (`mark`), `ask_changes` |
| **Outputs & Output Marks (7)** | `output` (`output`), `rule_output`, `set_by_output` (`project, by`), `save_output_mark`, `set_output_mark` (`mark, state`), `remove_output_mark` (`mark`) |
| **Files, Git & GitHub (16)** | `files` (`project, task`), `file` (`project, task, path`), `new_file` (`project, task, path`), `save_file` (`project, task, path, text, was`), `rename_file` (`project, task, path, to`), `delete_file`, `restore_file` (`project, task`), `branches`, `github` (`project, look`), `github_page` (`page, project`), `github_sign_in`, `stop_github_sign_in`, `leave_github` (`project`), `put_on_github`, `send_to_github` (`project`), `set_github` (`project, auto`) |
| **Browser Pointing & Reports (9)** | `place`, `point` (`project, task, spot, text, files`), `who_made` (`project, task, spot`), `whose_lines` (`pull, file, before, from, to`), `write_report` (`project, options`), `save_report` (`project, options, words`), `show_report` (`project`), `stop_report` (`project`), `report_pdf` (`project, to`), `report_read`, `set_report` |
| **Team, Skills, Memory & Routines (16)** | `hire`, `let_go` (`role`), `let_team_go`, `save_agent` (`role, person`), `set_paused` (`role, paused`), `suggest_team` (`change`), `stop_suggesting`, `skills`, `skill` (`id`), `read_skill` (`from`), `save_skill` (`skill`), `remove_skill` (`id`), `memory` (`project`), `remember` (`id, project, text`), `forget` (`id`), `save_routine`, `set_routine` (`id, on`), `run_routine` (`id`), `remove_routine` (`id`) |
| **Providers, Keys & Costs (26)** | `connection`, `connect`, `disconnect`, `sign_in` (`tool`), `sign_in_code` (`code`), `stop_sign_in`, `sign_out` (`tool`), `try_tool` (`tool`), `stand_by` (`tool`), `add_key` (`tool, key, limit`), `key_page` (`tool, bill`), `models` (`tool`), `get_model` (`model`), `stop_model`, `look_local` (`tool, at, key`), `open_local` (`tool`), `use_local` (`tool, model, at, key`), `look_provider` (`at, key`), `use_provider` (`name, at, key, model, price, limit`), `costs`, `bill`, `set_limit` (`tool, limit`), `add_to_limit` (`tool, more`), `set_thrift` (`thrift`), `subscribe` (`page`), `stop_paying`, `leave_subscription`, `check_subscription` |
| **MCP Plugins, Sandbox, Phone, Posts & Misc (17)** | `plugins`, `add_plugin`, `look_at_plugin` (`id`), `connect_plugin`, `disconnect_plugin`, `set_plugin` (`id, writes`), `plugin_key` (`id`), `stop_plugin`, `connect_page`, `disconnect_page`, `get_sandbox` (`allow`), `connect_phone`, `phone_page` (`page`), `set_phone` (`sends`), `leave_phone`, `save_draft` (`draft`), `drop_draft`, `send_post` (`post, text, at`), `drop_post` (`post`), `take_post_back` (`post`), `set_notify` (`on`), `set_keep_fresh` (`on`), `update_windows`, `client_report`, `freshen` |

---

## 3. Effective v25 SQLite Schema Dictionary (29 Tables)

All `CREATE TABLE` definitions merged with `ALTER TABLE` migrations (`PRAGMA user_version = 1..25`):

### 3.1 Workspace, Projects & Board
1. **`projects`**: `id PK`, `name`, `folder UNIQUE`, `phase DEFAULT 'talking'`, `request`, `research`, `proposal`, `changes`, `running DEFAULT 1`, `trouble`, `auto_approve DEFAULT 0`, `how_to_run`, `created_at`, + `budget DEFAULT 0`, `as_one DEFAULT 0`, `last_number DEFAULT 0`, `talk_id`, `begins`, `pulls`, `plans`, `outputs`.
2. **`apps`**: `id PK`, `project_id FK`, `name`, `folder`, `about`, `how_to_run`, `address`, `paused DEFAULT 0`.
3. **`epics`**: `id PK`, `project_id FK`, `title`, `description`.
4. **`features`**: `id PK`, `project_id FK`, `title`, `description`, `planned DEFAULT 0`, `done DEFAULT 0`, + `epic_id`.
5. **`tasks`**: `id PK`, `project_id FK`, `number` (`UNIQUE(project_id, number)`), `feature_id FK`, `title`, `description`, `criteria`, `assignee`, `priority`, `status`, `feedback DEFAULT '[]'`, `rounds DEFAULT 0`, `returns DEFAULT 0`, `session`, `question`, `updated_at`, + `needs DEFAULT '[]'`, `fixes`, `found_in`, `in_folder DEFAULT 0`, `size DEFAULT 'normal'`, `passed DEFAULT '[]'`, `run`, `came_back DEFAULT 0`, `given_to`, `routine`, `most DEFAULT 0`, `spot`, `helpers DEFAULT '[]'`, `rests_on`, `created_by`, `created_at`, `given_by`, `given_at`, `done_at`, `app_id`, `met DEFAULT '[]'`, `subtasks DEFAULT '[]'`, `bug DEFAULT 0`, `changed DEFAULT '[]'`, `edits DEFAULT 0`, `moved DEFAULT 0`, `talk_id`, `quick DEFAULT 0`.
6. **`work`**: `id PK`, `task_id FK` (`INDEX work_task`), `role`, `helper`, `step`, `began`, `ended`.
7. **`comments`**: `id PK`, `task_id FK` (`INDEX comments_task`), `author`, `text`, `at`.

### 3.2 Conversations & Events
8. **`talks`**: `id PK`, `project_id FK` (`INDEX talks_project`), `name`, `at`, `request`, `next`.
9. **`messages`**: `id PK`, `project_id FK` (`INDEX messages_project(project_id, role)`), `role`, `from_founder`, `failed DEFAULT 0`, `text`, `at`, + `app_id`, `talk_id`.
10. **`events`**: `id PK`, `project_id FK` (`INDEX events_project(project_id, role)`), `role`, `task`, `kind`, `text`, `detail`, `at`, + `talk_id`.
11. **`chats`**: `id PK AUTOINCREMENT`, `name`, `request`.
12. **`chat_messages`**: `id PK`, `chat_id FK` (`INDEX chat_messages_chat(chat_id, role)`), `role`, `from_founder`, `failed DEFAULT 0`, `text`, `at`.

### 3.3 Reviewable Artifacts (`pulls`, `plans`, `outputs`) & Inline Marks
13. **`pulls`**: `id PK AUTOINCREMENT`, `project_id FK`, `number` (`UNIQUE(project_id, number)`), `feature_id FK` (`INDEX pull_feature`), `task_id FK` (`INDEX pull_task`), `title`, `about`, `branch`, `goes_into`, `state DEFAULT 'making'`, `round DEFAULT 0`, `readers`, `reviewer`, `seen`, `merged`, `files DEFAULT 0`, `added DEFAULT 0`, `removed DEFAULT 0`, `secrets DEFAULT '[]'`, `made_at`, `updated_at`, `ended_at`, `github`, `trouble`.
14. **`pull_tasks`**: `pull_id FK`, `task_id FK` (`INDEX pull_of_task`, `PK(pull_id, task_id)`), `id`, `fits DEFAULT 0`, `at`.
15. **`pull_marks`**: `id PK`, `pull_id FK` (`INDEX mark_pull`), `author`, `writer`, `file`, `before`, `line`, `last_line`, `quote`, `text`, `wish`, `state`, `round`, `whom`, `task_id FK` (`INDEX mark_task`), `answer`, `again`, `at`, `answered_at`, `github`.
16. **`pull_files`**: `pull_id FK`, `file`, `was`, `PK(pull_id, file)`.
17. **`pull_news`**: `id PK`, `pull_id FK` (`INDEX news_pull`), `who`, `what`, `at`.
18. **`plans`**: `id PK AUTOINCREMENT`, `project_id FK`, `number` (`UNIQUE(project_id, number)`), `about`, `state DEFAULT 'drafting'`, `round DEFAULT 0`, `readers`, `reviewer`, `reopened DEFAULT 0`, `made_at`, `updated_at`, `ended_at`.
19. **`plan_marks`**: `id PK`, `plan_id FK` (`INDEX mark_plan`), `author`, `writer`, `file`, `before`, `line`, `last_line`, `quote`, `text`, `wish`, `state`, `round`, `whom`, `task_id FK` (`INDEX plan_mark_task`), `answer`, `again`, `at`, `answered_at`.
20. **`outputs`**: `id PK AUTOINCREMENT`, `project_id FK`, `number` (`UNIQUE(project_id, number)`), `task_id FK` (`INDEX output_task`), `kind DEFAULT 'other'`, `path`, `title`, `about`, `state DEFAULT 'making'`, `round DEFAULT 0`, `readers`, `reviewer`, `made_at`, `updated_at`, `ended_at`.
21. **`output_marks`**: `id PK`, `output_id FK` (`INDEX mark_output`), `author`, `writer`, `file`, `before`, `line`, `last_line`, `quote`, `text`, `wish`, `state`, `round`, `whom`, `task_id FK` (`INDEX output_mark_task`), `answer`, `again`, `at`, `answered_at`.

### 3.4 Roster, Knowledge, Automation, Metering & Settings
22. **`agents`**: `position PK`, `key UNIQUE`, `person`, `gone DEFAULT 0`.
23. **`skills`**: `id PK`, `skill`.
24. **`memory`**: `id PK`, `project_id FK`, `author`, `text`, `at`, + `app_id`.
25. **`routines`**: `id PK`, `project_id FK`, `name`, `what`, `every`, `day`, `at`, `who`, `most`, `state`, `next`.
26. **`posts`**: `id PK`, `project_id FK`, `task`, `author`, `text`, `picture`, `status DEFAULT 'draft'`, `why`, `link`, `at`, + `goes_at`.
27. **`sessions`**: `id PK`, `model`, `context`, `at`, + `tool`.
28. **`usage`**: `id PK`, `project_id FK` (`INDEX usage_project`), `task`, `role`, `tool`, `session` (`INDEX usage_session`), `input`, `cached`, `output`, `at` (`INDEX usage_at`), + `step`, `model`, `ran`, `cost`.
29. **`paid`**: `tool`, `month`, `model`, `what`, `price`, `amount`, `usd`, `PK(tool, month, model, what, price)`.
30. **`settings`**: `key PK`, `value`. *(Note: 30 tables total counting `settings`!)*

### 3.5 ZysQ Scope Mapping
- **MVP v1**: `settings`, `agents`, `projects`, `epics`, `features`, `tasks`, `work`, `talks`, `messages`, `chats`, `chat_messages`, `pulls`, `pull_tasks`, `pull_marks`, `pull_files`, `plans`, `plan_marks`, `memory`, `skills`, `usage`.
- **v0.2+**: `apps`, `events`, `comments`, `pull_news`, `outputs`, `output_marks`, `routines`, `sessions`, `paid`.
- **Dropped**: `posts` (social media drafts) unless requested as a plugin.
