# Changelog

All notable changes to **Mission Board for Orca** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.1] - 2026-12-31

### Fixed
- **Follow Repo Default Base Branch Instead of Hardcoding `main`**:
  - Unconfigured repositories now leave `defaultBaseBranch` empty (`""`) instead of hardcoding `main`, while keeping `{KEY}` as the default branch template.
  - `mission.addWorktree` omits `--base-branch` (CLI) and `baseBranch` (Host API `workspace.create`) whenever Base Branch is left empty, letting Orca automatically branch from each repository's real default branch (`master`, `main`, or custom `orca repo set-base-ref`).
  - Updated the Add Worktree form and Repo Branch Conventions modal (including autofill, add-row, save, and repo switching) to allow and clearly indicate an empty Base Branch ("Repo default" / "默认主分支").

## [0.3.0] - 2026-12-31

### Added
- **Custom Jira Status Mapping & Column Routing Transparency**:
  - Added a configurable Jira status-to-column mapping modal (`statusMappings.save`) allowing teams to route any Jira workflow status to `todo`, `doing`, `waiting`, `testing`, `cleanup`, or `hidden`.
  - Suspended / on-hold Jira statuses (`已挂起`, `暂停`, `On Hold`, `Paused`, `Suspended`, `Deferred`, `Shelved`) without active worktrees are now hidden by default (and stay safely in `Waiting / Parked` if local feature worktrees exist).
  - Exposed explicit `columnReason` and `isColumnPinned` indicators on cards and in the sidebar, with one-click unpin (`mission.clearColumnOverride`) to restore automatic routing.

### Fixed
- **Clean Board Host Lifecycle & Sidebar/Board Isolation**:
  - `openFullBoardView` now calls `editor.open` **before** `workspace.open` so Orca opens the `.mission-board` custom editor tab directly without auto-spawning an unwanted default shell terminal (`>_`) in Orca's "Open" conversations sidebar.
  - Automatically hides the dedicated plugin-owned `~/.mission-board` folder project from Orca's sidebar once via `project.setHidden` (Host API 1.9+, persisted per project ID so manual unhiding by the user is respected; user-configured `boardWorkspaceName` folders are never hidden).
  - Excluded the internal `~/.mission-board` host folder workspace (and its terminals/sessions) from `collectSnapshot()` so it never appears as a `WT:.mission-board/.mission-board` card or inflates board stats, and suppressed idle plain shell cards on explicitly configured `boardWorkspaceName` folders.

## [0.2.3] - 2026-12-29

### Fixed
- **Automatic Jira Description & Wiki/PRD Link Hydration**:
  - `orca jira search` returns empty `description` fields in list results, which previously prevented Jira issue descriptions and embedded wiki/PRD links from appearing on synced cards and in the Notes drawer.
  - Added single-issue detail caching with in-flight request deduplication (`fetchJiraIssueDetail` / `hydrateJiraIssueDetails`), merging cached descriptions back into JQL snapshots and automatically invalidating stale details when Jira reports a newer `updatedAt`.
  - Added a low-concurrency background warmup pass after snapshot sync (up to 25 active Jira cards, concurrency 3) plus an on-demand `mission.ensureJiraDetail` RPC triggered when opening a mission drawer or focusing a Jira mission in the sidebar.
  - Preserved strict local-first precedence: custom `docUrl` values saved in local Markdown notes always override auto-extracted Jira links, and active unsaved drawer edits are never clobbered.

## [0.2.2] - 2026-12-25

### Fixed
- **Dedicated `~/.mission-board` Host Workspace Isolation**:
  - When `boardWorkspaceName` is empty (default), opening the full-width board now always targets the dedicated `~/.mission-board` local folder workspace (auto-created and registered via `orca repo add --path ~/.mission-board --kind folder`) instead of hijacking the user's first unrelated local folder workspace and writing `Mission Board.mission-board` into it.
  - When `boardWorkspaceName` is explicitly configured, missing folder workspaces now report a clear localized error (`worker.configuredFolderNotFound`) rather than silently falling back to another workspace.
  - Normalized folder path matching with `fs.realpath` so symlinked paths (e.g. macOS `/var` vs `/private/var`) match reliably.

## [0.2.1] - 2026-12-24

### Fixed
- **Cross-Platform `Auto (System)` OS Locale Detection**:
  - Resolves OS display language reliably across platforms when `language` is set to `auto`: macOS (`AppleLanguages` / `AppleLocale`), Linux POSIX locale environment variables (`LC_ALL`, `LC_MESSAGES`, `LANG`, `LANGUAGE`), and Windows native `Intl`.

### Improved
- **De-Noised Background Sync & Calm Refresh UX**:
  - Ignores noisy shell terminal title churn and volatile timestamp fields when diffing workspace and board state, eliminating spurious background refresh notifications.
  - Main board now silently applies incoming background updates at all times unless the user is actively dragging a card or has a modal open (with automatic flush once drag/modal ends).
  - Redesigned the topbar Refresh button to a calm secondary action with last-sync clock + shortcut tooltip, subtle pending-update indicator when deferred, and explicit localized diff / "Already up to date" toast feedback on manual refresh.

## [0.2.0] - 2026-12-24

### Added
- **Bilingual UI & Backend (`en` / `zh`)**:
  - New `language` plugin setting (`auto` | `en` | `zh`, default `auto`) with `Auto (System)`, `English`, and `简体中文` labels.
  - Zero-dependency `src/i18n.ts` localization catalog covering the full-width board, sidebar panel, status bar, cleanup guards, diagnostics, and generated agent context/resume prompts.
- **Zero-Friction Full-Width Board Host Setup**:
  - Automatically creates `~/.mission-board` and registers it via `orca repo add --kind folder` when no local folder workspace exists yet, with a localized fallback notice if the CLI is unavailable.
  - Exposed `hasFolderWorkspace` in board diagnostics.
- **In-Board Onboarding, Help & Discoverability**:
  - Dismissible 3-step Quick-Start onboarding banner for first-run setup (persisted via `localStorage`).
  - Lightweight `?` Help & Shortcuts modal documenting keyboard shortcuts, drag-to-pin overrides, Git badge inspection, and fail-closed cleanup guards.
  - Clickable `Jira not connected` indicator with actionable guidance for connecting Jira in Orca or switching to local-only mode.
  - **Fill from Orca Repos** one-click auto-fill and `{KEY}` / `{key}` / `{slug}` template variable legend in the **Repo Conventions** modal.
  - Direct **Open Full Mission Board** action in the sidebar empty state when the current workspace is not yet linked to a mission.
- **Bilingual Open-Source Documentation & Demo Screenshots**:
  - Added Simplified Chinese README (`README.zh-CN.md`) with top language switcher links, workflow recipes (local-only mode, custom `jiraJql`, local `.md` note format), and troubleshooting FAQ.
  - Added clean, scrubbed demo screenshots in `docs/screenshots/`.
  - Standardized non-Jira tracked items as **Custom Mission** (`+ New Mission` / `自定义任务` / `+ 新建任务`) across UI and documentation while preserving backward compatibility with existing local storage.

## [0.1.0] - 2026-12-24

### Added
- Initial open-source release of **Mission Board for Orca** (`>=1.4.300`).
- Full-width 5-column `.mission-board` custom editor tab (`To Do`, `In Progress`, `Waiting / Parked`, `Review / QA`, `Cleanup`) paired with a compact right-sidebar panel.
- Orca-native Jira sync (`orca jira`) with zero stored Jira credentials, custom `jiraJql`, automatic column routing, and offline/local-only fallback.
- Multi-repo Git worktree orchestration with per-repo base branches, naming templates, and dynamic installed agent detection (`orca agent installed`).
- Editable local Markdown notes & reusable prompt blocks stored lazily under `~/.mission-board/notes/` with path-traversal protection and one-click prompt dispatch.
- Park & resume handoffs stored in Orca workspace metadata and optional `HANDOFF.md`.
- Fail-closed Git worktree cleanup guard blocking removal on dirty files, unpushed commits, unmerged branches, main worktrees, or Git check errors.
- Minimal 9-capability security model (no `terminal:send`).
