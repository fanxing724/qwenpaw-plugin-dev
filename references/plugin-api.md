# PluginApi — Low-Level Reference

`PluginApi` is the low-level registration interface. Use it for tool plugins, provider plugins, and any plugin that does not need the full PawApp SDK.

Import:

```python
from qwenpaw.plugins.api import PluginApi
```

Your backend entry must export a `plugin` object with a `register(api: PluginApi)` method.
(On 2.2.2 the loader falls back to a module-level `app` variable if `plugin` is absent.)

---

## Constructor (internal — created by PluginLoader)

```python
PluginApi(plugin_id: str, config: Dict[str, Any], manifest: Dict[str, Any] | None = None)
```

You never call this yourself. The loader passes the `api` instance to `register()`.

---

## register_tool

Register a callable the Agent can invoke.

```python
def register_tool(
    self,
    tool_name: str,
    tool_func: Callable,
    description: str = "",
    icon: str = "\U0001F6E0",
    enabled: bool = False,
    tool_type: str = "network",
    target_param: str = "",
) -> None
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tool_name` | `str` | required | Globally unique tool name. Collisions raise `RegistrationConflict`. |
| `tool_func` | `Callable` | required | Async or sync callable. Signature matches tool params. |
| `description` | `str` | `""` | Shown in UI and to the LLM. |
| `icon` | `str` | wrench emoji | Display icon. |
| `enabled` | `bool` | `False` | Whether enabled by default. |
| `tool_type` | `str` | `"network"` | Governance classification: `"file"` / `"network"` / `"shell"` / `"internal"`. |
| `target_param` | `str` | `""` | Governance target parameter name. |

**Deferred**: registration is scheduled via an internal startup hook (priority 50). The tool is not available until startup completes.

**Ownership**: the first plugin to claim a tool name owns it. Re-registering the same name from a different plugin raises `GovernanceRegistrationConflict`. Hot-reload of the same plugin unregisters the old entry first.

### Example

```python
class MyPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_tool(
            tool_name="search_docs",
            tool_func=self._search_docs,
            description="Search internal documentation",
            icon="🔍",
            enabled=True,
            tool_type="network",
        )

    async def _search_docs(self, query: str, top_k: int = 5) -> str:
        from qwenpaw.plugins import get_tool_config
        cfg = get_tool_config("search_docs")
        api_key = cfg.get("api_key", "") if cfg else ""
        # ... implementation ...
        return f"Results for: {query}"

plugin = MyPlugin()
```

---

## register_http_router

Mount a FastAPI `APIRouter` under `/api` + prefix.

```python
def register_http_router(
    self,
    router: Any,
    *,
    prefix: str,
    tags: Optional[List[str]] = None,
) -> None
```

| Parameter | Type | Description |
|---|---|---|
| `router` | `fastapi.APIRouter` | Router with endpoint definitions. |
| `prefix` | `str` | Path under `/api`, e.g. `"/my-plugin"`. Do not repeat the `/api` segment inside `prefix`. |
| `tags` | `List[str]` | Optional OpenAPI tags. |

Routes become available at `/api{prefix}/...`. For example, prefix `"/my-plugin"` with endpoint `GET /status` becomes `GET /api/my-plugin/status`.

> That is the *served* path. From plugin frontend code, reaching it is a separate
> question — `host.getApiUrl()` does not treat the `/api` segment the same way on every
> host version. See *API Communication* in `references/frontend.md`.

### Example

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/status")
async def status():
    return {"status": "ok"}

@router.post("/process")
async def process(data: dict):
    return {"result": "done"}

def register(self, api: PluginApi) -> None:
    api.register_http_router(router, prefix="/my-plugin", tags=["my-plugin"])
```

---

## register_startup_hook / register_shutdown_hook

Lifecycle hooks run on application start/stop.

```python
def register_startup_hook(self, hook_name: str, callback: Callable, priority: int = 100) -> None
def register_shutdown_hook(self, hook_name: str, callback: Callable, priority: int = 100) -> None
```

| Parameter | Description |
|---|---|
| `hook_name` | Unique identifier. |
| `callback` | Async or sync callable. No required arguments. |
| `priority` | Lower = earlier. Default 100. |

Shutdown hooks run on every app shutdown. For uninstall-only cleanup, use `register_uninstall_hook`.

---

## register_uninstall_hook

Runs only when the plugin is explicitly unloaded or removed.

```python
def register_uninstall_hook(self, hook_name: str, callback: Callable, priority: int = 100) -> None
```

Callback signature: `(plugin_id: str, delete_files: bool) -> None`.

---

## register_workspace_created_hook

Fires when a new workspace (agent session) is created.

```python
def register_workspace_created_hook(
    self,
    hook_name: str,
    callback: Callable,
    priority: int = 100,
    reload_safe: bool = False,
) -> None
```

Callback receives `workspace_info: dict` with at least `agent_id` and `workspace_dir`.

Set `reload_safe=True` to also fire during workspace reload (for restoring in-memory state).

---

## register_slash_command

Register a `/command` into per-workspace command registries.

```python
def register_slash_command(
    self,
    name: str,
    handler: Callable,
    *,
    aliases: tuple = (),
    category: str = "plugin",
    help_text: str = "",
    metadata: Optional[Dict[str, Any]] = None,
) -> None
```

| Parameter | Description |
|---|---|
| `name` | Command name without `/`. |
| `handler` | `async (ctx, args) -> Msg | None`. |
| `aliases` | Extra names that resolve to the same handler. |
| `category` | Origin tag for introspection. |
| `help_text` | Shown in command menus. |
| `metadata` | Arbitrary key-value data. |

Commands auto-propagate to all existing and newly created workspaces.

---

## register_mode

Register a plugin-contributed `AgentMode`.

```python
def register_mode(self, mode_cls: Type) -> None
```

`mode_cls` must be an `AgentMode` subclass with a unique `name` class attribute. Propagates to all workspaces.

---

## register_runtime_hook

Register a runtime-phase hook.

```python
def register_runtime_hook(self, hook: Any) -> None
```

`hook` must be a `HookBase` subclass instance with `phase`, `name`, and `run()` defined.

---

## register_agent_stop_handler

Handle agent stop events.

```python
def register_agent_stop_handler(
    self,
    handler: Callable,
    *,
    priority: int = 100,
    name: str = "",
) -> None
```

Handler signature: `async (ctx) -> StopHandlerResult`. Lower priority = higher precedence.

---

## register_prompt_section

Inject text into the system prompt.

```python
def register_prompt_section(
    self,
    name: str,
    after: str,
    provider: Callable,
    *,
    priority: int = 100,
    condition: Optional[Callable] = None,
    agent_id: Optional[str] = None,
) -> None
```

| Parameter | Description |
|---|---|
| `name` | Unique section name. |
| `after` | Host anchor: `"workspace"` / `"multimodal"` / `"env_context"`. |
| `provider` | `(agent) -> str` returning text. |
| `priority` | Order within same anchor (lower = earlier). |
| `condition` | Optional `(ctx) -> bool` gate. |
| `agent_id` | Filter to specific agent; `None` = global. |

---

## register_provider

Register a custom LLM provider.

```python
def register_provider(
    self,
    provider_id: str,
    provider_class: Type,
    label: str = "",
    base_url: str = "",
    **metadata,
) -> None
```

`provider_class` must inherit from `BaseProvider`. Metadata can include `chat_model`, `require_api_key`, etc.

---

## register_channel

Register a custom messaging channel.

```python
def register_channel(
    self,
    channel_class: Type,
    label: str = "",
    description: str = "",
    config_fields: Optional[List[Dict[str, Any]]] = None,
    icon: str = "",
    doc_url: Any = "",
) -> None
```

| Parameter | Type | Description |
|---|---|---|
| `channel_class` | `Type` | `BaseChannel` subclass with `channel` class attribute (unique key). |
| `label` | `str` | Display name. Supports i18n dict: `{"zh-CN": "...", "en-US": "..."}`. |
| `description` | `str` | Channel description. |
| `config_fields` | `List[Dict]` | Form fields for settings panel. Types: `text`, `password`, `number`, `switch`, `select`. |
| `icon` | `str` | Card icon URL. Only `http`/`https` accepted; falls back to default otherwise. |
| `doc_url` | `str` or `dict` | Documentation link. Supports i18n dict. Shows "Doc" button in settings panel. |

`channel_class` must implement:
- `from_config(cls, process, config, ...)` — `config` is `types.SimpleNamespace`, use `getattr()`
- `start()` / `stop()` — lifecycle hooks
- `send(to_handle, text, meta)` — send messages

Plugin channels share enable/disable, access control, and `bot_prefix` with built-in channels. If a plugin channel key conflicts with a built-in, the built-in wins.

---

## register_memory_backend

Register a plugin-owned memory backend.

```python
def register_memory_backend(
    self,
    *,
    backend_id: str,
    factory: Type,
    label: str = "",
    config_schema: Type | None = None,
    metadata: Optional[Dict[str, Any]] = None,
) -> None
```

| Parameter | Type | Description |
|---|---|---|
| `backend_id` | `str` | Unique backend identifier. |
| `factory` | `Type` | `BaseMemoryManager` subclass. Receives `MemoryBackendContext` in constructor. |
| `label` | `str` | Display name. |
| `config_schema` | `Type` | Optional Pydantic model for config validation. |
| `metadata` | `Dict` | Backend metadata (see below). |

Key `metadata` fields:

| Key | Type | Description |
|---|---|---|
| `description` | `str` | Backend description shown in UI. |
| `network_access` | `bool` | Whether the backend needs network access. |
| `secret_fields` | `List[str]` | Config fields that contain secrets (masked in UI). |
| `tools` | `List[Dict]` | Tool entries with `python_name`, `policy_name`, `tool_type`, `target_param`, `sandbox_required` for governance. |

Must be called before workspaces start. Memory plugins should declare `type: "memory"` in `plugin.json` and register in the regular `register()` method.

---

## register_middleware

Register an AgentScope middleware factory.

```python
def register_middleware(self, middleware_factory: Callable, *, priority: int = 100) -> None
```

Factory signature: `(ctx: HookContext, agent_config: AgentProfileConfig) -> MiddlewareBase | None`.

| Parameter | Description |
|---|---|
| `ctx` | Request-level context with `session_id`, `agent_id`, `workspace_dir`, etc. |
| `agent_config` | The agent profile configuration being built. |
| Returns | `MiddlewareBase` instance to insert, or `None` to skip this request. |

- Lower `priority` = outermost in onion model (enters first, exits last)
- Factory is called during each `AgentBuilder.build()` invocation
- The returned middleware instance is inserted into the agent's middleware chain

`MiddlewareBase` hooks:
- `on_acting(agent, input_kwargs, next_handler)` — wraps tool call execution
- `on_reasoning(agent, input_kwargs, next_handler)` — wraps model reasoning

Both are async generators: `async for item in next_handler(): yield item`

---

## register_skill_provider

Register plugin directory as a skill provider.

```python
def register_skill_provider(
    self,
    skills_dir: Path,
    *,
    enabled_by_default: bool = True,
    channels: Optional[List[str]] = None,
) -> None
```

| Parameter | Description |
|---|---|
| `skills_dir` | Path to directory containing skill sub-directories. |
| `enabled_by_default` | Enable skills immediately. Default `True`. |
| `channels` | Channel filter. Default `["all"]`. |

---

## register_control_command

Register a control command handler.

```python
def register_control_command(self, handler: Any, priority_level: int = 10) -> None
```

`handler` must be a `BaseControlCommandHandler` instance.

---

## Helper: get_tool_config

Module-level convenience for retrieving tool config inside tool functions:

```python
from qwenpaw.plugins import get_tool_config

config = get_tool_config("my_tool")
if config:
    api_key = config.get("api_key")
```

Returns `Dict[str, Any]` or `None`. Reads from the active agent's configuration.

---

## Runtime Property

```python
api.runtime  # -> RuntimeHelpers | None
```

Provides access to runtime helper functions when the registry is available.

```python
def my_hook():
    # Access provider manager
    provider_manager = api.runtime.provider_manager

    # List all registered providers
    providers = provider_manager.list_provider_info()
```

---

## Tool Config (per-agent)

Each tool can have per-agent configuration. Inside tool functions, use the module-level helper:

```python
from qwenpaw.plugins import get_tool_config

config = get_tool_config("my_tool")
if config:
    api_key = config.get("api_key")
```

Returns `Dict[str, Any]` or `None`. Reads from the active agent's configuration.

The `PluginApi` also exposes per-agent get/set:

```python
config = api.get_tool_config(tool_name: str, agent_id: str)  # -> dict
api.set_tool_config(tool_name: str, agent_id: str, config: dict)
```
