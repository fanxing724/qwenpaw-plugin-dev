# Complete Plugin Examples

Full working examples for each major plugin type.

---

## 1. Tool Plugin — Image Generator

A tool plugin that registers two Agent-callable tools for image generation and editing.

### plugin.json

```json
{
  "id": "gpt-image2-tool",
  "name": "GPT Image 2 Tool",
  "version": "1.1.1",
  "type": "tool",
  "description": "Generate and edit images using OpenAI GPT Image 2 model",
  "author": "Your Name",
  "entry": { "backend": "gpt_image2.py" },
  "dependencies": ["httpx>=0.24.0"],
  "qwenpaw_version": { "min": "1.1.1", "max": "2.1.0" },
  "meta": {
    "tools": [
      {
        "name": "generate_image_gpt",
        "description": "Generate high-quality images from text prompts",
        "icon": "🎨",
        "requires_config": true,
        "config_fields": [
          {
            "name": "api_key",
            "label": "OpenAI API Key",
            "type": "password",
            "required": true,
            "placeholder": "sk-..."
          },
          {
            "name": "endpoint",
            "label": "API Endpoint",
            "type": "text",
            "required": false,
            "default": "https://api.openai.com/v1"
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
      },
      {
        "name": "edit_image_gpt",
        "description": "Edit images using reference images",
        "icon": "✏️",
        "requires_config": true,
        "config_fields": [
          {
            "name": "api_key",
            "label": "OpenAI API Key",
            "type": "password",
            "required": true
          }
        ]
      }
    ]
  }
}
```

### gpt_image2.py

```python
import logging
import httpx
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger("qwenpaw.plugin.gpt_image2")


class GPTImage2ToolPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_tool(
            tool_name="generate_image_gpt",
            tool_func=generate_image_gpt,
            description="Generate images using OpenAI GPT Image 2",
            icon="🎨",
            enabled=True,
            tool_type="network",
        )
        api.register_tool(
            tool_name="edit_image_gpt",
            tool_func=edit_image_gpt,
            description="Edit images using reference images with GPT Image 2",
            icon="✏️",
            enabled=True,
            tool_type="network",
        )


async def generate_image_gpt(
    prompt: str,
    size: str = "1024x1024",
    quality: str = "auto",
) -> dict:
    from qwenpaw.plugins import get_tool_config

    cfg = get_tool_config("generate_image_gpt")
    if not cfg:
        return {"status": "error", "message": "Tool not configured"}

    api_key = cfg.get("api_key", "")
    endpoint = cfg.get("endpoint", "https://api.openai.com/v1")
    timeout = cfg.get("timeout", 120)

    try:
        async with httpx.AsyncClient(timeout=timeout) as client:
            resp = await client.post(
                f"{endpoint}/images/generations",
                headers={"Authorization": f"Bearer {api_key}"},
                json={"model": "gpt-image-2", "prompt": prompt, "size": size, "quality": quality},
            )
            resp.raise_for_status()
            data = resp.json()
            image_url = data["data"][0]["url"]
            return {"status": "success", "url": image_url}
    except Exception as e:
        logger.error("Image generation failed: %s", e)
        return {"status": "error", "message": str(e)}


async def edit_image_gpt(
    prompt: str,
    reference_images: list,
    size: str = "1024x1024",
    quality: str = "auto",
) -> dict:
    from qwenpaw.plugins import get_tool_config

    cfg = get_tool_config("edit_image_gpt")
    if not cfg:
        return {"status": "error", "message": "Tool not configured"}

    api_key = cfg.get("api_key", "")
    endpoint = cfg.get("endpoint", "https://api.openai.com/v1")

    try:
        async with httpx.AsyncClient(timeout=120) as client:
            resp = await client.post(
                f"{endpoint}/images/edits",
                headers={"Authorization": f"Bearer {api_key}"},
                json={
                    "model": "gpt-image-2",
                    "prompt": prompt,
                    "reference_images": reference_images,
                    "size": size,
                    "quality": quality,
                },
            )
            resp.raise_for_status()
            data = resp.json()
            return {"status": "success", "url": data["data"][0]["url"]}
    except Exception as e:
        logger.error("Image edit failed: %s", e)
        return {"status": "error", "message": str(e)}


plugin = GPTImage2ToolPlugin()
```

---

## 2. App Plugin — Kanban Board

A full app plugin with PawApp backend, REST API, SSE streaming, and React frontend.

### plugin.json

```json
{
  "id": "agent-kanban",
  "name": "Agent Kanban",
  "version": "0.1.1",
  "type": "app",
  "description": "Task management with Agent-powered issue resolution",
  "license": "MIT",
  "entry": {
    "backend": "plugin.py",
    "frontend": "ui/index.js"
  },
  "qwenpaw_version": { "min": "2.0.1" },
  "min_version": "2.0.1",
  "menu": {
    "label": "Agent Kanban",
    "icon": "📋",
    "description": "Task management with Agent-powered issue resolution",
    "location": "primary.settings"
  },
  "permissions": [
    "workspace.read",
    "workspace.write"
  ],
  "meta": {
    "pawapp": {
      "icon": "📋",
      "category": "productivity",
      "entry_page": "/apps/agent-kanban",
      "launch_scope": "page"
    }
  }
}
```

### plugin.py

```python
import asyncio
import json
import logging
from typing import Optional
from fastapi import APIRouter, Depends, HTTPException
from pydantic import BaseModel
from qwenpaw.pawapp import PawApp, get_ctx

logger = logging.getLogger("qwenpaw.plugin.agent_kanban")

app = PawApp(name="Agent Kanban", app_id="agent-kanban")
router = APIRouter()


class IssueCreate(BaseModel):
    title: str
    description: str = ""
    priority: str = "medium"


class IssueUpdate(BaseModel):
    title: Optional[str] = None
    status: Optional[str] = None
    priority: Optional[str] = None


# --- REST Endpoints ---

@router.get("/issues")
async def list_issues(ctx=Depends(get_ctx)):
    issues = await ctx.storage.get("issues")
    return issues or []


@router.post("/issues")
async def create_issue(body: IssueCreate, ctx=Depends(get_ctx)):
    issues = await ctx.storage.get("issues") or []
    issue = {
        "id": len(issues) + 1,
        "title": body.title,
        "description": body.description,
        "priority": body.priority,
        "status": "open",
        "result": None,
    }
    issues.append(issue)
    await ctx.storage.set("issues", issues)
    return issue


@router.patch("/issues/{issue_id}")
async def update_issue(issue_id: int, body: IssueUpdate, ctx=Depends(get_ctx)):
    issues = await ctx.storage.get("issues") or []
    for issue in issues:
        if issue["id"] == issue_id:
            if body.title is not None:
                issue["title"] = body.title
            if body.status is not None:
                issue["status"] = body.status
            if body.priority is not None:
                issue["priority"] = body.priority
            await ctx.storage.set("issues", issues)
            return issue
    raise HTTPException(404, "Issue not found")


@router.post("/issues/{issue_id}/run")
async def run_issue(issue_id: int, ctx=Depends(get_ctx)):
    issues = await ctx.storage.get("issues") or []
    target = None
    for issue in issues:
        if issue["id"] == issue_id:
            target = issue
            break
    if not target:
        raise HTTPException(404, "Issue not found")

    target["status"] = "running"
    await ctx.storage.set("issues", issues)

    # Ask the Agent to resolve the issue
    reply = await ctx.chat(
        f"Please help resolve this issue: {target['title']}. {target['description']}",
        session_id=f"kanban-{issue_id}",
    )

    target["status"] = "done"
    target["result"] = reply.content if hasattr(reply, "content") else str(reply)
    await ctx.storage.set("issues", issues)

    await ctx.toast(f"Issue #{issue_id} resolved", kind="success")
    return target


@router.get("/issues/{issue_id}/stream")
async def stream_issue(issue_id: int, ctx=Depends(get_ctx)):
    from fastapi.responses import StreamingResponse

    async def event_stream():
        issues = await ctx.storage.get("issues") or []
        target = next((i for i in issues if i["id"] == issue_id), None)
        if not target:
            yield f"data: {json.dumps({'error': 'not found'})}\n\n"
            return

        async for event in ctx.chat_stream(
            f"Resolve: {target['title']}. {target['description']}",
            session_id=f"kanban-{issue_id}",
        ):
            yield f"data: {json.dumps(event)}\n\n"

        yield f"data: {json.dumps({'done': True})}\n\n"

    return StreamingResponse(event_stream(), media_type="text/event-stream")


@router.delete("/issues/{issue_id}")
async def delete_issue(issue_id: int, ctx=Depends(get_ctx)):
    issues = await ctx.storage.get("issues") or []
    issues = [i for i in issues if i["id"] != issue_id]
    await ctx.storage.set("issues", issues)
    return {"ok": True}


app.include_router(router)


@app.on_launch
async def on_launch():
    logger.info("Agent Kanban session launched")


@app.on_terminate
async def on_terminate():
    logger.info("Agent Kanban session terminated")


plugin = app
```

### ui/index.js (Frontend)

```javascript
(function() {
  const pluginId = "agent-kanban";
  const QwenPaw = window.QwenPaw;
  const host = QwenPaw.host;
  const React = host.React;
  const { Card, Button, Tag, Space, List, Typography, Input, Select } = host.antd;
  const { Title, Text } = Typography;
  const { TextArea } = Input;

  if (!QwenPaw || !React) return;

  // One probe decides whether this host already prepends /api (see references/frontend.md).
  const API_PREFIX = (() => {
    try {
      return /\/api\/__probe__\/x$/.test(String(host.getApiUrl("/__probe__/x") || "")) ? "" : "/api";
    } catch (e) { return "/api"; }
  })();
  const api = (path, opts = {}) => fetch(host.getApiUrl(API_PREFIX + path), {
    headers: { "Content-Type": "application/json" },
    ...opts,
  });

  const STATUS_COLORS = { open: "blue", running: "orange", done: "green" };
  const PRIORITY_COLORS = { low: "default", medium: "blue", high: "red" };

  function KanbanBoard() {
    const [issues, setIssues] = React.useState([]);
    const [loading, setLoading] = React.useState(false);
    const [newTitle, setNewTitle] = React.useState("");
    const [newDesc, setNewDesc] = React.useState("");

    const fetchIssues = async () => {
      setLoading(true);
      try {
        const res = await api("/agent-kanban/issues");
        if (!res.ok) throw new Error("HTTP " + res.status);
        setIssues(await res.json());
      } finally {
        setLoading(false);
      }
    };

    const createIssue = async () => {
      if (!newTitle.trim()) return;
      await api("/agent-kanban/issues", {
        method: "POST",
        body: JSON.stringify({ title: newTitle, description: newDesc }),
      });
      setNewTitle("");
      setNewDesc("");
      fetchIssues();
    };

    const runIssue = async (id) => {
      await api(`/agent-kanban/issues/${id}/run`, { method: "POST" });
      fetchIssues();
    };

    React.useEffect(() => { fetchIssues(); }, []);

    return React.createElement(Card, { style: { margin: 24 } },
      React.createElement(Title, { level: 3 }, "Agent Kanban"),

      React.createElement(Space, { style: { marginBottom: 16 }, direction: "vertical" },
        React.createElement(Input, {
          placeholder: "Issue title",
          value: newTitle,
          onChange: (e) => setNewTitle(e.target.value),
        }),
        React.createElement(TextArea, {
          placeholder: "Description",
          value: newDesc,
          onChange: (e) => setNewDesc(e.target.value),
          rows: 2,
        }),
        React.createElement(Button, { type: "primary", onClick: createIssue }, "Add Issue"),
      ),

      React.createElement(List, {
        loading,
        dataSource: issues,
        renderItem: (issue) => React.createElement(List.Item, {
          actions: [
            issue.status === "open"
              ? React.createElement(Button, {
                  type: "primary",
                  size: "small",
                  onClick: () => runIssue(issue.id),
                }, "Run Agent")
              : null,
          ].filter(Boolean),
        },
          React.createElement(List.Item.Meta, {
            title: React.createElement(Space, null,
              React.createElement("span", null, issue.title),
              React.createElement(Tag, { color: STATUS_COLORS[issue.status] }, issue.status),
              React.createElement(Tag, { color: PRIORITY_COLORS[issue.priority] }, issue.priority),
            ),
            description: issue.result
              ? React.createElement("pre", { style: { fontSize: 12 } }, issue.result)
              : issue.description,
          }),
        ),
      }),
    );
  }

  QwenPaw.registerRoutes(pluginId, [{
    path: "/apps/agent-kanban",
    component: KanbanBoard,
    label: "Kanban",
    icon: "📋",
  }]);
})();
```

---

## 3. Hook Plugin — Startup Initializer

Minimal plugin that runs code on startup and shutdown only.

### plugin.json

```json
{
  "id": "my-init-hook",
  "name": "My Initializer",
  "version": "1.0.0",
  "type": "hook",
  "description": "Initializes resources on startup",
  "entry": { "backend": "main.py" },
  "qwenpaw_version": { "min": "2.0.0" }
}
```

### main.py

```python
import logging
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger("qwenpaw.plugin.my_init")


class InitPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_startup_hook("my_init_startup", self._startup, priority=90)
        api.register_shutdown_hook("my_init_shutdown", self._shutdown, priority=110)

    async def _startup(self) -> None:
        logger.info("Initializing resources...")
        # Load caches, warm connections, etc.

    async def _shutdown(self) -> None:
        logger.info("Cleaning up resources...")
        # Flush buffers, close connections, etc.


plugin = InitPlugin()
```

---

## 4. Command Plugin — Slash Commands

### plugin.json

```json
{
  "id": "my-commands",
  "name": "My Commands",
  "version": "1.0.0",
  "type": "command",
  "description": "Custom slash commands",
  "entry": { "backend": "main.py" },
  "qwenpaw_version": { "min": "2.0.0" }
}
```

### main.py

```python
import logging
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger("qwenpaw.plugin.my_commands")


class CommandPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_slash_command(
            name="summary",
            handler=self._handle_summary,
            help_text="Generate a summary of the current conversation",
            aliases=["sum", "tldr"],
        )

        api.register_slash_command(
            name="reset",
            handler=self._handle_reset,
            help_text="Reset the current session",
        )

    async def _handle_summary(self, ctx, args):
        # ctx is the agent context, args is the command arguments string
        logger.info("Generating summary with args: %s", args)
        # Return a Msg object or None
        return None

    async def _handle_reset(self, ctx, args):
        logger.info("Resetting session")
        return None


plugin = CommandPlugin()
```

---

## 5. Provider Plugin — Custom LLM Endpoint

### plugin.json

```json
{
  "id": "my-llm-provider",
  "name": "My LLM Provider",
  "version": "1.0.0",
  "type": "provider",
  "description": "Custom LLM endpoint",
  "entry": { "backend": "main.py" },
  "dependencies": ["httpx>=0.24.0"],
  "qwenpaw_version": { "min": "2.0.0" },
  "meta": {
    "chat_model": true
  }
}
```

### main.py

```python
import logging
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger("qwenpaw.plugin.my_provider")


class MyProvider:
    """Custom LLM provider. Must implement the BaseProvider interface."""

    def __init__(self, config):
        self.config = config
        self.api_key = config.get("api_key", "")
        self.base_url = config.get("base_url", "https://api.example.com")

    async def chat(self, messages, **kwargs):
        import httpx
        async with httpx.AsyncClient() as client:
            resp = await client.post(
                f"{self.base_url}/chat/completions",
                headers={"Authorization": f"Bearer {self.api_key}"},
                json={"messages": messages, **kwargs},
            )
            return resp.json()


class ProviderPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_provider(
            provider_id="my-llm",
            provider_class=MyProvider,
            label="My Custom LLM",
            base_url="https://api.example.com",
        )


plugin = ProviderPlugin()
```

---

## 6. Combined PawApp with Tools + Commands + Prompt Section

Shows how a single PawApp can register multiple capability types.

### plugin.py

```python
from pathlib import Path
from qwenpaw.pawapp import PawApp, get_ctx
from fastapi import APIRouter, Depends

app = PawApp("Smart Assistant", app_id="smart-assistant")
router = APIRouter()


@router.get("/status")
async def status(ctx=Depends(get_ctx)):
    count = await ctx.storage.get("query_count") or 0
    return {"queries": count}


app.include_router(router)


@app.tool("quick_search", description="Search internal knowledge base", icon="🔍")
async def quick_search(query: str, top_k: int = 5):
    # Tool implementation
    return {"results": [], "query": query}


@app.command("stats", description="Show usage statistics")
async def stats_command(ctx, args):
    logger.info("Stats command invoked")
    return None


@app.prompt_section(
    "smart-assistant-context",
    "You are a helpful research assistant with access to internal tools.",
    after="workspace",
    priority=50,
)


@app.hook("startup", priority=90)
async def on_start():
    app.skill_provider(Path(__file__).parent.parent / "skills")


@app.on_launch
async def on_launch():
    print("Smart Assistant ready!")


plugin = app
```

---

## 7. Data-Management PawApp — Thread Safety, Atomic Writes, Agent Tools

A PawApp that manages persistent YAML/JSON data with thread safety, atomic writes,
agent tools (`tool_type="internal"`), and system prompt injection.
Based on a production companion-app plugin pattern.

### plugin.json

```json
{
  "id": "my-data-app",
  "name": "My Data App",
  "version": "1.0.0",
  "type": "app",
  "description": "Data management with Agent tools",
  "license": "MIT",
  "entry": {
    "backend": "plugin.py",
    "frontend": "ui/index.js"
  },
  "qwenpaw_version": { "min": "2.0.1" },
  "min_version": "2.0.1",
  "menu": {
    "label": "My Data App",
    "icon": "📊",
    "description": "Data management with Agent tools",
    "location": "primary.settings"
  },
  "permissions": ["workspace.read", "workspace.write"],
  "meta": {
    "pawapp": {
      "icon": "📊",
      "category": "productivity",
      "entry_page": "/apps/my-data-app",
      "launch_scope": "page"
    }
  }
}
```

### plugin.py

```python
import json
import logging
import os
import threading
from pathlib import Path

import yaml
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel, Field

from qwenpaw.pawapp import PawApp

logger = logging.getLogger(__name__)

PLUGIN_ID = "my-data-app"
_DATA_DIR = Path(os.environ.get(
    "QWENPAW_MY_DATA_APP_DATA",
    Path.home() / ".qwenpaw" / "data" / PLUGIN_ID
))

_lock = threading.Lock()

app = PawApp("My Data App", app_id=PLUGIN_ID)
router = APIRouter()


# ── Atomic I/O helpers ────────────────────────────────────────────

def _read_yaml(path: Path) -> dict:
    if not path.exists():
        return {}
    with open(path, "r", encoding="utf-8") as f:
        return yaml.safe_load(f) or {}


def _write_yaml(path: Path, data: dict) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(".yaml.tmp")
    with open(tmp, "w", encoding="utf-8") as f:
        yaml.dump(data, f, allow_unicode=True, default_flow_style=False)
    os.replace(tmp, path)


def _read_json(path: Path) -> list | dict:
    if not path.exists():
        return []
    with open(path, "r", encoding="utf-8") as f:
        return json.load(f) or []


def _write_json(path: Path, data) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(".json.tmp")
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    os.replace(tmp, path)


# ── Schemas ───────────────────────────────────────────────────────

class ItemModel(BaseModel):
    name: str
    value: str = ""
    priority: int = Field(default=5, ge=1, le=10)


# ── REST Endpoints ────────────────────────────────────────────────

@router.get("/items")
def list_items():
    with _lock:
        return _read_json(_DATA_DIR / "items.json")


@router.post("/items", response_model=ItemModel)
def create_item(item: ItemModel):
    with _lock:
        items = _read_json(_DATA_DIR / "items.json")
        entry = item.model_dump()
        items.append(entry)
        _write_json(_DATA_DIR / "items.json", items)
    return entry


@router.get("/health")
def health():
    return {"status": "ok", "data_dir": str(_DATA_DIR)}


app.include_router(router)


# ── Agent Tools (tool_type="internal") ────────────────────────────

def _text_response(text: str):
    try:
        from agentscope.service import ToolResponse
        return ToolResponse(text=text)
    except ImportError:
        return text


@app.tool(
    "my_data_get_items",
    description="Read the item list from My Data App. "
                "Call when the user asks about their items or tasks.",
    icon="📋",
    tool_type="internal",
    target_param="",
)
async def my_data_get_items():
    with _lock:
        items = _read_json(_DATA_DIR / "items.json")
    if not items:
        return _text_response("No items found.")
    lines = [f"- {it['name']}: {it['value']} (priority: {it['priority']})" for it in items]
    return _text_response("Items:\n" + "\n".join(lines))


# ── System Prompt Injection ───────────────────────────────────────

app.prompt_section(
    "my_data_context",
    "【My Data App】The user has My Data App installed. "
    "Use my_data_get_items to read the item list when relevant.",
    after="workspace",
    priority=200,
)


# ── Lifecycle ─────────────────────────────────────────────────────

@app.on_launch
async def init_data():
    _DATA_DIR.mkdir(parents=True, exist_ok=True)
    seed_src = Path(__file__).resolve().parent / "data"
    if seed_src.exists():
        import shutil
        for f in seed_src.iterdir():
            dest = _DATA_DIR / f.name
            if not dest.exists():
                dest.write_bytes(f.read_bytes())
    logger.info("My Data App loaded, data dir: %s", _DATA_DIR)


@app.hook("shutdown")
async def on_shutdown():
    logger.info("My Data App stopped")


plugin = app
```

### Key patterns demonstrated:

| Pattern | Purpose |
|---|---|
| `_DATA_DIR` outside plugin dir | Data survives plugin updates |
| `threading.Lock` on all data access | Thread safety for concurrent routes/tools |
| `os.replace(tmp, path)` | Atomic writes prevent corruption |
| `tool_type="internal"` | Agent tools that read plugin data |
| `app.prompt_section()` | Agent knows when to call the tools |
| `_text_response()` helper | agentscope ToolResponse compatibility |
| Seed data from `data/` dir | First-launch defaults |
| `@app.on_launch` for init | Create dirs, seed files on first launch |
| `@app.hook("shutdown")` | Clean lifecycle management |

---

## 8. Frontend: Custom Tool Render + Welcome Screen

Frontend-only plugin that customizes tool result rendering and the chat welcome screen.

### plugin.json

```json
{
  "id": "custom-chat-ui",
  "name": "Custom Chat UI",
  "version": "1.0.0",
  "type": "frontend",
  "description": "Custom tool rendering and welcome screen",
  "entry": { "frontend": "ui/dist/index.js" },
  "qwenpaw_version": { "min": "2.0.0" }
}
```

### ui/src/index.js

```javascript
(function() {
  const { React, antd } = window.QwenPaw.host;
  const { Card, Descriptions } = antd;
  const pluginId = "custom-chat-ui";

  // Custom tool result renderer
  window.QwenPaw.host.chat.toolRender(pluginId, "get_weather", ({ result }) => {
    const data = typeof result === "string" ? JSON.parse(result) : result;
    return React.createElement(Card,
      { title: "Weather", size: "small", style: { marginTop: 8, maxWidth: 400 } },
      React.createElement(Descriptions, { column: 1, size: "small" },
        React.createElement(Descriptions.Item, { label: "City" }, data.city),
        React.createElement(Descriptions.Item, { label: "Temp" }, data.temperature + "°C"),
        React.createElement(Descriptions.Item, { label: "Weather" }, data.weather),
      )
    );
  });

  // Custom welcome screen
  window.QwenPaw.host.chat.welcome.set(pluginId, {
    greeting: (locale) =>
      locale.startsWith("zh") ? "你好！我是定制版助手" : "Hello! Custom assistant",
    description: "A customized chat assistant",
    prompts: [
      { label: "Analyze Code", value: "Help me analyze this code" },
      { label: "Unit Tests", value: "Write a unit test" },
      { label: "Optimize", value: "Optimize this logic" },
    ],
  });
})();
```

---

## 9. General Plugin: FastAPI HTTP Endpoints

Expose REST API endpoints under `/api`. Routes mount at `/api` + your prefix.

### plugin.json

```json
{
  "id": "pet-api-plugin",
  "name": "Pet API Plugin",
  "version": "1.0.0",
  "type": "general",
  "description": "Expose a small REST API under /api/pets",
  "entry": { "backend": "plugin.py" },
  "dependencies": [],
  "qwenpaw_version": { "min": "1.1.5", "max": "2.1.0" }
}
```

### plugin.py

```python
import logging
from typing import List
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger(__name__)


class Pet(BaseModel):
    id: int
    name: str
    species: str


class PetCreate(BaseModel):
    name: str
    species: str


_PETS: List[Pet] = [
    Pet(id=1, name="Mochi", species="cat"),
    Pet(id=2, name="Bao", species="dog"),
]


def build_router() -> APIRouter:
    router = APIRouter()

    @router.get("", response_model=List[Pet])
    def list_pets() -> List[Pet]:
        return list(_PETS)

    @router.get("/{pet_id}", response_model=Pet)
    def get_pet(pet_id: int) -> Pet:
        for pet in _PETS:
            if pet.id == pet_id:
                return pet
        raise HTTPException(status_code=404, detail="Pet not found")

    @router.post("", response_model=Pet, status_code=201)
    def create_pet(payload: PetCreate) -> Pet:
        new_id = (max((p.id for p in _PETS), default=0)) + 1
        pet = Pet(id=new_id, name=payload.name, species=payload.species)
        _PETS.append(pet)
        return pet

    return router


class PetApiPlugin:
    def register(self, api: PluginApi):
        api.register_http_router(
            build_router(),
            prefix="/pets",
            tags=["pets"],
        )
        logger.info("Pet API registered at /api/pets")


plugin = PetApiPlugin()
```

**Key points:**
- `prefix` must start with `/` and be semantic (e.g. `/pets`). Full path = `/api` + prefix.
- Each prefix can only be used by one plugin; duplicates raise `ValueError`.
- `tags` is optional; defaults to `plugin:<plugin-id>` in OpenAPI.
- Routes auto-unmount on plugin disable/uninstall.
- Routes appear in `/openapi.json` and `/docs`.

---

## 10. General Plugin: Tracing Middleware (on_acting)

Logs tool call name, input, and execution duration when `QWENPAW_TRACE` env var is set.

### plugin.json

```json
{
  "id": "middleware-demo-tracing",
  "name": "Tracing Middleware Demo",
  "version": "1.0.0",
  "description": "Logs tool calls with execution timing",
  "type": "general",
  "entry": { "backend": "tracing_plugin.py" },
  "dependencies": [],
  "qwenpaw_version": { "min": "1.0.0", "max": "2.1.0" }
}
```

### tracing_plugin.py

```python
import os
import time
from pathlib import Path
from typing import Any, AsyncGenerator, Callable

from agentscope.middleware import MiddlewareBase
from qwenpaw.plugins.api import PluginApi


class TracingMiddleware(MiddlewareBase):
    """Logs tool call name, input, and execution duration."""

    def __init__(self, trace_file: Path) -> None:
        self._trace_file = trace_file
        self._trace_file.parent.mkdir(parents=True, exist_ok=True)

    async def on_acting(
        self, agent: Any, input_kwargs: dict[str, Any],
        next_handler: Callable[..., AsyncGenerator[Any, None]],
    ) -> AsyncGenerator[Any, None]:
        tool_call = input_kwargs["tool_call"]
        tool_name = getattr(tool_call, "name", str(tool_call))
        tool_input = getattr(tool_call, "input", "")

        start = time.perf_counter()
        try:
            async for item in next_handler():
                yield item
        finally:
            elapsed_ms = (time.perf_counter() - start) * 1000
            line = f"[{time.strftime('%H:%M:%S')}] {tool_name}({tool_input[:100]}) — {elapsed_ms:.1f}ms\n"
            with open(self._trace_file, "a", encoding="utf-8") as f:
                f.write(line)


def _tracing_factory(ctx: Any, agent_config: Any) -> TracingMiddleware | None:
    """Create TracingMiddleware only when QWENPAW_TRACE is set."""
    if not os.environ.get("QWENPAW_TRACE"):
        return None
    workspace_dir = getattr(ctx, "workspace_dir", None)
    if workspace_dir is None:
        return None
    trace_file = Path(workspace_dir) / ".qwenpaw" / "trace.log"
    return TracingMiddleware(trace_file=trace_file)


class TracingPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_middleware(_tracing_factory, priority=50)


plugin = TracingPlugin()
```

**Key points:**
- **Conditional activation**: factory returns `None` when env var is unset
- **`priority=50`**: higher than default (lower = outermost), wraps other middleware
- **`on_acting` hook**: measures tool call execution time

---

## 11. General Plugin: Thinking Log Middleware (on_reasoning)

Captures and prints model reasoning stream (thinking chain) in real time.

### plugin.json

```json
{
  "id": "middleware-demo-thinking-log",
  "name": "Thinking Log Middleware Demo",
  "version": "1.0.0",
  "description": "Prints model reasoning steps to stdout",
  "type": "general",
  "entry": { "backend": "thinking_log_plugin.py" },
  "dependencies": [],
  "qwenpaw_version": { "min": "1.0.0", "max": "2.1.0" }
}
```

### thinking_log_plugin.py

```python
import sys
from typing import Any, AsyncGenerator, Callable

from agentscope.middleware import MiddlewareBase
from agentscope.event import ThinkingBlockDeltaEvent, TextBlockDeltaEvent
from qwenpaw.plugins.api import PluginApi


class ThinkingLogMiddleware(MiddlewareBase):
    """Prints reasoning stream events to stdout."""

    async def on_reasoning(
        self, agent: Any, input_kwargs: dict[str, Any],
        next_handler: Callable[..., AsyncGenerator[Any, None]],
    ) -> AsyncGenerator[Any, None]:
        async for item in next_handler():
            if isinstance(item, ThinkingBlockDeltaEvent):
                print(f"[THINKING] {item.delta}", end="", file=sys.stdout, flush=True)
            elif isinstance(item, TextBlockDeltaEvent):
                print(f"[TEXT] {item.delta}", end="", file=sys.stdout, flush=True)
            yield item


def _thinking_log_factory(ctx: Any, agent_config: Any) -> ThinkingLogMiddleware:
    """Always create the middleware (unconditional activation)."""
    return ThinkingLogMiddleware()


class ThinkingLogPlugin:
    def register(self, api: PluginApi) -> None:
        api.register_middleware(_thinking_log_factory, priority=80)


plugin = ThinkingLogPlugin()
```

**Key points:**
- **Unconditional activation**: factory always returns an instance
- **`on_reasoning` hook**: captures streaming events during model reasoning
- **`ThinkingBlockDeltaEvent`**: thinking chain tokens
- **`TextBlockDeltaEvent`**: text response tokens
- Real-time printing while yielding to downstream (non-blocking)

---

## 12. Channel Plugin: Custom Messaging Platform

Add a new messaging channel to QwenPaw with webhook support.

### plugin.json

```json
{
  "id": "sample-channel",
  "name": "Sample Channel",
  "version": "1.0.0",
  "type": "channel",
  "description": "Sample messaging channel integration",
  "entry": { "backend": "plugin.py" },
  "dependencies": ["sample-sdk>=1.0.0"],
  "qwenpaw_version": { "min": "1.1.5", "max": "2.1.0" }
}
```

### channel.py

```python
import logging
from pathlib import Path
from typing import Optional

from qwenpaw.app.channels.base import BaseChannel, OnReplySent, ProcessHandler
from qwenpaw.app.channels.renderer import ChannelDisplayConfig

logger = logging.getLogger(__name__)


class SampleChannel(BaseChannel):
    channel = "sample"  # Unique key, must match config key

    def __init__(self, process, enabled=True, bot_token="",
                 signing_secret="", bot_prefix="",
                 on_reply_sent=None, display_config=None, **kwargs):
        super().__init__(process, on_reply_sent=on_reply_sent, display_config=display_config)
        self.enabled = enabled
        self.bot_prefix = bot_prefix
        self.bot_token = bot_token
        self.signing_secret = signing_secret

    @classmethod
    def from_config(cls, process, config, on_reply_sent=None,
                    display_config=None, workspace_dir=None):
        # config is SimpleNamespace, NOT dict
        return cls(
            process=process,
            enabled=getattr(config, "enabled", False),
            bot_token=getattr(config, "bot_token", ""),
            signing_secret=getattr(config, "signing_secret", ""),
            bot_prefix=getattr(config, "bot_prefix", ""),
            on_reply_sent=on_reply_sent,
            display_config=display_config or ChannelDisplayConfig.from_config(config),
        )

    async def start(self):
        logger.info("Sample channel starting (token=%s...)", self.bot_token[:8])

    async def stop(self):
        logger.info("Sample channel stopping")

    async def send(self, to_handle: str, text: str, meta=None):
        logger.info("Sending to sample %s: %s", to_handle, text[:50])
```

### plugin.py

```python
import logging
from fastapi import APIRouter
from qwenpaw.plugins.api import PluginApi

logger = logging.getLogger(__name__)


class SampleChannelPlugin:
    def register(self, api: PluginApi):
        from .channel import SampleChannel

        api.register_channel(
            channel_class=SampleChannel,
            label="Sample",
            description="Sample messaging channel integration",
            icon="https://example.com/sample-icon.png",
            doc_url={
                "zh": "https://example.com/docs?lang=zh",
                "en": "https://example.com/docs?lang=en",
            },
            config_fields=[
                {
                    "name": "bot_token",
                    "label": "Bot Token",
                    "type": "password",
                    "required": True,
                    "placeholder": "your-bot-token-here",
                    "help": "Bot access token",
                },
                {
                    "name": "signing_secret",
                    "label": "Signing Secret",
                    "type": "password",
                    "required": True,
                    "help": "Signing secret for request verification",
                },
                {
                    "name": "streaming_enabled",
                    "label": {"zh-CN": "流式输出", "en-US": "Streaming Output"},
                    "type": "switch",
                    "required": False,
                    "default": False,
                },
            ],
        )

        # Optional: webhook endpoint
        router = APIRouter()

        @router.post("/events")
        async def sample_events(request):
            body = await request.json()
            return {"ok": True}

        api.register_http_router(router, prefix="/sample", tags=["sample"])
        logger.info("Sample channel registered")


plugin = SampleChannelPlugin()
```

**Key points:**
- `channel_class` must subclass `BaseChannel` with `channel` class attribute
- `from_config` receives `config` as `types.SimpleNamespace` — use `getattr()`
- `config_fields` types: `text`, `password`, `number`, `switch`, `select`
- Field `label`/`help`/`placeholder` support i18n dicts (short codes `zh`/`en` work)
- Can combine `register_channel` + `register_http_router` for webhook-based channels
- Plugin channels share enable/disable and access control with built-in channels
