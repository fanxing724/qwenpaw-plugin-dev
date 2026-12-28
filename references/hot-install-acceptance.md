# Hot-Install, Verification & Acceptance — Battle-Tested Checklists

Distilled from two production PawApp plugins built and iterated on QwenPaw 2.3.x:
a companion app (scheduler, 5-tab panel, backup pipeline) and a memory-inspection
app (read-only scan + gated writes). Items marked **[host-specific]** were observed on
restricted/container/NAS hosts and may not reproduce everywhere — but each one cost
real debugging time, so check them first when symptoms match.

---

## 1. Hot-Install & Reload Semantics

- `qwenpaw plugins install <dir-or-zip> --force` hot-installs **without a restart**:
  backend routes take effect immediately; frontend static files are re-read from disk
  per request. The previous version is auto-backed-up to
  `.trash/pre-<name>-<version>-<timestamp>` — that is your rollback point.
- Hot-reload only affects **new sessions**. The current agent session is pinned to the
  modules loaded when it started. Verify tool/behavior changes in a *fresh* session
  (a one-shot cron task is the cheapest way). Retrying inside the current chat
  produces a false "not working" diagnosis.
- **Newly added frontend pages require one host restart.** The SPA route table is
  built at host startup; hot-installed routes never enter the already-running table
  (existing plugins display fine because they registered before the last restart).
  This is a platform mechanism, not a bug — do not reinstall repeatedly to "fix" it.
  A restart interrupts all sessions, so let the user decide when.
- **Push-to-git ≠ live.** The host runs the *installed* copy. After changing a panel,
  `--force` install, then check the version reported by `qwenpaw plugin list` /
  the frontend registry against disk *before* debugging rendering. (Real precedent:
  repo at 0.5.3 while the host still ran 0.5.2 — the "bug" was that 0.5.3 was never
  installed.)
- **Manifest drift:** after hand-editing `plugin.json` on disk (version bump, meta
  changes), `--force` can fail with `DEPENDENCY_ORIGIN_INVALID` — the running host
  cached the old manifest and force does not refresh that record. Fix without a
  restart:
  1. Uninstall the plugin (`DELETE /api/plugins/{id}` or CLI).
  2. Re-place the directory atomically (`mv` from a staging copy on the same
     filesystem — never a half-finished `cp`).
  3. Reinstall with force.
  4. Verify `status=active` and the version matches the new manifest. If the plugin
     bundles a skill copy, md5-compare workspace skill / bundled copy / release zip.
  Uninstall does **not** wipe `data/` (verified by checksum), but back up first anyway.
- **Runtime-hook buildup:** re-registering the same runtime hook across hot-installs
  can trigger `hook ordering cycle detected`. Removal APIs may not clean
  workspace-level residue; only a host restart clears stale hook generations. For
  high-frequency accumulation logic, prefer **polling + tool-driven** designs over
  runtime hooks.

## 2. Frontend Hard Constraints (verified)

- **Reduced antd whitelist only:** `Button / Tabs / Tag / Space / Input / Switch /
  Empty`. `Card / Table / Statistic / Descriptions` are `undefined` in the host —
  rendering one white-screens the panel. Check the whitelist *before* designing the
  layout.
- **Never call plain helper functions as components** via `h()` /
  `React.createElement`: React passes only `props`, so your second argument arrives as
  `undefined` and throws — same white screen, different cause. Call helpers as plain
  functions.
- Register pages via `QwenPaw.registerRoutes` + `QwenPaw.menu.add` (copy the wiring
  of a known-good plugin; do not invent your own registration path).
- Asset URL format: `/frontend_plugin/{id}/files/{path}`; some hosts additionally need
  the `/api` prefix — probe once (see the Step 3 probe snippet in `SKILL.md`).
- **Bundle cache key may include the version:** if you changed frontend code but the
  URL did not change, rename the output file to force a new URL.
- Host Tabs CSS class prefix is `qwenpaw-tabs-*`, not `ant-tabs-*` — measure real DOM
  class names in the browser before writing override rules, or they silently miss.
- **No-build-chain alternative:** a hand-written static SPA
  (`ui/dist/index.html` + `app.js` + `style.css`, optionally iframe-hosted behind a
  tiny `index.js` entry) is a proven pattern for tool panels — no vite/npm/React, no
  bundle-cache surprises.
- The automation Browser SDK has **no `evaluate`**: syntax-check JS locally with
  `node --check`. But syntax pass ≠ renders — UI structure changes must be verified in
  a real browser.
- **Guest/incognito browsers have no login state**, and the SPA does not mount plugin
  panel routes for guests at all. A "blank panel" there proves nothing. Run a control
  experiment (a mature panel is equally blank), then do UI acceptance in the user's
  own logged-in browser.

## 3. Backend / PawApp Pitfalls

- **`ctx.agent_id` is always `"default"`** on host-invoked PawApp routes, and the
  `X-Agent-Id` header does not change it. Multi-workspace plugins must accept
  `agent_id` explicitly (query parameter) and let the UI offer a workspace dropdown —
  otherwise you scan the default workspace and get a false-green "4 files / 100
  points" result.
- Workspace resolution order that works: `ctx.workspace_dir` → explicit env override
  → `<WORKING_DIR>/workspaces/<agent_id>`; always `resolve()` before comparing.
- **[host-specific]** Data dirs are often symlinks (e.g. to NAS). `relative_to()`
  before `resolve()` raises `ValueError` and surfaces as a 500 on listing/backup
  routes.
- Business rejections must return **4xx with a clear message** — a bare `ValueError`
  becomes a 500 and hides semantics from both users and agents.
- **Never create cron/scheduled jobs silently in startup hooks** — users cannot remove
  hardcoded jobs. Ship a reproducible command + job spec file, and ask before creating
  schedules.
- **Uninstall/upgrade hooks:** branch on the `delete_files` flag to distinguish a real
  uninstall from an upgrade — otherwise every upgrade wipes user config and schedules.
- The plugin directory is **not on `sys.path`** — load sibling modules with
  `importlib`, not plain `import`.
- Session ids: use `chat.session_id`, not `chat.id` (the wrong field makes a pipeline
  "run" while accumulating zero records).
- After adding fields to a Settings schema, **re-PUT the config once** — old stored
  configs ignore new fields, which looks like "writes not persisted".
- **[host-specific]** `requirements.txt`: restricted hosts run pip at install time —
  heavy deps (torch & friends) can eat gigabytes of disk within minutes, and some
  hosts crash in `importlib.invalidate_caches` when a requirements file is present.
  Prefer pure stdlib + host-provided fastapi; keep `requirements.txt` empty when you
  can.
- **[host-specific]** Outbound HTTP via urllib inherits the container's
  `http(s)_proxy`; CONNECT may be rejected (426 Upgrade Required) while curl succeeds.
  Force direct connections with `ProxyHandler({})`, or extend `NO_PROXY` in the
  supervisor environment.
- **[host-specific]** `register_skill_provider` uses `renameat2(RENAME_NOREPLACE)`,
  which returns `EINVAL` on some NAS mounts and fails the *entire* install. Drop the
  call and copy bundled skills into `skills/` manually.
- Plugin config is **scoped per agent profile** — a config "not persisted" complaint
  is often a scope mismatch. Locate the real file under the profile directory first,
  and always read the file back after writing.

## 4. Testing & Acceptance (six-step delivery loop)

1. **Develop** in `plugins/<name>/`; keep the plugin id and route prefixes stable.
2. **Hot-install** with `--force`; confirm `status=active` and the version matches.
3. **Test trio + import self-check:** existing suite green (including new cases) +
   new tests for this version + `node --check` on JS. Then import the backend module
   in an isolated process and count registered routes — an early `return` introduced
   by a patch can silently kill every route after the insertion point.
4. **Real acceptance:** hit every new endpoint; expect 200 *and* real data
   (content-level assertions — status-only checks miss "0 files" false greens);
   version strings match. If the plugin claims read-only, prove it with before/after
   **sha256 fingerprints** over the target data set.
5. **Package:** `plugin.json` at the zip **root**; `testzip` passes; per-file md5
   matches the installed copy. GitHub Actions artifacts are double-wrapped zips —
   ship an `-installable` artifact or unwrap one layer, or installs fail with
   "No plugin.json found".
6. **Deliver:** upload, then read the public link back and compare sha256 — a 200
   only proves receipt, not integrity.

Version bumps: synchronize every version string (plugin.json / README / CHANGELOG /
docs) in one commit, and have a packaging test assert they match.

## 5. Gated-Write Design Pattern (plugins that modify user data)

- **Read-only by default.** All inspection endpoints mutate nothing.
- **Two-phase writes:** `approve` (records the decision, no mutation) → `apply`
  (executes). Nothing unapproved is ever applied.
- **Automatic backup before apply:** per-file copies + tarball + manifest with
  before/after sha256 and byte counts, under `<plugin-data>/backups/<timestamp>/`.
- **Append-only ledger** of applied proposal ids; re-apply returns
  `already_applied`. Rollback (`POST /rollback {backup_id}`) restores byte-exact and
  replays the ledger in time order (set-difference bookkeeping misjudges
  "rolled-back-then-reapplied" items).
- **Stale refusal:** proposals carry the scanned "before" content; if the file changed
  since the scan, refuse as `stale` — never blind-write over concurrent edits.
- **Path whitelist:** reject `..`, credential files, and anything outside the data
  scope with 400/403.
- **Fold multiple proposals for the same file into one sequential rewrite** —
  computing each "after" from the original text and writing them back one by one
  silently drops all but the last.
- **Truncation budgets:** an ellipsis counts as a character; budget `limit - 1`, and
  suppress the finding when the compressor cannot shrink further (otherwise scanner
  and fixer deadlock into a report/no-op loop).
- Diagnostic UIs: read-only display + "copy fix command". Never auto-apply fixes to
  user configuration — the fix action stays behind the user's explicit approval.
- Heuristic checks report evidence, not verdicts, and the report states what the tool
  *cannot* determine.

## 6. Scheduling Guidance

- Host cron supports only `text` / `agent` task types — it cannot call HTTP endpoints
  or plugin routes directly.
- High-frequency agent-type cron jobs burn tokens and hit rate limits. Put timing
  logic in a **plugin-internal timer** (started from a startup hook), and expose the
  work as tools the agent can call.
- Jobs that call models: use non-reasoning models for structured-output chores
  (reasoning models spend the token budget on chain-of-thought and return empty
  bodies), chunk long inputs (~≤6K context per chunk), tolerate truncated JSON, and
  distinguish failure semantics (`content_filter` vs `length`) explicitly.

---

## 7. Patterns from the Official QwenPaw Creator Plugin

Read from `/app/bundled-plugins/qwenpaw-creator` (v2.1.2) and cross-checked against the
installed host source. These are the conventions the first-party app plugin follows.

### Manifest

- `pack_requires` / `pack_exclude`: **packaging-only** fields. The host manifest model
  sets `extra="ignore"` (unknown top-level fields pass validation untouched), so these
  are contracts between you and your own packaging/verify scripts — Creator lists
  bundled `backend/skills/*/SKILL.md` and player runtime files in `pack_requires`, and
  dev-only paths (`ui/src`, `e2e`, `backend/tests`, …) in `pack_exclude`.
- `meta.pawapp`: the host's pawapps router reads `category`, `icon`, `icon_url`,
  `entry_page`, `launch_scope` for the Apps listing. `icon_url` uses the
  `/api/frontend_plugin/<id>/files/<path>` form.
- `meta.runtime_dependencies`: declare external binaries with `required_for`,
  `path_env` (override the lookup path), `bundled_fallback` (e.g. `imageio-ffmpeg`
  standing in for ffmpeg), and — for optional auto-provisioning — `auto_install_env`
  + `auto_install_default: false` so nothing heavy downloads without opt-in.
- `meta.features`: short capability tags for display.
- Tool config fields document their env fallback in `help` (e.g. "Environment
  fallback: TEXT_API_KEY") so the settings UI stays self-explanatory.

### Backend entry (`backend/main.py` when the plugin has multiple modules)

- `sys.path.insert(0, str(BACKEND_DIR))` at module top, then import sibling packages
  (`from api.router import router`) — the first-party alternative to importlib loading.
- `plugin.json` is the single source of truth at runtime too: the entry reads its own
  manifest for the declared dependency list and self-checks each with
  `importlib.util.find_spec`, never letting the check itself raise.
- Startup hook keeps only the minimal synchronous set (configure IO pool, data root,
  logging), then **defers recovery to a background task** created before the hook
  returns, setting a "preparing" gate first — between `create_task` and the
  coroutine's first scheduling step the loop still serves requests, and an ungated
  request would race the recovery. Business routes answer 503 while the gate is up;
  the health route answers 200 immediately. Context: host startup budget is
  `REGISTER_WALL_CLOCK_SECONDS = 300`; overruns are cancelled and the plugin is
  marked FAILED.
- Failure text is written by the host into `record.diagnostics` (Apps page) — Creator
  raises `RuntimeError(_load_failure_message(exc)) from exc` where the message lists
  missing declared dependencies plus remediation steps.
- Loud-over-silent configuration: env vars that override settings-center toggles
  produce a startup `logger.warning` naming each override (a stale injected env once
  kept a feature running with the UI switched off).
- Shutdown hook: cancel recovery/maintenance tasks first and join them under
  `contextlib.suppress(asyncio.CancelledError, Exception)` — otherwise they
  repopulate a half-stopped registry — then drain in-flight jobs and stop services
  in dependency order via nested `try/finally`.
- Logger: `logging.getLogger("qwenpaw").getChild("plugin.qwenpaw_creator")`.
- Sync IO inside async handlers goes through the host utility
  `qwenpaw.utils.io_utils.run_sync_io`.

### Frontend

- **Thin entry + embedded app**: `entry.frontend` points at a small
  `ui/dist/index.js` (source `ui/plugin-entry.js`) that guards on the host API
  (`if (!QwenPaw || !React || !host.getApiUrl || !QwenPaw.registerRoutes) return`),
  normalizes routes from `location.hash` (rejecting non-`/`, `//`, `#` inputs), maps
  host URL ↔ app route, and communicates with the embedded app via `postMessage`
  (`<id>:navigation` / `<id>:restore-route`). The real SPA builds to
  `ui/dist/app/` and is iframe-hosted by the entry.
- **Version injected at build time**: `vite.config.ts` reads `../plugin.json` and
  exposes `__CREATOR_VERSION__` via `define` — no hardcoded version in source.
- Dev loop: vite `server.proxy` forwards `/api/qwenpaw-creator` to a configurable
  local backend (`CREATOR_BACKEND_URL`), so UI dev runs against a live host.
- Build hygiene: `base: "./"`, `manualChunks` splitting vendor bundles, a
  `__CREATOR_BUILD_ID__` placeholder stamped at package time.

### Packaging & verification scripts (`ui/scripts/`)

- `verify-package.mjs` (run against the staged or installed package) fails the build
  when: any `pack_requires` file is missing or **empty**; the entry bundle lacks the
  `registerRoutes` or `/apps/<id>` tokens; an unresolved `__CREATOR_BUILD_ID__`
  placeholder survives; or legacy host-integration tokens (e.g. `slot.replace`,
  `menu.add`) reappear. It even loads the entry in a Node `vm` sandbox with mocked
  host APIs to smoke-test registration without a browser.
- `package-plugin.mjs` produces the distributable zip honoring `pack_exclude`.
