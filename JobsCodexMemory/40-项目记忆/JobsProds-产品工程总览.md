---
type: project-memory
status: active
scope: JobsProds
repository: /Users/jobs/Documents/GitHub/JobsProds
source: 用户2026-11-17明确要求维护产品工程总览、修改任何内容必须同步README及工程改名
confirmation: confirmed
created: 2026-11-17
updated: 2026-12-18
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

目录根为 `/Users/jobs/Documents/GitHub/JobsProds`，总览入口为该目录的 `README.md`，本地执行规约为 `AGENTS.md`。工程按一级产品目录计数，客户端、后端和独立子仓归入所属产品。

## 一、<span id="root-readme-sync">任何修改必须同步根总览</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户2026-11-17明确要求“但凡是修改了JobsProds目录下的内容，都要同步的更新根README.md”；状态 confirmed；适用整个目录及全部子工程；创建／更新2026-11-17。
- 新增、修改、删除、重命名或迁移任何内容，均须在同一任务中实际同步根 `README.md`。子工程文档不能替代总览，单改日期或追加过程流水不能代替实质同步。
- 核对工程数量、名称、路径、用途、版本／实施标段、当前能力与完成度及文档入口，保持相对链接有效；保留无关正文及用户已有改动。
- 用户明确要求总览体现JobsIM包含的版本；依据其当前唯一需求区分客户端版本与产品实施标段，并说明当前完成度，不沿用旧分档记忆替代项目现行需求。

## 二、<span id="projects">当前产品与命名</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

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
