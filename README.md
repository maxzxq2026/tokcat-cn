# Tokcat CN — Chinese modified fork / 中文改版

> Based on / modified from [handlecusion/tokcat](https://github.com/handlecusion/tokcat), originally by **handlecusion**. This is a Tauri/Rust adaptation with Chinese localization, not an original project. The supplied README has an MIT badge but the file list has no LICENSE: restore the original MIT LICENSE and copyright notice before redistribution.

## English

A Chinese-localized macOS menu-bar monitor for AI coding token usage and estimated cost. The supplied README describes Tauri 2 with a Rust backend and React/Vite frontend, targeting **Apple Silicon, macOS 11+**. Do not confuse this variant with the Swift/macOS 13+ Tokcat snapshot.

### What it offers

- Local usage views for Claude Code, Codex, Cursor, OpenCode, Gemini, Copilot, Amp, Droid and Hermes, subject to supported logs being present.
- A 2D contribution heatmap or an interactive 3D tile graph, with per-client filters.
- Menu-bar tokens, estimated cost, totals or tokens/min, plus optional animated cat/parrot icons.
- Live trace for recent throughput, streaks, summaries, light/dark adaptation and opt-in launch at login.
- Chinese localization is identified by the brief and description; `README.zh-CN.md` is listed. Exact UI translation coverage needs maintainer confirmation.

The description also mentions DeepSeek, Qwen and “10+” tools. The supplied README does not substantiate those integrations, so this draft makes no support claim for them. Model names alone do not establish a supported client log format.

### Screenshot placeholders

Capture this fork with synthetic data; verify Chinese UI coverage before publication. The following assets are listed in the input, but their actual contents were not inspected. Paths are relative to the target repository after adopting this README.

| Placement | Capture instruction | Target path |
|---|---|---|
| After the introduction | Menu-bar tokens/cost and cat animation from this variant | `docs/screenshots/menubar-cat2.gif` |
| After features | Same sample dates in the 2D heatmap and 3D graph, filters visible | `docs/screenshots/dashboard-2d.png`, `docs/screenshots/dashboard-3d.png` |
| Before FAQ | Settings showing actual localized labels, title mode and launch-at-login | `docs/screenshots/settings.png` |

If an asset still shows upstream English UI, replace it with a verified fork capture; do not label it a Chinese UI screenshot.

### Installation and use

The supplied README points to [this variant's release page](https://github.com/maxzxq2026/tokcat-cn/releases) and names `Tokcat_<version>_aarch64.dmg`. Release availability, a concrete version, signing status and installation behavior have not been verified from this snapshot. If a matching artifact exists, follow that release's instructions and place the app in Applications. The maintainer must supply a tested version and installation steps before publication.

The supplied command `brew install --cask handlecusion/tokcat/tokcat` belongs to **upstream**, not to a verified Chinese package. Use it only if you intend to install upstream; it is not this fork's installation shortcut.

1. Open the installed Tokcat from Applications and click its menu-bar icon.
2. Complete a request in a supported client, then choose Refresh Now.
3. Toggle client filters and 2D/3D views to inspect usage.
4. Use Settings for title mode, animation and optional launch at login.

The supplied README describes Tauri update checks at launch and every 30 minutes. Confirm the fork's update feed, keys and actual release artifacts before promising working automatic updates.

### FAQ

**Does it support Intel or Windows?** This variant's supplied README targets Apple Silicon/macOS 11+. Other targets are not established by the input; icon files for other systems do not prove support.

**Is every Chinese label verified?** No. A Chinese README file is listed and the brief identifies localization, but the translation scope and runtime UI need maintainer review.

**Is cost exact?** Where logs omit cost, the Rust backend estimates from a bundled model-price table. It is a usage view, not a billing reconciliation guarantee.

**Why no data?** Only existing supported local logs can be read. Complete a request and refresh.

**Does usage leave my Mac?** The supplied README says local log processing, no account and no telemetry, with network requests for the updater manifest. This is source documentation, not an independent network audit.

### License and credit

Original author **handlecusion**; upstream https://github.com/handlecusion/tokcat. This variant is a Tauri/Rust adaptation with Chinese localization. Do not attribute upstream features to a new release without a verified diff. MIT is indicated by the README badge; metadata has no license and the supplied file list lacks LICENSE. Restore the original MIT LICENSE and copyright notice before redistribution.

## 中文

**基于原作者 handlecusion 的 [handlecusion/tokcat](https://github.com/handlecusion/tokcat) 修改，Tauri/Rust 改版并中文化，非原创。** README 有 MIT badge，但文件列表无 LICENSE，重新分发前需补回原 MIT LICENSE 与版权声明。

Tokcat CN 在 macOS 菜单栏展示 AI 编程 Token 用量与估算费用。输入描述的是 Tauri 2、Rust 后端与 React/Vite 前端，面向 **Apple Silicon、macOS 11+**，与 Swift/macOS 13+ 的 tokcat 快照不同。

### 适合怎样使用

- 把 Claude Code、Codex、Cursor、OpenCode、Gemini、Copilot、Amp、Droid、Hermes 的支持日志集中到 2D 热力图或 3D 方块图，按客户端筛选。
- 在菜单栏查看 Token、估算费用、累计值或 tokens/min，使用猫咪/鹦鹉动画提示活跃程度。
- 查看 Live trace、连续使用天数和汇总；在设置里选择标题模式、动画和可选登录启动。

中文化依据任务说明和 description，文件列表含 `README.zh-CN.md`；实际界面的翻译范围待维护者核对。description 提及 DeepSeek、Qwen、10+，但输入 README 未证实相应集成，因此不把它们写成已支持功能。

### 截图怎么放

简介后放本分支菜单栏动图 `docs/screenshots/menubar-cat2.gif`；功能后并列放同一演示日期的 `docs/screenshots/dashboard-2d.png` 与 `docs/screenshots/dashboard-3d.png`；FAQ 前放 `docs/screenshots/settings.png`，展示实际中文标签、菜单栏模式和登录启动。输入只确认路径存在，未核验图片内容。若仍是上游英文截图，请先重拍；用演示数据并去掉账号信息。

### 安装与使用

输入提供的[本分支 Releases 入口](https://github.com/maxzxq2026/tokcat-cn/releases)及文件名模式 `Tokcat_<version>_aarch64.dmg` 不代表已验证包可用、签名或安装成功。维护者需补充实际版本及测试过的安装步骤；若有匹配产物，按对应发布页说明安装至 Applications。输入 Homebrew 命令指向**上游**，不能当作中文版安装命令。

打开应用并点击菜单栏图标；在支持的客户端完成一次请求，选择 Refresh Now；切换客户端过滤器和 2D/3D 视图，在 Settings 调整显示。输入虽描述启动时和每 30 分钟的 Tauri 更新检查，本分支的更新源与产物仍需核验。

### 常见问题

**Intel、Windows 能用吗？** 输入仅支持本文 Apple Silicon/macOS 11+ 的定位，其他平台待验证，不能靠图标目录推断兼容性。

**费用为什么与账单不同？** 日志缺少费用时会用内置价格表估算，不保证与最终账单一致。

**为什么没有数据？** 先确认有支持的本地日志，再完成请求并刷新。

**中文化完整吗？隐私如何？** 翻译覆盖待维护者核对。输入 README 声明本地日志处理、无账号与遥测，更新 manifest 会联网；本文未作独立网络审计。

### 出处与许可

原作者 handlecusion，原项目 https://github.com/handlecusion/tokcat。本分支为 Tauri/Rust 改版与中文化；上游已有功能不等于本次新增。MIT badge 不替代 LICENSE 正文，需补回原 MIT LICENSE 和版权声明并保留署名。
