<!-- fanxing-style:start -->
<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://fanxing724.github.io/new-make/fanxing724/projects/qwenpaw-plugin-dev/cover.light.svg">
  <img alt="Plugin Dev · 开工手册" src="https://fanxing724.github.io/new-make/fanxing724/projects/qwenpaw-plugin-dev/cover.svg" width="100%">
</picture>

**少一点从头摸索，早一点把插件做出来。**

这里维护一份供 AI 使用的 QwenPaw 插件开发手册。原版来自 QwenPaw 技能市场，本仓库在原版基础上做经宿主源码核实的事实修正，原始来源与修正记录保留在下方说明。

<sub>番星 / 星轨手记 · <a href="https://fanxing724.github.io/new-make/fanxing724/projects/style.html">风格样板</a> · <a href="https://fanxing724.github.io/">个人小站</a></sub>
<!-- fanxing-style:end -->

# qwenpaw-plugin-dev

QwenPaw 插件（扩展）开发教程 —— 一个 **Agent Skill**：装进 QwenPaw 智能体的工作区后，Agent 就能按教程从零开发、打包、安装、排障 QwenPaw 2.x 扩展。

> 注意：这是给 Agent 用的技能（skill），不是 QwenPaw 扩展（plugin）本身。

## 内容

- `SKILL.md` — 教程主体：插件类型 / 目录结构 / plugin.json / 后端（PluginApi & PawApp）/ 前端 / 打包安装 / 排障
- `references/plugin-api.md` — `PluginApi` 低层 API 参考
- `references/pawapp-sdk.md` — `PawApp` SDK 与 `PawAppContext` 参考
- `references/frontend.md` — `window.QwenPaw` 前端 Host SDK 参考
- `references/examples.md` — 12 个完整可运行示例

## 安装

```bash
# 方式一：git clone 到智能体工作区
git clone https://github.com/fanxing724/qwenpaw-plugin-dev.git <workspace>/skills/qwenpaw-plugin-dev

# 方式二：下载 Release zip，解压到 skills/ 下（得到 skills/qwenpaw-plugin-dev/SKILL.md）
```

安装后**开新会话**才会加载。验证：`qwenpaw skills test skills/qwenpaw-plugin-dev`

## 来源与修正

原版由作者发布于 QwenPaw 平台技能市场（[platform.agentscope.io](https://platform.agentscope.io/skills/01a101cd-4f9a-7e29-b44e-2499bdd2c4bd)，`@user/qwenpaw-plugin-dev` v1.2.3）。本仓库在原版基础上仅做了经 QwenPaw 2.2.2 源码核实的事实修正：

1. 插件类型 9 → **10**（补 `hub`，见 `PluginType` 枚举）
2. Memory 后端示例修正为真实契约（抽象方法 `start`/`memory_search`/`auto_memory`；旧例的 `store`/`search` 不存在）
3. 日志路径修正为 `<WORKING_DIR>/qwenpaw.log`（无 `logs/` 子目录）
4. 入口导出补充 `app` 变量回退（loader 找不到 `plugin` 时回退找 `app`）

完整 API 以宿主自带官方文档为准：`python3 -c "from qwenpaw.constant import DOCS_DIR; print(DOCS_DIR)"` 下的 `plugins.zh.md`。

## 发布

推送 `v*` tag 自动打包 zip 并创建 Release（`.github/workflows/release.yml`）。

## License

MIT © 2026 fanxing724（范安星）
