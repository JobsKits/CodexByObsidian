---
type: project-memory
status: confirmed
scope: JobsDocs IM 技术研究与自建产品需求
source: 用户于 2026-09-25 确认完整 iOS IM 研究范围，2026-10-07 确认自建 IM 方向、三阶段/主营内核、低门槛部署与 AI 主力，2026-10-08 明确独立从零新建、本人 Swift 模板与 iOS SQLite 引擎，并委托 Codex 完成工程选型与验证、强调后端正式灾备、多端同步竞品对标和架构图交付；2026-10-09要求按审计意见整改原文、回归并同步README
created: 2026-09-25
updated: 2027-01-01
tags:
  - ios
  - im
  - documentation
---

# JobsDocs IM 研究文档

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [一、项目与入口](#jobs-toc-heading-2)
- [二、已确认的范围](#jobs-toc-heading-3)
- [三、自建 IM 产品的已确认约束](#jobs-toc-heading-4)
- [四、三阶段工程与开放集成补充](#jobs-toc-heading-5)
- [五、主营消息内核与删除扩展](#jobs-toc-heading-6)
- [六、工程交付与选型原则](#jobs-toc-heading-7)
- [七、独立新工程与本人 Swift 模板](#jobs-toc-heading-8)
- [八、工程决策与验收责任委托](#jobs-toc-heading-9)
- [九、聊天数据备灾约束](#jobs-toc-heading-10)
- [十、多端同步对标与架构图交付](#jobs-toc-heading-11)
- [十一、通信方式图文与高级入口组](#jobs-toc-heading-12)
- [十二、面向非技术新人的产品首屏导航](#jobs-toc-heading-13)
- [十三、高级转账与配套账单](#jobs-toc-heading-14)
- [十四、JobsIM迁移与每份文档的同名目录](#jobs-toc-heading-15)
- [十五、README入口与独立文档审计](#jobs-toc-heading-16)
- [十六、数据库设计独立维护](#jobs-toc-heading-17)
- [十七、单一需求与基础自托管优先](#jobs-toc-heading-18)
- [十八、第一阶段编码与需求归档](#jobs-toc-heading-19)
- [十九、部署原生路线、低总体成本与手机H5](#jobsim-native-cost-h5-20261118)
- [二十、机器代码索引、物理目录与真机交付](#jobsim-codegraph-xcode-signing-20261118)
- [二十一、iOS入口、三Tab与联系人聊天交互](#jobsim-ios-ui-20261118)
- [二十二、旧 IM 弱网收发蒸馏与文档先行](#jobsim-legacy-reliability-doc-first-20261124)
- [二十三、独立 JobsIM 的 OC Demo 界面基准](#jobsim-oc-demo-ui-20261125)
- [二十四、JobsIM 三阶段需求继承与实时校核](#jobs-toc-heading-25)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

> 当前总行数：246（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

> 分别记录已确认的技术研究范围与自建产品约束；不把选型候选或尚未实施的能力写成已完成事实。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、项目与入口 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- <span id="jobsprods-location">当前产品项目位置</span>：来源：用户2026-11-17明确要求将学术服务平台、啄木鸟维修平台-V3.8、JobsIM移入新建的 `JobsProds/`；状态 confirmed；2026-11-17 创建，2026-12-24 根据用户指示更新。`/Users/jobs/Documents/GitHub/JobsProds/JobsIM/` 现在是两期的分组目录。原单仓根路径和分期平铺路径均已被取代（superseded），历史条目按[[40-项目记忆/JobsProds-产品工程总览#jobsim-editions-20261223|JobsIM 分期、官网与本地提交约定]]解析到对应工作区。研究文档的现行入口见下文。本轮整目录移动，目录设备号与inode、Git工作区状态前后一致，原有未提交改动保留；未做业务运行或构建验收。

- 仓库：`/Users/jobs/Documents/Github/JobsDocs`。
- <span id="telegram-kit-lab-20270101">TelegramKitLab 双端组件研习</span>。用户于 2027-01-01 确认（confirmed）在 GitHub 目录集中维护独立的 Swift 和 Objective-C 演示工程，选址 `/Users/jobs/Documents/GitHub/TelegramKitLab/`。从当前 Telegram iOS 源码抽取组件，沿用上游命名，便于后续逐项平行对账。每个组件配中文 README 和匹配的官网，分析结构、机制、原理并给出评价。根 README 和官网汇总所有组件。
- <span id="jobsdocs-im-learning">IM 研习入口</span>。用户于 2026-12-25 确认，状态 confirmed，2026-12-31 更新入口。唯一总册为 `/Users/jobs/Documents/GitHub/JobsDocs/IM/IM.md`。同目录的 `telegram/telegram.md` 是单独的 iOS 源码精读，`index.html` 是左上角署名「IM学习研讨」的离线 Three.js 学习页。面向懂 iOS 但缺少 IM 产品与开发经验的读者。从多个独立的产品故障入手，用口语讲现象、猜测、复现和验证，避免围绕回执丢失一个例子讲完整份手册。保留 `#cases` 按现象选题，`#intro-ack` 的回执演示可切回时序图，示例编号与 1.2 一致。 用户于 2026-12-27 确认（confirmed）将源码下载与 iOS 精读合到一个「Telegram 专题」。另在 /Users/jobs/Documents/GitHub/JobsDocs/Bazel/ 独立维护 Bazel.md、配套 index.html 与 lab/，和 IM 专题互链。从熟悉 Xcode 的开发者视角讲清采用原因、历史、实际操作和迁移成本。知名 App 案例按平台和公开资料区分，不能从公司其他团队或依赖库的使用推断主工程。
- 旧 iOS 目录内总册、四篇专题、SQL 面试手册和 Telegram 旧笔记的分散路径已被取代（superseded）。后续核对一手资料与源码后维护统一版本，不再并行保留旧稿。面试口述区分亲自做过的实验、源码证据和上线经历，不能把 AI 编写的 JobsIM 当成本人项目实战。
- 用户于 2026-12-26 确认（confirmed）Telegram 源码下载跨 Mac 和 Windows，命名为 `【MacOS】Telegram 源代码下载.command`、`【WindowsOS】Telegram 源代码下载.cmd`（同目录 `.ps1`），脚本按功能封装并有中文注释和 Mermaid 说明。位于 `IM/telegram/`，学习页和博客分发 Mac 单文件与 Windows 整包。每个所选版本只保留一份 Git 源码，依赖与开发入口在原目录准备。旧 ZIP 阅读版外加同级 -Xcode 工作树的方案已被取代（superseded）。目前菜单覆盖 iOS、Android、Android X、Desktop、原生 macOS、Web K、Web A 和 TDLib。跟随上游真实工程或导入入口，区分打开阅读和编译运行。 2026-12-27 用户确认（confirmed）两端各有配套的 Telegram API 配置向导。IM 总册、Telegram 专题、脚本 README 与网页同步说明六步。浏览器由本人登录并申请应用，终端回填两项应用凭据，仓库外保存私有 JSON。普通下载器的已有工程打开行为保留。2026-12-28 用户确认（confirmed）两个 Mac .command 各置于含后缀的同名平级目录，各有 README.md。配置向导直达 https://my.telegram.org/apps，首屏选项只提示一次。可仅保存配置，继续生成和编译前必须询问源码位置，无效反复询问，允许主动取消。编译显示进度，自动打开所选模拟器。Windows 在官方 Telegram Android 工程上体检、经确认补齐环境、编译并运行选定的模拟器，缺工程明确提示，另可导出配置给 Mac。没有官方原生鸿蒙工程时不提供鸿蒙入口。脚本目录不存放 Windows ZIP，只在离线页和博客提供下载包。记忆、文档和公共附件不放个人凭据。
- 用户于 2026-12-25 至 26 日确认（confirmed）下载默认放在脚本旁。使用 fzf，提供无 fzf 的数字选择。存在目标则先询问，回车默认覆盖，n 沿用已有源码继续工程询问。显示下载速度、处理断流并遵循[[30-工作流决策/工作流决策#development-download-routing-20261216|自动下载选路]]，境外或地区未知不额外启用代理。Mac 生成工程单独确认，n 跳过，先体检 Python。Xcode 版本不符要提示风险，回车按本机版本继续并传 --overrideXcodeVersion，保持已运行的 Xcode，首次生成只显示路径，已有工程回车打开成功返回 0。源码会迁移或更新，保留 `telegram/telegram.md#tg-files` 的文件名、相对目录、职责、搜索词及固定提交链接，不另建导读工作区。改正文、脚本或 README 后从 `IM/.web` 构建并核验单文件网页和 Windows 包，按[[40-项目记忆/JobsDocs-博客自动构建|JobsDocs 博客约定]]核对本地页面和附件。
- 2026-12-26 实测（scoped-verified）新版在脚本旁 `Telegram-iOS-latest` 检出 4334a025cfdf，核对 14 个子模块，使用 Xcode 27.3 与研读配置原地生成 `Telegram/Telegram.xcodeproj`，工程及 Scheme 校验通过。Windows 脚本在 Mac PowerShell 和本地测试仓库验证，未在 Windows 实机验证。用户同日明确要求（confirmed）在 IM.md 官网提供手动操作的 Telegram 专题。#tg-source 从官网下载地址、生成工程到模拟器和真机分步讲解，区分脚本代做项与实际验证。原工程研读签名仍缺描述文件。同一工作树用 build-input/JobsSimulator/BUILD.bazel 生成 Telegram/Telegram-Simulator.xcodeproj，只有模拟器 Debug，详见 #tg-simulator。两种编译路径（直接 Bazel 和 xcodebuild 的 Telegram Scheme）均在 iOS 27.3 启动到欢迎页，后者用 LLDB 命中 Telegram 模块 main 符号断点。#tg-device 仅为个人签名步骤。未验证登录、收发和真机。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、已确认的范围 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 用户明确要求面向完整的 iOS IM 开发开展研究，文档尽可能完备；此前“大量消息如何插入数据库”的面试问题只是其中一个方面。
- 后续维护应以完整研发体系组织内容，不把数据库入库或面试答题作为整套文档的唯一主线；保留原问题作为数据库专题案例。
- 这项约束仅适用于本套 IM 研究文档，不据此推断所有技术文档都必须扩写成百科。

## <span id="jobs-toc-heading-4" data-jobs-toc="v2">三、自建 IM 产品的已确认约束 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- <span id="jobsim-required-e2ee-20261231">JobsIM 一二期单聊与群聊强制端到端加密</span>。用户在 2026-12-31 明确要求，状态 confirmed，创建和更新 2026-12-31，范围为 /Users/jobs/Documents/GitHub/JobsProds/JobsIM/。一期和二期的 1 对 1 单聊与群聊都必须默认强制端到端加密，取消仅靠 HTTPS／WSS 传输保护的普通聊天选项，禁止失败时回落明文。官网和项目 README 同步解释加密范围、优势以及与传输加密的区别。此条记录产品要求，验收进度另查两期资产盘点。

- <span id="jobsim-exchange-evaluation-20261228">JobsIM 第三期的交易所接入选型</span>。2026-12-28 用户明确希望将来接入交易所，要求先向初学者介绍中心化交易所（CEX）和去中心化交易所（DEX），按相同条件客观比较优劣，并分别论证两条路线与 JobsIM 的对接。适用范围为 JobsIM 进阶版的候选方案及 `/Users/jobs/Documents/GitHub/JobsDocs/区块链交易所/` 教程。创建与更新同日，意向 confirmed。运营地区和技术路线尚未确定，当前仅做本机演练，未授权实盘或修改 JobsIM 产品。

- 来源与状态：2026-10-07 用户十二条明确说明，`confirmed`；只适用于自建 IM 产品，不替代第二章的既有技术研究范围。
- 文档所属仓库：`/Users/jobs/Documents/Github/JobsIM`（原第十四章根目录布局已由第十八章需求归档取代）；产品总纲为 `IM需求明细表.md`，服务/硬件/后端依赖放在 `IM后端架构表.md`；原由后端承载表字段的分工已由第十六章的独立数据库文档取代，平台/工程/端侧数据与构建放在 `IM前端架构表.md`，逐项交付台账为 `IM功能验收表.md`，输入原表为 `IM需求明细表.xlsx`。此处原“需求阶段尚无业务工程”已superseded，现按第十八章授权执行I编码。
- 产品当前及长期可预见阶段免费、全量源码公开，不希望半公开或闭源；希望掌握完整产品源码，未来商业方式保留自主决策。原“正式许可证未选定”状态由第八章的工程委托更新；OpenIM 是研究/评估对象，尚未选作底座。
- 基础（轻质）→ 标准 → 高级逐级继承，当前实施范围以[[40-项目记忆/JobsDocs-IM研究文档#十七、单一需求与基础自托管优先|第十七章]]为准；第五章的纯文本基础／高级置顶提及收藏分档已于2026-11-14被取代（superseded）；三档不是独立工程，特殊模块按需配置。旧“基础图文、标准含置顶/@/收藏”的分档已 `superseded`，由 2026-10-07 用户明确的纯文本基础及高级体验边界取代。
- 同一套产品源码，后台预设与细粒度开关决定前端开放哪些能力；普通业务选择尽量做成带默认值的配置，后端模块可插拔、按需初始化，并在关键链路预埋探针、告警和调试/重启入口。
- 采用实施期主流、稳定易用且可维护的技术，用户后续明确认可“最新服从稳定和可维护”；移动端尽量原生，iOS 本人 Swift 模板路线已确认，详见第七章。其他端具体框架、最低系统与适配由 Codex 依第八章选定并验证，不把工程建议说成用户亲自选择。服务端不信任客户端输入，各端均按高质量标准实施与验证。
- 前端提供小/标准/大三档受控字体，兼顾老年人与视力不佳人群；功能多，必须逐项记录通过、存疑、不通过等验收状态与证据，不能把 AI 生成代码视为已经通过验收。
- 只借鉴公开需求与产品优势，形成自己的设计和实现，不抄袭或盲目临摹。现阶段的模块能力与性能目标是需求约束，不是已完成代码或实测收益。

## <span id="jobs-toc-heading-5" data-jobs-toc="v2">四、三阶段工程与开放集成补充 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于 2026-10-07 在同一 IM 需求任务中明确补充，`confirmed`；适用范围为自建 IM 产品。
- 第一阶段先完成基础版，验收通过后封版；第二阶段标准版从基础基线增量继承；第三阶段高级/定制版从标准基线增量继承。明确各阶段工作目标和功能域工程标段，冻结基线与继承回归需有证据，当前尚未实施或封版。
- 基础版必须包括终端/CLI 简单收发，并覆盖 Android/iOS/鸿蒙/Web 的基础能力；CLI 可先打通链路，但不代替四图形端的完整基础验收。
- 后端按不同功能域采用微服务，服务可插拔、按需启动/停止，关键节点有探针、告警和受控重启。用户明确选用 [**Redis**](https://redis.io/)；不得再以“缓存候选/默认换用其他兼容产品”代替该决定。
- 自建邮件发送服务，用用户已绑定邮箱完成注册/验证/恢复 OTP，不获取用户外部邮箱密码。用户要求保护用户密码，文档工程方案采用加盐 Argon2id 单向哈希；不记录密码、验证码或实际秘密。
- 封禁/解封、账户墓碑/恢复只有获权管理员可操作；与用户发起的账户注销和不可恢复物理删除分开，恢复不能复活旧会话或已删除数据。通讯录好友发现/同步先由用户确认，支持撤回授权。
- 机器人提供类似 [**Telegram**](https://core.telegram.org/bots) 的开放接口，高级用户可创建/编辑机器人、接入自己的程序，支持默认功能与批量/定时/计划任务。接口合同基础阶段定义，完整机器人及调度属于标准阶段；默认功能具体方案由设计提出，用户未逐项选定。
- IM 可嵌入其他产品，支持独立 IM 微服务/服务器，通过独立业务中间件绑定宿主身份、业务资源与聊天数据；宿主与 IM 的业务代码不融合。最小接入合同属于基础阶段，后续能力增量扩展。
- <span id="jobsim-standard-remote-desktop-20261220">JobsIM 版本递进与屏幕共享、远程控制独立封装</span>。用户于 2026-12-20 明确要求，状态 confirmed，创建与更新于 2026-12-20。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。标准版在基础版上扩展，进阶版继承标准版。当前优先打磨基础版界面与用户体验，整合、封装和升级 JobsIMKits 与 JobsMobileDB。屏幕共享和远程控制均归 [II 标准版](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#standard-remote-desktop>)，共用屏幕采集、传输和显示等底层能力。组件独立于 JobsIM，与两项既有中间件并列。用户同日确认[[40-项目记忆/JobsProds-产品工程总览#jobsremote-product-kits-20261220|JobsRemote 与 JobsRemoteKits 独立开发]]，先写 TODO 后再动工的阶段已完成（旧阶段 superseded）。[原专题](<../../../../../JobsProds/JobsIM/TODO/02-远程控制/README.md>)只作标准版接入参考。等 JobsIM 成熟并开始标准版工作后再接入。基础版不混入后期组件或示例。原则上一产品版本一 GitHub 分支，本轮不打标签、不切分支。
- <span id="jobsim-native-desktop-20261218">JobsIM 原生桌面客户端</span>。来源为用户 2026-12-18 明确要求，状态 confirmed，创建与更新于 2026-12-19。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 客户端。MacOS 和 WindowsOS 各自使用原生技术独立开发，复用 JobsIM 服务协议，禁止跨平台应用实现、Web 套壳或转调 CLI。原五端的验收记录与两个原生桌面端分别维护，需求和资产盘点先同步再改代码。 用户于 2026-12-19 确认两端 Debug 登录和注册与 iOS 对齐，自动带入本次部署的 HTTPS 地址和公开 CA，Release 隔离。调试连接区标注 Debug，默认收起，允许展开。纸飞机以更小半径快速绕行，定格后才显现蓝底。两端均需找回密码、可选记住密码、点击用户名查看本机登录历史和登录后设置入口。用户同日确认两端也须像 iOS 一样支持多账号登录，已登录时可「添加其他账户」并切换，登录历史单独保留。按 iOS 资产盘点逐项对齐功能，未验项目不标作完成。
- <span id="jobsim-host-voice-20261217">JobsIMKits 宿主能力限制</span>。2026-12-17 用户明确确认，创建与更新同日。适用 /Users/jobs/Documents/GitHub/JobsProds/JobsIM。嵌入其他前端时由宿主业务决定启用哪些能力并在宿主后台配置。通话授权、限时、倒计时、提示音和断开等通用机制放在 JobsIM 与 JobsIMKits，业务订单资格、付款和换师留在宿主，见 [[40-项目记忆/学术服务小程序#academic-mentoring-20261217|陈泉羽项目]]。
- <span id="jobsim-host-chat-20261127">Web／移动端宿主聊天接入</span>。来源为 2026-11-27 用户确认的陈泉羽项目协作要求。状态 confirmed，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，创建于 2026-11-27，用户于 2026-12-14 补充确认官网和全部接入前端统一采用蓝底白色耳麦客服入口，带文字时图标在前，遵循[[30-工作流决策/软件项目开发与交付规范#jobsim-support-entry|JobsIM 客服入口]]。JobsIM 保持独立服务、数据、发布与部署，提供可复用的拖动入口、同页小窗及新页打开目标。Web／移动端传入打开方式，默认同页，选择新页时由宿主决定跳转，移动端支持宿主选 `present` 或 `push`。订单业务通过双方之间的独立接入层处理，JobsIM 提供聊天、图片和通用界面扩展。先融合两项目现行需求，再实现并验证 JobsIM 通用能力，最后接入学术服务平台。具体合同见[JobsIM 现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#host-chat-embedding>)。[[40-项目记忆/学术服务小程序#course-payment-jobsim-20261127|学术服务平台支付版本与订单协作]]

- 非付费会员策略在标准阶段交付：最大等级 N 可自定义，后台每级有能力勾选表，高等级继承低等级并可增加能力；实际开放能力由后台配置。等级界面与数据库物理建表分开，不能将运行版本、会员等级和收费套餐混同。
- 本需求文件只保留最终结果，去掉原表纠错与需求版本对照；需求表与架构表独立。架构要列服务器最低/推荐配置、外源框架确切版本，以及数据库表与字段；硬件容量仍须实施后压测，不能把设计值记作已验证性能。

## <span id="jobs-toc-heading-6" data-jobs-toc="v2">五、主营消息内核与删除扩展 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于 2026-10-07 明确要求融合进需求/架构/验收三表，`confirmed`；只适用于自建 IM 产品。本文第三章旧分档由本章取代，不修改其他 IM 研究范围。
- 主营业务始终聚焦消息传递；基础版内核仅纯文本单聊，标准版增量支持静态图/动图、音频/视频消息、文件和群聊，高级版继承标准并强化私密性和聊天体验。原有身份、运维、机器人、中间件、会员等周边仍保留，但不成为主营消息可用的必经依赖。
- 对话加密仅属高级能力的旧分期已 superseded，见[[40-项目记忆/JobsDocs-IM研究文档#jobsim-required-e2ee-20261231|JobsIM 一二期单聊与群聊强制端到端加密]]。原记录中的阅后即焚以及消息置顶、@群成员、消息收藏属于高级能力；加密模块必须独立，允许切换加解密协议。具体安全协议与协商/迁移细节由 Codex 依第八章选定并验证，不能记成已实现或已审计。
- 收讫后 n 秒删除的 n 由后台配置，不在代码中写死；触发删除必须预留回调，方便未来接入其他行为。删除生命周期与扩展接口作为基础内核设计、后续版本继承；云端副本清理与高级阅后即焚分别定义。
- 需求、架构与验收表共同维护这些边界；当前仅文档设计，代码尚未实现、三个阶段尚未验收/封版。

## <span id="jobs-toc-heading-7" data-jobs-toc="v2">六、工程交付与选型原则 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于 2026-10-07 明确要求把既有工程中低门槛部署/反部署的思路写进产品文档，并说明 AI 是主要代码实现力量，`confirmed`；适用于自建 IM 产品。
- 旧“既有代码可完全重构”的在原工程修改解释已于 2026-10-08 被用户明确取代（`superseded`）；按[[40-项目记忆/JobsDocs-IM研究文档#七、独立新工程与本人 Swift 模板|第七章]]另起 IM 工程。旧代码仍提供值得提取的经验，不把 AI 编写等同于正确或已经验收。
- 基础交付须让不懂后端或只有部分代码经验的人以低成本完成主流平台安装、运行与反部署。部署参考已按用户2026-11-14明确指示更新为陈泉羽 `/Users/jobs/Documents/Github/学术服务平台/部署` 与李林哲 `/Users/jobs/Documents/Github/啄木鸟维修平台-V3.8/部署` 的现行经验；旧 `啄木鸟维修平台/Deployment` 与 `unDeployment` 参考入口已被取代（`superseded`）。它们是待适配的参考，不是 IM 已实现或已验证的部署能力。
- 来源与状态：用户于2026-11-14要求将上述两项目部署经验蒸馏进JobsIM需求，`confirmed`；范围为 `/Users/jobs/Documents/Github/JobsIM`，创建／更新2026-11-14。部署合同收口在 `IM需求明细表.md/IM需求明细表.md` 的2.11节，涵盖平台成对入口、相对寻址与键盘选择、只读计划、机器环境与工具体检、确认后安全重开、关窗回收、用途分明的URL／离线二维码、资源原点与备份恢复，子场景挂T-44～46／ARCH-33。
- 蒸馏不照搬旧业务、端口、账号／密码、存储或机器预算；原“保留JobsIM既定容器／虚拟机路线”默认载体条款已被[[40-项目记忆/JobsDocs-IM研究文档#jobsim-native-cost-h5-20261118|原生低成本交付取向]]取代（superseded）；生产灾备门禁继续保留。工具／SDK查询官方稳定目标与能力，业务库只报告、独立回归后升级，普通部署不改源码锁；默认保留数据，进入清理流程才默认备份后清理，正式灾备资源及密钥销毁另行授权。文档校验不替代部署、原生系统、消息互通或真实恢复验收，243项仍全部未验收。
- AI 作为开发主力，架构、安全、并发、多端同步与恢复仍按高级工程标准实施并留下可重复验收证据。分标段验收后须完成集成与五端验收，不能仅以代码生成或服务启动代表基础封版。
- 客户端数据库的原未定状态已由第七章的 SQLite 确认及第八章的工程委托更新；访问框架、其他端适配与验收由 Codex 负责，不把工程选型写成用户亲自确认或已验证。

## <span id="jobs-toc-heading-8" data-jobs-toc="v2">七、独立新工程与本人 Swift 模板 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于 2026-10-08 在同一需求任务中明确说明并要求写进产品文档，`confirmed`；适用于自建 IM，不授权当前直接创建业务代码或修改模板工程。
- IM 另起一套独立工程，从零实现业务；不在原业务代码上修改、改名或覆盖。原代码只提取有价值的工程经验；后续标准/高级增量继承新 IM 的基础/标准封版基线。
- iOS 使用 Swift，以 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo` 为本人模板；新业务工程独立建立，承接自有 `JobsByPods`、`Podfile + Podfile.deps` 解耦和各类挂载脚本。自有通用框架按需复用与来源锁定，不把旧业务或无关 Demo 搬入，也不扩大第三方/生成源码修改权限。
- 安装后的行为、Xcode 工程挂载、编译后 `build` 内产物以及根 README 的说明均属于工程交付合同；安装、编译、签名/发布和设备运行分别验收，模板历史成功不能替代新 IM 集成结果。
- UI 使用 Swift 侧 JobsByPods、自有 DSL 点语法＋链式语法以及既有代码块/懒加载闭包习惯；真实框架 API 优先，代码块须与其一致。新 IM 采用本人现行 UIKit 模板，不把 SwiftUI 另设为默认主路线。
- 用户同意 iOS 本地消息引擎 SQLite；其后委托 Codex 确定访问框架、自建封装边界及其他端方案，详见第八章。用户深入意见针对熟悉的 iOS；工程选择与实际验证分别记录，不外推用户逐项亲自确认。
- 产品、前端架构、后端架构、验收四份文档独立维护并互相映射；当前仅文档设计，尚未创建、安装或编译新 IM 工程。

## <span id="jobs-toc-heading-9" data-jobs-toc="v2">八、工程决策与验收责任委托 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于 2026-10-08 针对“具体版本/最低系统、SQLite封装、默认参数、硬件与SLO实测、E2EE协议及许可证仍待锁定”明确表示这些应由 Codex 完成，用户仅熟悉 iOS；责任委托为 `confirmed`，适用于自建 IM 的工程设计与后续验收，不等同于当前授权实施新业务代码。
- Codex 负责提出并确定工程基线、平台最低系统、存储访问层、默认参数、服务器配置、容量/SLO及测试方法、安全协议与许可方案，继而完成兼容整合、部署脚本、构建、压测、安全/恢复验证及整改；用户负责产品目标和体验反馈。不把技术抉择再次交给不熟悉该领域的用户。
- 原文档基线编号已按2026-11-14单一现行需求决策停止作为需求版本维护（superseded），具体版本与官方出处维护在各专题文档，后续按稳定与可维护原则更新，不在永久记忆逐项复制易变补丁号。iOS 工程路线为系统 SQLite＋GRDB.swift standard＋自有 JobsIMStorage 薄封装，承接现行 Swift/UIKit、JobsByPods和安装/构建脚本；Android 用 Kotlin/Compose＋Room/BundledSQLiteDriver，鸿蒙用 ArkTS/ArkUI＋系统RDB，Web用React＋IndexedDB，CLI用Go＋pure-Go SQLite。
- Codex 已选择高级消息主线 MLS 1.0/OpenMLS统一 Rust 内核，以及新自有源码 Apache-2.0 基线；第三方保留各自许可，不重授旧模板/JobsDocs的权利。仅一个合格协议可以交付 E2EE 子能力，真实第二协议及切换未通过前不得启用协议切换或宣称高级全量封版；第二协议的工程责任仍归 Codex。
- 设计值、工程选定、实现完成与验收通过分开记录。当前四文档已写具体默认值与测试目标，243项保持未验收；真实依赖锁、摘要、五端构建、容量、SLO、安全及恢复证据须实际执行取得，不虚构结果。普通 Web IndexedDB 不能仅凭事务成功成为云端唯一正文清理的耐久收讫依据。

## <span id="jobs-toc-heading-10" data-jobs-toc="v2">九、聊天数据备灾约束 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08明确表示聊天数据很重要、后端架构需要备灾；该产品约束为 `confirmed`，限自建IM，当前仍为文档阶段，不表示已部署或演练。
- 强保护专项保留单主A/异地同步温备D、独立安全journal B、第三故障域不可变归档C、替代同步节点E预留和独立离线恢复集F；按2026-11-14新决策，完整拓扑不再作为基础快速搭建门禁，默认基本自托管仍需本地耐久／独立回退日志／备份／恢复拒旧，不能宣称跨站RPO0。强保护与自动HA按后续专项验证，媒体和私密模块继承其实际保护档。不同故障场景及采购预算维护在后端第十一章，不把四节点资源计成一台业务机。
- 接受成功须由主/备持久保护，缺同步副本不静默降级本机确认；单业务域已确认提交RPO0与双业务域备份恢复RPO≤5分钟分开，均须实测。完整新写目标RTO≤2小时包含资源取得/替代副本/门禁；仅当前授权路径合格时历史查询目标≤30分钟，更大容量/归档重建单列目标。
- 同步副本、历史备份、离线恢复集分别保护节点故障、误删/损坏及在线备份故障；正文/对象/配置/密钥恢复材料/源码镜像/任务与外发状态均列入资产清单。恢复先隔离旧写者并核对最新journal/删除/撤权/绝对截止，不能复活已删除数据或降低权限。writer_generation与回退时的restore_epoch分开，外发未知按原ID对账，不盲目重放。
- 四文档同步增加T-56～58与ARCH-35，现共243项均未验收；Codex负责后续恢复向导、故障演练、证据和整改。源Excel/原模板不因此修改，文档检查不替代灾备通过。

## <span id="jobs-toc-heading-11" data-jobs-toc="v2">十、多端同步对标与架构图交付 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08明确要求围绕同一中性IM后端与iOS/Android/鸿蒙/Web/CLI多前端的数据同步比较竞品、学习优点和规避弱点，并补充“架构，需要有架构图”；上述工作方向为 `confirmed`，限自建IM。
- Telegram是用户提出的主要体验对照对象，也允许比较其他产品；只借鉴公开行为和协议设计，不复制竞品代码，不据此选定Telegram后端为底座。不把资料核查或主观体验判断写成同条件性能排名；讨论中的新增体验规则仍须纳入产品行为、架构和验收合同。
- 前/后端架构交付须包含可编辑Mermaid图和阅读入口，分别表达服务/数据依赖、五端存储与分层、不同用户及同账号独立设备同步、消息接受与异地耐久、增量/完整快照、端侧事务及灾备/受控恢复；图与正文、表所有权、配置和实际实现/部署一致，既有ARCH-01/34/35承担门禁。
- 同步图明确统一逻辑后端可以多节点部署，客户端通过协议对账而非直接复制数据库；普通推送/展示不构成耐久收讫，云端已清正文不能靠服务器给新设备复原，账号登录/后端灾备不代替用户E2EE密钥恢复。当前仅补图与文档合同，243项仍未验收。

## <span id="jobs-toc-heading-12" data-jobs-toc="v2">十一、通信方式图文与高级入口组 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08明确要求把中心化／去中心化讨论落盘为图文架构说明，倾向一级分类“中心化IM／去中心化IM”，并要求回归当前对话、补术语和逻辑边界；上述阅读与审查要求为 `confirmed`，限本IM文档。
- 文档按两大类组织，再说明联邦、中继与设备互联等可组合路线；控制权、服务器数量、BaseURL、加密和蓝牙／Wi-Fi通道分别解释。用户表示附近蓝牙／Wi-Fi场景有价值，但尚未确定具体协议或五端支持，不记成基础封版或已实现；当前中心化同步／删除／管理／备灾保证不外推到独立运营者或设备互联。
- 用户明确要求**仅高级版**预埋一组同部署BaseURL，当前入口失达时依次验证其他候选，正确连通后切换并拉新刷新清单，客户端发版也可整组更新；基础／标准不启用组轮询或组刷新。该能力是中心化连接容错，不记成去中心化或已验证抗干扰效果。
- 工程合同和原编号映射维护于四份主文档，新增 `IM通信方式图解.md` 作为通俗入口，本地图片与可编辑Mermaid并存。真实服务身份、签名防回滚、原ID未知结果对账、权限与灾备门禁由Codex实现验证；具体数值与可变依赖不重复抄入永久记忆。
- 用户委托回归查漏补缺仍由Codex承担，不要求用户补后端技术判断。文档修订与图文检查不代表软件验收，现243项仍全部未验收。

## <span id="jobs-toc-heading-13" data-jobs-toc="v2">十二、面向非技术新人的产品首屏导航 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08提供“方向→功能”两级列表示例，明确要求放在需求文档最前头、让完全不懂技术的新人快速抓住重点；该阅读要求为 `confirmed`，限本IM产品文档。
- 同日补充位置与排版：用户明确纠正导航应进入“前言”之后，并用截图要求同一版本同一端的功能合并成一个列表项，用“·”串联，不重复多条“用户端”；之前放在文档标题后、前言之前的执行解释已被取代（`superseded`）。
- 产品导航放在“前言”标题之后，提炼产品全貌和基础／标准／高级功能，以两级列表展示，标明用户端、管理后台和后台服务；同端功能写在同一条，功能名称链接到本文实际标题，详细需求继续保留。首屏不讲数据库、框架和专业架构实现，不把技术架构文档作为主要功能详情入口。
- 首屏保留版本继承、场景选配、候选路线及当前未实现／未验收状态；群主／群管理员操作与平台管理员后台区分，免费会员能力策略与收费预留区分。此约束不表示产品新增能力已实现。

## <span id="jobs-toc-heading-14" data-jobs-toc="v2">十三、高级转账与配套账单 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08明确要求高级版增加转账，并表示涉及钱就必须有账单；这两项产品约束为 `confirmed`，只适用于自建IM。
- 高级资金模块明确包含转账和配套个人账单／后台对账；开启任何真实资金能力时账单不可缺席，基础／标准不启用。资金功能与免费聊天、收费订阅预留分开，聊天卡片和消息生命周期不取代资金权威记录。
- 产品规则、前后端字段／状态合同及既有验收编号同步维护；默认费用、待收款期限、取消开关和实现协议由Codex选定并在项目文档记录，不冒充用户逐项亲自选定。本人账单权限、受控退款／对账、模块关停／受限账户收尾和防灾备重复付款均须实际验证，当前仍未实现，243项保持未验收。

## <span id="jobs-toc-heading-15" data-jobs-toc="v2">十四、JobsIM迁移与每份文档的同名目录 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08确认文件夹移至 `/Users/jobs/Documents/Github/JobsIM`，并明确每个 `*.md` 用与文件全名一致的文件夹包裹，便于管理其图片引用；迁移和目录约束为 `confirmed`，限当前JobsIM文档。
- 当前文档根为 `/Users/jobs/Documents/Github/JobsIM`，五份专题包装目录直接位于根下，已按实际文件核对；旧 `/Users/jobs/Documents/Github/JobsDocs/IM需求明细表` 及迁移中间层 `/Users/jobs/Documents/Github/JobsIM/IM需求明细表` 已被取代（`superseded`）。例如主需求路径为 `IM需求明细表.md/IM需求明细表.md`；前端架构、后端架构、验收、通信方式图解同样采用含`.md`扩展名的同名目录，不只取文件名stem。原始xlsx现与主需求md同处其包装目录。
- 本地图片／SVG置于对应文档目录，通信图解保留其完整图解资源，需求使用图的本地副本；跨文档、模板与其它外部文件引用均以包装后的md位置重新计算相对路径，本文锚点保持不变。原始xlsx继续作为输入材料保留，不能因包装目录修改表格内容。

## <span id="jobs-toc-heading-16" data-jobs-toc="v2">十五、README入口与独立文档审计 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-08要求为JobsIM写README，并要求在其中开辟独立审计／审核与打分模块，重点挑出逻辑不能自洽的地方；该内容要求为 `confirmed`，限本IM文档，排除原始xlsx。
- 当前总入口实际为根 `README.md`，专题文件维持第十四章的包装形态；这是本次入口组织事实，不据此推断用户取消其它文档包装规则。README包含三版产品全貌、文档入口、实施顺序、现状及独立审计；同版同端功能仍合并一条。
- 审计需交叉覆盖需求、前后端架构、验收和通信图解，问题给原文定位、影响、整改条件及扣分依据；评分评价文档逻辑／合同完整性，不能冒充实现完成度、安全认证或实际验收。已明示的待实施／实测阶段门禁不直接扣分。
- 2026-10-08首轮只在README登记问题；用户于2026-10-09明确要求按整改意见修改原文、完成回归并同步README，此授权与闭环要求为 `confirmed`。Codex负责同步需求／字段接口／图／验收、按证据关闭问题和重新评分；文档静态回归和真实功能验收分别记录，当前243个主验收项仍未验收，不把文档检查当作业务通过。

## <span id="jobs-toc-heading-17" data-jobs-toc="v2">十六、数据库设计独立维护 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-10-18要求重新审计需求、查漏补缺并补齐数据库设计，随后明确“后端架构不应该有数据库设计的内容，需要移除，另表（文件）写”；该文档边界为 `confirmed`，适用于 `/Users/jobs/Documents/Github/JobsIM`。
- 数据库设计独立维护于 `数据库设计.md/数据库设计.md`，延续同名目录包装；原后端的数据库设计章节完整迁出，不在后端保留字段副本。后端维护服务职责、协议、数据所有权和部署运维，数据库文件维护表字段、关系约束、索引、类型、事务及迁移门禁；前端逻辑数据职责继续在前端文档，以链接关联物理合同。
- 需求、前后端、数据库、验收和根README同步引用；此前四文档职责表中“数据库字段属于后端”已 `superseded`，以本章为准。审计记录继续落根README，文档修复、局部DDL语义探针与真实业务验收分别记录，不把新增文件当作业务已实现。

- 来源与状态：用户于2026-10-18进一步明确“根据审计报告反哺需求”，`confirmed`。审计结论须落实到需求总纲的最终产品行为、原FE／BE／SEC／T条目和验收条件，并与README审计、专项台账双向引用；物理字段／DDL继续留在独立数据库文档，不能只在报告登记问题就视为需求已补全。

## <span id="jobs-toc-heading-18" data-jobs-toc="v2">十七、单一需求与基础自托管优先 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-11-14明确要求先吸收友商／竞品优势完善现有JobsIM需求，最后再写代码；SDK在核心代码形成后考虑；全局只维护一套需求，不建V1.0等平行版本或版本对照。状态confirmed，适用仓库 `/Users/jobs/Documents/Github/JobsIM`，创建／更新2026-11-14。
- 当前I基础自托管优先快速搭建并覆盖更多自有日常能力：本地账号密码／非邮件恢复、单聊群聊、文字／图动图／语音视频消息／文件、群管理、回复编辑反应转发搜索、@／置顶／收藏、静态头像、前台及本地通知、主题／十语和备份恢复。此前纯文本基础、标准才媒体群、高级才@／置顶／收藏的阶段划分已superseded；基础完整五端目标保留，可先交付范围明确的端侧试用。
- 外部业务账号／凭据／费用／资质／厂商通道及独立专项资源后排：II邮件OTP／SMTP、远程推送、RTC／TURN、地图、通讯录发现和协作自动化；III协议切换／焚毁（仅在 III 提供端到端加密的旧安排已 superseded，见[[40-项目记忆/JobsDocs-IM研究文档#jobsim-required-e2ee-20261231|JobsIM 一二期单聊与群聊强制端到端加密]]）、多入口、强保护灾备及特定业务。自托管开源数据库／缓存／编解码不是延后普通媒体／群功能的理由。SDK及宿主接入产品化列代码稳定后的II-06，不作基础门禁。
- 部署保护档独立于功能标段：基本自托管默认，强保护完整A/D/B/C/E/F及原RPO/RTO合同归III-02，启用后仍须守住。基本档的日志与restore_epoch不能随业务PITR回滚；after_receipt等不可逆功能具备相应端存储及删除事实保护后才可启用。
- 用户进一步明确基础聊天不接入支付；普通支付、IM内部资金转账／账单、数字货币钱包收付款均后续专项。普通支付按用户不具备支付牌照的约束接持牌渠道SDK／API；数字货币范围是钱包收款和付款，网络／资产／地址／手续费、签名广播确认、交易哈希与对账分别定义，不将链上钱包与内部余额混同，不推断免牌照或合规结论。
- 用户插入询问并确认IM加密协议可切换及地图定位：原E2EE／协议选择切换／旧密文可读与不降级要求保留；单次／实时位置、地图卡片、双向授权的附近发现保留在后续扩展，不作为基础依赖。
- 数据库正文与同名包装目录均改为 `JobsIM数据库设计.md/JobsIM数据库设计.md`，替代第十六章旧路径；物理模型与字段保留，跨文档与目录过滤引用同步。所有243主验收项仍未验收，文档回归不代表代码、SQL、部署或真机通过。
- 当前工程设计定位（2026-11-14全套文档回归，来源：本次用户要求查漏细化；状态：文档设计已写入，软件未验收）：主需求2.17～2.20集中定义本地账号／恢复材料、好友／陌生请求／拉黑、群资格／群主与历史、固定实例首连及TLS信任；2.15区分导出、同账户受控端侧迁移与服务端备份恢复。工程默认由Codex维护，不标为用户逐项确认；前端／后端／数据库与验收同步，头像处理按有类型来源而非伪造聊天消息，处理job与owner发布操作分离、持久原结果支持丢响应核对；账号／MFA恢复按purpose隔离，拉黑提升门禁代际并废弃旧接受交接，群及direct／bot准入绑定真实参与者代际。地址组控制缓存同样按可信连接档案隔离，基本档与强保护的实际日志／备份条件分别验收；I媒体群混合容量须另有实测。仍维护原243主验收编号及一套需求，文档检查不替代运行证据。

## <span id="jobs-toc-heading-19" data-jobs-toc="v2">十八、第一阶段编码与需求归档 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源与状态：用户于2026-11-14明确授权开始落盘代码，要求组合本人0～1软件开发、前端体验及外源UI Skills，前端尽量原生、不用跨平台，先满足I基础版；本次编码授权为confirmed。第三区域“尚未创建业务工程”和第十七章此前“先完善文档再代码”的等待状态已superseded；单一现行需求、SDK及外部渠道后置的边界继续有效。
- 用户进一步明确“JobsIM这个文件夹以前的内容，都是需求”。仓库为 /Users/jobs/Documents/GitHub/JobsIM；编码前七份文档、原始xlsx及图解整体置于 需求/，原根README承接为 需求/README.md，各专题继续使用含.md后缀的同名包装目录。主需求现为 需求/IM需求明细表.md/IM需求明细表.md，数据库为 需求/JobsIM数据库设计.md/JobsIM数据库设计.md；旧的专题直接位于仓库根路径已superseded。
- 仓库根README用于工程导航；业务工程在代码/，测试在工程外测试/，平台部署在部署/。需求文件只维护一套，不以代码切片替代完整产品合同，不建V1.0等平行需求或版本对照；逐端构建、接口联调、部署演练与全量243项验收分别记录，当前不得宣称全I完成。

- <span id="jobsim-persistent-runtime">运行数据必须放持久目录。</span>2026-11-15用户确认运行过本机 `clean` 和 Cleaner for Xcode；已读其指定的 JobsMacEnvVarConfigs `scripts/clean.command/clean.command`，确认直接清空 `~/Library/Caches` 内容且不经废纸篓。JobsIM 开发运行库／密钥／唯一备份不能存 Cache：新运行状态、实例CA与已安装工具在 `~/Library/Application Support/JobsIM`，备份另存 `~/Documents/JobsIMBackups`，缓存仅容纳可重建内容；部署入口原有持久State默认保持。重新初始化用新部署身份与CA，不冒充恢复原数据；仓库已有报告只证明其历史构建。此为项目工程约束与源码核验事实，不归因于未经审计的具体清理步骤；不修改用户清理工具，不将同机分目录视为异地灾备。

- <span id="jobsim-central-reports">JobsIM 报告集中与资产同步。</span>2026-11-15按用户确认的全局 App 盘点规范，工程 `/Users/jobs/Documents/GitHub/JobsIM` 的统一入口为 `项目相关报告/README.md`，五端表为 `项目相关报告/资产盘点/README.md`；执行证据、实现进度、统计分别归 `项目相关报告/测试/`、`实现进度/`、`项目统计/`。根 README、原需求正文、代码地图、接口契约及工具固定入口保留原位；历史报告目录用相对兼容链接保留聊天导航，工具默认直接写中央新子项，不依赖 Windows 软链接。原始 JSON／PNG／log／包及旧 SHA 不改，原导航先留存，导航修订另封校验；秘密和备份仍在工程外。每次 App 修改同任务同步入口、行为、默认值、持久化、生命周期、源码、差异与证据，不把源码／主机替身／构建通过外推为原生或全 I／243项验收。状态：confirmed／本轮迁移限定验证。

- <span id="jobsim-validation-scope">限定回归基线与未完范围。</span>2026-11-16历史限定基线（以下未接／尚无为该日冻结输入，现状以2026-11-17增量为准）：各轮依项目中央资产表、逐轮SHA与源冻结，不能累计成243验收。Android旧5774的11JVM／23原生／3真HTTPS与UI、Web旧D5的26本地／11真／16模拟认证、CLI旧15a4的55本地／13真分别保留。新正式导出Web有18注入／全工程TS／生产构建，CLI13cd有88本地／Mac构建，Android1588有16JVM及主／测试APK编译、5新增原生方法仅编译，均无本轮真API；iOS正式导出App89e／test94a1完整编译与31原S2＋10导出共41本地执行通过、123输入前后核齐，自有sim已关闭；完整UI／Files／真实API另验。iOS固定30原生／旧真接口与新sim完整UI失败分列，六family实际logout且精确核revoked/active0；公开档案源修31目标已纳新41本地，不借旧30包或未过完整UI。CLI主动改密7150有97本地／0失败／2环境跳过及Mac构建，计数器旧提示粘连少报按原raw＋99源码方法名集合独立核正、未改旧原件，未真API；CLI对象eb42的80本地／Mac构建已过，完整准备记录与global迟到围栏有本地证据，未真实批准或API。Harmony旧35host／41旧规则、双HAP／37方法仅编译；正式导出已源接、首15host限定通过，后补18目标被磁盘门禁拦下、新5Hypium仅源／42方法，本轮HAP与设备均未验，无HDC目标。后端云草稿含真实恢复，正式导出2b58限定完成全媒体／源排空／取消／恢复；对象9f3b有7纯／9真PG及构建；本人主动改密62d3有4纯／12真PG及构建，原责任密封恢复／全family撤销／原结果限流／迟到Cookie与独立epoch均有反例；后续注销普通准入门禁fee94两cmd及4纯／25PG事件（含原12、5新组、8子项）过，none才普通认证／恢复／导出，prepared管理员重置与初始交付另有复核，尚无公开注销／受限证明／取消／清理worker；这些新专项owner依赖是进程夹具，不是HTTPS／独立恢复或端落盘。完整冻结目标／连续累计ACK／保留worker、五端完整导出和主动改密、注销／普通迁移及其余I未交付，after_receipt仍false。用户于2026-11-16明确保持当前磁盘状况继续写代码：低于本轮4GiB只暂停新编译／VM／真实专项，源码继续，不擅自清理／迁移已有缓存、数据、SDK或模拟器；既成会话最窄收尾，保失败原件和秘密。新对象56443运行域尚未创建。状态scoped-verified／全I未交付，不新增或降排原需求。

2026-11-17增量（scoped-verified，适用当前`/Users/jobs/Documents/GitHub/JobsProds/JobsIM`）：完整注销申请／受限证明／等待期／取消／worker已经源码接通，旧“尚无公开注销”现状描述已superseded。追加Identity／Governance持久last_attempt_at，失败原责任保留安全围栏并让出后续批次；注销completed后，仅独立正常管理员可经真实MFA与审计重新签发短期query证明，旧密码／恢复码、取消和普通授权仍拒绝。新增3反例修前均失败，修后19项注销相关方法全部通过／0跳过，使用新独立PG与进程内生产角色RPC，未接用户实例；运行前后冻结输入一致，之后迁移并发变更另验。Web通用API两处刷新等待后核原身份，防止后继family发送旧body；群29／认证16／改密22／注销23／导出19浏览器组、TS及固定输入私有包通过，HTTP为显式夹具，不涵盖随后普通迁移新增源码。证据分别在中央`测试/后端/20261117-注销续跑公平性/README.md`和`测试/前端/Web/20261117-原身份等待围栏/README.md`，资产表与接口契约同步。当前源码明显超过2026-11-16总报表的旧“待接”，后续任务先读`实现进度/20261116-剩余能力闭环/`及当前源码，不重复开发已有模块；真实HTTPS／原生设备和完整I／243项仍分别验收。用户保持现状继续源码的约束有效，追加全包编译已因低于4GiB在启动前阻止，不清理缓存、运行库或SDK。

2026-11-17附件接续（来源：当前自有源码及中央专项原件；状态scoped-verified）：初始Web音频与Android131输入候选保留，后加耐久队列不借旧包。后端真实WebM轨道分类及stable-upload-v1固定nonce／纯结果／同体续跑／准备态清理和恢复拒旧，原182冻结输入已有8纯规则、27隔离PG及双cmd构建；角色RPC为进程内、未触用户实例。资源恢复后，Web strict IDB原件／固定原任务与原消息ID／明确恢复取消／global与completed拒旧经过三实际修前误删或复活反例、修后41项真实Chrome／IDB／WebLocks验证；global6、Outbox10、auth16、当前8MiB音频19各自通过。旧index-CCqfIXzK的冻结输入与证据保留；随后仅ReceiptContext与AccountDeletionCleanup两文件增量：原声明结果按required7／成对新增2布尔状态兼容，历史信息不授新资格；receipt-queries本机原查询按本人全scope清理并阻晚写。13收讫组、3实际IDB专项、14归属纯规则及新类型／build通过，新index-B3U1AnNU与当前82产品输入、7Public、11产物SHA核齐；本聊天未操作默认实例；随后另一JobsIM聊天已通过当前原部署入口重建Go／Web并重启原a4，原deployment与CA保留，先加密备份并解密验真；14:59交付记录显示228输入无漂移、严格CA的health／bootstrap／首页／B3 JS／CSS均200，资源逐字节匹配候选，未创建生产测试账号或消息。依据为项目中央剩余能力闭环/最终默认实例/实际原入口-严格HTTPS与产物.json，本聊天只读核对证据、未重复访问或启停。原09双tab认证失败仍未复现且未归因；新增诊断后固定5次（3无尾slash、2尾slash）各16组通过，不记成修复。Android NoBackup／AtomicFile队列、两种GC先后的独立消息floor及object冲突保原件／清理pending，已在完整145输入候选实际通过46 JVM／0失败跳过和应用c035189d／测试841c540c双APK编译；源码与成品SHA核齐，构建后两份README变化另封，其他143输入不变。该145输入候选当时98仪器方法仅编译，保留其原范围；后续同一当前9660aa38应用／7b3f14b4测试包的独立API37模拟器记录中，VoiceUploadApi4／GlobalFloor3／Queue11共18方法已实际全部通过，真实录音3方法均Assume跳过、不计通过。依据为项目中央剩余能力闭环/普通迁移两端证据/Android独立AVD-20261117-153544-d52437/最终105逐方法实际核对.json；18项含原生文件／Room及既有HTTP注入，不能将同期3项共享HTTPS回归扩大为语音完整网络或麦克风采集成功。已在既有Android原生录音README增量同步，未改Voice源或重编。语音真实麦克风／完整HTTPS、跨端与完整I／243项仍另验。原低盘／编译失败及旧成品保留，本任务未删缓存／数据、不替换默认实例。后续新源仍须重新冻结与对应成品核对，普通IDB成功不能作为qualified ACK或断电证明。



## 十九、<span id="jobsim-native-cost-h5-20261118">部署原生路线、低总体成本与手机H5</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

JobsIM交付取向：来源为用户2026-11-18在JobsIM聊天明确要求；状态confirmed；适用当前 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，创建／更新2026-11-18。

- 用户要求以尽可能低的总体付出获取可持续收益，倾向原生代码与系统能力，减少不必要中转、内存／配置／维护成本。工程不能把“原生必然更省”当实测事实；可直接编译为原生产物的源码复用与运行时中转分别判断。
- 用户明确要求部署做成李林哲现行项目的样子：六系统MacOS／Windows／Ubuntu／Debian／RockyLinux／AlibabaCloudLinux，成对双击快捷入口、Deployment／Undeployment、自述／选择、环境健康与版本、运行与网页菜单、离线二维码、原点归属、默认备份／明确清零及受保护材料保留。仅停止备份和目录改名均不足以交付。
- <span id="jobsim-macos-volume-origin-20261125">MacOS 同卷实例以卷 UUID 和 inode 验证归属</span>。来源为用户 2026-11-25 确认采用卷 UUID 与 inode，移除对历史设备编号的硬匹配。状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，创建和更新于 2026-11-25。保留用户、实例路径及资源归属校验。旧设备号变化时，持实例锁核对已绑定的部署 ID 及登记的顶层资源后迁移原点，原资源登记保留。旧反部署快照沿用原校验，清理仍按原计划。两份入口已语法检查及隔离回归，默认实例仅只读核验迁移资格，实际迁移与启动状态见项目资产盘点。
- <span id="macos-same-wifi-debug-20261125">MacOS 同一 Wi-Fi 真机调试</span>。来源为用户 2026-11-25 要求 JobsIM、陈泉羽及李林哲三项目先更新需求，再提供可在同一 Wi-Fi 使用的真机地址与醒目终端步骤。状态 `confirmed`，创建和更新于 2026-11-25，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。当时默认为仅本机，显式选局域网后仅网关绑定 Mac Wi-Fi 的私有 IPv4，终端打印实际 HTTPS 根地址和实例专用证书信任步骤，沿用原部署 ID 和 CA。用户随后明确 JobsIM 六个平台均将仅本机／模拟器与同 Wi-Fi 真机放在本地部署下，回环只给 URL 和网页菜单，跳过二维码及相关输出，局域网和有效临时穿透继续扫码。手机与各目标系统原生实测分别记录。六平台 JobsIM 的本地调试和回环定位后来经用户更新，见 [[#jobsim-deploy-first-connection-20261126|部署先行与连接记录]]。 [需求正文](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#deployment-readiness-addresses>)
- <span id="jobsim-deployment-progress-20261126">JobsIM 六系统部署在同一行更新阶段耗时</span>。来源为用户明确要求部署计时像下载进度一样原地刷新。状态 `confirmed`，创建于 2026-11-26，更新于 2026-12-19，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的六系统部署入口。用户于 2026-12-19 要求恢复 MacOS 部署时的彩色提示，无参数双击快捷入口默认不受继承的 `NO_COLOR` 影响，仍支持显式关闭，在交互终端区分阶段、成功、警告和失败，日志和重定向保留纯文本。准备、编译和启动阶段在支持交互刷新的终端约每秒更新同一行，实际业务输出保留。重定向、纯文本终端和日志保留阶段起止，实际业务输出沿用原有记录路径，阶段成功、失败或取消继续按实际退出与资源生命周期收尾。 [需求正文](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#deployment-environment-health>)
- <span id="jobsim-dependency-download-progress-20261202">JobsIM 终端下载在同一行显示实际百分比</span>。来源为用户 2026-12-02 要求 MacOS 部署下载期间实时显示单行百分比并排查下载慢。状态 `confirmed`，创建及更新于 2026-12-02，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。下载进度依据实际已收字节与可验证的传输总长，断点续传计入已收到的字节。响应缺少总长时显示累计字节或未知进度。阶段耗时继续按 [[#jobsim-deployment-progress-20261126|既有阶段进度约定]] 更新。 [部署说明](<../../../../../JobsProds/JobsIM/部署/README.md#tool-download-progress>)
- <span id="jobsim-native-connection-draft-20261126">JobsIM Web 连接表单与初始地址</span>。来源为用户 2026-11-26 明确确认的连接设置行为。状态 `confirmed`，创建及更新于 2026-11-26，适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的 Web 表单。优先采用页面实际 HTTPS origin。来源不足时空输入聚焦提供可编辑的 `http://`，显式提交后按 HTTPS 打开目标站点。正式 API、会话和历史按页面来源隔离。旧 Web 固定回环初值已更新。前一轮原生回环初值状态为 `superseded`，现行规则见 [[#jobsim-mobile-import-deployment-address-20261126|导入部署地址]]。 [需求正文](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#instance-connection-contract>)
- <span id="jobsim-mobile-lan-connection-clear-20261126">JobsIM 移动端固定局域网初值</span>。来源为用户 2026-11-26 的移动端要求，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，状态 `superseded`，创建及更新于 2026-11-26。旧版在没有已存地址时预填固定的局域网 URL。现行规则见 [[#jobsim-mobile-import-deployment-address-20261126|导入部署地址]]。
- <span id="jobsim-mobile-import-deployment-address-20261126">JobsIM 移动端导入本轮部署地址</span>。来源为用户 2026-11-26 要求移除移动端固定地址，运行时使用部署文件。状态 `confirmed`，创建及更新于 2026-11-26，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。六系统部署就绪后打印实例目录内的公开 `connection.json` 路径。同 Wi-Fi 模式由部署端自动准备本轮 `connection.json` 和公开 `ca.crt` 的下载，终端显示两份文件路径、实际下载入口与可信 SHA256 指纹。MacOS 在唯一已配对实体 iPhone 和 JobsIM 文件容器均可用时还可尝试直传，手机收到的文件按用户确认命名为 `部署地址.json` 和 `信任证书.crt`。用户明确要求将旧件清理纳入脚本。两份新文件读回验真后，才从 PATH 或当前 Flutter SDK 缓存发现已装 `ios-deploy`，逐个清理经核对的同实例旧文件。归属、内容或工具无法确认时保留并报告。用户要求在 MacOS 同网会话运行期间，iPhone 重连或 JobsIM 安装／重装后能后台核对并补送缺失资料，也可用终端菜单或 `sync-iphone` 主动补送，沿用既有运行实例。用户分别操作浏览器信任与应用内实例信任。MacOS 只在同网模式输出六位调试校验码，iOS Debug 在明确带端口的 RFC1918 IPv4 HTTPS origin 下且用户已选公开 CA 时可输入。计算使用 CA 指纹前八个十六进制字符取模一百万并补零，保存和后续信任使用完整 SHA256。iOS、Android、HarmonyOS 的现有连接表单优先显示已存地址，缺失时可用本次构建带入的部署收据。无可用初值时空输入聚焦提供 `http://`。用户可手填或选择该文件，将合法 HTTPS origin `url` 导入可编辑草稿。「清除」只清草稿，连接档案、CA 信任与显式验证采用原流程。地址变化后可在同一安装包导入新文件。已配对 iPhone 的 Debug 自动刷新范围见 [[#jobsim-lan-debug-menu-20261205|调试访问与设备资料]]。 [需求正文](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#instance-connection-contract>)
- <span id="jobsim-mobile-manual-start-20261225">JobsIM 三端构建资料与手动启动</span>。来源为用户 2026-12-25 对部署日志的明确要求。状态 `confirmed`，创建及更新于 2026-12-25，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM/` 各期部署。iOS、Android、鸿蒙地位相同。调试部署必须为本期三个移动端工程共同准备 `部署地址.json` 和 `信任证书.crt`，不依赖真机在线。准备成功后明确告知可手动运行任一端。部署、重连和补送均不代用户启动或激活任何移动客户端。文件就绪、设备收到和客户端实际连接分别报告。
- 依据该目标，Codex建议原生Go＋PostgreSQL业务与物理独立journal＋NATS，并推进为当前默认；用户随后明确认可上述原生低成本思路并要求直接融入现行需求。先前将Docker／Lima／WSL列为默认路线的设计在本项目范围superseded；不因此改别的项目，不减少JobsIM安全、journal或基础业务合同。
- 需求只维护一套最终正文，直接改功能、架构与验收，不写本次升级、版本对照或变更流水。原文证据可留项目报告，不能用摘要盖掉无关需求；已选Redis等业务目标不因部署适配被删除。
- Web必须同时适配桌面与手机H5，同一前端／API覆盖触控导航、聊天／附件／认证／设置、横竖屏、软键盘／安全区、十语三主题和大字号。移动端仍为Swift／Kotlin／ArkTS原生，需求里的Flutter／Unity仅属明确排除依赖，不能解读为选用跨端App。
- 回归须同时对照需求符合性与现有实现测试。原有启停备份切片的绿灯不证明T-44～46／ARCH-33完成；目标机、浏览器模拟／真机及完整243项验收分开，当前源码和证据查中央资产及部署报告，不用本笔记充当测试通过凭据。

- <span id="jobsim-web-connection-sync-display-20261211">JobsIM 业务 Web 连接状态与同步反馈</span>。来源为用户 2026-12-11 调试实例实测反馈，状态 confirmed，创建／更新 2026-12-11。业务 Web 源码位于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。网关可达时不显示离线及侧栏底部连接入口，后台同步校验不显示技术提示，保留手动刷新。[现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#web-connection-and-sync-display>)。

- <span id="jobsim-web-personal-center-layout-20261211">JobsIM 业务 Web 个人中心弹窗</span>。来源为用户 2026-12-11 对左下角头像弹窗的重排要求，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。日期 2026-12-11。用户确认重排方向，具体分组与视觉参数由实现确定。保留个人资料编辑和现有账号操作。[现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#web-personal-center-layout>)。

- <span id="jobsim-deploy-first-connection-20261126">JobsIM 部署先行与连接记录</span>。来源为用户 2026-11-26 明确确认的项目需求。状态 `confirmed`，创建及更新于 2026-11-26，适用 JobsIM。六系统本地调试使用同 Wi-Fi 的真实私有局域网，回环供内部服务和探针使用，正式上线使用公有信任链。健康检查通过后发布明确带端口的实际 HTTPS 根地址、公开构建收据和原有信任指引。正常前端构建首先校验公开收据，只有显式隔离开发与测试路线允许放行。证书辅助入口只提供公开 CA，经独立确认后限时展示。业务公开隧道在 HTTPS 健康后另行确认。连接设置优先沿用已保存地址，空白聚焦提供可编辑的 `http://`，提交仍按严格 HTTPS 验证。历史只存近期成功确认的实际 HTTPS origin，去重、有上限，点选仅回填草稿。Web 依浏览器页面来源保留验证与历史。 [部署和连接需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#instance-connection-contract>)
- <span id="jobsim-lan-debug-menu-20261205">JobsIM 调试访问与设备资料</span>。来源为用户 2026-12-05 提出调试从局域网部署开始，菜单区分局域网 IP 与临时映射域名，随后要求实施优化。状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。六系统默认局域网 IP，第二项为同一实例增加经过独立公开确认的 Cloudflare 临时 HTTPS 域名。部署后自动准备同网地址、公开 CA 和 Debug 构建收据；Tunnel 地址用于本轮公网访问描述，已安装 App 可继续使用本轮同网连接资料。现场 ngrok 分享公开 CA 在同网运行菜单独立确认，取代原访问选择第三项。2026-12-06 用户确认，JobsIM 本地调试一次部署应同步刷新当前已配对 iPhone 上 Debug 客户端的实际生效服务器 URL 和实例 CA，无需再按原手动导入流程逐项绑定。此项适用 MacOS 同网调试和当前配对 iPhone，信任及部署身份仍须通过校验。其中由脚本唤起客户端并确认实际生效的做法自 2026-12-25 起已被取代（`superseded`），见 [[#jobsim-mobile-manual-start-20261225|移动端手动启动]]。用户同日根据终端截图确认，MacOS 部署的网关、文件下载、六位证书联调码和网页入口需要集中醒目显示，同一结果避免同时出现大字与小字。主终端保留可复制的完整值，窗口放不下时保留普通文本。六位码在 iOS Debug 手动选择实例 CA 后使用，配对自动交付生效后可直接连接。访问方式菜单等待输入时，先在主终端和会话日志提示需要按回车确认，菜单同样明示按键。用户 2026-12-06 要求结果标题位于项目官网之前。2026-12-07 用户最终要求六系统在普通终端日志输出唯一一份部署结果，支持终端用较大的红字突出标题等关键信息。结果包括设备、系统、内外网 IP 和公网归属地估算、本机时区时间、模式与穿透、网页、构建和联调资料。按回车用默认浏览器打开官网和后台，然后进 fzf。一级包含官网、后台、Web 用户端、CLI 和其他。其他层按左方向键返回，可停止并保留资料、查看穿透诊断或补送 iPhone、Android、鸿蒙联调文件。调试管理员凭据仅用于调试，生产首次管理员由部署者通过后台创建并验证邮箱与 TOTP。用户随后确认，Tunnel 临时域名的公网探测超时后，交互终端用 fzf 让部署者选择继续等待当前域名、重建穿透或明确回退。回退保留同网服务，公网失败后可在菜单打开局域网网页。用户同日确认，MacOS 自动打开或从菜单打开已通过部署校验的 HTTPS 页面时，即使系统信任检查失败也应调用默认浏览器，证书验证由浏览器执行。交互式 Tunnel 进程退出后提供明确重建或回退，仍运行时可继续等待。用户于 2026-12-07 要求节点连接后的 MacOS 公网 HTTPS 探测逐秒显示已等待时间，结束后显示该次用时。结果标题使用「━━━━━━━━━━ 部署结果 ━━━━━━━━━━」。实际验收见项目资产盘点。[部署说明](<../../../../../JobsProds/JobsIM/部署/README.md#debug-access>)。 2026-12-16 用户明确补充（confirmed，适用本项目六系统），运行菜单选择 CLI 时另开终端，Windows 另开 CMD。编译、登录、聊天均与原窗口隔离，保留部署结果和服务控制。无法开窗也不在原窗口接管交互。同日用户确认 CLI 默认中文，输入 `help` 通过 [**fzf**](https://formulae.brew.sh/formula/fzf) 调出操作菜单。未登录可注册、登录、找回密码，登录后可添加好友、查看申请及好友列表、查看与修改个人资料。
- <span id="jobsim-backend-dependency-prompt-20261206">JobsIM 后端依赖更新确认</span>。来源为用户 2026-12-06 与 2026-12-07 的确认，状态 `confirmed`，适用六系统部署。列出候选后，直接回车更新，输入任意字符后回车跳过。候选解析及回归通过后更新源码 go.mod 和 go.sum。更新阶段在交互终端显示实际下载或校验进度。EOF、非交互及 `--yes` 跳过。[部署说明](<../../../../../JobsProds/JobsIM/部署/README.md>)。
- <span id="jobsim-deployed-admin-20261206">JobsIM 部署管理员与后台预填</span>。来源为用户 2026-12-06 明确要求，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。部署时通过实例的私有运维凭据机制核对管理员账号与密码，从部署机打开管理后台时可预填登录表单。密码框默认遮盖，右侧眼睛切换显示，清空按钮只清掉密码。部署日志按当前用户权限保护，预填限部署机打开的短时单次交付，登录由操作者提交。用户于 2026-12-19 补充，部署后打开后台，确认未登录时默认弹出一次登录框，已有会话沿用原流程。用户于 2026-12-07 明确要求验证器限正式上线模式，调试后台用管理员账号与密码登录，已开启临时穿透的调试会话仍使用调试模式。后台桌面左侧目录、右侧内容随当前模块切换，窄屏将目录放到内容上方。用户 2026-12-06 要求正式上线部署终端明确说明使用哪款手机验证器、在哪里找首次绑定资料、如何添加基于时间的条目，以及把当前六位动态码填入后台哪一栏。用户同日追加：终端醒目展示管理员账号与密码，并直接以绿色展示格式化首次绑定 JSON、保留来源与绑定说明。2026-12-10 用户更新终端展示规则。项目官网、后端管理与用户端在部署结果中各显示一次完整 HTTPS 地址和对应二维码。只有本机或局域网调试的交互终端在后端管理二维码下显示管理员账密，含穿透失败的有效回退。正式上线隐藏两项。2026-12-11 用户更新成功穿透口径，部署机交互终端同样显示自动准备并核对的调试管理员账号密码。保留独立日志重建业务库时按新账号隔离日志操作键，允许原操作续跑并保留旧审计。未登录时切换任何后台目录均弹出登录。此口径覆盖旧版普通日志展示方式，普通部署日志和二维码备份省略明文账密。未登录的后台入口卡仅展示「登录」，目录的选中态去掉左缘竖线。首次由部署生成的管理员密码为随机六字符。用户同日明确既有受管管理员也需要在下次部署迁移旧版初始密码，保留原验证器并撤销该账号旧会话，手动改过的账号由操作者管理。用户还要求手动密钥和扫码绑定并存。绑定二维码仅在本机交互终端显示，可从运行菜单重新显示。为默认管理员保留 80 列 × 24 行终端的紧凑绘制。用户确认放大管理后台左上角 JobsIM 字标，使其与图标比例协调。登录面板外遮罩点击保留表单和已填内容，可显式关闭。用户同日确认 Web 登录面板统一用「登录」提交，补填或更新验证码时直接点「登录」重新验证，服务端验证成功后结束关联旧请求。部署预填可填入已打开的空白登录面板，手动输入优先。2026-12-11 明确调试公网后台通过原部署终端打开时应可回填，弹窗图标与标题居中，两个输入框等宽等高，密码非空才在框内显示显隐和清空。未登录时激活任一后台目录都打开登录弹窗，当前项也可触发。关闭后在同一页面重开，重新填入已通过单次交付取得的账密，当前打开期间保留手动编辑与清空。密码图标无底色及圆角，保留键盘焦点（confirmed）。验收以项目资产盘点为准。[部署说明](<../../../../../JobsProds/JobsIM/部署/README.md#deployment-admin>)。2026-12-11 用户确认直接使用局域网 IP 的后台登录也填入两栏，并使用固定调试凭据。固定入口仅限部署机直连可信本机局域网或回环 HTTPS、显式调试以及受管管理员。临时公网及其他设备保留实例专属凭据（confirmed）。 2026-12-11 用户明确调试 Web 管理员在浏览器会话内不因时间自动退出。仍执行主动退出、撤权及安全和恢复代际检查。功能开关应区分当前与提交后的状态，提交后显示可核对的结果（confirmed）。
- <span id="jobsim-ios-auth-settings-20261126">JobsIM 注册和 iOS 全局设置</span>。来源为用户 2026-11-26 的正式需求。状态 `confirmed`。注册即时显示实际密码规则与可修正的反馈，提交前按现有服务端规则验证。iOS 全局设置保持既有分组，主题与语言分别可切换。按实际实例健康决定是否显示包括连接和演示入口的登录设置，原重新验证身份流程须有确实的待处理认证上下文。 [注册和设置需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md>)

- <span id="jobsim-ios-connection-form-20261126">JobsIM iOS 服务器连接表单</span>。来源为用户于 2026-11-26 提供的 iPhone 截图与明确要求，状态 `confirmed`，创建及更新于 2026-11-26。适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的 iOS 服务器连接页。导入部署地址在地址输入框前，「验证并连接」放在页面最后。点按输入框时有历史才显示，移除独立向下箭头。「清除」需有前景图标和背景色。证书操作由默认收起的「更多设置」控制伸缩，展开后实例专用信任和网址导入等大并排，下排单独为移除实例信任。既有验证和证书安全规则见[连接合同](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#instance-connection-contract>)，实现及实测范围以项目资产盘点为准。

- <span id="jobsim-ios-auth-input-20261126">JobsIM iOS 认证输入与各端密码下限</span>。来源为用户于 2026-11-26 明确补充，状态 `confirmed`，创建于 2026-11-26，2026-12-26 用户明确要求找回和修改密码沿用注册、登录的本地调试下限。适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM/` 各期的普通用户认证输入和密码校验。密码睁眼对应明文，闭眼对应掩码。点按当前输入框外收起键盘，点按按钮时该操作也同时生效。<span id="jobsim-user-password-min-20261226">本地调试实例注册、密码登录、找回密码和修改密码均至少 4 个字符</span>，表单提示、确认密码和按钮同步遵循该规则。正式实例最低 15 个字符。提交按验真实例的实际策略检查，缺少声明时使用生产下限。原调试找回与改密单独要求 15 个字符的规则已被[统一下限](#jobsim-user-password-min-20261226)取代（`superseded`）。[密码合同](<../../../../../JobsProds/JobsIM/JobsIM@1/需求/IM需求明细表.md/IM需求明细表.md#local-account-contract>)

## 二十、<span id="jobsim-codegraph-xcode-signing-20261118">机器代码索引、物理目录与真机交付</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

来源：用户2026-11-18提供Finder／终端／Xcode截图及iPhone签名安装错误并明确要求修正；状态confirmed；适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，创建／更新2026-11-18。具体源码与实测范围查项目当前资产和报告，不在记忆中追认未执行项。

- 2026-12-11，用户报告 JobsIM 的 Xcode「当前工程 · Pod Install」与「当前工程 · Pod Update」都因旧目录无法启动。现行共享 Behavior 从 iOS 工作区根解析 `Scripts/ScriptsByPods/`，JobsIM 的两个自包含脚本包按该路径随工程移动，保留各自确认与只读定位。后续移动须对照两条本机 Behavior 和工程相对路径。验收范围以 JobsIM 资产盘点为准。
- 用户所说“代码地图”指项目根实际可供AI排查的`.codegraph/`机器索引，沿用`OS@Extension`的“更新代码地图（.codegraph）”工具链；人工README职责表不能替代。首次索引在本任务获明确授权；排除第三方／生成／构建、历史冻结副本和秘密，更新后用真实符号查询验证并说明语言支持边界，不仅核目录存在。
- JobsIM 部署地址二维码。2026-11-26 的普通终端绘图口径已由[图片扫码页](#jobsim-browser-access-qr-20261210)替代（`superseded`）。局域网及有效公网地址的二维码直接显示在当前终端，窄窗口优先用适合终端尺寸的紧凑绘制。空间不足时提示放大窗口并从运行菜单重绘，保留完整 URL 和本轮离线文件路径。图片及离线页面仅由用户手动打开。仅本机地址只提供 URL，扫码展示不改变地址的可达范围。
- <span id="jobsim-browser-access-qr-20261210">JobsIM 部署扫码页与 MacOS Go 复用</span>。用户于 2026-12-10 指出窄终端滚动使部署二维码错乱，以及同一 Go 安装包反复下载，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。普通网页二维码保留本轮本地图片，用户在运行菜单选择「打开网页二维码」。2026-12-11 用户明确在三张黑白网页二维码中央使用正式 JobsIM 标志（confirmed）。终端每项单行醒目标题和完整 URL 保留。2026-12-11 用户明确调试模式下的临时公网穿透通过 HTTPS 验证后，在官网、后端管理、用户端各公网网址下直接显示对应二维码（confirmed）。尺寸足够且支持颜色时使用黑白整方格，实际 Terminal 的整方格和紧凑码分别逐张解码通过。较矮而够宽时，完整整方格进入普通滚动区。空间不足、纯文本或重定向使用扫码页。换地址或退场使旧页失效。私有验证器绑定与官网 Banner 二维码按原入口处理。MacOS Go 按官方摘要及架构校验后持久安装于 JobsIM 工具目录，部署、反部署跨会话重新验证并复用。实际实现及验证见[部署说明](<../../../../../JobsProds/JobsIM/部署/README.md#terminal-preflight>)。2026-12-11 用户补充：默认局域网调试和穿透回退后，在三个经核验的同网 HTTPS 网址下同样直接输出普通黑白二维码，保留带中央标志的本地网页扫码页（confirmed）。 2026-12-16 用户明确补充（confirmed，适用 JobsIM 各部署入口）：工具安装一次后跨会话复用。正常部署核对目标版本，本机健康版本达标就直接采用。缺失、过旧或损坏时优先复用本机已校验归档，不按部署次数重复下载。
- <span id="jobsim-reset-confirmation-progress-20261207">JobsIM 归零确认与清理进度</span>。来源为用户 2026-12-07 的终端反馈和确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 六系统。部署与反部署按各自约定等待单独的归零选择。选择不备份直接归零后必须输入大写 YES。空回车或错误输入留在原确认步骤，不再另开 fzf 菜单。确认后按实际阶段显示停服、预检、可选备份、各业务域清理与 JetStream 隔离进度。用户于 2026-12-14 确认部署耗时阶段原行动态显示秒数、进度和旋转符，按[[30-工作流决策/软件项目开发与交付规范#temporary-terminal-lifetime|部署进度与关窗提示]]执行。[部署说明](<../../../../../JobsProds/JobsIM/部署/README.md#database-reset>)。用户于 2026-12-16 确认调试实例归零应提供干净的测试环境，部署脚本须同步清理该实例的 CLI 本地 [**SQLite**](https://sqlite.org/)，包括登录未成功时留下的记录。
- <span id="jobsim-deploy-preflight-20261208">JobsIM 六系统部署预检和归零回退</span>。来源为用户于 2026-12-08 的明确要求及后续终端反馈，状态 confirmed，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。磁盘用十进制 GB 显示，按字节校验。工具版本与完整路径采用紧凑的蓝色边框表，重定向保留纯文本。部署时回车保留数据，输入字符打开归零方式；保留提示省去回退文案。归零方式第一项为「返回」，第二项「备份后归零（默认）」默认选中，Esc 或 Ctrl+C 取消。无备份须精确输入大写 YES，「高危操作」黄字，YES 红字，其余提示白字，左键返回重选。JobsIM 新实例默认采用 PostgreSQL 19。用户明确将后端数据库目标统一到 19.x 后，MacOS 的 `upgrade-postgresql` 已把本机原有的 18.7 业务库与独立日志库一起迁到 19.0（confirmed／local-verified）。原 18 双库保留，迁移前后应用表内容摘要及序列一致，实例维持停机。切换断点由原入口接续；其他平台的存量库仍须分别迁移和验证。详见[双库维护入口](<../../../../../JobsProds/JobsIM/部署/MacOS/Deployment/README.md#postgresql-upgrade>)。源码和隔离实测范围见[部署说明](<../../../../../JobsProds/JobsIM/部署/README.md#terminal-preflight>)及该仓资产盘点。 2026-12-10 用户确认表格不随终端宽度自适应，路径列固定最多 32 个显示格。摘要只按完整目录或文件名省略，完整长路径另列，表中不显示 fzf。部署成功结果的官网、管理后台、用户端二维码标题下显示其各自完整 HTTPS 地址，与扫码目标相同。高危提示图标与相邻文字保持明确留白。
- <span id="jobsim-readme-logo-20261210">JobsIM README 的项目标志</span>。用户于 2026-12-10 在部署说明与项目首页两次确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。README 顶部沿用 JobsIM 标志并显式限定为小尺寸，根说明与部署说明目前均为 72 × 72。核对时须打开实际目标 Markdown 页面，验证宽窄页面的标志尺寸与相对资源路径。
- <span id="jobsim-docs-20261220">JobsIM 文档归属</span>。用户于 2026-12-20 明确要求，状态 `confirmed`，创建和更新于当日，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。项目根目录原则上只保留一份 Markdown 文件 `README.md`，其余按用途归档。当前 FAQ 沿用需求专题目录 `需求/FAQ.md/FAQ.md`，产品与设计参考位于 `.agents/context/`。`JobsIMKits/README.md` 只介绍组件本身和通用接入，具体宿主的部署、账号与业务流程归对应项目或接口文档。
- <span id="jobsim-terminal-resize-20261118">Mac部署菜单缩放与按键</span>：来源为用户2026-11-18的Terminal截图，状态confirmed／scoped-verified。部署／反部署两份自包含入口使用fzf备用屏，窗口缩放不将旧边框累积到主滚屏；Esc仅收起、回车可重开，Ctrl+C通过精确首行标记进入既有本轮清理链，归属与资料保留逻辑不变。当前fzf0.75的14组真实PTY回归通过，每组5次resize，包含无匹配时Ctrl+C；不冒充原生鼠标拖拽目视验收（CUA连接超时）。旧运行控制器不热载入源码，修复下次正常启动生效；未操作用户在跑服务。证据归JobsIM根项目报告的测试/部署/MacOS/20261118-终端菜单缩放，具体版本与目标机边界查该项目资产。
- Xcode主JobsIM目录使用蓝色文件系统同步文件夹，完整对应磁盘上的App／Resource／Services／UI层级；工程生成器同源维护，不能重新生成又回到文件平铺，也不能破坏Pods、target／资源例外与外置测试归属。
- iPhone真机交付要有有效签名和匹配现有团队／Bundle ID／设备的描述文件；模拟器无签名构建设置不得变成iphoneos默认。源码、编译、签名、实际安装／启动分别验收；优先复用现有证书／配置，不擅自改身份或删App数据。

## 二十一、<span id="jobsim-ios-ui-20261118">iOS入口、三Tab与联系人聊天交互</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源与状态：用户2026-11-18看到真实iOS界面后提出十二条整改，产品要求confirmed；适用当前仓库 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。本章记录目标，不作为新源码构建或真机通过的证据；创建／更新2026-11-18。
- 必须有打包AppIcon；登录门沿用本人OC新工程JobsAppDoor Style1视觉与动画，JobsIM仍以Swift／UIKit和自己的认证协议实现。未认证进登录门，正式一级页面去掉顶部JobsIM及重复Tab标题；旧“演示对应品牌位置”的要求已superseded，当前仅一个可拖环境浮标，点击退出至登录、不自动恢复正式登录。
- 三Tab顺序为联系人、消息、当前已登录账户个人中心；最后Tab以当前用户名和头像渲染。收藏／设置归入个人中心，可切换／添加账户；账户切换保留各自数据与凭据，不以退出撤销旧家族代替切换。原头像长按进入资料的方式已被 [2026-11-27 当前规则](#jobsim-current-edition-supersession-20261127)取代，聊天头像改为点按。
- 联系人顶部滚动搜索，新朋友／群聊／星标朋友后接普通通讯录；🌟A～Z#右侧索引，emoji／空格等名字归#；星标从普通区提至星区，不重复。右上加友推独立页，原搜索框滚走后加友左侧有搜索入口并推独立搜索页。点人直达1v1，不要新建会话中转；消息页不保留编辑／新建对话按钮。
- 1v1 原右上聊天设置入口已由 2026-11-27 现行需求移除。拉黑／解除、删除和举报的业务规则继续适用。拉黑保留friend及联系人，阻止双方新的直接消息，不接收屏蔽期间新消息；解除后按当前关系与新准入恢复，不补投、不复活旧队列。删除移除好友而不抹合法聊天，确认左红删除／右手滑；cell右向左滑可删。删掉“允许此人发起新的好友申请”功能，未拉黑且尚未成为好友时可主动提交新申请，保留现行频控。2026-12-12 确认已有待处理申请仍可发新申请，重试沿用原请求 ID。旧拒绝后永久关门／reopen及block顺带删好友的实现口径superseded，以本章及现行需求为准。
- 聊天push独占、隐藏全部Tab，返回恢复；点击输入框外收键盘。长按消息有回复、收藏、置顶、撤回、举报和编辑，按本人／类型／来源权限提供；编辑先成功撤回，再将原文放输入框，非空输入弹左覆盖／右保存；用户2026-11-18进一步确认右保存为“保存现有草稿，再装入待编辑消息原文”，并提供已保存草稿恢复入口。不能把对他人消息的编辑、未成功撤回或假PATCH当作达标。
- 举报送JobsIM官方后台，按举报和被举报用户查看；仅提交用户选中的图片、视频与可多选聊天记录，不能自动传整段会话。材料和消息引用仍遵守当前权限、生命周期与最小化；深色设置cell需匹配主题，所有新入口同步十语／三主题。
- 来源：用户同日实际截图追加、产品合同confirmed；登录门标题居中、克制字号，输入背景／描边、两密码眼睛；真实随包图片与可选本地静音视频背景，中间可见背景光色的毛玻璃、两侧实色轨。卡片禁止用户手势上下滚动，保留键盘程序避让；侧轨“新用户注册／返回登录”使用约18pt竖排居中文字；原卡片品牌副说明已由 [2026-12-11 四端认证规则](#jobsim-mobile-account-removal-and-return-20261211)取代（superseded）。密码下记住左／找回右，记住圆圈与眼睛约18–20pt视觉、保留至少44pt触控；记住默认关闭，勾选且真实登录成功才进当前档案／账户的本机Keychain，取消清除，不自动提交，演示密码不保存。
- 双重验证由服务端策略及认证挑战决定，登录卡片不保留“已启用双重验证？”等客户端自选入口；收到真实挑战才显示所需验证码。“重新验证身份”只在登录设置；卡片不展示登录帮助展开、核对原改密结果或只核对原申请等技术恢复入口。原证明可用时内部核对，缺少证明时由设置身份验证自然提示补充；不能仅凭落盘nonce查询需密码证明的旧单，不能丢未知请求、重造nonce或自动重复提交。
- 登录右上齿轮推独立设置，服务器地址／CA／状态归此；未连接或连接异常持久弹框“取消／跳转设置”。用户明确演示后端是当前Mac的独立实例；设置开关经有限固定HTTPS控制面启动隔离原生服务／Web与预埋非管理员数据，验真后明文预填，用户点登录走正常API，不能拿客户端假数据冒充启动。只一个可拖演示浮标，点击回登录；关开关只断前端，保正式凭据／Outbox／草稿，不自动恢复正式会话。
- 此处原先从用户档案点头像进设置，现由[个人中心头像与签名规则](#jobsim-personal-avatar-history-20261126)替代。头像仍支持静态图和真实多帧 GIF。档案显示实际注册时间、只读 UID、真实邮箱／手机号绑定或隐私状态，并可改昵称／签名。早期保留保存按钮的决策已被 [2026-11-26 离页保存](#jobsim-requirements-first-20261126)取代。不能凭普通输入伪造已验证绑定。他人资料只显示获权字段。
- 统一导航／状态栏／返回更多／标准cell背景与选中态的三主题语义，模板迟到默认浅色不能覆盖。全局空列表同一个竖排UIButton：前景图在上、主标题／副标题在下，点击重载，iOS复用JobsEmptyAuto。
- 需求正文直接更新最终合同，相关资产盘点、架构、数据库及验收同步；当前十二条源码与实际验证统一查项目根 `项目相关报告/测试/前端/iOS/20261118-UI整改/README.md`。历史签名App及旧原生用例不追认本轮新UI。

- <span id="jobsim-avatar-index-parity-20261128">头像轮播和联系人索引五工程保持一致</span>。用户 2026-11-28 明确确认。头像组件显示首次视频的实际下载进度，完成后默认静音播放并提供喇叭；联系人索引略放大当前字母。同步到 OC 新、Swift、SwiftUI 的本地 Pod，Flutter 的 pub，以及四套 Demo。OC 旧工程的源码和 Demo 直接进主 target。JobsIM 当前要求见 3.3.24 和 3.3.25，设备验收记录以各工程资产盘点为准。

- <span id="jobs-contact-index-layout-avatar-20261129">联系人索引导航布局与头像点击</span>。用户于 2026-11-29 实机巡检确认，适用 JobsBaseConfig 仓库族、OC 新工程与 JobsIM。列表起点锚到实际导航栏底边，右侧字母索引在列表可用高度内紧凑居中，首尾完整。圆形头像取名字的首个完整字符，覆盖汉字、字母、数字与组合 Emoji，点按显示 Tips 并提供接入回调。现有 Demo 同轮修正后回补 JobsIM。[现行需求 3.3.20](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-me-tab-and-contact-index-20261128>)

- <span id="avatar-carousel-source-sheet-20261129">下拉头像为轮播图与照片来源面板</span>。来源为用户 2026-11-29 实机巡检，状态 confirmed，适用 JobsBaseConfig 各现有同类 Demo 与共用依赖消费方。导航栏下显示头像，移除编辑和收起行。点头像显示从屏底滑出的相册、照相和取消面板，前两项带图标并同组，取消独立红底白字。仅需要这三项的入口复用独立依赖，头像轮播依赖该组件，OC 老工程编入主 target。轮播兼容图片和视频，视频默认静音，右上喇叭切换声音，中央旋转指示实际缓冲。OC 用 ZFPlayer，Swift UIKit 用 BMPlayer，其他端按技术栈选用成熟现有播放器。

- <span id="jobsim-ios-shared-media-grid-20261204">好友申请共享九宫格</span>。用户于 2026-12-04 确认 JobsIM 移动端发起申请使用九宫格编辑模式，接收确认使用只读模式。覆盖 iOS、Android、HarmonyOS。两种模式长按资源有触感反馈，编辑可换位或拖删，只读进入统一浏览器。工程位于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。组件规则见 [[Jobs-iOS-仓库族#jobs-media-grid-20261204|三端九宫格与朋友圈浏览]]。
- 同日用户确认 JobsIM iOS 资源来源改用 [[Jobs-iOS-仓库族#ios-draft-media-source-sheet-20261204|图文草稿媒体来源面板]]。好友申请编辑页使用拍摄、相册、取消。头像的同类来源入口共用面板。

- <span id="jobsim-mobile-build-regression-20261128">移动端改动用实际工程构建验收</span>。来源为用户 2026-11-28 报告 Xcode 缺少 `IMAvatarDownload` 并明确要求连同其他移动端一起编译。状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 及本轮关联组件工程。CocoaPods 本地 Pod 源文件清单与 lockfile 分开生成，锁文件一致仍可能漏挂新增文件。增删或移动本地 Pod 源文件后，刷新实际开发工作区、检查 target 成员并重新构建。2026-12-24 用户报告分期搬迁后两期 iOS 报错，已复现锁文件一致但配置指向旧目录的情况。以后移动工作区时逐期准备依赖，检查 Debug 和 Release 配置归属本期并分别编译。标准版真机调试使用自己的部署收据。各端具体产物和签名范围记在 JobsIM 的移动端资产盘点。

- <span id="jobsim-mobile-account-removal-and-return-20261211">JobsIM 四端账号移除与认证返回</span>。来源为用户 2026-12-11 的 iOS 手测反馈，状态 confirmed，创建／更新 2026-12-11。适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的 Web 移动页面、iOS、Android、鸿蒙。非当前账号确认后仅从本机切换列表移除。左滑当前账号必须复用退出确认，取消保留会话，确认退出并移除条目。添加账号保留来源会话，在认证各模式主按钮下显示「<<<返回应用」，真正未登录时无此入口。移除认证卡片品牌页脚，后台同步诊断留在诊断链路。先同步需求和验收口径，再落源码及更新资产盘点。[现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#mobile-account-removal-and-return>)

- <span id="jobsim-personal-scroll-and-contact-icons-20261211">JobsIM 个人中心滚动与联系人快捷入口图标</span>。来源为用户 2026-12-11 的跟进手测，状态 confirmed，创建／更新 2026-12-11，范围为 JobsIM 移动端。个人中心继续纵向滚动，隐藏右侧指示条。现有「新的朋友」「群聊」「星标朋友」的数量为零时用中性色镂空图标，非零时用各自的彩色实心图标。2026-12-12 用户补充确认，iOS 的「新的朋友」只按待处理数亮起，接受或拒绝清零后暗淡，仍可打开近期记录。群聊按当前账号的群聊数，星标按该账号的有效星标好友数。接受申请后返回联系人，显示已通过的好友。[现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#contact-entry-icon-data-state>)

## 二十二、<span id="jobsim-legacy-reliability-doc-first-20261124">旧 IM 弱网收发蒸馏与文档先行</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源与状态：用户于 2026-11-24 要求深度学习旧 `IM` 的弱网和消息收发处理，先打磨现行 JobsIM 需求各文档，再按需求落代码。本项目约束为 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，参考旧工程 `/Users/jobs/Documents/GitHub/IM`，创建／更新 2026-11-24。
- 现阶段优先把消息处理和业务流程做成可核对的合同。旧工程沿真源码区分传输拆合包、提交与收讫、断线回放和极端环境下的缺陷，凝结到唯一需求、前后端架构、存储和验收。界面按运行态更新后的 `jobs-gui`，服从业务状态语义。第十八章的旧编码记录仍是历史事实，本次补强先做文档评审，再进入对应实现。

- <span id="jobsim-ios-home-settings-profile-20261126">JobsIM iOS 首页、设置与资料联调</span>。来源为用户于 2026-11-26 实测后确认，创建及更新于 2026-11-26，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。iOS 联系人与消息标题保留，搜索在标题下。新的朋友、群聊、星标朋友标实际数量，零条禁用；联系人常驻本人，可跨设备收发本人消息和文件。列表空态使用 JobsIM Logo，点按沿当前页的 JobsByPods 刷新机制。
- 已登录 iOS 设置的服务器地址与本机收讫资格仅 Debug 可见。字号底部列表选中后保留当前页，通知状态以应用顶部横幅反馈。登录设备每台一段可伸缩，本机主动退出，异机撤销有效凭据。仅一份本地账号时切换入口进入登录／注册，多份保留选择。
- 头像更换的底部菜单为相册、相机、取消，点选后复用 JobsByPods 对应授权。签名编辑点输入区外收键盘，长按 UID 一次复制并显示提示。用户名遵循确切大小写并原样展示；重复注册显示原因，添加朋友命中时显示实际账号。实现及验收以 JobsIM 资产盘点为准。

- <span id="jobsim-requirements-first-20261126">JobsIM 功能变更先更新现行需求</span>。来源为用户于 2026-11-26 对本轮联系人、资料和聊天工作的明确流程纠正，创建及更新于 2026-11-26，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。将确认的产品行为、权限边界和可验证的验收写入现行需求后，再进入对应代码。2026-12-01 补充确认：每轮核对官网的基础版、标准版、进阶版功能方向，并同步有变动的版本标题和文案。此约束延续本节的弱网文档实践，并适用于后续 JobsIM 功能变更。已确认本轮在联系人导航内右上加好友，搜索在其下，点按其它控件可收起键盘；本人标题只用名字。本人档案离页提交，有改动才保存，多账号选择前置头像。消息「全部」首行有条件显示归档，去掉本地历史及会话显示独立入口。会话和聊天内置顶按服务端确认，采用本人／共享范围，清除本地记录保留获权置顶。好友申请可提交核验文字、图片或视频，聊天背景沿用原创线描，即时标题仅在需要时展示。完整合同见[现行需求 3.3.2](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-contacts-chat-refinement>)，实现和验证范围见[资产盘点](<../../../../../JobsProds/JobsIM/项目相关报告/资产盘点/README.md#ios-contact-chat-refinement-20261126>)。

- <span id="jobsim-personal-avatar-history-20261126">JobsIM iOS 个人中心、签名与头像历史</span>。2026-11-26 用户后续实机反馈，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 与对应三套 iOS Demo。无论本机挂载账号数量，切换入口打开底部窗体，仅列已挂载账号及最后的登录其他账号。退出在个人中心列表下用红底白字按钮，确认后关闭当前账户会话。当时将头像设置移到个人中心。2026-11-27 后从聊天进入本人档案也有头像行，折叠头像点按直接打开更换来源。编辑签名按原生键盘通知抬升、回收复位，沿用离页保存。好友申请从右向左滑出删除，明确点击提交，添加朋友点框外收键盘。收藏移除冗余会话文案。个人中心下拉使当前头像连续放大，达到阈值进入本人历史头像轮播，长按删除指定头像。Objective-C 新工程与 Swift UIKit 分别交付自维护本地 Pod 和 Demo，Objective-C 老工程直接编入主工程。两个智能体分别实现 Objective-C 新旧和 Swift 路线，验证 Demo 后接 JobsIM。先落现行需求再写所有源码。[现行需求 3.3.3](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-personal-center-avatar-history>)

## 二十三、<span id="jobsim-oc-demo-ui-20261125">独立 JobsIM 的 OC Demo 界面基准</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源为用户于 2026-11-25 提供的三张截图及同轮明确说明。状态为 `confirmed`，创建／更新 2026-11-25，适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的 iOS 会话列表与聊天页。
- 界面参考用户本人编写的 OC 版 JobsIM Demo。会话列表参考头像、会话名称、消息摘要、时间和下拉刷新。聊天页参考头像、发送人、气泡、时间和底部输入区。正式会话、用户资料和消息继续使用独立工程的真实数据，截图里的姓名、消息和头像样例只用于展示 Demo。
- 用户头像支持静态图片和动态图片，沿用既有静态图片和多帧 GIF 资料合同。头像显示以独立工程当前获权的用户资料为准。

## <span id="jobs-toc-heading-25" data-jobs-toc="v2">二十四、JobsIM 三阶段需求继承与实时校核</span><!-- jobs-toc:heading-end -->

<span id="jobsim-current-edition-supersession-20261127"></span>

- 用户于 2026-11-27 确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。基础、标准、进阶按同一产品方向递进，本对话所有同步到 JobsIM 的修改归基础版。能力前置时删除标准／进阶的重复交付项，后续仅引用基础能力并记录增量。每次核验版本实时同步现行需求、界面、身份权限、数据／接口、架构和验收表，检查方向冲突、重复和范围错位。现行需求先于代码，冻结历史证据不改。

- 2026-11-27 用户确认 iOS 基础版时间线、恢复和返回语义。消息时间按设备自然日分组，双勾依据获权对方真实阅读，Tab 红点与返回计数排除草稿和手动未读标记。短暂失焦和前后台恢复保留已有授权的本地历史，权威撤权与代际失效仍收束显示。二级页沿一级 Tab 标题返回，头像展开与收起沿同一几何路径。`confirmed`，仍以[现行需求 3.3.5](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-chat-timeline-20261127>)为准。

- 2026-11-27 用户追加确认，`confirmed`。始终先呈现获权的本机会话及聊天历史，临时断网与明确撤权分开；群邀请确认、用户名发现和两类码分别用各自权限。恢复材料页不重复填写 App 密码。消息页「未读」筛选数字按会话计数，标为未读时显示，标为已读后移除该会话的计数，零隐藏。个人中心头像轮播只展示真实当前头像及历史，无头像数据时才用占位。详见[现行需求 3.3.6](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-offline-profile-settings-20261127>)和[现行需求 3.3.7](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-contacts-avatar-tabs-20261127>)。

- 2026-11-27 用户追加确认，`confirmed`。个人中心子页返回固定用「个人中心」，底栏仍可显示账户名。本人档案用 UITableView，多邮箱和电话同组直接填写，电话复用 Swift Demo 的旗帜和区号选择，表单保留取消及保存，并允许删除私有填写值，发送验证码仅属于原认证流程。本人头像从当前账号获权本机快照优先展示，历史头像选择用 Jobs Swift 通知刷新全局。聊天底栏按语音切换、输入、Emoji、加号排列，长按采样、松手结束，面板在切换器悬停保留。详见[现行需求 3.3.9](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-chat-composer-panels-20261127>)及[现行需求 3.3.10](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-profile-messages-polish-20261127>)。

- <span id="ios-login-dropdown-and-empty-theme-20261129">登录历史下拉与添加朋友空态</span>。来源为用户 2026-11-29 iOS 实机反馈，状态 confirmed。JobsIM 登录历史使用用户名框锚定下拉，复用 Swift UIKit Demo 组件，安装和已验证实例边界各自隔离。添加朋友空态的图标和主标题在 App 的有效黑夜主题用白色。

- <span id="ios-forward-local-timeline-20261129">iOS 转发记录、聊天方向与重新定位</span>。来源为用户 2026-11-29 JobsIM 录屏及实机巡检，状态 confirmed。长按菜单使用「多选」。逐条／合并放在底部弹层的同一组两行，取消单独成行，多选时聊天工具栏保持可见。聊天记录按发件身份排列，主动方靠右，被动方靠左，语音在本页以波形条播放。详情标题使用「和某某的聊天记录」，右拖下移，反向拖动可恢复。转发意图及送达结果本地持久化，读取优先使用同账号及同版本已验证的数据，仍执行同步和失效清理。本人资料每次开始定位立即清掉旧输入。实现与验证查 [资产盘点](<../../../../JobsProds/JobsIM/项目相关报告/资产盘点/README.md#ios-forward-local-timeline-20261129>)。

- <span id="jobsim-voice-demos-20261127">JobsIM 与 iOS 语音组件同源验收</span>。用户于 2026-11-27 确认，`confirmed`。语音条在顶部直接循环切换倍速，波形可拖动定位。OC 新旧、Swift UIKit 和 SwiftUI Demo 均保留示例并补麦克风录音、回放及左滑删除临时录音。OC 新工程、Swift UIKit、SwiftUI 保持本地 Pod；OC 老工程的对应组件独立编入主工程。JobsIM 同步基础版，优先复用 Swift UIKit Pod。JobsIM 长按录音在屏幕中央显示波形与计时，继续按着向上离开说话键立即取消，滑回或松手也不保存和发送。消息发送时间只显示时分，随消息内容排版。各工作区编译和原生交互按能力分别记录。[现行需求 3.3.11](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-voice-seek-demos-20261127>)

- <span id="jobsim-ios-search-composer-settings-20261128">JobsIM iOS 二级搜索、聊天和设置反馈</span>。来源为 2026-11-28 用户确认，状态 `confirmed`。基础版联系人、消息首页用短按钮进入复用 JobsSwiftSearcher 的二级搜索，保留模糊匹配、高亮和获权范围。2026-12-12 用户更新 iOS 输入栏规则。有有效文字时，发送只取代右端的加号，表情仍可点。清空恢复加号，中文选字完成后与普通文本一致。成功进入发送队列给短音，实际开始录音给一次触感。用户同日确认语音消息在首次播放前显示实际总时长。设置分组箭头靠尾，连接失败在消息标题下点按重试。本条更新前一日首页内输入和聊天发送末端布局。[现行需求 3.3.15](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-search-composer-settings-20261128>)。

- <span id="jobsim-mobile-timeline-parity-20261212">JobsIM 移动客户端平行行为与聊天回显</span>。来源为 2026-12-12 用户确认，状态 `confirmed`。iOS 实机反馈同步核对具备同一流程的 Android、鸿蒙及移动 Web，按宿主实际提供的功能核对 Flutter、React Native、JavaScript 与 Vue。建群后直接进入且成员可从联系人群目录打开，群提及通过输入 `@` 进入候选。位置确认后立即显示气泡，弱网失败用红色「重新发送」重试同一原消息。相册视频显示首帧，圆环点击暂停或继续，传输最终中断保留首帧及红色叹号。撤回倒计时放在红底确认按钮内，到期禁用，取消无底色。个人中心下拉至头像轮播后停止额外位移。联系人搜索进入导航时完整标题向左腾位，搜索消失后复位。详见[当日资产盘点](<../../../../../JobsProds/JobsIM/项目相关报告/资产盘点/README.md#jobsim-mobile-daily-parity-20261212>)。

- <span id="jobsim-ios-chat-tools-lifecycle-20261212">JobsIM iOS 聊天工具面板与列表联动</span>。来源为 2026-12-12 用户明确确认，状态 `confirmed`。每次进入聊天时创建并布局工具面板和内部控件，收在可视区下方。点加号只展开已布局的面板。面板出现和消失时输入栏与时间线同步调整，位于历史时保存当前阅读位置。移除聊天导航标题下方的多余横条，首条日期在滚回顶部时完整可见。有效录音松手进入原有语音发送流程，已提交但结果未知时沿用原消息标识确认。[现行需求 3.3.9](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-chat-composer-panels-20261127>)。

- <span id="jobsim-ios-contact-and-album-media-20261212">JobsIM iOS 待办发起人数、建群、星标和聊天媒体</span>。来源为 2026-12-12 用户补充确认，创建及更新于 2026-12-12，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的 iOS 客户端。联系人入口和底部 Tab 按待处理发起人计数，同一人可提交多份独立申请，仍有待处理则继续占一位。建群去掉重复空态，候选使用联系人主列表的获权目录，以原生编辑态圆勾多选。本人自动选中并加入，建成进入群聊，成员数量以实际加入状态为准，沿用受邀方的确认设置。星标在本人上方的主列表内展开和收起，普通索引组排除星标。位置在授权和明确确认后沿原消息发送。相册视频显示首帧和可暂停或继续的圆形百分比，分片按确认进度接续，未完成且已中断时仅保留首帧及左下角红圆白叹号。相册视频总量与时长没有固定业务门槛，继续校验格式、授权和存储容量。实现与验证分别记录在项目资产盘点。[联系人需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-contact-actions-and-groups>) · [聊天媒体需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-chat-composer-panels-20261127>) · [资产盘点](<../../../../../JobsProds/JobsIM/项目相关报告/资产盘点/README.md#ios-contact-inbox-and-chat-media-20261212>)。

- <span id="jobsim-ios-auth-settings-qr-20261128">JobsIM iOS 登录设置、诊断与个人二维码</span>。2026-11-28 用户明确确认，状态 `confirmed`。字号弹层确认按钮靠尾且带底色。登录前的服务器入口标出部署脚本动态注入，沿用连接验证。崩溃日志由独立模态入口承接，空态使用 Tips，批量删除只在编辑态显示。两种个人码账号就绪后提前生成并本地保存，维持独立用途及五分钟有效期。页面显示实时倒计时和本人头像，点码复制链接。[现行需求 3.3.16](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-auth-settings-qr-20261128>)。

- <span id="jobsim-mobile-profile-chat-polish-20261129">JobsIM 移动端导航、个人二维码与聊天交互</span>。2026-11-29 用户明确确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。iOS 次级页沿用本人 Swift 工程的 push／pop 封装，快速连点只进入一级。个人二维码短按复制当前链接，长按保存图片到系统相册，中心为当前头像和用户名。表情面板关闭即归位，有最近记录时每次先显示最近项。消息双勾只由已获权的真实对方回执驱动。完整行为见[现行需求 3.3.26](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#mobile-profile-chat-polish-20261129>)。

- <span id="jobsim-ios-qr-contact-request-20261128">JobsIM iOS 双码、诊断详情和好友申请附件</span>。2026-11-28 用户反馈，状态 `confirmed`。联系人码默认展开且不显示倒计时，现有短期授权仍适用；收文件码显示真实剩余时间，到期由服务端重新签发。扫码相机可从底部选择相册图。原长按复制条款于 2026-11-29 被[[#jobsim-mobile-profile-chat-polish-20261129|短按复制、长按存相册]]取代。崩溃日志标题动作横排，详情有独立标题和导出图标。添加朋友的返回固定写「返回」，好友申请用三列媒体预览和拖拽删除。[现行需求 3.3.17](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-qr-contact-request-20261128>)。

- <span id="jobsim-ios-auth-profile-contact-index-20261128">JobsIM iOS 认证、联系人、撤回和个人中心</span>。2026-11-28 用户明确确认，状态 `confirmed`。改 JobsIM 时先把确认内容写进需求再改源码。服务器入口改为「后端地址由部署脚本自动注入」，两类导入从本机 JobsIM 目录进入。可折叠分组标题统一字号，打开时才高亮。单条崩溃日志删除需确认，删空隐藏关闭图标。首次登录后立即拉取资料。撤回时限五分钟，长按显示余量，超时保留置灰入口。个人名片摘要和详情仅显示有值且获权的数据。个人中心 Tab 选中显示「我」，离开恢复头像和名称。联系人索引气泡用透明底，Swift UIKit／SwiftUI／Objective-C 新工程本地 Pod，Objective-C 老工程直接入主 target。[现行需求 3.3.18–20](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#mobile-auth-section-states-20261128>)。

- <span id="jobsim-ios-auth-import-history-feedback-20261128">JobsIM iOS 双文件导入与认证反馈</span>。来源为 2026-11-28 用户明确要求，状态 `confirmed`。服务器连接图标进入「导入」，部署地址与 CA 各占一条只读路径，首选 JobsIM 内的部署子目录，返回时用当前选择。成功用户名按已验证的服务器实例保留，模糊匹配并高亮；密码经用户选择才存在 Keychain，取消仅清除密码。认证错误在对应输入框上提示、描红和轻微摇晃。注册三框通过校验且密码一致才可提交，切换认证页使用触感和短音。[现行需求 3.3.21](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-auth-import-history-feedback-20261128>)。

- <span id="jobsim-avatar-auth-reusable-platforms-20261128">JobsIM 头像轮播与认证组件跨端复用</span>。2026-11-28 用户确认，状态 `confirmed`。头像下拉限制最大高度，成功展开触感和短声各一次。数据有任何视频即停自动翻页，增删重算，当前视频静音起播。相机和相册入口带图标。将头像与认证门在 Objective-C 新旧、Swift UIKit／SwiftUI、Flutter、React Native、Android Java／Kotlin、HarmonyOS 的 Demo 中复用。Objective-C 旧工程依旧集成源码，新工程与其他消费方用对应本地包。认证协议、登录成功历史和凭据由宿主负责。[现行需求 3.3.23](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#avatar-auth-reusable-demos-20261128>)。

- <span id="jobsim-mobile-visual-refinement-20261127">JobsIM 基础版移动端视觉细化</span>。来源为 2026-11-27 用户确认，状态 `confirmed`，适用三套原生移动端。移动端视觉维护以现有品牌、系统字体、语言回退和字号设置为基线，调整字体层次、间距和控件样式。现有功能和页面交互沿用各端逻辑，已明确提出的缺陷单独按基础版要求修正。[现行视觉要求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#mobile-visual-refinement-20261127>)。
- 本轮 iOS 单独确认的行为包括语音会话摘要、转场期间隐藏底栏、1 分钟头像视频、档案表单、用户名及有权阅读正文的模糊查询。以[基础版 3.3.13](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-previews-search-profile-20261127>)为当前合同。
- <span id="jobsim-profile-tabs-hidden-20261127">JobsIM 档案分组与会话隐藏</span>。2026-11-27 用户确认，`confirmed`。本人档案首组常开，之后各组点按标题展开收起。地址可手填或经授权填本次位置，扫码图标放在我的二维码右上角。隐藏会话先给出明确确认和恢复说明，归档保持消息全部列表首行。联系人及消息的 Lottie 以原静态图为停帧。[现行需求 3.3.12](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-profile-tabs-hidden-20261127>)

- <span id="jobsim-profile-focus-avatar-accounts-20261129">档案失焦保存、头像上传与账号切换</span>。用户 2026-11-29 确认，适用 JobsIM。签名失去焦点即保存，头像视频在用户名边显示中空环和上行动效，传输结束收起。视频后台准备与上传期间，定位和昵称编辑照常使用，按服务端确认更新。头像经服务端确认后按实例及账号在本机保存，本人联系人头像优先读取。用户于 2026-11-30 更新确认。切换列表账号行从右往左跟手滑动，达到阈值后以账号头像和短标题确认红底白字删除，仅移除本机条目。已登录账号验证或续期成功后在个人中心直接切换，凭据失效只提示。登录／注册／找回密码的居中页脚随已核实的服务器状态在品牌文案和连接提示之间切换。另确认保存的联系人码图片应能在同实例切换账号后经相册识别；不同用途须分别处理有效期。现行需求见 3.3.27。

- <span id="jobsim-splash-and-debug-reset-20261129">JobsIM 基础版开屏与调试归零</span>。用户 2026-11-29 确认，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。iOS 使用 Jobs Swift 开屏模块，用户确认的橙色朝阳与蓝色山脊默认图始终随包。后台可配置替换图，只有完整拉取并验证后才使用。用户于 2026-11-30 确认，JobsIM 隐藏右上倒计时按钮，保留原自动结束计时。iOS 调试设置的归零须先确认服务端清理，再清理当前实例本机登录后数据并退回登录页。现行需求见 2.11.8、3.3.28。

- <span id="jobsim-ios-chat-media-report-20261130">JobsIM iOS 聊天媒体与举报证据</span>。2026-11-30 用户确认，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。聊天底部称「相册」，选取视频、静态图及 GIF 后在消息内直接展示，媒体下方省略文件名。举报原因放进控件占位，紧接三列方形证据格，支持拖到底部红区删除及底部圆点翻页预览。举报标题带警灯，提交前用警察图标和二次确认。详见基础版 3.3.29。

- <span id="jobsim-basic-presence-20261129">基础版好友在线状态</span>。用户于 2026-11-29 确认，2026-11-30 更新，状态 `confirmed`，适用 JobsIM。单聊副标题、联系人和消息列表的好友头像区分在线、离线。在线用明绿，离线用暗灰并调暗头像，联系人列表本人标为「当前用户」。已接受且未拉黑的好友可读，群聊及陌生人不展示。状态由当前实例认证设备的前台租约得出。切换已登录账号时交接本机租约，其他设备的有效租约继续计入在线。现行条款见 3.3.30、3.3.31、9.2.4，交付状态以项目资产盘点为准。

- <span id="jobsim-ios-incoming-media-and-contacts-20261130">JobsIM iOS 好友申请、空聊天与联系人操作</span>。2026-11-30 用户确认，状态 `confirmed`，适用 JobsIM。收阅附件按发送顺序展示三列格子，可全屏分页。空聊天只显示背景和输入栏。消息列表无可显示摘要时留空，本人会话保留签名。切换已登录账号成功后通过 JobsToast 显示「切换账户成功」及动画勾。联系人分隔线从名称起画，好友行长按提供带图标的星标、聊天、删除与建群。建群从底部弹出联系人索引与多选，发起者还需选择至少两位好友；后续按成员权限维护群，退出需确认。首页搜索随列表滚动，完全离场时导航栏淡入搜索图标。见[现行需求 3.3.30](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-incoming-media-and-presence>)及[现行需求 3.3.31](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-contact-actions-and-groups>)。

- <span id="jobsim-deployment-source-layout-20261130">JobsIM 部署源码路径与页面入口</span>。2026-11-30 由用户部署日志定位并经隔离 MacOS 回归，状态 `verified`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。Web 和其他客户端现位于 `代码/项目代码/项目代码/`，后端与独立官网分别位于 `代码/项目代码/后端/`、`代码/项目官网/`。六系统部署在现行 Web 目录确实不存在时才兼容旧 `前端/` 路径，并在归零或启动前确认源码与锁文件。先交付网关联调资料。2026-12-19 根据用户要求扩展到三站，前端、后台和三个官网连同关键脚本通过 HTTPS 探测后再公布地址。工作流与测试入口按当前源码路径维护。见[现行需求 9.2.3](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#project-web-and-deployment>)。

- <span id="jobsim-ios-startup-contact-video-feedback-20261130">JobsIM iOS 开屏返回、联系人导航与视频首帧</span>。2026-11-30 用户确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。开屏结束后默认显示登录、注册或找回密码；未连接服务器时才自动打开登录设置，返回直接显示认证页。联系人标题保持居中，顶部搜索未离场时右侧只保留紧凑的添加按钮。好友申请上传附件时在发送按钮内显示循环上升箭头，确认成功时显示绿勾 Tips。好友申请收阅和个人中心下拉轮播优先展示视频首帧，原件独立下载，其他图片不排在视频后面。详见需求 3.3.17、3.3.24、3.3.28、3.3.30 和 3.3.31。

- <span id="jobsim-mobile-tab-badges-and-avatar-cancel">JobsIM 移动端待办与上传交互</span>。用户 2026-12-12 确认（confirmed），适用移动 Web、iOS、Android 和鸿蒙。联系人 Tab 数字只算收到的待处理申请，用户处理完最后一条后返回联系人。长按第二个「消息」Tab 触发振动和提示音，菜单尾巴指向该 Tab；「全部已读」只清当前账号的外层提醒，会话行未读数及服务器阅读状态保留，新消息重新计数。聊天页省略反复出现的只读提示，单个表情及表情混排都可在可写会话中发送。点击头像上传指示器，左侧「继续上传」，右侧「取消上传」。[现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#ios-chat-timeline-20261127>)。
- <span id="jobsim-ios-group-settings-and-friend-requests-20261201">JobsIM 群设置与好友申请</span>。2026-11-30 至 12-01 用户确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。好友申请可不附资料，附件换位后以新顺序发送。待处理分区可折叠，接受后移入「最近添加」。建群完成后立即进入群聊。群设置有头像、成员选择、四项权限、退出前确认。既有默认群与新群均显示实际成员数，默认成员可改名，验收需使用保留旧库的升级场景。联系人按有效昵称或用户名归类，重复同步和切换账号后仍不会把缺资料的占位关系渲染成空白「#」行。群搜索在本机查关键词、提及和日期，群输入支持结构化提及。见现行需求 3.3.17、3.3.30～32。

- <span id="jobsim-retire-product-demo-20261201">JobsIM 停用产品演示</span>。2026-12-01 用户确认，状态 `confirmed`。项目各端、服务及部署移除面向用户的演示入口和演示业务路径。真实离线缓存与正式待发按原账号保留，测试使用隔离夹具，保留历史验收证据。见现行需求 4.1、9.2.3。2026-12-24 用户确认新增[[40-项目记忆/JobsProds-产品工程总览#website-demo-20261224|官网独立三期互动体验]]，产品演示退役要求仍有效。

- <span id="jobsim-website-trusted-https-20261201">JobsIM 官网的展示与 HTTPS 信任</span>。来源为用户于 2026-12-01 对官网截图与导航的纠正，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。官网在测试、局域网和正式环境均使用 HTTPS。部署端另核验浏览器可用的信任，未受信时提供实例公开 CA、指纹、手动确认与重试入口。首页展示项目特色与版本方向。2026-12-22 用户确认所有官网顶栏与正文分组同步，原隐藏「版本与功能」的约定已被取代（`superseded`）。见[[30-工作流决策/软件项目开发与交付规范#website-page-jump|分组导航]]。此前右上角业务入口菜单已由[[40-项目记忆/JobsDocs-IM研究文档#jobsim-website-banner-controls-20261210|页头及扫码入口约定]]取代（`superseded`）。依据 JobsIM 现行需求 9.2.3。

- <span id="jobsim-ios-actions-and-error-details-20261202">JobsIM iOS 消息动作与诊断</span>。来源为用户 2026-12-02 真机验收，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。本人聊天直接置顶，多条上下滑切换。撤回从长按菜单进入底部确认，成功后在原位置重新编辑，举报用警察头像。联系人左滑为透明红色垃圾桶。联系方式表单白底取消，邮箱前缀和区号靠左。错误指出失败动作与已核实的理由，区分证书、网络、超时、业务权限、会话失效及续期结果不明。换号失败保留当前会话，未知建群继续原请求标识核对。见现行需求 3.3.33。

- <span id="jobsim-storage-todo-20261213">JobsIM 跨端移动数据库与排期</span>。来源为用户 2026-12-13 选型与排期要求，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。原根目录待办位置及仅共享规则的建议已被取代（superseded）。[工作排期](<../../../../../JobsProds/JobsIM/TODO/TODO.md>) 与[分项目提纲](<../../../../../JobsProds/JobsIM/TODO/README.md>) 集中在 `TODO/`。用户要求架构先行，已写入[总体架构设计草案](<../../../../../JobsProds/JobsIM/TODO/01-跨端移动数据库/00-总体架构设计/README.md>)。2026-12-15 用户明确启动实施。原定下周期开展调研和原型的排期意愿已进入实施（superseded）。仍须研究 SQLite、SQLCipher、GRDB、WCDB 的设计与公开问题，维护库 README、压测报告、根据正式测评自动更新的独立官网和同条件同行对比。工程选型为独立目录 [JobsMobileDB](<../../../../../JobsProds/JobsIM/JobsMobileDB/README.md>)，C++17 共享核心和版本化 C ABI，随包 SQLite，不依赖 WCDB，Rust 保留为对照探针。用户明确本轮鸿蒙保留编译结果，未做鸿蒙运行验收。当前为隔离原型，尚未切换 JobsIM。后续先读[实际证据](<../../../../../JobsProds/JobsIM/JobsMobileDB/项目相关报告/README.md>)及下条逐仓门槛。研发选择和限定实测为 scoped-verified，不等同生产验收。
- <span id="jobsbaseconfig-demo-testbed-20261213">JobsBaseConfig 实验与演示</span>。用户 2026-12-13 确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 下各前端语言 Demo，以及用户在 2026-12-15 明确指出的独立新工程 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`。清点子仓后还须按照维护结对索引单列新旧 OC 两个工作区，分别验证本地 Pod 与主工程直接集成、首页入口、编译和工作流。基础工程兼顾技术实验、验证与演示。用户明确要求通用移动数据库先在 JobsBaseConfig 全部子仓逐一接入、验证和压测，各子仓的该库 Demo 统一并入首页「数据库」Section，全部通过后最后接入 JobsIM。2026-12-15 用户明确要求立即接入并保持各工程编译及 [**GitHub Actions**](https://docs.github.com/en/actions) 流程可用，鸿蒙先保留编译结果。接入靶场不放行真实聊天数据迁移。见[逐仓验收表](<../../../../../JobsProds/JobsIM/TODO/01-跨端移动数据库/03-JobsBaseConfig演示与验证/README.md#subrepo-checks>)。
- <span id="jobsim-middleware-verification-20261220">JobsIMKits 与 JobsMobileDB 巡检、升级收尾</span>。用户 2026-12-20 明确，状态 `confirmed`，创建与更新同日。每次巡检或升级任一中间件，先核对实际消费路径，接口有变动则同步调用方。完成后用本轮包逐个编译 JobsIM、陈泉羽的学术服务平台、李林哲的啄木鸟维修平台、JobsBaseConfig 下全部工程。两组件测试报告分别写进自己的官网并验证站点构建。记录实测与阻塞，缺少工具链不能算编译通过。保留数据库三处同步规则。更新官网源码不含提交、推送或发布授权。 两项分别以超过 95 分为目标，理想 97～98 分，按证据实评。官网报告只列当期数据，不展示历史对比和开发版本。每项数字或术语旁用小于正文的蓝圈白问号，通俗说明取值原因、场景、单位和分位数。桌面悬停临时显示，移开收起，鼠标点击不固定。移动端轻点显示，再点问号或空白处关闭，保留宽松触控区域。

- <span id="jobsmobiledb-product-20261215">JobsMobileDB 独立产品线与三处同步</span>。用户 2026-12-15 明确，状态 `confirmed`。在 [JobsIM/JobsMobileDB](<../../../../../JobsProds/JobsIM/JobsMobileDB/README.md>) 维护独立产品线。产品内的[极简示例](<../../../../../JobsProds/JobsIM/JobsMobileDB/Examples/README.md>)只突出安装、调用和数据库行为，与基础工程的多功能靶场分开。后续修改同轮同步 JobsBaseConfig 全部靶场（含独立 OC 新工程）、JobsIM 客户端和产品内独立示例。均经本地包管理或构建工具接入，唯一例外是 OC 老靶场直接集成主目标。用户同日明确 Swift 工程只用 CocoaPods。UIKit、SwiftUI、JobsIM iOS 与独立 iOS 示例都从各自的 `JobsByPods/JobsMobileDB@Pods` 引入组件。此前 SwiftPM 接法已被替代（superseded），自动生成清单时也排除该组件，其他包不受影响。原“最后接入”对包接入已由三处同步取代，真实聊天库切换仍需独立验收。
- <span id="jobsim-website-2-20261213">JobsIM 三维官网与品牌图标</span>。用户于 2026-12-13 确认并创建，2026-12-24 更新，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。保留原站信息，用 [**Three.js**](https://threejs.org/) 地球和纸飞机接管两期的 `官网/` 与 `/website/`。用户于 2026-12-19 确认，鼠标移入地球区域时纸飞机沿轨迹绕一圈后停回原位，移入首屏入口二维码时仅当前码轻微放大，移开复原。保留拖动和放飞。2026-12-24 用户确认双页横向轮播取代三段文案（superseded）。左侧第一张为「让沟通跨端接续」，第二张为「数据库与版本」，自动轮播、支持横拖。右侧地球和飞机保持原有交互。互动体验里的机头随飞行方向改变。图标统一为用户截图中的蓝色气泡白纸飞机。旧版和 2.0 并行预览的要求已由用户在同日验收后取代（`superseded`）。移除旧站专属图片、切换逻辑、构建和部署引用，静态回退使用地球。[现行官网需求](<../../../../../JobsProds/JobsIM/JobsIM@1/需求/IM需求明细表.md/IM需求明细表.md#website-2>)。

- <span id="jobsim-website-pages-20261219">JobsIM 官网产品线与 GitHub Pages</span>。用户于 2026-12-19 明确要求，状态 confirmed，创建与更新于 2026-12-19，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。官网独立展示产品线和各端入口，「数据库与版本」中的桌面技术信息采用 GitHub 风格双色徽标。GitHub Pages 由 GitHub Actions 在每次推送主分支后自动更新，仅发布静态官网。用户同日确认继续自行推送并沿用自动部署。根 README 展示 [JobsIM官网](https://jobskits.github.io/JobsIM/)，主站直达同一发布包里的 [JobsIMKits](https://jobskits.github.io/JobsIM/JobsIMKits/) 和 [JobsMobileDB](https://jobskits.github.io/JobsIM/JobsMobileDB/) 官网。部署脚本也要随主站发布两个组件官网，三站在本轮网关同源互访。主站 JobsMobileDB 板块直接展示与「内部架构」共用的图示。前往两个组件官网时新开标签页。JobsIMKits 的单聊和聊天室演示均显示消息时间，Web 单聊语音接入方式直接展示在本页。配置 Pages 的单次授权不延伸至其他远程操作。[发布规则](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#website-pages>)。

- <span id="jobsim-website-databases-20261213">JobsIM 官网数据库与版本</span>。用户于 2026-12-13 确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。官网需列出移动端和浏览器前端实际使用的数据库及版本。2026-12-26 用户根据官网截图确认，「数据库与版本」下的双色技术徽标随产品清单同步。同日用户明确，原来所有端都显示徽标的做法已被取代（superseded）。仅有符合条件的导入时才展示平台，独占一行，内容多时在行内换行。没有可列框架时省略整行，不用横线占位。保留 Web／H5 的数据库信息。只写平台及其提供、项目实际导入的框架或模块，以源码中的 `import` 或等价导入为准。iOS 包括 UIKit、CallKit、PushKit、WebKit 等。2026-12-18 用户补充确认，官网还需单独介绍 JobsMobileDB，并在下方展示其[跨端架构图](<../../../../../JobsProds/JobsIM/JobsIM@1/README.md#jobs-mobile-db-architecture>)。根据源码、锁文件与内嵌引擎核对，分清系统提供的版本、访问库和库结构。变更时同步[官网数据库说明](<../../../../../JobsProds/JobsIM/JobsIM@1/官网/README.md#databases>)，实际发布和验收以项目资产盘点为准。
- <span id="jobsim-website-communication-faq-20261202">JobsIM 通信说明与常见问题</span>。用户于 2026-12-02 确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。仓库 FAQ 维护消息防丢、弱网去重、当前通信选型、是否采用 SIP、SIP 的使用现状及适用场景。官网说明底层协议各自的职责和收益，FAQ 按现状标明各端边界和实时通话规划。现行合同见[需求 9.2.3](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#project-web-and-deployment>)。
- <span id="jobsim-website-consultation-governance-20261210">JobsIM 官网咨询、后台治理和标准版部署授权</span>。用户于 2026-12-10 明确要求先更新相关需求与验收，再修改代码。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，状态 `confirmed`。本轮部署的官网、后台和用户端三张 HTTPS 二维码置于官网 Banner，码中央有图标、下方有名称，生成或加载失败则整组不可见。官网右下「联系我们」用 JobsIMKits，独立后台「官网咨询」收件及回复。设备信息、用户搜索、永久封禁、限时禁言、服务端截止和专用超级管理员申诉见现行治理合同。独立部署监控、六位推荐码及限时管理授权只归标准版规划，未获后台授权仍可使用普通聊天。2026-12-11 确认官网咨询可通过点击外部或焦点移出收起，重开保留未发送草稿，刷新丢弃草稿并通过访客 Cookie 恢复已发送历史。实现及验收状态以[需求明细](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#website-contact-kits>)为准。2026-12-11 用户补充：单条咨询最多 9 个文件，同一访客来源 IP 累计不超过 1 GB，双方最后发送后闲置 7 天清理会话、全部聊天和文件；面板标题前加 JobsIM 标志，「联系我们」前加 ☎️（confirmed）。2026-12-11 用户确认后台咨询列表和会话均用「刷新」，桌面回复区靠近底部并使用留白（confirmed）。 2026-12-11 用户确认官网联系按钮默认仅显示圆形电话图标，悬停时图标向左移动并在右侧露出「联系我们」，图标和展开区域均打开原咨询小窗（confirmed）。
- <span id="jobsim-website-banner-controls-20261210">JobsIM 官网 Banner 与页面控件</span>。用户于 2026-12-10 以实际官网截图确认。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`，状态 `confirmed`。Banner 标题和描述横排，二维码加载不压缩文案列，三张入口码悬停时均在各自上方预览。基础版标题右上改为红字黄边的「hot」，标准版和进阶版标题右上显示蓝字白边的「规划」。其中标准版持续显示「规划」的旧口径已于 2026-12-23 被取代（superseded），按[[40-项目记忆/JobsProds-产品工程总览#jobsim-editions-20261223|JobsIM 分期、官网与本地提交约定]]显示开发进度。2026-12-24 用户确认 JobsIM 右下角保留客服入口，首尾箭头在右侧页头下方，取代本项目旧左上角位置（superseded）。「项目特色」直达正文。「产品线」点击下拉，包含互动体验、版本与功能。新增「中间件」收纳 JobsMobileDB 和 JobsIMKits。工程自评去掉总分加法式，分项只高亮实得分。移除两个图表的可见缩放提示，保留缩放。部署 README 链接在部署图上方右侧，同步选中的系统。2026-12-13 用户确认「内部架构」的「查看 README 原图」与上方部署 README 链接右对齐，图示选择保留在左侧。2026-12-11 用户更新了官网的角标、扫码和导航规则（confirmed）。2026-12-24 用户更新角标样式，基础版保留小火焰 HOT，标准版「开发中」和进阶版「规划中...」用白底圆角对话气泡承托蓝字，紧贴各自版本名。产品线的设备插画悬停时使用 Three.js 动效。三张码位于 Banner 右下方，切出浏览器后保留已验证的图。页首只显示向下箭头、页中显示两个方向、页尾只显示向上箭头。单个箭头采用白色描边的圆形外框，读屏名称跟随语言。通信图标保留圆角框并缩小内留白，图表按节点类型使用有区分度的颜色，连线标签背景透明。2026-12-11 用户补充：有效横拖松手后立即切换，点击、纵向滚动和取消不切换。旧切图方式已由[[40-项目记忆/JobsDocs-IM研究文档#jobsim-website-2-20261213|三维官网]]的文案切换取代（`superseded`）。2026-12-11 用户确认官网页头右侧仅保留主题与语言，撤下「实例入口」菜单，部署二维码仍在 Banner（confirmed）。 2026-12-11 用户指出两处图表首次为空，确认按需加载期间需有可见占位，等待和失败应有反馈（confirmed）。

- <span id="jobsim-single-node-webrtc-20261203">JobsIM 单机同步及基础版 WebRTC 通话</span>。用户于 2026-12-03 确认，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。本轮限定单机，先更新需求，再统一原单的离线入队、查询及显式重试，分开数据库事务与 JetStream 确认等待，Android／HarmonyOS 前台使用 WSS 提示和游标补拉。基础版新增私聊面板的一对一前台 WebRTC 视频通话，现有 HTTPS 负责业务信令。多人、后台来电和电话网互通仍走各自专项。这条决定更新上条 FAQ 中的实时通话阶段，官网同轮同步基础版条目及实际验收范围。[现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#single-node-sync-webrtc>)

- <span id="jobsim-direct-calls-20261217">JobsIM 私聊语音和视频通话</span>。用户于 2026-12-17 明确要求，状态 `confirmed`，创建及更新于 2026-12-17，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。iOS 私聊的「语音通话」与「视频通话」入口相邻。语音和视频通话都由底部弹出全屏通话界面，挂断后回到原页面，不使用横向导航推入。前台应能收到对方的通话邀请。通话页面左上角不显示取消按钮，麦克风和摄像头仅首次使用各自申请系统权限。通话应抑制尖锐回授音。视频小窗可以拖动，点击放大为全屏，再点击恢复。已接通的语音通话在 App 退到后台时继续保持，不能因切换应用主动挂断。从多任务界面上划强退后，对端确认失联应自动结束并退出。发起语音或视频通话也算发送消息，双方聊天里要显示对应的通话记录。联系人里的群聊列表显示最新可见消息及其发送时间。iOS 模拟器语音通话应使用 Mac 系统麦克风，视频通话同时使用 Mac 系统麦克风和摄像头，不能把模拟测试音或测试画面发给对方。iOS 聊天背景图案更密集，整体斜向、错位排列。CLI 同时支持语音与视频，每次使用前按通话类型检测设备，条件不足时不启动通话服务。[基础版通话约定](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#single-node-sync-webrtc>)

- <span id="jobsim-message-reliability-20261225">JobsIM 消息升级范围</span>。来源为用户对消息可靠性评估表的明确批复，状态 `confirmed`，创建和更新于 2026-12-25，适用 JobsIM 基础版和标准版。保留现有消息内核，落实会话创建顺序、连续补同步、待发与普通附件恢复、聊天窗口和媒体预算。真机基线与服务时限分开核验。暂缓替换即时通讯底座、传输协议或数据库、平板专属双栏和批量租户发布。严格按点击顺序发布另议。
- <span id="jobsim-callkit-pushkit-20261225">JobsIM 系统来电封装</span>。用户于 2026-12-25 明确要求，状态 `confirmed`，创建及更新于 2026-12-25，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 与 Jobs iOS 基座。先在 Objective-C 新旧工程和 Swift 工程封装 CallKit、PushKit，再由 JobsIM iOS 复用封装接入系统来电。业务层不直接调用两个系统框架。三套 iOS 工程分别提供可操作的封装 Demo，JobsBaseConfig 名下其他工程无需同步接入或新增 Demo。

- <span id="jobsim-kits-20261203">JobsIMKits 宿主组件交付</span>。用户于 2026-12-03 确认名称及分工，状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。根目录的 JobsIMKits 可单独复制，提供一对一单聊与群聊聊天室两种组件，由宿主挂载并传入授权传输。JobsIM 服务独立部署。组件目录保留 README，官网介绍两个模块和接入方式。2026-12-18 用户补充确认，官网须说明宿主可按业务需求限制使用时长，授权分工见 [[40-项目记忆/JobsDocs-IM研究文档#jobsim-host-voice-20261217|宿主能力限制]]。基础命令行复用 JobsIM CLI，登录后可用 `chat 会话ID`。[[40-项目记忆/学术服务小程序#academic-jobsim-kits-20261203|学术服务部署接入]]
- <span id="jobsim-kits-native-20261204">JobsIMKits 原生语言组件</span>。用户于 2026-12-04 明确要求按目标语言提供原生接入，状态 `confirmed`，适用 JobsIMKits。iOS 提供 Objective-C、Swift 本地 Pod，Android 提供 Java、Kotlin 原生库，HarmonyOS 提供 ArkTS、仓颉原生模块。每种语言可单独复制至宿主，原生入口覆盖单聊与聊天室，复用由宿主授权的传输，Web 和 Flutter 继续作为接入选项。能力与验证范围以 [JobsIM 资产盘点](<../../../../../JobsProds/JobsIM/项目相关报告/资产盘点/README.md#jobsim-kits-native-assets>) 为准。

- <span id="jobsim-ios-networking-20261211">JobsIM iOS 业务网络与模板依赖</span>。用户在 2026-12-11 核对安装日志后明确要求 Swift 业务使用本人封装的 JobsNetworking 和底层 Alamofire，JobsIM 不接入 YTKNetwork 或 AFNetworking。状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。核对 Podfile 的直接声明及共享 JobsSwiftDSL／JobsSwiftBlock 的传递依赖。用户于 2026-12-12 补充，JobsIM iOS 的自有业务、传输和 UI 使用 Swift，AFNetworking、YTKNetwork 需从共享 JobsSwiftDSL／JobsSwiftBlock 的 podspec 和 SwiftPM 清单中移除，依赖验收同时检查源清单及实际安装图。独立 Objective-C 宿主组件按其原有语言合同维护。 [iOS 工程说明](<../../../../../JobsProds/JobsIM/代码/项目代码/项目代码/iOS/README.md#native-project-support>)

- <span id="jobsim-ios-pod-groups-20261217">JobsIM iOS 的 Pod 归属与测试</span>。用户明确要求，状态 `confirmed`，创建及更新于 2026-12-17，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM` 的移动端 iOS。仅本人生产或封装的 Pod 使用本地路径进入 `Development Pods`，Moya 等外部库及外部传递依赖由 CocoaPods 安装到 `Pods`。按实际归属判断，保留本人封装的 `BRPickerViewSwift`。`JobsIMCore`、`JobsIMStorage`、`JobsIMTransport` 均须在 `Podfile.deps` 声明 `:testspecs => ['Stability']`，配套各自的测试规格与用例。重复安装后核对实际分组与测试目标。

- <span id="jobsim-contact-pending-repeat-20261212">JobsIM 重复主动发起好友申请</span>。用户于 2026-12-12 确认，已有的待处理申请不妨碍同一发送人主动向同一收件人再发新申请。每次主动提交使用独立请求 ID，结果未知时沿用原请求 ID 和原提交内容重试。拒绝只结束选中的申请，接受一条后建立双向关系并结束同一对账号之间其余待处理申请，保留频率限制和拉黑约束。状态 `confirmed`，适用 JobsIM 各客户端和服务端。[产品合同](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#contact-relationship-contract>)

- <span id="jobsim-web-settings-ios-baseline-20261211">JobsIM 桌面 Web 与移动 H5 设置</span>。用户于 2026-12-11 明确区分桌面浏览器和手机 H5，并要求本轮重做桌面设置、移动 H5 以其已测试的 iOS 端为主要对齐基准。状态 `confirmed`，适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM`。先依据 iOS 实际设置分组、入口和控件行为对齐，浏览器保留独立的历史、触控和平台能力边界。 [现行需求](<../../../../../JobsProds/JobsIM/需求/IM需求明细表.md/IM需求明细表.md#web-settings-desktop-h5>)

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>

<span id="jobsim-runtime-native-20261117">2026-11-17运行与原生限定收口</span>（来源：用户继续完成本轮回归的授权及项目中央原件；状态scoped-verified）：当前源码由原MacOS入口实际重建并接续原a4，原数据／部署身份／CA保留、加密备份解密验真；当次严格CA健康、bootstrap、首页与B3资源均200，生产未造测试账号。后续任务先读当前根目录的`项目相关报告/实现进度/20261116-剩余能力闭环/README.md`与资产表，不据旧“在接／仅编译”重复开发。iOS122原生＋1演示UI通过；Android150输入、54 JVM、同包本地102=86过／16环境跳过及独立3 HTTPS通过，新增OS可信根别名、待写字节预算、同physical库probe和global迟到回填修复均有原生反例；CLI135过／2环境跳过。Harmony70输入双unsigned HAP仅构建，NAPI／签名设备未验；Web真实HTTPS改密7链通过，但旧09双tab失败仍未归因，新增10轮未复现不当修复。自有测试域及模拟器已精确停止且保数据；4GiB仍是宿主新重型验证门禁，不机械套作手机功能门槛。完整I／243项、物理真机／断电及全端合格收讫保护实链继续单独验收，不按历轮数量累加。
