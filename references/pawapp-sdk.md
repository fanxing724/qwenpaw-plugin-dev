# PawApp SDK — High-Level Reference

`PawApp` is the high-level SDK for building full applications. It wraps `PluginApi` with decorator-based registration, built-in capability routes, and lifecycle management.

Import:

```python
from qwenpaw.pawapp import PawApp, get_ctx
```

---

## Constructor

```python
PawApp(name: str = "", *, app_id: str = "")
```

| Parameter | Description |
|---|---|
| `name` | Display name. |
| `app_id` | Unique identifier. Must match `plugin.json` `id`. |

---

## include_router

Mount a FastAPI `APIRouter`. Routes are prefixed with the app's mount path.

```python
app.include_router(router: APIRouter, **kwargs) -> None
```

The host mounts the app's routes under `/api/{app_id}`. A route `GET /hello` on the router becomes `GET /api/{app_id}/hello`.

> When calling those routes from the plugin's own frontend, do not assume
> `host.getApiUrl()` keeps or adds the `/api` segment — hosts disagree. See
> *API Communication* in `references/frontend.md` for the probe pattern.

---

## Decorators

### @app.route

Register a route directly on the app.

```python
@app.route(path: str, *, methods: Optional[List[str]] = None)
```

### @app.tool

Register an agent tool.

```python
@app.tool(
    name: str,
    *,
    description: str = "",
    icon: str = "🛠",
    enabled: bool = True,
    tool_type: str = "network",
    target_param: str = "",
)
```

`tool_type` values:
- `"network"` — makes network requests (default for external APIs)
- `"internal"` — reads local/plugin data, no external calls (use for data-reading tools)
- `"file"` — reads/writes local files
- `"shell"` — executes shell commands

Tools with `tool_type="internal"` are typically used alongside `prompt_section` so the Agent knows when to call them to access plugin data.

### @app.command

Register a slash command.

```python
@app.command(name: str, *, description: str = "")
```

### @app.hook

Register a lifecycle hook.

```python
@app.hook(phase: str, *, priority: int = 100)
```

`phase`: `"startup"` | `"shutdown"`

### @app.on_launch / @app.on_terminate

Session lifecycle hooks.

```python
@app.on_launch     # fires when a user session starts
@app.on_terminate  # fires when a user session ends
```

### @app.on_install / @app.on_uninstall

Plugin install/uninstall hooks.

```python
@app.on_install
@app.on_uninstall
```

---

## Capability Registration

### middleware

```python
app.middleware(factory: Callable, *, priority: int = 100) -> None
```

### prompt_section

```python
app.prompt_section(
    name: str,
    content: str | Callable,
    *,
    after: str = "workspace",
    priority: int = 100,
    condition: Optional[Callable] = None,
    agent_id: Optional[str] = None,
) -> None
```

`content` can be a static string or a callable `(agent) -> str`.

### skill_provider

```python
app.skill_provider(
    skills_dir: Path | str,
    *,
    enabled_by_default: bool = True,
    channels: Optional[List[str]] = None,
) -> None
```

### runtime_hook

```python
app.runtime_hook(hook: Any) -> Any
```

### on_workspace_created

```python
app.on_workspace_created(func: Optional[Callable] = None, *, priority: int = 100)
```

---

## Advanced: Managed Resources

### agent_profile

Register a managed agent profile.

```python
app.agent_profile(
    agent_id: str,
    *,
    name: str,
    description: str = "",
    persona_dir: Path | str | None = None,
    language: str | None = None,
    plan_enabled: bool = True,
    pinned: bool = True,
) -> ManagedAgentProfile
```

### managed_service

Register an external process managed by the host.

```python
app.managed_service(
    name: str,
    *,
    command: Sequence[str],
    health_path: str = "/health",
    host: str = "127.0.0.1",
    startup_timeout: float = 30.0,
    shutdown_timeout: float = 10.0,
    cwd: Path | str | None = None,
    env: Optional[Mapping[str, str]] = None,
) -> ManagedService
```

### dependency

Declare an external dependency.

```python
app.dependency(
    dependency_id: str,
    *,
    display_name: str | None = None,
    ownership: str = "external",
    capabilities: Sequence[str] = (),
    required: bool = True,
    probe: DependencyProbe,
    lifecycle: DependencyLifecycle | None = None,
    replace: bool = False,
) -> DependencySpec
```

### remove_dependency

```python
app.remove_dependency(dependency_id: str) -> bool
```

### enable_dependency_agent_tools

```python
app.enable_dependency_agent_tools() -> PawApp
```

---

## Built-in Capability Router

When you create a `PawApp`, it automatically registers these routes (mounted under `/api/{app_id}`):

| Method | Path | Description |
|---|---|---|
| `POST` | `/chat` | Send a message to the Agent, get a reply |
| `POST` | `/chat/stream` | SSE stream of Agent response |
| `GET` | `/chat/history` | Get session message history |
| `GET` | `/chat/sessions` | List all chat sessions |
| `POST` | `/chat/sessions` | Create a new chat session |
| `PATCH` | `/chat/sessions/{id}` | Rename/archive/pin a session |
| `DELETE` | `/chat/sessions/{id}` | Delete a session |
| `GET` | `/storage` | Get a value from KV storage |
| `PUT` | `/storage` | Set a value in KV storage |
| `DELETE` | `/storage` | Delete a value from KV storage |
| `POST` | `/toast` | Show a toast notification |
| `POST` | `/notify` | Send a notification |

These are also accessible via `PawAppContext` methods (preferred).

---

## Export Convention

The host looks for a `plugin` variable in your entry module (falling back to
`app` if `plugin` is absent — verified on 2.2.2):

```python
app = PawApp("My App", app_id="my-app")
# ... configure app ...
plugin = app
```

---

## PawAppContext

Injected via `Depends(get_ctx)` in route handlers. Provides the bridge between your app and the QwenPaw host.

```python
from qwenpaw.pawapp import PawApp, get_ctx
from fastapi import Depends

@router.post("/analyze")
async def analyze(ctx=Depends(get_ctx)):
    reply = await ctx.chat("Analyze this data")
    return {"reply": reply}
```

### Chat Methods

```python
# Send message, get complete reply
reply = await ctx.chat(
    message: str,
    *,
    skill=None,
    session_id=None,
    channel=None,
    user_id=None,
) -> ChatReply

# Stream response events
async for event in ctx.chat_stream(
    message: str,
    *,
    skill=None,
    session_id=None,
    channel=None,
    user_id=None,
) -> AsyncIterator[Any]

# Get session history
history = await ctx.get_session_history(session_id=None) -> List[Dict[str, Any]]
```

### Session Management

```python
sessions = await ctx.list_chat_sessions() -> List[Dict[str, Any]]
session = await ctx.create_chat_session(*, name="New analysis") -> Dict[str, Any]
session = await ctx.ensure_chat_session(session_id=None, *, name=None) -> Optional[Dict]
session = await ctx.rename_chat_session(chat_id: str, *, name: str) -> Optional[Dict]
session = await ctx.archive_chat_session(chat_id: str) -> Optional[Dict]
session = await ctx.pin_chat_session(chat_id: str, *, pinned: bool) -> Optional[Dict]
ok = await ctx.delete_chat_session(chat_id: str) -> bool
```

### Storage (KV, namespaced per app)

```python
await ctx.storage.set("key", {"data": "value"})
value = await ctx.storage.get("key")          # -> Any
keys = await ctx.storage.keys()                # -> List[str]
await ctx.storage.delete("key")
await ctx.storage.clear_namespace()
```

### Tool Invocation

```python
result = await ctx.tools.invoke("tool_name", arg1="val", arg2=42)
```

### UI Push (SSE)

```python
await ctx.ui.push(event_type: str, data: Any)
```

Pushes real-time events to the frontend via SSE. Use with `ctx.ui.push("update", {...})`.

### User Confirmation

```python
result = await ctx.ui.confirm(message: str, ...) -> bool
```

### Notifications

```python
await ctx.notify(
    *,
    channels=None,
    title="",
    body="",
    user_id="",
    session_id="",
) -> None

await ctx.toast(message: str, *, kind: str = "info") -> None
```

`kind`: `"info"` | `"success"` | `"warning"` | `"error"`

### Settings & User

```python
config = await ctx.settings.get("some_key", default="value")
user = ctx.user       # -> Dict[str, Any]  (current user info)
config = ctx.config    # -> Dict[str, Any]  (app config)
```

### Properties

| Property | Type | Description |
|---|---|---|
| `ctx.app_id` | `str` | Current app identifier |
| `ctx.agent_id` | `str` | Current agent/workspace ID |
| `ctx.channel` | `str` | Current channel (`"console"`, etc.) |
| `ctx.user_id` | `str` | Current user ID |
| `ctx.storage` | `AppStorage` | KV storage interface |
| `ctx.tools` | `ToolProxy` | Tool invocation proxy |
| `ctx.ui` | `UIBridge` | UI push/confirm bridge |
| `ctx.settings` | `AppSettings` | App settings reader |
| `ctx.user` | `Dict` | Current user info |
| `ctx.config` | `Dict` | App configuration |
