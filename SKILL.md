---
name: qwenpaw-plugin-dev
description: "从零开发、调试、打包、发布 QwenPaw 2.x 插件的实战指南，覆盖全部 10 种插件类型（tool / app / provider / channel / memory / hook / command / frontend / hub / general）。适用场景：搭建新插件骨架、编写 plugin.json 清单、实现 PluginApi 或 PawApp 后端、构建前端面板（window.QwenPaw Host SDK）、注册 Agent 工具、创建带 FastAPI 路由与 UI 的完整 PawApp 应用、排查热装或前端不生效、打包分发插件。内含两个生产级 PawApp 插件真机沉淀的热装验证闭环、前端白名单与验收排障清单。"
---

# QwenPaw Plugin Development

Use this skill to create QwenPaw 2.x plugins. For migrating 1.x plugins, use the `plugin-migrator` skill instead.

Keep this file as the working guide. Load references only when needed:

- `references/plugin-api.md`: complete `PluginApi` low-level API signatures and examples.
- `references/pawapp-sdk.md`: complete `PawApp` high-level SDK and `PawAppContext` reference.
- `references/frontend.md`: complete `window.QwenPaw` Host SDK reference for frontend plugins.
- `references/examples.md`: full working plugin examples for each type.
- `references/hot-install-acceptance.md`: battle-tested hot-install, verification, frontend-constraint and acceptance checklists — distilled from two production PawApp plugins (a companion app and a memory-inspection app) on QwenPaw 2.3.x.

## Plugin Types

QwenPaw supports 10 plugin types. Choose based on what you are building:

| Type | Value | Use when |
|---|---|---|
| Tool | `tool` | Adding functions the Agent can call (image gen, search, API calls) |
| App | `app` | Building a full application with backend routes and frontend UI |
| Provider | `provider` | Adding a custom LLM model endpoint |
| Channel | `channel` | Adding a new messaging platform (Slack, Teams, etc.) |
| Memory | `memory` | Adding a custom memory/knowledge backend |
| Hook | `hook` | Running code during startup/shutdown only |
| Command | `command` | Adding `/slash` control commands |
| Frontend | `frontend` | Shipping a frontend JS bundle only |
| Hub | `hub` | Registering a skill marketplace source |
| General | `general` | Middleware, uncategorized, or mixed capabilities |

If `type` is omitted from `plugin.json`, the system infers it from `meta` fields (`meta.tools` -> TOOL, `meta.chat_model` -> PROVIDER, `meta.channel` -> CHANNEL).

## Directory Structure

### Minimal Tool Plugin

```
my-tool/
├── plugin.json
├── my_tool.py
└── requirements.txt        # optional
```

### Full App Plugin

```
my-app/
├── plugin.json
├── plugin.py                # PawApp backend (root-level, exports plugin)
├── ui/
│   └── dist/
│       └── index.js         # frontend entry
├── skills/                  # optional: Agent skill definitions
│   └── my-skill/SKILL.md
├── data/                    # optional: seed data templates
├── requirements.txt
└── .github/
    └── workflows/
        └── release.yml      # optional: auto-release on tag push
```

> **Note:** For simple-to-moderate plugins, place `plugin.py` at the root instead of `backend/main.py`. Use `backend/` only when the plugin has multiple Python modules that need organizing.

### With Frontend Source

```
my-app/
├── plugin.json
├── plugin.py
├── ui/
│   ├── src/
│   │   └── App.tsx
│   ├── package.json
│   ├── vite.config.ts
│   └── dist/
│       └── index.js         # built output
└── requirements.txt
```

## Step 1: Create `plugin.json`

Required fields: `id`, `version`. Recommended: `name`, `description`, `entry`, `qwenpaw_version`.

### Complete Field Reference

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `str` | Yes | Unique plugin identifier (lowercase + hyphens) |
| `version` | `str` | Yes | Semantic version (e.g. `"1.0.0"`) |
| `name` | `str` | Recommended | Display name |
| `type` | `str` | No | Plugin type: `tool`/`app`/`provider`/`channel`/`memory`/`hook`/`command`/`frontend`/`general`. Inferred from `meta` if omitted |
| `description` | `str` | No | Human-readable description |
| `description_i18n` | `dict` | No | Localized descriptions, keys: `zh-CN`, `en-US`, etc. |
| `author` | `str` | No | Author name |
| `license` | `str` | No | SPDX identifier (e.g. `"MIT"`, `"Apache-2.0"`) |
| `entry` | `dict` | Recommended | `{"backend": "path.py"}` and/or `{"frontend": "ui/dist/index.js"}` |
| `dependencies` | `list[str]` | No | Python package requirements |
| `qwenpaw_version` | `dict` | Recommended | `{"min": "2.0.0", "max": "2.2.0"}` — uses `>=min, <max` interval |
| `min_version` | `str` | Legacy | Shorthand for `qwenpaw_version.min`; prefer `qwenpaw_version` |
| `max_version` | `str` | Legacy | Shorthand for `qwenpaw_version.max`; prefer `qwenpaw_version` |
| `menu` | `dict` | No | `{"label", "icon", "description", "location"}` — adds to host navigation |
| `permissions` | `list[str]` | No | Array of permission strings: `"workspace.read"`, `"workspace.write"`, `"network"` |
| `pack_requires` | `list[str]` | No | Files that must ship in the package. Packaging-only: ignored by the host loader (`extra="ignore"` on the manifest model), consumed by your own pack/verify scripts — pattern from the official Creator plugin |
| `pack_exclude` | `list[str]` | No | Paths excluded from the package (packaging-only, same consumer as above) |
| `optional_dependencies` | `dict` | No | Named dependency groups for optional features; requires `sdk.capabilities` to include `"dependencies"` |
| `meta` | `dict` | No | Type-specific metadata (see below) |
| `entry_point` | `str` | Legacy | Old-style entry; use `entry` instead |

### Tool Plugin Manifest

```json
{
  "id": "my-tool",
  "name": "My Tool",
  "version": "1.0.0",
  "type": "tool",
  "description": "Does something useful for the Agent.",
  "description_i18n": {
    "zh-CN": "为 Agent 提供有用功能。",
    "en-US": "Does something useful for the Agent."
  },
  "author": "Your Name",
  "entry": { "backend": "my_tool.py" },
  "dependencies": ["httpx>=0.27.0"],
  "qwenpaw_version": { "min": "2.0.0", "max": "2.2.0" },
  "meta": {
    "tools": [
      {
        "name": "my_tool",
        "description": "A useful tool the Agent can call",
        "icon": "🔧",
        "requires_config": true,
        "config_fields": [
          {
            "name": "api_key",
            "label": "API Key",
            "type": "password",
            "required": true,
            "placeholder": "sk-...",
            "help": "Get your key from example.com"
          },
          {
            "name": "model",
            "label": "Model",
            "type": "text",
            "required": false,
            "default": "v1"
          },
          {
            "name": "quality",
            "label": "Quality",
            "type": "select",
            "required": false,
            "default": "medium",
            "options": ["low", "medium", "high"]
          },
          {
            "name": "timeout",
            "label": "Timeout (seconds)",
            "type": "number",
            "required": false,
            "default": 120,
            "min": 30,
            "max": 600
          }
        ]
      }
    ]
  }
}
```

### App Plugin Manifest

```json
{
  "id": "my-app",
  "name": "My App",
  "version": "1.0.0",
  "type": "app",
  "description": "A full application with UI.",
  "author": "Your Name",
  "license": "MIT",
  "entry": {
    "backend": "plugin.py",
    "frontend": "ui/dist/index.js"
  },
  "dependencies": ["httpx>=0.27.0"],
  "qwenpaw_version": { "min": "2.0.1" },
  "min_version": "2.0.1",
  "menu": {
    "label": "My App",
    "icon": "📊",
    "description": "A full application with UI",
    "location": "primary.settings"
  },
  "permissions": [
    "workspace.read",
    "workspace.write"
  ],
  "meta": {
    "pawapp": {
      "icon": "📊",
      "icon_url": "/api/frontend_plugin/my-app/files/ui/logo.png",
      "entry_page": "/apps/my-app",
      "launch_scope": "page",
      "category": "productivity"
    },
    "tools": [],
    "features": ["feature-a", "feature-b"],
    "runtime_dependencies": {
      "ffmpeg": {
        "required_for": "media processing",
        "path_env": "MY_APP_FFMPEG_PATH",
        "bundled_fallback": "imageio-ffmpeg",
        "auto_install_env": "MY_APP_AUTO_INSTALL_BINARIES",
        "auto_install_default": false
      }
    }
  }
}
```

> **plugin.json field notes:**
> - `license`: SPDX identifier (e.g. `"MIT"`, `"Apache-2.0"`).
> - `min_version`: shorthand for `qwenpaw_version.min`; include for clarity.
> - `menu`: adds the plugin to the host navigation menu. `location` can be `"primary.settings"`, `"sidebar"`, etc.
> - `permissions`: use an **array** of permission strings (not an object). Common values: `"workspace.read"`, `"workspace.write"`, `"network"`.

### Config Field Types

| Type | UI Control | Extra Properties |
|---|---|---|
| `password` | Password input (masked) | `required`, `placeholder`, `help` |
| `text` | Text input | `required`, `default`, `placeholder` |
| `select` | Dropdown | `options[]`, `default` |
| `number` | Number input | `default`, `min`, `max` |
| `switch` | Toggle switch | `default` (boolean) |

Field `label`, `help`, and `placeholder` support i18n dictionaries: `{"zh-CN": "...", "en-US": "..."}` (short codes `zh`/`en` also work, mixed allowed). Fallback order: exact locale -> short code -> prefix match -> English -> Chinese -> first non-empty value.

## Step 2: Implement Backend

Choose the API level based on plugin complexity:

| Need | Use |
|---|---|
| Simple tool registration | `PluginApi` (low-level) |
| Full app with routes, lifecycle, tools | `PawApp` (high-level SDK) |

### Option A: `PluginApi` (Tool Plugins)

```python
import logging
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger("qwenpaw.my_plugin")


class MyPlugin:
    def register(self, api: PluginApi) -> None:
        # Register tool
        api.register_tool(
            tool_name="my_tool",
            description="A useful tool",
            icon="🔧",
        )(self._my_tool)

        # Register HTTP endpoints
        from fastapi import APIRouter
        router = APIRouter()

        @router.get("/status")
        async def status():
            return {"status": "ok"}

        api.register_http_router(router, prefix="/my-plugin", tags=["my-plugin"])

        # Lifecycle hooks
        api.register_startup_hook("my_startup", self._startup, priority=90)
        api.register_shutdown_hook("my_shutdown", self._shutdown, priority=110)

    async def _my_tool(self, query: str) -> str:
        from qwenpaw.plugins import get_tool_config
        cfg = get_tool_config("my_tool")
        api_key = cfg.get("api_key", "") if cfg else ""
        return f"Processed: {query}"

    def _startup(self) -> None:
        logger.info("My plugin started")

    def _shutdown(self) -> None:
        logger.info("My plugin stopped")


plugin = MyPlugin()
```

### Option B: `PawApp` (App Plugins)

```python
import logging
import os
import threading
from pathlib import Path

from qwenpaw.pawapp import PawApp, get_ctx
from fastapi import APIRouter, Depends

logger = logging.getLogger(__name__)

PLUGIN_ID = "my-app"
_DATA_DIR = Path(os.environ.get(
    "QWENPAW_MY_APP_DATA",
    Path.home() / ".qwenpaw" / "data" / "my-app"
))
_lock = threading.Lock()

app = PawApp("My App", app_id="my-app")
router = APIRouter()


@router.get("/hello")
async def hello(ctx=Depends(get_ctx)):
    return {"message": "Hello!"}


@router.post("/analyze")
async def analyze(ctx=Depends(get_ctx)):
    reply = await ctx.chat("Analyze this data", session_id="analysis")
    await ctx.storage.set("last_result", {"data": "value"})
    value = await ctx.storage.get("last_result")
    await ctx.toast("Analysis complete", kind="info")
    return {"result": "done"}


app.include_router(router)


# ── Agent Tools (tool_type="internal" for data-reading tools) ──────

@app.tool(
    "my_app_get_status",
    description="Read the current status from My App.",
    icon="📊",
    tool_type="internal",
    target_param="",
)
async def my_app_get_status():
    with _lock:
        data = _read_yaml(_DATA_DIR / "status.yaml")
    return {"status": data}


# ── System Prompt Injection ────────────────────────────────────────

app.prompt_section(
    "my_app_context",
    "【My App】The user has My App installed. Use my_app_get_status to read status data.",
    after="workspace",
    priority=200,
)


# ── Lifecycle ──────────────────────────────────────────────────────

@app.on_launch
async def on_launch():
    _DATA_DIR.mkdir(parents=True, exist_ok=True)
    logger.info("My App launched, data dir: %s", _DATA_DIR)


@app.hook("shutdown")
async def on_shutdown():
    logger.info("My App stopped")


# Required: export plugin variable
plugin = app
```

### Data Storage Convention

Store user data **outside** the plugin directory so it survives plugin updates:

```python
_DATA_DIR = Path(os.environ.get(
    "QWENPAW_MY_APP_DATA",
    Path.home() / ".qwenpaw" / "data" / "my-app"
))
```

- Default path: `~/.qwenpaw/data/<plugin-id>/`
- Allow override via environment variable for testing
- Seed default data files on first launch using `@app.on_launch`
- Ship seed templates in a `data/` directory inside the plugin package

### Startup Budget & Load Diagnostics (from the official Creator plugin)

- Plugin startup has a wall-clock budget (`REGISTER_WALL_CLOCK_SECONDS = 300` in the host). A startup hook that exceeds it is cancelled and the plugin is marked **FAILED** — its routes go 404 and readiness probes hang. Keep the startup hook to a minimal synchronous set; defer heavy recovery/migration to a background task created just before the hook returns, gate business routes with 503 until recovery finishes, and keep a lightweight health route returning 200 immediately.
- When startup fails, the exception text lands in the plugin's `record.diagnostics`, shown on the Apps page — so make load failures *actionable*: state what is missing and how to fix it. The official Creator self-checks `plugin.json`-declared dependencies with `importlib.util.find_spec` and appends remediation text; its diagnostics helpers are written to never raise themselves.
- Official sibling-import pattern: `sys.path.insert(0, str(BACKEND_DIR))` at the top of the entry module, then import sibling packages normally (`from api.router import router`).
- Shutdown discipline: cancel background tasks **first** (join them under `contextlib.suppress(asyncio.CancelledError)`) so they cannot repopulate a half-stopped registry; drain in-flight jobs; then stop services in dependency order with `try/finally` chains.
- Logger naming: `logging.getLogger("qwenpaw").getChild("plugin.<id>")` inherits the host's log configuration.

### Backend API Selection Guide

| Need | PluginApi | PawApp |
|---|---|---|
| Mount HTTP endpoints | `register_http_router` | `include_router` |
| Lifecycle hooks | `register_startup_hook` / `register_shutdown_hook` | `@app.hook("startup")` / `@app.hook("shutdown")` |
| Agent tools | `register_tool` | `@app.tool(name, description)` |
| Slash commands | `register_slash_command` | `@app.command(name)` |
| Custom LLM provider | `register_provider` | N/A |
| Prompt injection | `register_prompt_section` | `app.prompt_section` |
| Skills | `register_skill_provider` | `app.skill_provider` |
| Middleware | `register_middleware` | `app.middleware` |
| Runtime hooks | `register_runtime_hook` | `app.runtime_hook` |
| Agent profiles | N/A | `app.agent_profile` |
| Managed services | N/A | `app.managed_service` |
| Dependencies | N/A | `app.dependency` |

Load `references/plugin-api.md` for full `PluginApi` signatures.
Load `references/pawapp-sdk.md` for full `PawApp` and `PawAppContext` reference.

### Option C: Memory Backend Plugin

Memory plugins register a custom memory/knowledge backend. Must declare `type: "memory"` and register before workspaces start.

```python
from qwenpaw.plugins.api import PluginApi
from qwenpaw.memory import BaseMemoryManager, MemoryBackendContext


class MyMemoryManager(BaseMemoryManager):
    """Custom memory backend.

    Verified contract on QwenPaw 2.2.2 (qwenpaw/agents/memory/
    base_memory_manager.py): constructed with
    ``context=MemoryBackendContext(...)`` (fields: agent_id, working_dir,
    host_working_dir, backend_config, language, token_estimate_divisor).
    Abstract methods: ``start`` / ``memory_search`` / ``auto_memory``.
    Lifecycle: construct -> await start() -> memory_search()/auto_memory()
    during sessions -> await close().
    """

    async def start(self) -> None:
        # Initialize storage backend
        pass

    async def memory_search(self, query: str, max_results: int = 5, **kwargs):
        # Return agentscope ToolChunk(s); see the host's
        # reme_light_memory_manager.py for the exact yielding pattern
        ...

    async def auto_memory(self, messages: list, **kwargs) -> str:
        # Distill memories from the conversation; return a status string
        ...

    async def close(self) -> bool:
        # Flush and release resources
        return True


class MyMemoryPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_memory_backend(
            backend_id="my-memory",
            factory=MyMemoryManager,
            label="My Memory Backend",
            config_schema=MyMemoryConfig,  # optional Pydantic model
            metadata={
                "description": "Custom memory backend",
                "network_access": True,
                "secret_fields": ["api_key"],
            },
        )


plugin = MyMemoryPlugin()
```

### Option D: Middleware Plugin (General Type)

Middleware plugins intercept agent reasoning (`on_reasoning`) or tool execution (`on_acting`). Register a factory function that returns `MiddlewareBase | None`.

```python
from typing import Any, AsyncGenerator, Callable
from agentscope.middleware import MiddlewareBase
from qwenpaw.plugins.api import PluginApi


class MyMiddleware(MiddlewareBase):
    async def on_acting(self, agent, input_kwargs, next_handler):
        # Before tool call
        async for item in next_handler():
            yield item  # Pass through (or transform)
        # After tool call

    async def on_reasoning(self, agent, input_kwargs, next_handler):
        async for item in next_handler():
            yield item


def my_middleware_factory(ctx, agent_config):
    # ctx has: session_id, agent_id, workspace_dir
    # Return None to skip this request
    return MyMiddleware()


class MyMiddlewarePlugin:
    def register(self, api: PluginApi) -> None:
        api.register_middleware(my_middleware_factory, priority=80)
        # Lower priority = outermost in onion model


plugin = MyMiddlewarePlugin()
```

### Option E: Channel Plugin

Channel plugins add new messaging platforms. Must subclass `BaseChannel` and implement `from_config`, `start`, `stop`, `send`.

```python
from qwenpaw.app.channels.base import BaseChannel, ProcessHandler, OnReplySent
from qwenpaw.app.channels.renderer import ChannelDisplayConfig
from qwenpaw.plugins.api import PluginApi


class MyChannel(BaseChannel):
    channel = "my_channel"  # Unique key

    @classmethod
    def from_config(cls, process, config, on_reply_sent=None,
                    display_config=None, workspace_dir=None):
        # config is SimpleNamespace, NOT dict — use getattr()
        return cls(
            process=process,
            enabled=getattr(config, "enabled", False),
            bot_token=getattr(config, "bot_token", ""),
            on_reply_sent=on_reply_sent,
            display_config=display_config or ChannelDisplayConfig.from_config(config),
        )

    async def start(self): ...
    async def stop(self): ...
    async def send(self, to_handle, text, meta=None): ...


class MyChannelPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_channel(
            channel_class=MyChannel,
            label="My Platform",
            description="My messaging platform",
            icon="https://example.com/icon.png",
            doc_url={"zh": "https://docs.example.com/zh", "en": "https://docs.example.com/en"},
            config_fields=[
                {"name": "bot_token", "label": "Bot Token", "type": "password", "required": True},
                {"name": "streaming", "label": "Streaming", "type": "switch", "default": False},
            ],
        )


plugin = MyChannelPlugin()
```

> **Important:** `from_config()` receives `config` as `types.SimpleNamespace` (not dict). Always use `getattr(config, "field", default)`.

Load `references/examples.md` for complete working examples of each type.

## Step 3: Implement Frontend (App Plugins)

The frontend entry is a built ESM bundle that registers with `window.QwenPaw`.

### Minimal Frontend Entry

```javascript
(function() {
  const pluginId = "my-app";
  const QwenPaw = window.QwenPaw;
  const host = QwenPaw.host;
  const React = host.React;

  if (!QwenPaw || !React || !host.getApiUrl) {
    console.warn("[my-app] Host API unavailable");
    return;
  }

  // Backend routes live at /api/my-app/*, but whether getApiUrl() adds the leading
  // /api itself varies by host version. Probe once instead of guessing.
  const API_PREFIX = (() => {
    try {
      return /\/api\/__probe__\/x$/.test(String(host.getApiUrl("/__probe__/x") || "")) ? "" : "/api";
    } catch (e) { return "/api"; }
  })();

  function MyComponent() {
    const [data, setData] = React.useState(null);

    React.useEffect(() => {
      fetch(host.getApiUrl(API_PREFIX + "/my-app/hello"))
        .then(r => { if (!r.ok) throw new Error("HTTP " + r.status); return r.json(); })
        .then(setData)
        .catch(e => setData({ error: e.message }));
    }, []);

    return React.createElement("div", null,
      React.createElement("h1", null, "My App"),
      data && React.createElement("pre", null, JSON.stringify(data))
    );
  }

  // Register route to App Center
  QwenPaw.registerRoutes(pluginId, [{
    path: "/apps/my-app",
    component: MyComponent,
    label: "My App",
    icon: "📊"
  }]);
})();
```

### Frontend Host SDK Summary

| Namespace | Use |
|---|---|
| `host.React`, `host.antd`, `host.antdIcons` | Shared dependencies (do NOT bundle your own) |
| `host.getApiUrl(path)` + `fetch` (or `host.fetch(path)`) | Call backend APIs — see the `/api` probe rule below |
| `host.useTheme()`, `host.useLocale()` | React hooks for theme/locale (`useLocale` may return an object *or* a string) |
| `menu.add`, `route.add` | Register navigation and pages |
| `slot.fill`, `slot.replace` | Inject into preset UI slots |
| `chat.requestPayload.add` | Transform outgoing chat payloads |
| `chat.response.set` | Set assistant avatar/nickname |
| `chat.toolRender` | Custom tool result rendering |

**API path rule:** the served URL is always `/api/{app_id}/<route>`, but hosts disagree on
whether `getApiUrl`/`host.fetch` prepends `/api` for you. Passing `"/api/my-app/x"` to a host
that auto-prepends produces `/api/api/my-app/x` and a 404. Detect the convention once at
bundle load and keep every call site free of the `/api` literal.

**Host UI whitelist (verified on 2.3.x):** the host exposes a reduced antd set only —
`Button / Tabs / Tag / Space / Input / Switch / Empty`. `Card / Table / Statistic / Descriptions`
are `undefined` in the host and white-screen the moment they render. Two sibling rules:
never call plain helper functions as components via `h()` (React passes only `props`, so the
second argument arrives as `undefined` and throws — same white screen, different cause), and
measure real DOM class names before overriding host CSS (Tabs use the `qwenpaw-tabs-*` prefix,
not `ant-tabs-*`).

**No-build-chain alternative:** for tool-style panels you can skip vite/npm/React entirely and
ship a hand-written static SPA (`ui/dist/index.html` + `app.js` + `style.css`, optionally
iframe-hosted behind a tiny `index.js` entry). Proven in production; zero build step means
zero bundle-cache surprises. If you do build: the bundle URL may be cached by version, so
rename the output file when a change must force a new URL.

Load `references/frontend.md` for the complete Host SDK reference.

### Frontend Build Rules

- Use Vite library mode, output a single ESM file
- Externalize `react` and `react-dom`
- Import CSS as raw text and inject `<style>`, or ensure host loads CSS
- Rebuild `ui/dist/index.js` after changes

## Step 4: Build, Package, Install

```bash
# Build frontend if present
cd ui && npm install && npm run build && cd ..

# Package the plugin contents (not the directory itself)
zip -r my-app.zip \
  plugin.py plugin.json requirements.txt \
  README.md CHANGELOG.md LICENSE \
  skills/ data/ ui/ \
  -x '*/node_modules/*' -x '*/__pycache__/*' -x '*.pyc' -x '*/.DS_Store'
```

> **Zip structure:** The zip should contain plugin files at the root level (not nested inside a directory). This ensures the plugin loader finds `plugin.json` and `plugin.py` directly.

### Validate and Install

```bash
qwenpaw plugin validate ./my-plugin
qwenpaw plugin install ./my-plugin
qwenpaw plugin list
```

After backend changes, restart or reload the host. After frontend changes, rebuild the bundle and refresh the page.

### Hot-Install & Verification Loop (battle-tested)

The day-to-day iteration loop that avoids the most common traps:

1. Develop in a workspace `plugins/<name>/` directory; keep the plugin id and route prefixes stable across iterations.
2. Hot-install without restart: `qwenpaw plugins install <dir-or-zip> --force`. Backend routes take effect immediately and frontend static files are re-read per request. The previous version lands in `.trash/pre-<name>-<ver>-<timestamp>` — that is your rollback point.
3. Hot-reload only affects **new sessions** — the current session is pinned to the old modules. Verify tool behavior changes in a fresh session (e.g. a one-shot cron task); retrying inside the current chat fakes "not working".
4. **Newly added frontend pages require one host restart**: the SPA route table is built at host startup, so hot-installed routes stay invisible until then (platform mechanism, not a bug — don't reinstall repeatedly).
5. Push-to-git ≠ live: the host runs the *installed* copy. After installing, confirm the version reported by `qwenpaw plugin list` matches disk **before** debugging anything else ("repo says 0.5.3, host still runs 0.5.2" is a real time sink).
6. Hand-edited `plugin.json` (e.g. version bump) followed by `--force` failing with `DEPENDENCY_ORIGIN_INVALID` = manifest drift: the running host cached the old manifest. Fix without a restart — uninstall, re-place the directory atomically (`mv`, never a partial `cp`), reinstall with force. Uninstall does not wipe `data/`, but back up first anyway.

Full checklists: `references/hot-install-acceptance.md`.

## Key Design Constraints

| Constraint | Detail |
|---|---|
| **Tool name uniqueness** | Each `tool_name` is globally claimed by one plugin; collisions raise `RegistrationConflict` |
| **Module isolation** | Plugins run in namespace packages; cannot import other plugins' internals |
| **Deferred registration** | Tools, commands, modes, and runtime hooks register at startup/workspace init, not synchronously in `register()` |
| **Security governance** | Tools classified as `file/network/shell/internal`; subject to approval policies |
| **Workspace propagation** | Slash commands, modes, hooks auto-propagate to all existing and new workspaces |
| **`plugin` variable required** | Backend entry must export `plugin` (a `PawApp` instance or object with `register(api)`); falls back to a module-level `app` variable if `plugin` is absent (2.2.2 loader) |
| **Version compatibility** | `qwenpaw_version` uses `>=min, <max` interval; omitting `max` derives `{major}.{minor+1}.0` |
| **Hot-reload** | Tool re-registration unregisters old entries before registering new ones |
| **PawApp `ctx.agent_id`** | Host-invoked PawApp routes always see `ctx.agent_id == "default"`; the `X-Agent-Id` header does not change it. Multi-workspace plugins must accept `agent_id` explicitly (query param) or they silently operate on the wrong workspace |
| **Symlinked data dirs** | `resolve()` paths before `relative_to()` — data dirs are often symlinks; unresolved `relative_to` raises `ValueError` and surfaces as a 500 |
| **Business errors** | Reject invalid requests with 4xx + a clear message; a bare `ValueError` becomes a 500 and hides semantics |
| **No silent schedules** | Never create cron/scheduled jobs inside startup hooks (users cannot remove hardcoded jobs) — ship a reproducible command + job spec and let the user opt in |
| **Uninstall guard** | In uninstall/upgrade hooks, branch on `delete_files` to tell real uninstalls apart from upgrades, or upgrades wipe user config and jobs |
| **Runtime-hook buildup** | Re-registering the same runtime hook across hot-installs can trigger `hook ordering cycle detected`; prefer polling + tool-driven designs for high-frequency accumulation |

## PawAppContext Quick Reference

Injected via `ctx = Depends(get_ctx)` in route handlers:

```python
# Chat with Agent
reply = await ctx.chat("message", session_id="sid")
async for event in ctx.chat_stream("message"): ...
history = await ctx.get_session_history(session_id="sid")

# Session management
sessions = await ctx.list_chat_sessions()
await ctx.create_chat_session(name="New")

# KV Storage (namespaced per app)
await ctx.storage.set("key", {"data": "value"})
value = await ctx.storage.get("key")
await ctx.storage.delete("key")

# Tool invocation
result = await ctx.tools.invoke("tool_name", arg1="val")

# UI push (SSE)
await ctx.ui.push({"type": "update", "data": ...})

# Notifications
await ctx.notify(title="Done", body="Task completed")
await ctx.toast("Success", kind="info")

# Settings
config = await ctx.settings.get("some_key")
```

## Best Practices

### Error Handling

Hook callbacks should handle errors gracefully to avoid blocking app startup:

```python
def startup_hook():
    try:
        # initialization code
        pass
    except Exception as e:
        logger.error(f"Initialization failed: {e}", exc_info=True)
        # Don't raise — let the app continue starting
```

### Logging

Use Python logging with `__name__` for plugin-scoped logs:

```python
import logging
logger = logging.getLogger(__name__)

logger.info("Plugin loaded")
logger.debug("Debug information")
logger.error("Error occurred", exc_info=True)
```

### Thread Safety

When multiple routes or tools access shared data, protect reads and writes with a lock:

```python
import threading
_lock = threading.Lock()

@router.get("/state")
def get_state():
    with _lock:
        data = _read_yaml(_DATA_DIR / "state.yaml")
    return data

@router.put("/state")
def update_state(state: StateModel):
    with _lock:
        existing = _read_yaml(_DATA_DIR / "state.yaml")
        merged = {**existing, **state.model_dump(exclude_unset=True)}
        _write_yaml(_DATA_DIR / "state.yaml", merged)
    return merged
```

### Atomic Writes

Prevent data corruption from interrupted writes by writing to a temp file first, then atomically replacing:

```python
import os

def _write_yaml(path: Path, data: dict) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(".yaml.tmp")
    with open(tmp, "w", encoding="utf-8") as f:
        yaml.dump(data, f, allow_unicode=True, default_flow_style=False)
    os.replace(tmp, path)  # atomic on POSIX and Windows

def _write_json(path: Path, data) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(".json.tmp")
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    os.replace(tmp, path)
```

### Agent Tools Pattern

Register read-only tools with `tool_type="internal"` so the Agent can access plugin data naturally:

```python
@app.tool(
    "my_plugin_get_data",
    description="Read current data from My Plugin. Call when the user asks about ...",
    icon="📊",
    tool_type="internal",
    target_param="",
)
async def my_plugin_get_data():
    with _lock:
        data = _read_yaml(_DATA_DIR / "data.yaml")
    return _text_response(f"Current data: {data}")
```

Use `app.prompt_section()` alongside tools so the Agent knows when to call them.

### Gated Writes (plugins that modify user data)

Default to read-only; route every mutation through a two-phase gate: `approve` (records the decision) → `apply` (executes). `apply` auto-backups first (per-file copies + tarball + manifest with before/after sha256), records an append-only ledger (re-apply returns `already_applied`), and supports `rollback {backup_id}` for byte-exact restore. Proposals carry the scanned "before" content; if the file changed since the scan, refuse as `stale` — never blind-write. Enforce a path whitelist: reject `..`, credential files, and out-of-scope paths with 400/403. For diagnostic plugins the UI shows findings and offers "copy fix command" — it never auto-applies fixes to user configuration.

### Acceptance Discipline

- "Response 200" ≠ "worked": assert on response *content* (real data, expected counts), and after writing config, read the file back.
- If the plugin claims to be read-only, prove it: compare sha256 fingerprints of the target data set before vs. after a full run.
- Test trio before packaging: existing suite green (with the new cases) + new tests for this version + `node --check` on JS. Add an import self-check that counts registered routes — an early `return` introduced by a patch can silently kill every route after it.
- Guest/incognito browsers have no login state, and the SPA never mounts plugin panel routes there — a "blank panel" in that environment proves nothing. Run a known-good panel as a control (it will also be blank), and do UI acceptance in the user's own logged-in browser. `node --check` passing ≠ the page renders.
- Packaging: `plugin.json` must sit at the zip **root**; `testzip` must pass; per-file md5 must match the installed copy. GitHub Actions artifacts are double-wrapped zips — ship an `-installable` artifact or unwrap one layer. After upload, read the public link back and compare sha256; a 200 only proves receipt, not integrity.

### Version Single Source of Truth

`plugin.json` is the canonical version. Inject it into the frontend at build time (Vite `define` reading `../plugin.json`) instead of hardcoding a copy, and have a packaging test assert every version string (manifest / README / CHANGELOG) matches. Pair packaging with a verify script that fails on: `pack_requires` files missing or empty, the entry bundle missing the `registerRoutes` + `/apps/<id>` tokens, or unresolved build placeholders. And if an environment variable overrides a UI/settings toggle, log a loud warning at startup — silent overrides cause "settings don't work" field incidents.

### GitHub Actions Auto-Release

Add `.github/workflows/release.yml` to auto-package and create a GitHub Release on tag push:

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Get version from tag
        id: version
        run: echo "VERSION=${GITHUB_REF_NAME#v}" >> "$GITHUB_OUTPUT"

      - name: Package zip
        run: |
          zip -r "my-app-${{ steps.version.outputs.VERSION }}.zip" \
            plugin.py plugin.json requirements.txt \
            README.md CHANGELOG.md LICENSE \
            skills/ data/ ui/

      - name: Create Release
        uses: softprops/action-gh-release@v2
        with:
          files: "my-app-${{ steps.version.outputs.VERSION }}.zip"
          generate_release_notes: true
```

Release checklist:
1. Update `version` in `plugin.json`
2. Add entry to `CHANGELOG.md`
3. Commit and push
4. `git tag v2.2.0 && git push origin v2.2.0`
5. GitHub Actions builds the zip and creates the Release automatically

## Priority System

Hooks and middleware execute in priority order:

- **Lower value = earlier execution** (outermost in onion model)
- Priority 0 = highest (runs first)
- Priority 100 = default
- Priority 200 = lowest (runs last)

```python
api.register_startup_hook("early", callback, priority=0)    # runs first
api.register_startup_hook("normal", callback, priority=100) # default
api.register_startup_hook("late", callback, priority=200)   # runs last
```

For middleware: lower priority = outermost layer in the onion model (enters first, exits last).

## Dependency Management

### requirements.txt

```
httpx>=0.24.0
pydantic>=2.0.0
```

Dependencies auto-install on `qwenpaw plugin install`.

### Custom PyPI Source

```
--index-url https://custom-pypi.example.com/simple
my-package>=1.0.0
```

## Advanced Features

### Accessing Runtime Information

```python
def my_hook():
    provider_manager = api.runtime.provider_manager
    providers = provider_manager.list_provider_info()
```

### Modifying Agent Behavior

| Approach | API | Use when |
|---|---|---|
| Enhance reasoning loop | `register_middleware` | Intercept `on_acting` / `on_reasoning` |
| Intercept commands | `register_control_command` | Custom `/slash` command handlers |
| Inject lifecycle logic | `register_runtime_hook` | Hook into 8-phase request lifecycle |

Request flow: `Runtime.run()` -> `AgentBuilder.build()` -> `AgentExecutor.run()`

## Security Notes

1. **Only install trusted plugins** — plugin code runs in the QwenPaw process
2. **Audit dependencies** — ensure packages come from trusted sources
3. **Review source code** before installing
4. **Hot-reload caveat** — plugins can be installed/uninstalled at runtime via API; watch for state consistency

## FAQ

**Q: What APIs can plugins access?**
A: Via `PluginApi`: provider registration, middleware, hooks, commands, HTTP routes, runtime helpers. Via `PawApp`: all of the above plus chat, storage, UI push, sessions, tools.

**Q: Can plugins modify core QwenPaw behavior?**
A: Yes, via `register_middleware` (AgentScope middleware), `register_control_command`, `register_tool`, and runtime hooks. Use with caution.

**Q: Will plugins conflict with each other?**
A: If multiple plugins register the same `provider_id`, `command_name`, or `tool_name`, later registrations may override earlier ones. Use unique, plugin-prefixed IDs.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Plugin does nothing after install | Version constraint incompatible | Check logs for `is incompatible`; fix `qwenpaw_version` |
| `module must export plugin` | Missing `plugin` variable | Add `plugin = app` or `plugin = MyPlugin()` |
| Tool not appearing in Agent | Tool not enabled or deferred registration | Set `enabled=True` or verify after startup |
| Frontend blank page | Bundled own React | Externalize `react`/`react-dom`; use host React |
| HTTP routes 404 | Wrong prefix | Routes mount at `/api` + `prefix`; check `register_http_router` prefix |
| Frontend calls 404 only on some hosts | `getApiUrl` `/api` convention differs by host version | Probe the convention at bundle load (see Step 3) and keep `/api` out of call sites |
| New frontend page missing after hot-install | SPA route table is built at host startup | Restart the host once (interrupts sessions — let the user decide) |
| Panel blank in incognito / guest browser | No login state; SPA never mounts plugin routes for guests | Confirm with a known-good panel as control (also blank); do UI acceptance in the user's own logged-in browser |
| White screen when opening the panel | antd component outside the host whitelist, or a plain function called via `h()` | Use only whitelisted components; call helpers as plain functions |
| `--force` fails with `DEPENDENCY_ORIGIN_INVALID` after editing `plugin.json` | Host cached the old manifest (drift); force does not refresh it | Uninstall → re-place the dir atomically → reinstall with force (no restart needed) |
| Whole install fails on NAS with `renameat2 ... EINVAL` | `register_skill_provider` uses `RENAME_NOREPLACE`, unsupported on some NAS mounts | Drop the call; copy bundled skills into `skills/` manually |
| Hot-install crashes when `requirements.txt` exists | Restricted/container hosts run pip at install time (heavy deps can eat the disk; some hosts crash in `importlib.invalidate_caches`) | Prefer stdlib + host-provided fastapi; keep `requirements.txt` empty when possible |
| Plugin operates on the wrong workspace ("0 files" false green) | `ctx.agent_id` is always `default` on PawApp routes | Pass `agent_id` explicitly (query param); assert on content, not status |
| 500 listing files under a symlinked data dir | `relative_to()` before `resolve()` | Resolve paths first |
| Same runtime hook misbehaves after repeated hot-installs | Duplicate hook generations; `hook ordering cycle detected` | Prefer polling + tool-driven designs; only a restart clears stale hook generations |
| Config change "not persisted" | Plugin config is scoped per agent profile; also, new Settings fields are ignored by old stored config | Locate the real file under the profile dir; re-PUT the config once after schema changes |
| UI stuck in English on a Chinese host | `useLocale()` returned `{ locale: "zh-CN" }`, not a string | Normalize both shapes before comparing (see `references/frontend.md`) |
| Tool name conflict | Another plugin claimed the name | Use a unique, plugin-prefixed tool name |
| Skill settings reset on restart | Expected in 2.0 | Defaults written only on first claim; this is correct |
| Provider not showing | Plugin not restarted | Confirm installed, restart QwenPaw, check model management page |
| Command not responding | Name mismatch or not installed | Check logs for registration, verify `/command_name` matches |

### Debugging Steps

```bash
# Check plugin is installed
qwenpaw plugin list

# View plugin info
qwenpaw plugin info <plugin-id>

# Tail logs for plugin errors (log file is <WORKING_DIR>/qwenpaw.log — no logs/ subdir)
tail -f ~/.qwenpaw/qwenpaw.log | grep -i plugin

# Test dependencies manually
pip install -r /path/to/plugin/requirements.txt
```