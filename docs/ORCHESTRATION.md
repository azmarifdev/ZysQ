# Multi-Agent Orchestration & Workflows (`ORCHESTRATION.md`)

> **Scope**: Specification of the agent roster, project/task state machines, Plan/PR/Output inline review loops, browser element pointing, `SKILL.md` skills, memory, scheduled routines, and report generation observed in `/usr/bin/openhq` (`core/src/work/*`, `core/src/office/*`, `core/src/board/*`).

---

## 1. Agent Roster & Roles

### 1.1 Six Core Functional Roles (`Ue` in frontend, `core/src/office/team.rs`)
| Role Key | Responsibility | Default Prompt Purpose |
| :--- | :--- | :--- |
| `lead` | **Runs the office** | Talks with the user, clarifies requirements, coordinates hand-offs |
| `research` | **Researches** | Inspects codebase, files, docs, and external context |
| `plan` | **Plans the work** | Turns goals into Epics, Features, and Tasks with acceptance criteria |
| `make` | **Makes things** | Implements tasks inside isolated Git worktrees + `bwrap` sandbox |
| `test` | **Tests** | Runs tests, verifies acceptance criteria, files bug tasks if needed |
| `review` | **Reviews** | Audits diffs, checks quality/regressions before user merge |

### 1.2 Extensible Department Personas (Observed in `.rodata`)
`agents` table supports customizable personas (`key`, `person`, `gone`, `set_paused`, `suggest_team`). Observed department keys include:
`project_manager`, `developer`, `qa`, `researcher`, `designer`, `marketer`, `finance`.

---

## 2. Project & Task State Machines

### 2.1 Project Phase Machine
```mermaid
stateDiagram-v2
    [*] --> talking
    talking --> researching : User submits goal
    researching --> deciding : Research complete
    deciding --> approving : Features & Plan drafted
    approving --> planning : User approves (or auto_approve=1)
    planning --> building : Tasks scheduled
    building --> [*] : All tasks done / merged
```

### 2.2 Task Board State Machine
```mermaid
stateDiagram-v2
    [*] --> todo
    todo --> building : Scheduler assigns agent + worktree
    building --> blocked : Missing dependency (needs/rests_on) or user question
    blocked --> building : Dependency done or save_answer
    building --> testing : Builder finishes + criteria met
    testing --> building : Test fails (returns++, feedback)
    testing --> reviewing : Tests pass
    reviewing --> approving : Reviewer passes
    approving --> building : User/PM requests changes (marks)
    approving --> done : Pull merged / approved
```
- **Audit Trail (`work` table)**: Every step logs `(task_id, role, helper, step, began, ended)`.
- **Concurrency & Safety**: `set_at_once` controls parallel task execution; `rounds` & `returns` bound retry loops.

---

## 3. Three Reviewable Artifact Loops (`plans`, `pulls`, `outputs`)

All three deliverable types share a unified **inline annotation (`*_marks`)** review protocol:
1. **Plan Review (`plans` + `plan_marks`)**:
   - Policy (`set_by_plan`): `readers` (`"both"` = agent + human), `reviewer`, `loop_big`.
   - User adds `plan_marks` (`quote`, `text`, `wish`), requests changes, and Planner revises until approved.
2. **Pull Request / Diff Review (`pulls` + `pull_tasks` + `pull_files` + `pull_marks` + `pull_news`)**:
   - Policy (`set_by_pull`): `into` (`"dev"` or `main`), `each` (`"feature"` or `"task"`), `readers`, `reviewer`, `github` (optional GitHub PR sync).
   - Tracks `files`, `added`, `removed`, `secrets` (from `secrets.rs`), and `set_file_read` per-file review progress.
   - Inline `pull_marks` anchor to `(file, before, line, last_line, quote, wish)` and cycle through `draft` → `open` → agent fix + `answer` → `resolved`.
3. **General Output Review (`outputs` + `output_marks`)**:
   - Policy (`set_by_output`): `kinds`, `readers`, `reviewer` for non-code deliverables (docs, reports, assets).

---

## 4. Specialized Workspace Capabilities

1. **Browser Element Pointing (`point`, `who_made`, `whose_lines`)**:
   - Injects a `#2f7bf6` highlight overlay (`2px solid #2f7bf6`, `8px` radius) into the embedded WebView preview.
   - Clicking a UI element captures its DOM `spot` and maps it via `who_made` / `whose_lines` to the exact source file, lines, or task—creating a targeted follow-up task or chat prompt.
2. **Multi-App Project Support (`apps` table)**:
   - `find_apps` / `look_for_apps` detect runnable sub-apps (`folder`, `how_to_run`, `address`), launched via `launch` or paused via `pause_app`.
3. **`SKILL.md` Skills, Memory & Scheduled Routines**:
   - **Skills**: Markdown instruction bundles (`SKILL.md`, `.agents/plugins`) stored in `skills` (`read_skill`, `save_skill`, `remove_skill`).
   - **Memory**: Persistent project/app facts (`memory` table: `remember`, `forget`).
   - **Routines**: Recurring scheduled tasks (`routines` table) with intervals `+1 day`, `+7 days`, `+1 month`, `+3 months`.
4. **HTML → PDF Reports (`write_report`, `report_pdf`)**:
   - Generates structured project status reports (`save_report`, `show_report`) and exports to PDF via sandboxed headless Chromium.
