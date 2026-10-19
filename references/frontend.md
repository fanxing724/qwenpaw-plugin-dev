# Frontend Host SDK — `window.QwenPaw` Reference

QwenPaw frontend plugins are built ESM bundles that register with the `window.QwenPaw` global. The host provides shared React, Ant Design, routing, and API utilities.

---

## Entry Point Pattern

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

  // Define components and register routes
  function MyComponent() { /* ... */ }

  QwenPaw.registerRoutes(pluginId, [{
    path: "/apps/my-app",
    component: MyComponent,
    label: "My App",
    icon: "📊"
  }]);
})();
```

---

## Global Object: `window.QwenPaw`

### registerRoutes

Register pages into the App Center.

```javascript
QwenPaw.registerRoutes(pluginId, routes)
```

`routes` is an array of:

```javascript
{
  path: "/apps/my-app",       // route path
  component: MyComponent,     // React component
  label: "My App",            // display name
  icon: "📊",                 // icon (emoji or URL)
}
```

---

## host — Shared Dependencies & Utilities

### React & Ant Design

```javascript
const React = host.React;          // React 18
const antd = host.antd;            // Ant Design 5
const antdIcons = host.antdIcons;  // @ant-design/icons
```

**Do NOT bundle your own React or Ant Design.** Use the host-provided instances to avoid version conflicts and reduce bundle size.

### API Communication

**Backend truth:** a PawApp route is always served at `/api/{app_id}/<route>`, and a
`register_http_router(router, prefix="/x")` route at `/api/x/<route>`. The `/api`
segment is part of the URL regardless of host version.

**What is NOT stable across hosts:** whether `host.getApiUrl()` adds `/api` for you.

```javascript
// Host type A — passes the path through verbatim:
host.getApiUrl("/api/my-app/status");
// -> "http://localhost:7860/api/my-app/status"

// Host type B — prepends /api itself:
host.getApiUrl("/api/my-app/status");
// -> "http://localhost:7860/api/api/my-app/status"   <-- 404
// while this host expects:
host.getApiUrl("/my-app/status");
// -> "http://localhost:7860/api/my-app/status"
```

Hardcoding either convention works on one host family and 404s on the other, so do not
guess — probe once at bundle load and adapt:

```javascript
// Detect once whether this host already prepends /api.
var API_PREFIX = (function () {
  try {
    var probe = String(host.getApiUrl("/__probe__/x") || "");
    return /\/api\/__probe__\/x$/.test(probe) ? "" : "/api";
  } catch (e) { return "/api"; }
})();

// Every call site uses the app path WITHOUT /api:
function apiUrl(path) { return host.getApiUrl(API_PREFIX + path); }

async function apiFetch(path, opts) {
  opts = opts || {};
  var headers = opts.headers || {};
  headers["Content-Type"] = "application/json";
  var token = host.getApiToken ? host.getApiToken() : "";
  if (token) headers["Authorization"] = "Bearer " + token;
  var res = await fetch(apiUrl(path), {
    method: opts.method || "GET",
    headers: headers,
    body: opts.body ? JSON.stringify(opts.body) : undefined,
  });
  if (!res.ok) throw new Error("HTTP " + res.status);
  return res.status === 204 ? null : res.json();
}

const data = await apiFetch("/my-app/data");
```

Notes:

- Prefer `host.getApiUrl(API_PREFIX + path)` + global `fetch` over `host.fetch`.
  `host.fetch` resolves relative paths against the *page* origin, which differs when the
  plugin runs on a port other than the API, and its own `/api` handling is subject to the
  same version ambiguity.
- Wrap the probe in `try/catch`; some hosts expose `getApiUrl` only after mount.
- If you ship images/static files, those live under
  `/api/frontend_plugin/{pluginId}/files/...` — apply the same `API_PREFIX` rule.

### Theme & Locale Hooks

```javascript
const theme = host.useTheme();
// -> { isDark: boolean, theme: "light" | "dark", token: {...} }

const locale = host.useLocale();
// documented as { locale: "zh-CN" | "en-US", messages: {...} }
// but some hosts return the bare string "zh-CN"
```

Because the return shape is not uniform, normalize before comparing — a strict
`locale === "zh-CN"` or `String(locale).startsWith("zh")` check silently falls back to
English on hosts that return the documented object:

```javascript
function normalizeLocale(v) {
  var s = v && typeof v === "object" ? String(v.locale || v.language || "") : String(v || "");
  return /^zh/i.test(s.trim()) ? "zh" : "en";
}
```

Use these in React components to adapt to the host's theme and language.


---

## Navigation: `menu` & `route`

### menu.add

Add an item to the sidebar navigation.

```javascript
host.menu.add({
  key: "my-app",
  label: "My App",
  icon: "📊",
  path: "/apps/my-app",
  order: 100,
});
```

### route.add

Register a page route.

```javascript
host.route.add({
  path: "/apps/my-app",
  component: MyComponent,
  exact: true,
});
```

---

## Slot System: `slot`

Inject content into predefined UI locations.

### slot.fill

Append content to a named slot.

```javascript
host.slot.fill("chat-toolbar", {
  component: ToolbarButton,
  order: 50,
});
```

### slot.replace

Replace the entire content of a named slot.

```javascript
host.slot.replace("chat-header", {
  component: CustomHeader,
});
```

Common slot names:

| Slot | Location |
|---|---|
| `chat-toolbar` | Chat input toolbar area |
| `chat-header` | Chat header area |
| `chat-sidebar` | Chat sidebar |
| `settings-section` | Settings page |

---

## Chat Integration: `chat`

### chat.requestPayload.add

Transform outgoing chat payloads before they are sent.

```javascript
host.chat.requestPayload.add((payload) => {
  payload.extra_context = "injected data";
  return payload;
});
```

### chat.response.set

Customize assistant avatar and nickname in chat.

```javascript
host.chat.response.set({
  avatar: "/api/my-app/files/avatar.png",
  nickname: "My Assistant",
});
```

### chat.toolRender

Register a custom renderer for tool results.

```javascript
host.chat.toolRender.register("my_tool", (result) => {
  return React.createElement("div", null,
    React.createElement("pre", null, JSON.stringify(result, null, 2))
  );
});
```

### chat.welcome

Customize the chat welcome screen.

```javascript
host.chat.welcome.set(pluginId, {
  greeting: (locale) =>
    locale.startsWith("zh") ? "你好！" : "Hello!",
  description: "Custom chat assistant",
  prompts: [
    { label: "Analyze code", value: "Help me analyze this code" },
    { label: "Write tests", value: "Write unit tests for this" },
  ],
});
```

### chat.leftHeader / chat.rightHeader

Inject components into the chat header areas.

```javascript
host.chat.leftHeader(pluginId, () => {
  return React.createElement("span", null, "Left");
});

host.chat.rightHeader(pluginId, () => {
  return React.createElement("span", null, "Right");
});
```

### chat.sender

Extend the chat input area.

```javascript
host.chat.sender(pluginId, ({ onSend }) => {
  return React.createElement("button", {
    onClick: () => onSend("custom action"),
  }, "Custom");
});
```

### chat.actions

Add action buttons to chat messages.

```javascript
host.chat.actions(pluginId, (message) => {
  return [
    { key: "copy", label: "Copy", onClick: () => { /* ... */ } },
  ];
});
```

### chat.requestActions

Add actions to the request (user message) side.

```javascript
host.chat.requestActions(pluginId, (message) => {
  return [
    { key: "retry", label: "Retry", onClick: () => { /* ... */ } },
  ];
});
```

### chat.card

Register a custom card renderer for specific content types.

```javascript
host.chat.card.register("my-card-type", (data) => {
  return React.createElement("div", { className: "my-card" },
    React.createElement("h3", null, data.title),
    React.createElement("p", null, data.body)
  );
});
```

---

## Memory Backends: `memoryBackends`

Register a frontend configuration UI for custom memory backends.

```javascript
host.memoryBackends.register("my-backend", {
  configForm: (config, onChange) => {
    return React.createElement("div", null,
      React.createElement("input", {
        value: config.apiKey || "",
        onChange: (e) => onChange({ ...config, apiKey: e.target.value }),
        placeholder: "API Key",
      })
    );
  },
});
```

---

## Audit: `audit`

Access audit logging for plugin actions.

```javascript
host.audit.log({
  action: "data_export",
  detail: "Exported 42 records",
});
```

---

## File Assets

Access plugin-bundled files via the host's file serving endpoint:

```
/api/frontend_plugin/{pluginId}/files/{path}
```

For example, a logo at `ui/logo.png` in your plugin directory:

```javascript
const logoUrl = host.getApiUrl(API_PREFIX + "/frontend_plugin/my-app/files/ui/logo.png");
```

---

## iframe Embedding Pattern

For complex SPAs (Vue, standalone React apps), use iframe embedding:

```javascript
(function() {
  const pluginId = "my-app";
  const QwenPaw = window.QwenPaw;
  const host = QwenPaw.host;
  const React = host.React;

  function IframeApp() {
    const iframeRef = React.useRef(null);
    const apiUrl = host.getApiUrl();

    React.useEffect(() => {
      const iframe = iframeRef.current;
      if (!iframe) return;

      const handleMessage = (e) => {
        if (e.data && e.data.type === "route-change") {
          // Sync iframe route with host URL
        }
      };
      window.addEventListener("message", handleMessage);
      return () => window.removeEventListener("message", handleMessage);
    }, []);

    return React.createElement("iframe", {
      ref: iframeRef,
      src: `${apiUrl}/api/frontend_plugin/${pluginId}/files/ui/dist/index.html`,
      style: { width: "100%", height: "100%", border: "none" },
    });
  }

  QwenPaw.registerRoutes(pluginId, [{
    path: "/apps/my-app",
    component: IframeApp,
    label: "My App",
    icon: "📊",
  }]);
})();
```

> `host.getApiUrl()` with **no** argument returns the API base, so this hand-built
> concatenation is a second place where the `/api` convention matters. Verify the base on
> your target host; the probe in *API Communication* is the safe default.

---

## Build Configuration

### Vite (Recommended)

```javascript
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: "src/index.js",
      formats: ["es"],
      fileName: "index",
    },
    rollupOptions: {
      external: ["react", "react-dom", "antd", "@ant-design/icons"],
      output: {
        globals: {
          react: "React",
          "react-dom": "ReactDOM",
        },
      },
    },
    outDir: "ui/dist",
    cssCodeSplit: false,
  },
});
```

### Build Rules

1. Output a single ESM file to `ui/dist/index.js`
2. Externalize `react`, `react-dom` (use `host.React`)
3. Externalize `antd`, `@ant-design/icons` (use `host.antd`, `host.antdIcons`)
4. Import CSS as raw text and inject `<style>`, or set `cssCodeSplit: false`
5. Do NOT use code splitting or dynamic imports — the host loads a single file
6. Rebuild after every change: `npm run build`

---

## Complete Frontend Example

```javascript
(function() {
  const pluginId = "my-app";
  const QwenPaw = window.QwenPaw;
  const host = QwenPaw.host;
  const React = host.React;
  const { Card, Button, Space, Typography } = host.antd;
  const { Title, Text } = Typography;

  if (!QwenPaw || !React) return;

  // Host-dependent /api convention — see "API Communication".
  var API_PREFIX = (function () {
    try {
      return /\/api\/__probe__\/x$/.test(String(host.getApiUrl("/__probe__/x") || "")) ? "" : "/api";
    } catch (e) { return "/api"; }
  })();

  function Dashboard() {
    const [data, setData] = React.useState(null);
    const [loading, setLoading] = React.useState(false);
    const theme = host.useTheme();

    const fetchData = async () => {
      setLoading(true);
      try {
        const res = await fetch(host.getApiUrl(API_PREFIX + "/my-app/data"));
        if (!res.ok) throw new Error("HTTP " + res.status);
        setData(await res.json());
      } finally {
        setLoading(false);
      }
    };

    React.useEffect(() => { fetchData(); }, []);

    return React.createElement(Card, {
      style: { margin: 24 },
    },
      React.createElement(Title, { level: 3 }, "My App Dashboard"),
      React.createElement(Space, null,
        React.createElement(Button, {
          type: "primary",
          onClick: fetchData,
          loading,
        }, "Refresh"),
      ),
      data && React.createElement("pre", null, JSON.stringify(data, null, 2)),
    );
  }

  QwenPaw.registerRoutes(pluginId, [{
    path: "/apps/my-app",
    component: Dashboard,
    label: "My App",
    icon: "📊",
  }]);
})();
```
