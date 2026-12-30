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
- `references/hot-install-acceptance.md` — 热装/验证/前端硬约束/真机验收清单（两个生产级插件实战沉淀）

## 安装

**方式一（推荐）**：在 QwenPaw 平台技能市场搜索 `qwenpaw-plugin-dev` 安装（[技能页](https://platform.agentscope.io/skills/01a2bc53-d565-7328-b9c2-694d24fa965f)）。

**方式二**：命令行安装本地目录或 URL 包。

```bash
# 本地目录装进指定智能体工作区
qwenpaw skills install /path/to/qwenpaw-plugin-dev --agent-id <你的 agent id> --enable

# 或从 URL 装进共享技能池
qwenpaw skills install https://example.com/qwenpaw-plugin-dev.zip
```

**方式三**：clone 到工作区（跟随主分支，可能包含未发版改动）。

```bash
git clone https://github.com/fanxing724/qwenpaw-plugin-dev.git <workspace>/skills/qwenpaw-plugin-dev
```

安装后**开新会话**才会加载。验证：`qwenpaw skills test skills/qwenpaw-plugin-dev`

## 来源与修正

原版由作者发布于 QwenPaw 平台技能市场（[platform.agentscope.io](https://platform.agentscope.io/skills/01a101cd-4f9a-7e29-b44e-2499bdd2c4bd)，`@user/qwenpaw-plugin-dev` v1.2.3）。本仓库在原版基础上做了两类改动：

**A. 实战补充**（基于两个生产级 PawApp 插件——一个陪伴类应用与一个记忆检视应用——的真机经验）：

1. 新增「热装与验证闭环」：`--force` 免重启热装、热重载只影响新会话、新前端页面须重启、manifest 漂移（`DEPENDENCY_ORIGIN_INVALID`）免重启修法
2. 前端硬约束：宿主精简 antd 白名单（Card/Table 等白屏）、`h()` 误用、`qwenpaw-tabs-*` 类名、无构建链静态 SPA 方案、guest 浏览器验不了面板
3. 后端陷阱：`ctx.agent_id` 恒为 default 须显式传 agent_id、symlink 目录先 `resolve()`、业务拒绝回 4xx、禁止 startup 里偷建定时任务、`delete_files` 卸载守卫、runtime hook 热装累积
4. 门禁写入模式（approve→apply→备份→回滚+账本）与验收纪律（内容级断言、sha256 指纹证只读、打包 md5 逐文件比对）
5. 排障表新增 10 行实战症状；详见 `references/hot-install-acceptance.md`
6. 对照官方插件 QwenPaw Creator v2.1.2（`/app/bundled-plugins/qwenpaw-creator`）补充第一方约定：300 秒启动预算与延迟恢复、`record.diagnostics` 可读化加载失败、`pack_requires`/`pack_exclude` 打包字段、版本构建期注入（vite define）、薄入口+内嵌 SPA、verify-package 打包自检脚本

**B. 经 QwenPaw 2.2.2 源码核实的事实修正**：

1. 插件类型 9 → **10**（补 `hub`，见 `PluginType` 枚举）
2. Memory 后端示例修正为真实契约（抽象方法 `start`/`memory_search`/`auto_memory`；旧例的 `store`/`search` 不存在）
3. 日志路径修正为 `<WORKING_DIR>/qwenpaw.log`（无 `logs/` 子目录）
4. 入口导出补充 `app` 变量回退（loader 找不到 `plugin` 时回退找 `app`）

完整 API 以宿主自带官方文档为准：`python3 -c "from qwenpaw.constant import DOCS_DIR; print(DOCS_DIR)"` 下的 `plugins.zh.md`。

## 分发

技能产物是 **zip**，两种形状别搞混：

- **平台包**：`SKILL.md` 与 `references/` 直接在 zip **根**目录 —— 上传 QwenPaw 平台技能市场用这个。
- **目录包**：外层套一层 `qwenpaw-plugin-dev/` —— 供 `qwenpaw skills install` 用；直接传平台会报「zip 包中缺少 SKILL.md」。

本仓库自身的 `v*` tag 会触发 `.github/workflows/release.yml`，一次产出上述两种包（`qwenpaw-plugin-dev-<ver>.zip` 与 `qwenpaw-plugin-dev-<ver>-platform.zip`）并挂到 GitHub Release；平台包的 README 会自动剥掉仓库专属品牌头，两个 action 均 pin 到 commit sha。此为作者维护用，与本技能教的内容无关。

## License

MIT © 2026 fanxing724（范安星）
