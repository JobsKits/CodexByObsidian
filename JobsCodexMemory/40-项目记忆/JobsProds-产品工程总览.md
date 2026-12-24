---
type: project-memory
status: active
scope: JobsProds
repository: /Users/jobs/Documents/GitHub/JobsProds
source: 用户2026-11-17明确要求维护产品工程总览、修改任何内容必须同步README及工程改名
confirmation: confirmed
created: 2026-11-17
updated: 2026-12-23
tags:
  - codex-memory
  - project
  - documentation
---

# JobsProds · 产品工程总览

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、任何修改必须同步根总览](#root-readme-sync)
- [二、当前产品与命名](#projects)
- [三、基础工程共享依赖同任务同步](#shared-dependencies-sync)
- [四、数据库归零入口与部署流程共用方法](#database-reset-lifecycle)
- [五、三套管理后台工作台](#admin-workbenches)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

> 当前总行数：46（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

目录根为 `/Users/jobs/Documents/GitHub/JobsProds`，总览入口为该目录的 `README.md`，本地执行规约为 `AGENTS.md`。工程按一级产品目录计数，客户端、后端和独立子仓归入所属产品。

## 一、<span id="root-readme-sync">任何修改必须同步根总览</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户2026-11-17明确要求“但凡是修改了JobsProds目录下的内容，都要同步的更新根README.md”；状态 confirmed；适用整个目录及全部子工程；创建／更新2026-11-17。
- 新增、修改、删除、重命名或迁移任何内容，均须在同一任务中实际同步根 `README.md`。子工程文档不能替代总览，单改日期或追加过程流水不能代替实质同步。
- 核对工程数量、名称、路径、用途、版本／实施标段、当前能力与完成度及文档入口，保持相对链接有效；保留无关正文及用户已有改动。
- 用户明确要求总览体现JobsIM包含的版本；依据其当前唯一需求区分客户端版本与产品实施标段，并说明当前完成度，不沿用旧分档记忆替代项目现行需求。

- <span id="root-readme-platforms">产品支持平台</span>。用户于 2026-12-21 明确要求（confirmed，当日创建与更新），JobsProds 下每个一级工程的根 README 前言须准确列出所支持的平台。按实际客户端、组件宿主和部署入口核对，区分已有实现、仅编译、实测及规划。

## 二、<span id="projects">当前产品与命名</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="jobsim-editions-20261223">JobsIM 分期、官网与本地提交</span>。用户于 2026-12-23 明确要求，confirmed，当日创建与更新。适用于 `/Users/jobs/Documents/GitHub/JobsProds` 下 JobsIM 同一产品和远端。基础版 `JobsIM@1` 仍在测试收尾，标准版 `JobsIM@2` 从基础版切出并开始开发。进阶版 `JobsIM@3` 待启动时从标准版切出。本机分支依次为 `main`、`standard` 和预留名 `advanced`。两期并存时父仓 12 个产品、13 个一级子模块。
- 低期修复逐级合入已启动的高期，高期独有业务不向下合并。产品官网始终唯一，各目录同步最前一期的进度，先按需求逐期展示继承、增量和验证状态。Codex 负责核对所属分支并本地提交 JobsIM 改动及对应父仓指针，推送由 Jobs 本人执行。细则见各期 `.agents/skills/jobsim-project/SKILL.md`。

- <span id="jobsprods-parent-20261222">JobsProds 父仓与 JobsKits 展示</span>。2026-12-22 用户明确调整产品集合组织方式，confirmed，当日创建与更新。`/Users/jobs/Documents/GitHub/JobsProds` 以父 Git 和子模块统一管理 12 个一级工程，保留独立仓库与版本。语言学习内的三项 Python 工具保持二级关系。既有子仓变更与父仓 gitlink 分开核对。父仓本地初始化不代表有远端、已发布或已授权推送。
- <span id="jobskits-home-20261222">JobsKits 项目首页</span>。2026-12-22 用户指定，confirmed，当日创建与更新。`/Users/jobs/Documents/GitHub/JobsKits` 对应 JobsKits/JobsKits.github.io，`官网/index.html` 和 `官网/Catalog.js` 负责 Three.js 首页与项目清单。按 JobsProds 整体展示各子项目，覆盖 JobsBaseConfig 各子仓、独立 OC 新工程与 JobsGenesis 各级工程。OC 新旧分别指向 JobsOCBaseConfigDemo 的 byPods 和 main。重点展示 SourceTree、JobsMacEnvVarConfigs、[[40-项目记忆/JobsConfigOS-环境安装管理#setup-site-20261222|新系统配置]]、JobsPythonTools.py、OS@Extension 和 JobsDocs。项目源码与官网分别链接。2026-12-22 线上实测，首页构建时通过 `--probe` 把子站可用状态写入发布包的 `Catalog.js`。子站首次上线后，按授权重新运行首页的 `deploy.yaml`，再从精选卡片验证。
- <span id="jobsgo-home-20261222">JobsGo 个人项目入口</span>。2026-12-22 用户指定，confirmed，当日创建与更新。项目 `/Users/jobs/Documents/GitHub/JobsGo` 对应 `JobsKits/JobsGo`，用作个人项目展示，参考 [[40-项目记忆/JobsProds-产品工程总览#jobskits-home-20261222|JobsKits 官网]]，同时维护仓库侧栏 About。区分仓库 README、仓库 About 和账户个人资料页。同日核实账户名为 JobsKits，个人资料页自动展示需同名公开仓库 `JobsKits/JobsKits`。

- <span id="independent-20261221">一级工程与依赖布局</span>。用户 2026-12-21 确认，状态 confirmed，取代原计数和内挂管理方式。JobsProds 下 12 个独立工程为语言学习（单机版）、JobsDeviceInfo、JobsInlineAsk、学术服务平台（陈泉羽）、啄木鸟维修平台（李林哲）、JobsIM、JobsIMKits、JobsMobileDB、JobsRelayKits、JobsRemote、JobsRemoteKits 及 JobsOCR。2026-12-21 用户修订，原 OCR 目录名与嵌套布局 superseded。JobsOCR 在 `代码/项目代码/Core/` 维护 Rust 内核，平台与语言接入层和 Core 平级。JobsRemote 将 iOS、Android、HarmonyOS、WindowsOS、MacOS、AlibabaCloudLinux、Debian、RockyLinux、Ubuntu 与 Web 分设目录，复用协作页。没有 Git 的项目由用户手动建仓。用户同日确认，`/Users/jobs/Documents/GitHub/JobsProds` 全部层级的 `项目相关报告/` 在 Finder 隐藏且由 Git 忽略，含示例、内嵌依赖和历史快照。保留本地原件，构建与分发不依赖本地报告。JobsIM 的 `代码/项目依赖/` 下放 JobsIMKits、JobsMobileDB、JobsRelayKits、JobsRemoteKits。JobsRemote 内同步 JobsRemoteKits。修改任一端时平行同步其他对应副本。基础版不启用远控，标准版再接入。接入示例覆盖 12 个工程的全部适用平台，JobsIMKits 另含 React Native 组件与独立示例，详见[[30-工作流决策/软件项目开发与交付规范#modules-20261221|示例与依赖同步]]。

- <span id="website-scores">七个项目官网的百分制评分</span>。用户于 2026-12-22 明确要求（confirmed，当日创建与更新），适用于 JobsIM、JobsIMKits、JobsMobileDB、JobsRelayKits、JobsRemote、JobsRemoteKits 和 JobsOCR。各站同时给出满分 100 的总分、各分项得分与满分、对应依据和失分原因，让读者能够逐项复算。

- <span id="jobsrelaykits-20261220">JobsRelayKits 独立网络中间件</span>。来源为用户 2026-12-20 原始需求、正式命名与首版范围选择，状态 confirmed，创建和更新于当日。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsRelayKits`。先将需求与架构写入[首版 TODO](<../../../../../JobsProds/JobsRelayKits/TODO/TODO.md>)，最后写代码。服务端采用 [**C++**](https://isocpp.org/) 和 [**Rust**](https://www.rust-lang.org/)，借鉴 [**Tailscale**](https://github.com/tailscale/tailscale) 和 [**coturn**](https://github.com/coturn/coturn)。首版同时做标准中继和私有组网，包含设备身份、虚拟地址、路由、访问策略。兼容 [**WireGuard**](https://www.wireguard.com/) 和 [**Headscale**](https://headscale.net/)。各端脚本先准备环境、下载和更新依赖，再按本机调试或服务器线上模式部署。独立交付前做回归纠错并将与 Tailscale、coturn 的三方评测及评分结论放在 JobsRelayKits 官网。JobsRemoteKits 长期负责网络质量检测、直连与中继自动选路、切网与重连、码率／分辨率／帧率调整和统一网络接入。 2026-12-20 用户要求按计划进入开发，首轮实现与实测边界见[本机回归](<../../../../../JobsProds/JobsRelayKits/项目相关报告/首轮实测/README.md>)。同日用户确认继续打磨生产能力，先做本机实测和异地验收工具。[生产准备](<../../../../../JobsProds/JobsRelayKits/项目相关报告/生产准备/README.md>)已验证独立设备离线授权、双端测试票、恢复和监测，公网、跨系统原生部署与多机验证仍待完成，之后再接入 JobsRemote。 用户于 2026-12-20 明确生产成熟度目标为 95 分以上，优先补齐能力和验收。按[首版目标](<../../../../../JobsProds/JobsRelayKits/TODO/TODO.md>)分别核对核心功能、网络可靠性、安全与权限、跨平台、性能与稳定性、独立部署与维护。官网功能评测单列，后续证据见[多节点回归](<../../../../../JobsProds/JobsRelayKits/项目相关报告/多节点回归/README.md>)及[负载与权限回归](<../../../../../JobsProds/JobsRelayKits/项目相关报告/负载与权限回归/README.md>)。
- <span id="jobsrelaykits-deployment-20261220">JobsIM 标准版 → JobsRemote → JobsRelayKits</span>。用户 2026-12-20 确认的[部署目录与成功记录](<../../../../../JobsProds/JobsRelayKits/部署/模块路径与成功记录/README.md>)，状态 confirmed，创建和更新于当日。先完成 JobsRelayKits，再开发并接入 JobsRemote，最后在 JobsIM 标准版接入 JobsRemote。基础版保持独立。JobsRemote 单独部署仅在需要中继时询问 JobsRelayKits。JobsIM 标准版接入后，本机调试、服务器线上均先问 JobsRemote，再问 JobsRelayKits 两个独立根目录。每项须回车确认复用有效记录，拖入或输入可替换该项，无可用记录时留在当前题循环。整次部署成功后才保存，路径校验或子模块成功不写。失败或取消保留上次成功记录，首次失败不建记录文件。

- <span id="jobsremote-product-kits-20261220">JobsRemote 与 JobsRemoteKits</span>。用户 2026-12-20 确认，状态 confirmed，创建和更新于当日。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsRemote`。[独立产品](<../../../../../JobsProds/JobsRemote/README.md>)面向用户，独立的 [JobsRemoteKits](<../../../../../JobsProds/JobsRemoteKits/README.md>)面向开发者。先推进此产品线，JobsIM 进入标准版再接。需求、阶段及十端清单在 [TODO](<../../../../../JobsProds/JobsRemote/TODO/TODO.md>)。参考 TailRemote 的窄接口、原生采集和浏览器观看。Rust 与 C++ 为首轮技术选型，后续按实测评估。Swift 复用 JobsByPods。先验核心回归和压测，保留组件内独立 Demo，再分别接入 JobsBaseConfig 十二个子仓及 JobsOCBaseConfigDemo@ByPods。两个官网使用 Three.js，按新手、快速判断与专业读者分层。当前七个一级产品工程，另计 JobsMobileDB 共八条产品线。

用户于 2026-12-15 告知已将[[40-项目记忆/JobsInlineAsk-编辑器行尾问答|Jobs Inline Ask]]移入本目录。一级产品工程核对为六项。根 README 将位于 JobsIM 内的 JobsMobileDB 另计为一条产品线，合计七条产品线（confirmed／scoped-verified）。

2026-11-17按根目录实际一级产品工程核对为五项：`JobsDeviceInfo/`、`JobsIM/`、`啄木鸟维修平台/`、`学术服务平台/`、`语言学习（单机版）/`。规约、报告及同一产品的内部版本不另计；后续以实际目录和根README为准，不把此次数量当固定上限。

用户明确将“啄木鸟维修平台-V3.8”改名为“啄木鸟维修平台”，包含根目录及程序相关产品名称，原名称为 superseded；当前根目录为 `/Users/jobs/Documents/GitHub/JobsProds/啄木鸟维修平台`。版本化API、数据表及依赖版本保留各自语义，改名与验证状态见该项目根的 `项目相关报告/README.md`。详细项目约束见[[40-项目记忆/啄木鸟维修平台#jobsprods-location|啄木鸟维修平台当前位置与名称]]。

## 三、<span id="shared-dependencies-sync">基础工程共享依赖同任务同步</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-25 明确要求，OC 版或 Swift 版 `JobsByPods`、Flutter 基础工程 `JobsByPubs` 发生变更时，同一任务同步 JobsProds 中所有实际使用这些依赖的地方。常用调试工程为 iOS OC 新旧、Swift UIKit、SwiftUI 与 Flutter。状态为 confirmed，创建及更新日期均为 2026-11-25。
- 具体的依赖定位、同步与验证遵循现行 `jobs-objective-c-pods/项目路径与同步映射.md#jobsprods-shared-dependencies`，由 OC、Swift、Podspec 和 Flutter 专项 Skill 进入。产品内容发生变更时继续执行本页的[根总览同步](#root-readme-sync)。

## 四、<span id="database-reset-lifecycle">数据库归零入口与部署流程共用方法</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-29 明确确认，适用于 JobsIM、啄木鸟维修平台、学术服务平台的已有部署系统。状态 confirmed，创建和更新均为 2026-11-29。
- 独立「数据库数据归零」入口继续提供。部署、反部署与独立入口调用同一方法，归零方式由 `fzf` 方向键选择，直接归零保留独立危险确认。部署在实际部署前询问，回车跳过，任意字符加回车进入归零。反部署回车进入归零，任意字符加回车跳过并保留原数据库数据。归零完成或跳过后继续既定主流程。

- <span id="repair-reset-target-binding">维修平台 PostgreSQL 归零目标绑定</span>。2026-12-12 三项目部署回归确认的工程实现，适用于 `/Users/jobs/Documents/GitHub/JobsProds/啄木鸟维修平台`。成功部署记录私有连接配置摘要，归零停机前核对回执，后端对同一份连接字节再次核验。旧回执保持正常部署与数据保留能力，归零须先通过正常部署登记。MacOS 默认反部署定位常规原点，`--lan` 定位调试原点。

## 五、<span id="admin-workbenches">三套管理后台工作台</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 用户于 2026-12-18 明确确认，创建及更新同日。适用于 `/Users/jobs/Documents/GitHub/JobsProds` 下的 JobsIM、学术服务平台、啄木鸟维修平台。三边先同步现行需求再改代码，本轮为既有业务维护。三套 Web 总控后台左侧首项为工作台，提供快捷入口、搜索与 JobsIM 服务状态。
- JobsIM 工作台按实际服务角色分卡说明与预警，区分超载、故障和正常，显示注册总数及在线／离线人数，用户于 2026-12-19 补充确认可点击注册人数进入带搜索的注册用户表。桌面侧栏底部菜单收放按钮位于账号头像上方。监控卡片和文字适当放大，鼠标悬停只放大当前卡片，移出即复原。官网只说明服务名称和职责，省略端口。
- 学术后台按订单状态画环图，点击色块跳转对应状态订单。维修后台展示待办和项目编号、名称、经办人、进度、状态及计划完成日期，提前一天和逾期预警。工单分布沿用实际状态，提供一年、半年、一季度、一月、半月和一周六档。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
