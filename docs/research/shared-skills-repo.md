# Shared Agent Skills Repo: Cross-Tool Discovery, Format, and Architecture

Research into how **Claude Code**, **OpenCode**, and **Antigravity (Gemini)** discover, load, and execute agent skills, followed by a classification of `quickstack`'s existing skills and a one-page spec with starter tickets for replacing the current "snapshot, port by hand" approach with a shared skills repository.

---

## 1. Discovery & Loading Paths

All three tools use progressive disclosure: at session startup they scan skill directories and load only each skill's `name` and `description` into the prompt index; the full `SKILL.md` body is read on demand when activated.

| Dimension | Claude Code | OpenCode | Antigravity (Gemini) |
| :--- | :--- | :--- | :--- |
| **Workspace / project paths** | `.claude/skills/<name>/SKILL.md` (does **not** scan `.agents/skills/`) | `.opencode/skills/`, plus compatibility paths `.claude/skills/` and `.agents/skills/` (walks upward from `cwd` to git/FS root) | `.agents/skills/<name>/SKILL.md` (also `.agent/`, `_agents/`, `_agent/`; walks upward from `cwd` to `.git` root) |
| **User / global paths** | `~/.claude/skills/<name>/SKILL.md` | `~/.config/opencode/skills/`, plus compatibility paths `~/.claude/skills/` and `~/.agents/skills/` | `~/.gemini/config/` (skills under `~/.gemini/config/skills/`) |
| **Explicit manifest / custom paths** | Enterprise managed settings; no workspace JSON manifest for external paths | `opencode.json` / `opencode.jsonc` `skills` array (relative, `~/`, absolute paths, or HTTP URLs) | `.agents/skills.json` and `.agents/plugins.json` (`entries` + `inherits`, with `include_only` / `exclude` patterns) |
| **Precedence (highest → lowest)** | Enterprise → Project (`.claude/skills/`) → Personal (`~/.claude/skills/`) | Project dirs → `opencode.json` `skills` → Global `~/.config/opencode/skills/` → Global compat paths | Workspace hierarchical (CWD → repo root) → Workspace `skills.json` → Global `~/.gemini/config/` → Built-in → Global declared |
| **Symlinks / junctions** | Supported for skill dirs (e.g. `.claude/skills` → `.agents/skills`), though git cannot store Windows junctions and some desktop/watcher runtimes have had occasional symlink-watching quirks | Supported via filesystem traversal | Supported; customizations are deduplicated by resolved file path |

**Primary sources:**
- Claude Code Skills documentation (`code.claude.com/docs/en/skills`).
- OpenCode Skills documentation (`opencode.ai/docs/skills`).
- Antigravity Customization System Guide (`C:\Users\richa\.gemini\antigravity\builtin\skills\agy-customizations\SKILL.md`, `docs/skills.md`, `docs/json_configs.md`).
- Local workspace junction script ([link-skills.ps1](file:///c:/dev/quickstack/.agents/link-skills.ps1)).

### Packaging Implications
- **`.agents/skills/` is the best canonical workspace root:** OpenCode and Antigravity both read `.agents/skills/` natively. Only Claude Code needs a bridge (`.claude/skills` junction on Windows via `link-skills.ps1`, or `ln -s ../.agents/skills .claude/skills` on POSIX).
- **Submodules / external paths:** Antigravity's `.agents/skills.json` and OpenCode's `opencode.json` can point at a submodule or external folder (e.g. `vendor/agent-skills/skills`), but Claude Code still requires skills to appear under `.claude/skills/` (or `~/.claude/skills/`). Mounting or linking the shared repo into `.agents/skills/` and keeping the `.claude/skills` junction serves all three tools uniformly.

---

## 2. `SKILL.md` Format Compatibility

All three tools converge on the open **Agent Skills** specification (`agentskills.io`), meaning **one `SKILL.md` format can serve all three tools** if authors stay within the portable subset.

### Portable Subset (Works Everywhere)
- **Directory layout:** `<skill-name>/SKILL.md` with optional `scripts/`, `references/`, `examples/`, and `assets/` (or `resources/`) subdirectories. (OpenCode also allows standalone `skills/<name>.md`, but Claude Code and Antigravity require the folder + `SKILL.md` form.)
- **Frontmatter:**
  - `name` (required): lowercase `a-z0-9-`, max 64 chars, matching the parent directory name.
  - `description` (required): 1–1024 chars, third-person, stating **what** the skill does and **when** to use it.
  - Optional standard fields: `license`, `compatibility`, `metadata`.

### Tool-Specific Fields & Gotchas
- **Claude Code extensions:** `disable-model-invocation: true`, `context: fork`, `argument-hint`, `allowed-tools`, dynamic shell injection (`` !`cmd` ``), and the `${CLAUDE_SKILL_DIR}` template variable.
  - *Gotcha:* Extra YAML frontmatter keys are harmlessly ignored by OpenCode and Antigravity, **but** Claude-only body syntax (`` !`cmd` `` and `${CLAUDE_SKILL_DIR}`) is passed through as literal text to OpenCode and Antigravity models. Avoid them in shared skills.
- **OpenCode:** Documents `compatibility` alongside `name` and `description`; reads `.agents/skills/` and `.claude/skills/` automatically.
- **Antigravity:** Enforces progressive disclosure using relative markdown links (e.g. `[prepare.sh](./scripts/prepare.sh)` or `[guide](./references/guide.md)`) inside `SKILL.md`.

**Primary sources:**
- Agent Skills open specification (`agentskills.io`).
- Claude Code Skills documentation (`code.claude.com/docs/en/skills`).
- OpenCode Skills documentation (`opencode.ai/docs/skills`).
- Antigravity Workspace Skills Guide (`C:\Users\richa\.gemini\antigravity\builtin\skills\agy-customizations\docs\skills.md`).

---

## 3. Scripts & Relative Paths

Currently, `quickstack` skills invoke helper scripts via repo-root-relative paths such as `.agents\skills\opencode\scripts\oc.ps1` or `.agents\skills\orchestrate-tickets\scripts\new-worktree.ps1`. This works when skills live inside the repo's `.agents/skills/`, but breaks if a skill is installed at user-level (`~/.agents/skills/`) or mounted in a different directory.

### How Scripts Should Locate Themselves vs. the Repo Root
1. **Self-location (finding sibling files like `roster.json` or `oc.ps1`):**
   - **PowerShell:** Use `$PSScriptRoot` (e.g., `Join-Path $PSScriptRoot '..\roster.json'`).
   - **POSIX shell (`bash`/`sh`):** `SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"`.
   - **Python:** `Path(__file__).resolve().parent`.
2. **Repo-root location (finding `out/_tmp/`, `.scratch/`, `AGENTS.md`, worktrees):**
   - **Git-aware (recommended, already used in [new-worktree.ps1](file:///c:/dev/quickstack/.agents/skills/orchestrate-tickets/scripts/new-worktree.ps1#L33-L35)):**
     - Current checkout root: `git rev-parse --show-toplevel`
     - Main checkout root (across worktrees): `Split-Path -Parent (git rev-parse --path-format=absolute --git-common-dir)`
   - Never assume the script's own parent directory is inside the target repository.
3. **Invoking scripts from `SKILL.md`:**
   - Do **not** use `${CLAUDE_SKILL_DIR}` in shared skills (Claude-only).
   - Reference scripts relative to the skill directory (`./scripts/oc.ps1`) and note the canonical workspace path (`.agents/skills/<name>/scripts/<file>`) when workspace-mounted. Because all three tools give the agent the path of the `SKILL.md` it just loaded, relative references resolve reliably across Windows PowerShell and POSIX shells.

---

## 4. Classification of `quickstack`'s `.agents/skills/`

Inspecting all 33 skill directories in [c:\dev\quickstack\.agents\skills](file:///c:/dev/quickstack/.agents/skills) and [.agents/README.md](file:///c:/dev/quickstack/.agents/README.md):

### A. General / Portable Skills (20 skills)
Zero project-specific assumptions; usable in any repo or at user-level as-is:

| Category | Skills | Notes |
| :--- | :--- | :--- |
| **Engineering discipline** | `code-review-mp`, `codebase-design`, `diagnosing-bugs`, `domain-modeling`, `grill-with-docs`, `implement`, `implement-spec`, `improve-codebase-architecture`, `pr`, `prototype`, `research`, `retro`, `tdd`, `wizard` | Read repo-local docs (`GLOSSARY.md`, standards, check commands) at runtime when present. |
| **Router** | `ask-matt` | Routes over installed skills. |
| **Worker bridges** | `antigravity`, `opencode`, `swarm` | Wrap `agy.ps1`, `oc.ps1`, `swarm.ps1`. Portable, though `swarm/roster.json` is user/machine-tunable and logs write to `out/_tmp/`. |
| **Stack / vendor** | `neon`, `neon-postgres` | General Neon/Postgres skills (candidates for optional pack or external upstream). |

### B. Repo-Workflow / Config-Driven Skills (13 skills)
Depend on a repo's tracker layout, `AGENTS.md` contract, or worktree/model config:

| Category | Skills | Repo Config Dependencies |
| :--- | :--- | :--- |
| **Ticket delegation & execution** | `delegate-ticket`, `delegate-ticket-agy`, `delegate-ticket-haiku`, `delegate-ticket-opencode`, `work-ticket` | `AGENTS.md` 4-section contract (**Boot pointer**, **Test command**, **Read-only paths**, **Slow suites**); `docs/supervisor/` checklist; `out/_t<id>_<name>/` run dir. |
| **Batch orchestration** | `orchestrate-tickets`, `orchestrate-tickets-agy` | `AGENTS.md` contract; `.agents/link-skills.ps1`; `.agents/worktree-setup.ps1` hook; `.worktrees/<id>` convention. |
| **Swarm front-end** | `swarm-agy` | `AGENTS.md` contract; root `opencode.json` `swarm` agent definition; `swarm/roster.json`. |
| **Tracker & planning** | `setup-matt-pocock-skills`, `to-spec`, `to-tickets`, `triage`, `wayfinder` | Configured issue tracker (e.g. `.scratch/<feature>/` + triage label vocabulary). |

`quickstack` has already done the hardest part of decoupling: genericising the workflow skills to read the four `AGENTS.md` sections and delegating repo-specific worktree setup to `.agents/worktree-setup.ps1`.

---

## 5. One-Page Spec: Shared Skills Repo (`agent-skills`)

### Goal
Replace "snapshot `.agents/skills/` and port changes by hand" with a single versioned repository (`agent-skills`) consumed by `quickstack` and future repos across Claude Code, OpenCode, and Antigravity.

### Repository Layout
```text
agent-skills/
├── README.md
├── VERSION                       # Semver tag (e.g. 0.1.0)
├── skills/
│   ├── general/                  # 18 portable skills (excluding vendor skills like neon)
│   └── workflow/                 # 13 config-driven workflow skills
├── scripts/
│   ├── sync-skills.ps1           # Windows: installs/links pinned version + .claude\skills junction
│   ├── sync-skills.sh            # POSIX: installs/links pinned version + .claude/skills symlink
│   └── lint-skills.py            # CI check: Agent Skills spec + no Claude-only body syntax
└── templates/
    ├── AGENTS.md.snippet         # The 4-section contract template
    └── worktree-setup.ps1        # Starter project hook
```

### Consumption Model (Recommended: Pinned Git Submodule + Linker)
- Each consuming repo adds `agent-skills` as a pinned git submodule at `.agents/shared` (or syncs a tagged release via `sync-skills.ps1`).
- **Workspace wiring:**
  - `.agents/skills/` holds **repo-local overrides/additions** (tracked in the consuming repo, e.g. `neon`, `neon-postgres`, or project-specific skills).
  - Running `sync-skills.ps1` (or `sync-skills.sh`) links each skill from `.agents/shared/skills/{general,workflow}/*` into `.agents/skills/` (skipping any name overridden locally) and creates the `.claude/skills` → `.agents/skills` junction/symlink.
  - Because `.agents/skills/` is the single unified directory, **Antigravity**, **OpenCode**, and **Claude Code** (via `.claude/skills`) all see the exact same skill set with identical precedence (local override > shared).
- **Per-repo config layer (stays in the consuming repo):**
  - `AGENTS.md` (the 4 sections: Boot pointer, Test command, Read-only paths, Slow suites)
  - `.agents/worktree-setup.ps1` (dependency installs, `.env.local` copies)
  - `opencode.json` (project-specific agent/permission rules)
  - Optional `.agents/roster.json` override for `swarm`

### Compatibility Rules (Enforced by `lint-skills.py`)
1. Every skill lives in `<name>/SKILL.md` where `name` matches the folder (`^[a-z0-9]+(-[a-z0-9]+)*$`, ≤ 64 chars) and `description` is ≤ 1024 chars.
2. No Claude-only body syntax (`` !`...` `` or `${CLAUDE_SKILL_DIR}`) in shared skills.
3. All scripts under `scripts/` locate sibling assets via `$PSScriptRoot` / `BASH_SOURCE[0]` / `Path(__file__)` and locate the target repo via `git rev-parse`.

---

## 6. Starter Tickets

### Ticket 01: Bootstrap `agent-skills` Repo and Compatibility Linter
- **Goal:** Create the `agent-skills` repository with `skills/general/`, `skills/workflow/`, `templates/`, and `scripts/lint-skills.py`.
- **Scope:**
  - Copy the 18 general skills and 13 workflow skills from `quickstack/.agents/skills/` (leaving vendor skills `neon` and `neon-postgres` out of core).
  - Add `scripts/lint-skills.py` validating `SKILL.md` frontmatter (`name`, `description`, folder match) and rejecting Claude-only body syntax (`${CLAUDE_SKILL_DIR}`, `` !` ``).
  - Tag `v0.1.0`.
- **Acceptance:** `python scripts/lint-skills.py` passes on all 31 skills with 0 errors.

### Ticket 02: Self-Locating Scripts & Cross-Platform `sync-skills` Installer
- **Goal:** Make bundled scripts location-independent and provide one-command setup for Windows and POSIX across all three tools.
- **Scope:**
  - Audit `oc.ps1`, `agy.ps1`, `swarm.ps1`, `new-worktree.ps1`, `remove-worktree.ps1`, `check-pr.ps1`, `prune-branches.ps1`, and `mutate.py` so sibling lookups use `$PSScriptRoot` / `Path(__file__)` and repo paths use `git rev-parse`.
  - Write `scripts/sync-skills.ps1` and `scripts/sync-skills.sh` to link shared skills into `.agents/skills/` (respecting local overrides) and wire `.claude/skills` → `.agents/skills`.
- **Acceptance:** Running `sync-skills.ps1` in a fresh test repo makes all shared skills discoverable in Claude Code, OpenCode, and Antigravity, and `new-worktree.ps1` invokes it cleanly.

### Ticket 03: Migrate `quickstack` to Consume `agent-skills`
- **Goal:** Replace `quickstack`'s hand-copied `.agents/skills/` with the pinned `agent-skills` submodule while keeping `quickstack`'s local config layer intact.
- **Scope:**
  - Add `agent-skills` at `.agents/shared` (pinned to `v0.1.0`).
  - Remove the 31 duplicated skill folders from `quickstack/.agents/skills/`, keeping only `neon`, `neon-postgres`, `.agents/worktree-setup.ps1`, and `AGENTS.md`.
  - Update `.agents/link-skills.ps1` (or replace with `.agents/shared/scripts/sync-skills.ps1`) and `.agents/README.md`.
- **Acceptance:** Fresh clone + single setup command restores all 33 skills in Claude Code, OpenCode, and Antigravity; `git status` stays clean.
