# ZysQ Design System & UI Architecture (`DESIGN.md`)

> **Purpose**: This document captures the exact visual design language, color tokens, typography, glassmorphic elevation, motion curves, spatial shell layout, and component anatomy observed in the reference artifact (`/usr/bin/openhq`, extracted from embedded `/main.css`, `/main.js`, `/first.js`, `/index.html`, and `/code/chunk-6BMRZ2AA.js`), adapted as a clean-room reference for **ZysQ** (React + TypeScript + Tailwind CSS v4).

---

## 1. Design Philosophy & Aesthetic Identity

1. **Atmospheric Dark-Glass Spatial Workspace**:
   - Full-viewport (`100dvh`) dark slate/navy canvas (`#12151d`) with floating, translucent frosted-glass panels (`backdrop-blur-xl` / `backdrop-blur-2xl` + `backdrop-saturate-150`).
   - Subtle specular top-edge inner highlights (`inset 0 1px 0 rgb(255 255 255 / 0.08)`), hair-thin translucent borders (`rgba(255, 255, 255, 0.10–0.20)`), and deep ambient drop shadows (`0 24px 50px -18px rgb(0 0 0 / 0.85)`).
   - Cool ice-blue interactive accents (`#9cc2ff`, `#7fb0ff`, `#a9c7ff`, `#1f63d8`) rather than harsh neon, creating a calm, high-contrast engineering environment.
2. **Desktop-Native Ergonomics**:
   - Application chrome is `select-none` so clicking/dragging panels feels native; selectable text is explicitly enabled inside `[role="log"]` (chat/agent streams) and `[role="dialog"]` (modals/inspectors).
   - Thin, unobtrusive scrollbars (`scrollbar-width: thin; scrollbar-color: #ffffff40 transparent`) and `overscroll-contain` on scrollable lists.
   - `tabular-nums` on all counters, token meters, costs, line numbers, and timestamps to prevent layout jitter.
   - Crisp `focus-visible` keyboard rings (`outline-2 outline-[#7fb0ff]`).

---

## 2. Complete Design Token Reference (Tailwind CSS v4)

### 2.1 Theme CSS Variables (`:root` Light & `.dark` Default Dark)

The application defaults to `<html lang="en" class="dark">` with `color-scheme: dark`.

```css
:root {
  --background: oklch(100% 0 0);
  --foreground: oklch(14.5% 0 0);
  --card: oklch(100% 0 0);
  --card-foreground: oklch(14.5% 0 0);
  --popover: oklch(100% 0 0);
  --popover-foreground: oklch(14.5% 0 0);
  --primary: oklch(20.5% 0 0);
  --primary-foreground: oklch(98.5% 0 0);
  --secondary: oklch(97% 0 0);
  --secondary-foreground: oklch(20.5% 0 0);
  --muted: oklch(97% 0 0);
  --muted-foreground: oklch(55.6% 0 0);
  --accent: oklch(97% 0 0);
  --accent-foreground: oklch(20.5% 0 0);
  --destructive: oklch(57.7% .245 27.325);
  --success: oklch(52.7% .154 150.069);
  --warning: oklch(55.5% .163 48.998);
  --info: oklch(48.8% .243 264.376);
  --border: oklch(92.2% 0 0);
  --input: oklch(92.2% 0 0);
  --ring: oklch(70.8% 0 0);
  --radius: .625rem;
  --sidebar: oklch(98.5% 0 0);
  --sidebar-foreground: oklch(14.5% 0 0);
  --sidebar-primary: oklch(20.5% 0 0);
  --sidebar-primary-foreground: oklch(98.5% 0 0);
  --sidebar-accent: oklch(97% 0 0);
  --sidebar-accent-foreground: oklch(20.5% 0 0);
  --sidebar-border: oklch(92.2% 0 0);
  --sidebar-ring: oklch(70.8% 0 0);
  --ease-glide: cubic-bezier(.16, 1, .3, 1);
  color-scheme: light;
}

.dark {
  --background: oklch(14.5% 0 0);
  --foreground: #f4f6fb;
  --card: oklch(20.5% 0 0);
  --card-foreground: oklch(98.5% 0 0);
  --popover: oklch(20.5% 0 0);
  --popover-foreground: oklch(98.5% 0 0);
  --primary: #f3f6ff;
  --primary-foreground: #0d1322;
  --secondary: oklch(26.9% 0 0);
  --secondary-foreground: oklch(98.5% 0 0);
  --muted: oklch(26.9% 0 0);
  --muted-foreground: #b9c3d6;
  --accent: oklch(26.9% 0 0);
  --accent-foreground: oklch(98.5% 0 0);
  --destructive: oklch(70.4% .191 22.216);
  --success: oklch(72.3% .219 149.579);
  --warning: oklch(76.9% .188 70.08);
  --info: oklch(70.7% .165 254.624);
  --border: #ffffff21;
  --input: #ffffff2b;
  --ring: #9cc2ff;
  --sidebar: oklch(20.5% 0 0);
  --sidebar-foreground: oklch(98.5% 0 0);
  --sidebar-primary: oklch(48.8% .243 264.376);
  --sidebar-primary-foreground: oklch(98.5% 0 0);
  --sidebar-accent: oklch(26.9% 0 0);
  --sidebar-accent-foreground: oklch(98.5% 0 0);
  --sidebar-border: oklch(100% 0 0 / .1);
  --sidebar-ring: oklch(55.6% 0 0);
  color-scheme: dark;
}
```

### 2.2 Surface Elevation Ladder (Exact Dark-Mode Hex & Alpha Tokens)

| Elevation Layer | Background Token | Blur / Saturation | Border & Shadow | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **L0 — App Canvas** | `#12151d` | — | — | Root viewport (`h-dvh overflow-hidden`) |
| **L1 — Recessed / Code / Terminal** | `#0a0e18`, `#0d1117`, `#0e131f/95` | `backdrop-blur-md` (tooltips) | `border-white/15` | `xterm.js` canvas, code blocks, tooltips |
| **L2 — Main Glass Workspace** | `#10141e/72` | `backdrop-blur-xl backdrop-saturate-150` | `border-l border-white/10` | Primary right/center workspace panel |
| **L3 — Floating Glass Card** | `#161c2b/70` | `backdrop-blur-xl backdrop-saturate-150` | `border-white/20`, `shadow-[0_24px_50px_-18px_rgb(0_0_0/0.85),inset_0_1px_0_rgb(255_255_255/0.08)]` | Tool-call cards, inline prompts, glass callouts |
| **L4 — Sticky Sub-header** | `#1b212c` | — | `border-b border-white/[0.07]`, `min-h-[44px]` | Panel top bars, board/diff headers |
| **L5 — Message Bubble / Pill** | `#1b2232/90`, `#1b2232/95` | — | `border-white/10`, `shadow-[0_4px_16px_rgb(4_8_18/0.35)]` | Assistant chat bubbles, suggestion pills |
| **L6 — Elevated Popover / Sheet** | `#1c2333/96`, `#1c2333` | `backdrop-blur-2xl` | `border-white/15`, `shadow-[0_24px_60px_-12px_rgb(3_6_14/0.8)]` | Dropdown menus, floating inspector (`w-[450px]`) |
| **L7 — Modal / Dialog Surface** | `#1a2131/97` | Backdrop `bg-[#0a0e18]/45 backdrop-blur-[14px]` | `border-white/15`, `rounded-3xl`, `shadow-[0_24px_60px_-12px_rgb(3_6_14/0.85)]` | Settings, New Project, Tour, Review dialogs |
| **L8 — Interactive Hover** | `#2b3448`, `white/[0.04]`, `white/10` | — | — | Pill hover, row hover, icon button hover |

### 2.3 Ink / Typography Color Ladder

| Role | Hex Token | Usage |
| :--- | :--- | :--- |
| **Primary Ink** | `#f4f6fb` / `#f2f4f8` | Headings, active labels, primary body |
| **Secondary Body** | `#dbe3f2` / `#dfe5f0` / `#d5dcea` | Descriptions, markdown prose, task summaries |
| **Muted Metadata** | `#b9c3d6` / `#aab2c2` / `#c3cbda` | Secondary labels, timestamps, `--muted-foreground` |
| **Subtle / Placeholder** | `#8e9ab2` / `#6f7b92` / `#5b6679` | Input placeholders, disabled text, dividers |
| **Accent Link / Action** | `#a9c7ff` / `#9cc2ff` / `#7fb0ff` / `#8fbcff` | Inline links, active tabs, focus rings, prompt pointer |
| **Primary CTA Fill** | `#1f63d8` / `#2f7bf6` / `#f3f6ff` (text `#0d1322`) | Primary buttons, active badges, selection ring |
| **Selection Highlight** | `#7caeff73` | `::selection` background |

### 2.4 Semantic Status & Diff Palette

| State | Surface / Fill | Text / Border |
| :--- | :--- | :--- |
| **Success / Diff Added / Done** | `#12381f`, `#22c55e`, `#34d06f` | `#b6f2c8`, `#6ee7a0`, `#4ade80` |
| **Active / Running Toast** | `#12453d/95`, `#2fc4a5` | `#7fe0b8`, `#06251a` |
| **Warning / Waiting / Blocked** | `#4a3410`, `#f59e0b`, `#fbbf24` | `#f0c674`, `#e6c229` |
| **Destructive / Diff Removed / Error** | `#5a1c27`, `#6b1f2a`, `#dc2f3e`, `#e0475b` | `#ffb3bb` |

### 2.5 Agent Avatar Accent Palette (15 Colors + Fallback)

Each agent role/persona is assigned a deterministic accent color from this 15-color palette (fallback `#56627c`):

`#1f6f5c` · `#b4611a` · `#2f62c4` · `#b03a5b` · `#6a5596` · `#1f7a99` · `#8a6a1c` · `#a8521f` · `#2f7d46` · `#8a45b8` · `#3d6b8f` · `#a13f86` · `#4f7a2a` · `#4a5fc9` · `#8c4a3c`

---

## 3. Typography System

- **UI Sans Stack**: `-apple-system, BlinkMacSystemFont, "Segoe UI", "Helvetica Neue", "Noto Sans Bengali", sans-serif` (native Bengali + Latin rendering).
- **Monospace Stack**: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`.
- **Scale & Density**:
  - Compact labels & badges: `12px` (`text-xs`) and `12.5px` (`text-[12.5px]`).
  - Dense desktop controls / inputs / select: `13px` (`--text-sm: 13px`, `text-[13px]`).
  - Standard body / cards: `14px` (`text-sm`).
  - Conversational chat bubbles: `15px` (`text-[15px] leading-relaxed`).
  - Dialog / view titles: `20px` (`text-xl leading-snug font-semibold tracking-[-0.015em]`).

---

## 4. Motion & Micro-Interaction Tokens

All transitions respect `@media (prefers-reduced-motion: reduce)` (`motion-reduce:transition-none`).

- **Easing**: `--ease-glide: cubic-bezier(.16, 1, .3, 1)` (smooth deceleration for panels/cards).
- **Observed Keyframes**:
  - `come` / `come-card`: `0% { opacity: 0; filter: blur(8px..10px); transform: translateY(14px..22px) scale(.95); }` — staggered entrance for cards and views.
  - `leave`: `to { opacity: 0; filter: blur(6px); transform: translateY(-8px); }`
  - `glass-in`: `0% { opacity: 0; transform: translateY(18px) scale(.975); }` — frosted modal entrance.
  - `drop-in`: `0% { opacity: 0; transform: translateY(-8px) scale(.98); }` — popover/menu dropdown.
  - `panel-in`: `0% { opacity: 0; transform: translate(28px); }` — right-side drawer slide-in.
  - `bubble-in`: `0% { opacity: 0; transform: translateY(10px) scale(.92); }` — chat message & inline card appearance.
  - `.awaited:after` (`sweep`): `1.9s cubic-bezier(.4, 0, .3, 1) infinite`, `animation-delay: calc(var(--i, 0) * .13s)` — staggered loading shimmer across queued/thinking items.
  - `.prompt-mark:before`: `9px × 14px` `#8fbcff` CSS triangle (`clip-path: polygon(0 0, 100% 50%, 0 100%)`) anchored `left: -15px` on active prompt lines.

---

## 5. App Shell & Spatial Layout Blueprint

```
+-----------------------------------------------------------------------------------+
| [Spatial Stage: Full-bleed #12151d canvas — 2D/3D Agent Workspace behind glass]   |
|                                                                                   |
|  +--------------------+  +-----------------------------------------------------+  |
|  | LEFT RAIL (Sidebar)|  | MAIN FROSTED GLASS WORKSPACE (bg-[#10141e]/72)      |  |
|  |                    |  | border-l border-white/10 backdrop-blur-xl           |  |
|  | [Office Switcher]  |  +-----------------------------------------------------+  |
|  |  - Workspace       |  | Sticky Sub-Header (44px, bg-[#1b212c])              |  |
|  |  - Board           |  | [Project/Chat Title] [Phase Pill] [Cost] [Drawers]  |  |
|  |  - New chat        |  +--------------------------+--------------------------+  |
|  |  - New project     |  |                          |                          |  |
|  |                    |  |  PRIMARY PANE            |  SECONDARY PANE (opt.)   |  |
|  | PROJECTS           |  |  (Talks / Chat / Board / |  (Changes / Files /      |  |
|  |  * Project A       |  |   Plan / Outputs)        |   Preview / Terminal)    |  |
|  |  * Project B       |  |                          |  <-- Drag handle resize  |  |
|  |                    |  |                          |                          |  |
|  | CHATS              |  |                          |                          |  |
|  |  * Quick Chat 1    |  |                          |                          |  |
|  |                    |  +--------------------------+--------------------------+  |
|  | [Team] [Routines]  |  | Composer / Input Bar (rounded-2xl, attach, voice,   |  |
|  | [Skills] [Plugins] |  | model selector, suggestion pills)                   |  |
|  | [Settings] [Tour]  |  +-----------------------------------------------------+  |
|  +--------------------+                                                           |
+-----------------------------------------------------------------------------------+
```

### Keyboard Shortcuts (Linux / Windows `Ctrl+...`)
- `Ctrl+Shift+D`: Toggle **Changes** (Diff & Pull Request Review)
- `Ctrl+Shift+C`: Toggle **Canvas / Board** (Kanban Task Board)
- `Ctrl+T`: Toggle **Web Preview** (Embedded WebView)
- `Ctrl+Shift+F`: Toggle **Files** (Project Tree & Code Editor)
- `Ctrl+J`: Toggle **Terminal** (`xterm.js` PTY Drawer)

---

## 6. Component Anatomy & Visual Specifications

### 6.1 Chat & Talk Stream (`[role="log"]`)
- **Assistant Bubble**: `w-fit max-w-[88%] rounded-2xl rounded-bl-md border border-white/10 bg-[#1b2232]/90 px-3.5 py-2.5 text-[15px] leading-relaxed shadow-[0_4px_16px_rgb(4_8_18/0.35)] [overflow-wrap:anywhere]`.
- **Tool / Action Card**: `rounded-2xl border border-white/20 bg-[#161c2b]/70 px-4 py-3.5 backdrop-blur-xl backdrop-saturate-150` with collapsible `<details>` for command output/diffs.
- **Quick-Reply Suggestion Pills**: `min-h-9 rounded-full bg-[#1b2232]/95 px-3.5 text-sm text-[#cfe0ff] shadow-lg hover:bg-[#2b3448]`.
- **Streaming State**: `.awaited` sweep shimmer + "Jump to latest" floating pill when scrolled up.

### 6.2 Kanban Task Board
- **5 Columns**: `Todo` · `Building` (shows `Blocked` badge when waiting on dependency or user answer) · `Testing` · `Reviewing` (includes `Approving` / `PM Review`) · `Done`.
- **Card Anatomy**: Task `#number`, Title, Epic/Feature tag, Priority indicator, Assignee role badge + deterministic avatar color, Sub-task progress (`done/total`), and inline question prompt badge when awaiting founder input.
- **Controls**: Search tasks, filter by Epic/Feature or Assignee, "Add task" button, drag/status move.

### 6.3 Diff, Plan & Output Review Panels
- **Diff Viewer**: Unified or split view with `#12381f`/`#b6f2c8` additions and `#5a1c27`/`#ffb3bb` deletions; line-hover `+` button to attach an inline annotation (`mark`).
- **Inline Annotation (`mark`)**: Anchored to `file`, `line..last_line`, `quote`, `wish` (requested change), `state` (`open` / `resolved`), and `answer` from the assigned agent.
- **Review Footer**: `Approve & Merge` (primary `#1f63d8`), `Request Changes` (sends all open marks back to the builder agent), `Close`.
- **Secret Leak Banner**: Destructive `#6b1f2a` alert banner if pre-PR secret scanner detects credentials/keys in diff.

### 6.4 Floating Popover & Modal Dialogs (`[role="dialog"]`)
- **Inspector Popover**: `top-[64px] right-5 w-[450px] max-h-[calc(100%-84px)] rounded-[22px] border border-white/15 bg-[#1c2333] shadow-[0_30px_80px_-12px_rgb(3_6_14/0.9)]` (`drop-in` animation).
- **Centered Modal**: `fixed inset-0 z-50 grid place-items-center bg-[#0a0e18]/45 backdrop-blur-[14px]` wrapping `rounded-3xl border border-white/15 bg-[#1a2131]/97 p-5`.

### 6.5 Integrated Terminal (`Ctrl+J`)
- Powered by `xterm.js` + `@xterm/addon-fit`, rendered on `#000000` / `#0a0e18` recessed surface, supporting live resize, font bolding toggle, and flow-controlled PTY streaming.

### 6.6 Shared Component Class Constants (Observed in `chunk-6BMRZ2AA.js`)
- **Glass Modal Shell (`hr`)**: `glass rounded-3xl`
- **Assistant Message Bubble (`wr`)**: `w-fit max-w-[88%] rounded-2xl rounded-bl-md border border-white/10 bg-[#1b2232]/90 px-3.5 py-2.5 text-[15px] leading-relaxed shadow-[0_4px_16px_rgb(4_8_18/0.35)] [overflow-wrap:anywhere]`
- **Inline Link (`xr`)**: `cursor-pointer text-sm text-[#a9c7ff] underline underline-offset-2 hover:text-white`
- **Icon Circle Button (`yr`)**: `grid size-10 shrink-0 cursor-pointer place-items-center rounded-full hover:bg-white/15 focus-visible:outline-2 focus-visible:outline-[#7fb0ff] disabled:cursor-default disabled:opacity-40`
- **Secondary Pill Button (`qt`)**: `min-h-9 cursor-pointer rounded-full bg-white/12 px-4 text-sm font-medium transition-[background-color,transform] duration-150 hover:bg-white/20 active:scale-[0.97] focus-visible:outline-2 focus-visible:outline-[#7fb0ff]`
- **Ghost Nav Pill (`dt` / `Ar`)**: `inline-flex min-h-9 cursor-pointer items-center gap-1 rounded-full text-sm text-[#d5dcea] transition-colors duration-150 hover:bg-white/10 hover:text-white focus-visible:outline-2 focus-visible:outline-[#7fb0ff]`
- **Kanban Status Accent Colors (Observed in `office.js`)**: `todo: #3a4a6e`, `building: #2f62c4`, `testing: #b03a5b`, `reviewing: #6a5596`, `done: #2d8a5b`.

---

## 7. Spatial 3D / 2D Office Stage (`<crew-office>`)

- **Open-Source Asset Stack (Observed in `/office/LICENSES.txt`)**:
  - **Renderer**: `Three.js` (`WebGLRenderer` + `GLTFLoader` + `DRACO`).
  - **Avatars & Motions**: Microsoft Rocketbox Avatar Library (MIT License) with 22 skeletal animation clips (`motions.json`: `f_`/`m_` `cheer_01`, `gestic_listen_neutral_01`, `gestic_presentation_right_01`, `gestic_talk_neutral_01/02`, `idle_neutral_01`, `sit_chair_idle_neutral_01`, `sit_table_idle_neutral_01`, `walk_neutral`, `wave_01`, `work_mid`, `work_table`).
  - **Environment**: Poly Haven furniture, plants, and PBR surfaces (CC0 1.0 Public Domain).
- **Behavior**: Reception robot greets users, agents walk to desks, work at glowing monitors, and take periodic breaks; adaptive quality scaling persists in `localStorage`; `prefers-reduced-motion` disables idle camera/character animations.
- **ZysQ Strategy**: MVP uses a crisp 2D spatial workspace canvas behind the frosted glass; Slice 6 optionally enables the full MIT/CC0 Three.js `<crew-office>` stage.

---

## 8. Complete Screen, Drawer & Modal Inventory

1. **Primary Workspace (`work`)**: Resizable split of Project Talks + Active Drawer.
2. **Kanban Board (`board`, `Ctrl+Shift+C`)**: 5 columns (`Todo`, `Building`, `Testing`, `Reviewing`, `Done`), Epic/Feature filters, search, inline question badges.
3. **Changes & Diff Review (`changes`, `Ctrl+Shift+D`)**: Unified/split diff, inline `pull_marks` threads, secret-scan warning banner, Approve & Merge.
4. **Files & Code Viewer (`files`, `Ctrl+Shift+F`)**: File tree + One Dark Pro syntax viewer + edit/save/restore.
5. **Web Preview (`web`, `Ctrl+T`)**: Embedded child WebView + `#2f7bf6` Element Picker overlay (`point`).
6. **Terminal (`terminal`, `Ctrl+J`)**: `xterm.js` PTY drawer.
7. **Plan & Output Review**: Structured plan/deliverable viewer with `plan_marks`/`output_marks`.
8. **Management Modals**: Standalone `Chats`, `Team` (6 roles + personas), `Skills` (`SKILL.md`), `Plugins` (MCP catalog), `Memory`, `Routines`, `Reports` (HTML→PDF), `Costs & Limits`, `Sandbox` (AppArmor + allowlist), `Settings`, and `Tour`.
