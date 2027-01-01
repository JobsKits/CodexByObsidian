---
type: project-memory
status: active
scope: "Jobs Inline Ask · VS Code 桌面扩展"
repository: "/Users/jobs/Documents/GitHub/JobsProds/JobsInlineAsk"
source: "用户 2026-12-15 明确要求按行或指定名称提问、原位显示请求状态、提供双端安装脚本和 README，并告知已移入 JobsProds"
created: 2026-12-15
updated: 2026-12-29
tags:
  - codex-memory
  - project
---

# Jobs Inline Ask 编辑器行尾问答

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [当前交付](#jobs-toc-heading-2)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

> 当前总行数：23（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

记录 Jobs Inline Ask 的行尾提问、安装和交付约定。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">当前交付</span><!-- jobs-toc:heading-end -->

- 用户确认的工程要求（2026-12-15，confirmed）为在 [**Visual Studio Code**](https://code.visualstudio.com) 写行尾注释提问。双问号（全角或半角）解释整行，名称加单问号如 `//trOr？` 只问该名称。答案应能回填到注释中，并提供接入和 README 说明。
- 用户已把项目迁至 `JobsProds/JobsInlineAsk`，要求 MacOS 和 WindowsOS 均支持双击安装，问号附近应能看到请求进度。示例 `// AdaptiveTheme??` 问指定名称。之前的 outputs 交付目录和 1.0.0 单平台安装说明已被[[40-项目记忆/JobsInlineAsk-编辑器行尾问答#当前交付|当前交付]]取代（2026-12-15，confirmed，旧位置 superseded）。修改时同步[[40-项目记忆/JobsProds-产品工程总览#root-readme-sync|产品总览]]。

- <span id="inline-ask-site">独立官网</span>。用户于 2026-12-21 明确要求（confirmed，当日创建与更新）在 JobsInlineAsk 根目录维护 Three.js 官网，由用户推送代码后经 GitHub Pages 自动发布，根 README 前言保留官网地址。入口为 `官网/index.html`，本地示例演示行尾问答，提供双端安装包。本地配置按 `JobsKits/JobsInlineAsk` 的 `main` 分支编写，预期地址为 [官网](https://jobskits.github.io/JobsInlineAsk/)，实际仓库和首次上线待核。

- 2026-12-15，scoped-verified。版本 `JobsKits.jobs-inline-ask@1.0.1`，源码在 `代码/项目代码/VSCode`。双端入口位于 `部署`，当时共用 `部署/公共组件/JobsInlineAsk` 内的 VSIX 与发布清单（历史布局，superseded。2026-12-29 起按[[30-工作流决策/软件项目开发与交付规范#deployment-portable-self-contained|所有工程按系统独立交付部署脚本]]执行）。MacOS 已安装，隔离宿主实测名称提问、接受和撤销。WindowsOS 脚本在 MacOS 的 PowerShell 上隔离验证，原生双击待核。既有窗口升级后需重载，旧标记可手动「解释当前行」。
- 复用 CLI 登录，工作区授权由用户选择。按名称提问优先取工作区内定义，缺少定义时提示推测。显示请求秒数，预览后按 Tab 写入，Esc 取消。具体边界见工程资产盘点。该条只适用此插件，不作为其他工程自动发送源码的授权。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
