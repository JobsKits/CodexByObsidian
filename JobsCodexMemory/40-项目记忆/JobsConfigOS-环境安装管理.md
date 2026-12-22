---
type: project-memory
status: active
scope: cross-platform-environment-management
repository: /Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS
source: 2026-11-16 用户要求将 REA 加入新系统默认环境，并为新系统配置与 JobsMacEnvVarConfigs 增加可多选的安装／卸载面板及终端卸载入口
created: 2026-11-16
updated: 2026-12-22
tags:
  - codex-memory
  - project
  - macos
---

# JobsConfigOS 环境安装管理

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、需求与入口边界](#confirmed-scope)
- [二、源码行为与维护合同](#lifecycle-contract)
- [三、限定验证基线](#verification-baseline)
- [四、Indra OCR 终端入口](#orc-offline-cli)
- [五、新系统配置多平台目录](#multi-platform-bootstrap)
- [六、八平台图形管理入口](#platform-gui-managers)
- [七、八平台安装卸载统一目录](#paired-platform-uninstall)
- [八、新系统配置源码与成品按功能收拢](#cohesive-bootstrap-layout-20261118)
- [九、终端视频转换显示进度](#video-conversion-progress-20261120)
- [十、终端环境安装面板目录](#environment-panel-layout-20261123)
- [十一、macOS 环境配置播放器](#macos-player-iina-20261123)
- [十二、JobsSoftware 文件拆分与合并 GUI](#jobssoftware-file-parts-gui-20261124)
- [十三、终端下载中断清理](#download-cancel-cleanup-20261125)
- [十四、终端内网穿透的编号与生命周期](#tunnel-terminal-lifetime-20261126)
- [十五、终端浏览器整页截图](#jshot-20261201)
- [十六、环境仓工具链兼容](#environment-toolchain-upgrade-audit-20261210)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

> 当前总行数：93（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

保存本项目已确认的入口边界和当前交付基线；后续修改继续同步各仓根目录 `项目相关报告/` 下的资产表。

## 一、<span id="confirmed-scope">需求与入口边界</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户确认（2026-11-16）：仅本轮 macOS 范围。REA 纳入新系统环境；新系统配置和 JobsMacEnvVarConfigs 分别提供安装／卸载面板，允许多选自定义组件，并补终端反安装脚本。原有终端安装方式保留，不用 GUI 替换。
- 当前实现（source-verified）：REA 阶段只安装官方 `rea-agents` 包，客户端 MCP／Skill 注册和分析引擎按需另外配置。环境子仓原根安装器及快捷入口继续独立使用；面板实施未替换它们，并行的 OCR 任务后来增量扩展根安装器命令登记，不能再把当前根安装器称为实施前字节不变。2026-12-07 增设 [[#new-system-skills-cli-20261207|Skills CLI]] 第八阶段后，REA 顺延为第十一阶段。
- <span id="new-system-skills-cli-20261207">MacOS 新系统配置加入通用 Skills CLI</span>。用户于 2026-12-07 明确要求通用 npm 包 `skills`，并要求检查指定路径的 App 和 `npm` 搜索，状态 confirmed。适用 `JobsConfigOS/🆕新系统配置/MacOS`。终端和管理面板共用受管后端，面板搜索 `npm`／`npx` 可找到 `Node.js (npm / npx)` 与 `Skills CLI (npm / npx)`。按需安装 `skills` 工具，来源仓库由用户运行 CLI 时自行选择。现行 App、源码与验证状态见 `JobsConfigOS/项目相关报告/新系统配置安装管理资产盘点.md`。
- <span id="new-system-jobsskills-20261207">旧方案：从指定仓库浏览和安装技能</span>。这是先前根据截图的解读，用户于 2026-12-07 澄清工具需求后已替代（superseded）。现行方案见 [[#new-system-skills-cli-20261207|通用 npm Skills CLI]]。
- 2026-11-16 初版有两个独立 App，分别位于父仓根 `【MacOS】🧰新系统配置管理.app`、环境子仓根 `【MacOS】🌍环境配置管理.app`。两仓各自保有完整的源码、翻译与构建入口。初版位置已替代（superseded），现行目录见 [[#cohesive-bootstrap-layout-20261118|新系统配置]] 与 [[#environment-panel-layout-20261123|终端环境安装面板]]。
- 2026-11-16 初版终端反安装包为父仓根 `【MacOS】↩️卸载新系统配置.command/` 和环境子仓根 `【MacOS】卸载终端环境.command/`。两仓受管后端均使用完整同名包 `【MacOS】环境管理后端.command/`，父仓后端随原新系统安装包维护。初版卸载包位置已替代（superseded），现行目录见 [[#paired-platform-uninstall|八平台安装卸载]] 与 [[#environment-panel-layout-20261123|终端环境安装面板]]。

## 二、<span id="lifecycle-contract">源码行为与维护合同</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="native-terminal-command-names-20261210">JobsMacEnv 原生命令名边界</span>。来源为用户 2026-12-10 要求解除 `df`、`code`、`dart`、`git` 同名冲突，状态 confirmed，适用 JobsMacEnv 终端。项目入口分别为 `jdf`、`jcode`、`jdart`、`jgit`，四个原名恢复原生解析。Git 动态选路在终端由 `jgit` 显式启动，Sourcetree 原有显式挂载沿用。目录共享和编辑器保留安装组件 `cmd-df`、`cmd-code` 的收据归属，只迁移确认属于 Jobs 的旧短命令。现场验收见环境安装管理资产盘点。
- <span id="list-feature-toolchain-20261205">list 功能按实际操作自愈工具链</span>。来源为 2026-12-05 用户基于内网穿透缺少 ngrok 的反馈，状态 confirmed，创建及更新于 2026-12-05。适用 JobsMacEnvVarConfigs 的全部 list 菜单入口。用户确认执行后，在当前功能中体检所需工具，复用健康候选，自动补齐可安装缺项并复检后续行。查看、停止、取消与纯文字清单不引入无关工具安装。首次第三方账号授权与系统权限仍由本人按当前入口完成。通用依赖原则沿用 [[30-工作流决策/工作流决策#dependency-self-healing|必要依赖自动补齐]]。
- <span id="terminal-install-fzf-health-20261202">快捷安装须准备可运行的 fzf</span>。用户于 2026-12-02 发现另一台 Mac 同步后 `list` 缺少 fzf，确认同步前必须补齐并验证实际筛选。用户于 2026-12-10 明确跳过 Homebrew 全局更新时应复用健康 fzf，替代原「已有时定向升级」规则（superseded）。当前只在缺失或不可用时安装或修复并复检。适用于 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs` 的根环境同步，状态 confirmed。缺失 JDK 仍独立选择，已选择安装的 JDK 须复检主版本和可运行性。`list --plain` 只读取文字清单。
- <span id="terminal-install-intro-20261211">根环境安装器的内置自述</span>。用户于 2026-12-11 根据运行截图确认，创建及更新于 2026-12-11，状态 confirmed。适用 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs` 的根环境安装入口。内置自述的章节仅保留「一、同步位置」和「二、流程」，同步位置说明原生 Shell 同步 `scripts/`，同步后的脚本可独立运行，也可通过 `list` 搜索并运行。流程使用「Homebrew健康体检」。
- <span id="update-download-progress-20261214">脚本下载进度单行刷新</span>（2026-12-14 创建／更新，用户明确要求，confirmed）。下载量和可信百分比在终端原位刷新，行尾持续旋转，增量不逐行打印。无可信总量时只报可观察数据。警告、错误和最终结果单独保留，识别下载失败与已停用项目。此规则写入 `jobs-macos-shell`，适用于 Mac 终端、Finder 以及[[40-项目记忆/MacOS-Finder-扩展体系#extension-folder-labels-20261214|Windows 桌面右键 update]]，各平台维护自己的工具链。

- <span id="paired-update-20261129">Finder 与终端 update 同轮维护</span>。用户于 2026-11-29 明确要求，状态 confirmed，适用于 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension/【MacOS】更新开发环境（update）` 的 Finder 更新和本仓 `scripts/【MacOS】update.command` 的终端入口。任一侧改动同轮对账和同步共同行为，独立维护入口所需的宿主与寻址。终端中升级成功的完成行绿色加粗，文件日志保留纯文本。执行规则归 `jobs-macos-shell/系统右键菜单双端与独立安装规范.md#environment-update-exception`。
  - <span id="update-system-wait-20261216">macOS 系统更新保留自动安装与等待保护</span>。用户于 2026-12-16 明确选择（confirmed）。终端与 Finder 的 `update` 保留 `softwareupdate --install --all`，继续自动安装全部可用系统更新。等待必须有上限，避免系统更新长时间阻塞后续开发工具。限时数值由脚本维护。
  - <span id="update-pub-cache-feedback-20261130">Dart pub 缓存修复的下载反馈</span>。用户于 2026-11-30 要求下载期间有终端反馈，状态 confirmed。两套 `update` 在缓存修复开始时说明可能下载和解压，执行期间定时显示实际用时并转发可用的 Dart 输出。提示同步写入纯文本日志，完成或取消后停止。验证状态见 OS@Extension 右键菜单资产盘点。
  - <span id="update-pub-cache-opt-in-20261201">Pub 缓存默认保留</span>。用户于 2026-12-01 重申两个入口结对，并为节省重复下载的带宽确认按键约定（confirmed）。直接回车保留缓存并继续更新，任意字符加回车先执行现有的 Pub 缓存修复，再更新。先前每次自动修复的行为已替代（superseded）。选择修复后沿用原下载反馈，规则归 `jobs-macos-shell/系统右键菜单双端与独立安装规范.md#environment-update-pub-cache`。
- <span id="android-sdk-highest-stable-20261128">Android SDK 升级选最高正式平台</span>。用户于 2026-11-28 标注正式 SDK 37.2 并明确要求将平台升级到最高级别，状态 confirmed，创建及更新 2026-11-28。适用 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs` 的 `scripts/【MacOS】update.command`。环境升级从稳定目录按数字比较主、次版本，安装当前最高正式平台；多个 SDK 版本由 Android SDK 管理器并存，各 App 通过 Gradle 分别固定其编译 SDK。
- 面板默认空选；搜索／多选、计划预览、安装和卸载确认；整批 ID 交给后端处理依赖顺序，不能逐 ID 启动造成公共依赖预检误拒。目录协议为四列 TSV，执行事件与目录分开。
- 收据记录归属、安装后指纹和原件；卸载恢复本工具实际变更。旧安装缺凭据、对象被用户修改、未知引用或共享依赖仍存时保留并返回未完成，不把目录存在或旧收据存在当作工具健康。
- 命令安装按需补公共支持；卸载发生部分失败时按真实加载关系保留仍被引用的基础模块。旧安装器不参加新事务锁，避免同时运行，发布前继续做指纹复检。
- 两面板均有十语与三主题、独立偏好、日志、手动滚动暂停追尾、后台状态栏及忙碌退出保护。新装 Homebrew 明确选择位置；系统路径使用保留的终端权限流程，不在后台等待密码或失败后暗换路线。
- 2026-11-16 用户进一步确认（confirmed）：针对 Node 缺库不能只报健康检查失败；已授权的当前任务必要依赖应自动定位、补齐／修复、刷新并复检，环境可用后自动续行。只读查询与卸载不触发修复；确定的权限／认证等外部阻断仍如实报告，不原样盲循环。全局专项原则见 [[30-工作流决策/工作流决策#dependency-self-healing|依赖链条件式自愈]]，具体实现与真实环境结果以项目资产表为准。
- 新系统实际安装可发出协作停止请求：当前安全步骤结束后停止后续组件，等待和退避可取消；不强杀包管理器、不自动撤回已完成变更。环境配置部署／卸载不传入系统安装专用停止参数。

## 三、<span id="verification-baseline">限定验证基线</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 2026-11-16（scoped-verified）：新系统基础 42 组件，45 组生命周期／自愈／终端 PTY 与真实 semver 测试通过；后续两行指纹批量化小修改另做新旧原始输出及 5 种状态摘要兼容验证。环境当前 50 组件（含并行接入的 OCR），固定源码隔离回归 44 项重跑通过，覆盖文件部署／恢复；终端卸载另有真实 fzf＋假后端的 11 个 PTY 场景，未执行 OCR 依赖或模型。
- 两 App 为 macOS 13 部署目标的 `x86_64 arm64` 通用包；签名、157／153 份运行资源一致性、97 键×十语三主题原生控件检查和中文空格路径独立复制诊断通过。新系统停止联动使用真实 AppKit 事件循环与有界假工作进程，环境面板保留受控忙碌状态检查；不等同真实鼠标或业务安装验收。
- 本机限定实跑（scoped-verified）：Node 的 simdutf ABI 缺库已用官方匹配修订包修复，实际 Node `v26.13.1`；原全局 npm `12.2.2` 的 1953 个文件／链接与备份一致。REA `6.9.0` 官方包已安装至独立用户前缀，版本、帮助、新登录终端、重复执行及 installed 收据／指纹一致性通过；未额外装 ABI 37，未自动注册客户端 MCP／Skill 或安装分析引擎。
- 本轮面板任务未在真实用户环境运行全量环境同步／反安装，未把原生控件检查等同人工鼠标验收；计算机界面控制通道超时。并行 OCR 定向部署的实跑结果保留在环境仓资产表，本轮只验证其打包及文件生命周期。实际平台下载、权限授权、另一台 Mac 与旧环境接管继续以最新资产表为准。

## 四、<span id="orc-offline-cli">Indra OCR 终端入口</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 用户明确要求（2026-11-16，confirmed）：在 `JobsMacEnvVarConfigs` 加入 `pip install indra-ocr` 的离线识别能力，终端命令使用 `ORC` 拼写、不区分大小写；保留八种组合，不能自行纠正为 `OCR` 而遗漏用户命令。
- 实现位置为环境子仓 `scripts/orc.command/`；根安装器、zsh 入口和 `list` 同步接线，分项后端登记规范 `cmd-orc`。源码组件数为50，旧App包仍49，本次终端任务未重建GUI。工具使用独立 `jobs-orc/venv`，默认模型缓存为同数据目录的 `models/`，仅注入本工具进程，保留显式 `HF_HOME`／`HF_HUB_CACHE`。
- `--install` 只准备工具，不预下载模型；首次实际识别按需下载，`--offline` 同时禁止环境安装与模型联网。已就绪环境不更新Homebrew或pip，stdout保留识别正文，提示与日志走stderr。
- 2026-11-16（scoped-verified）：本机Apple Silicon真实安装indra-ocr 1.1.2与依赖检查通过；在线样张与禁止网络进程中的严格离线识别均退出0、正文逐字节一致。接线17项、终端配色17场及后端50组件生命周期44项隔离通过；其它Mac、数学模型及GUI新包未验，最终运行态与源码差异查项目资产表。


## 五、<span id="multi-platform-bootstrap">新系统配置多平台目录</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- <span id="setup-site-20261222">新系统配置官网</span>。2026-12-22 用户明确要求新增官网，confirmed，当日创建与更新。`/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/🆕新系统配置/官网/index.html` 属于 JobsConfigOS 仓库。三维预览按八个平台切换安装计划，网站只展示预览命令。[新系统配置官网](https://jobskits.github.io/JobsConfigOS/)由 JobsConfigOS 独立发布。2026-12-22 经用户授权启用 Pages，发布源为 GitHub Actions，已核验线上七个公开文件与总首页入口。

- 来源：用户于2026-11-17明确要求将原 `【MacOS】🆕新系统配置.command` 目录改为 `【MacOS】🆕新系统配置`，内按操作系统分目录，并以学术服务平台 `部署/` 的平台集合为范围；状态 confirmed。新根名称保留用户指定的 MacOS 前缀，不把它解释为只支持 MacOS。
- 平台集合为 MacOS、WindowsOS、Ubuntu、Debian、RockyLinux、Alpine、AlibabaCloudLinux、FreeBSD；学术项目的 Windows 目录在这里用 WindowsOS 命名。该要求覆盖系统环境初始化，不表示在配置仓复制业务部署，也不将 Apple 专属能力假装为跨平台可用。
- MacOS 原完整包位于 `【MacOS】🆕新系统配置/MacOS/【MacOS】🆕新系统配置.command/`，原组件后端随包迁移，卸载与面板构建引用同任务同步；原“仅本轮macOS范围”只描述2026-11-16任务，已由此次明确平台扩展补充。
- 2026-11-17（scoped-verified）：MacOS迁移后46组生命周期隔离回归通过，42项四列目录及计划、中文空格复制与工程外启动寻址通过；真实整机安装/卸载未执行。现成App本轮未重建，保留自身包内旧布局资源；源码构建器采用新布局。新平台为WindowsOS 20项组件、Unix每平台9项基础组件；macOS PowerShell 7的45项Windows隔离断言与6平台204项Unix隔离断言通过，未冒充目标系统原生验收。各新平台的最新实现与实机边界以项目根 `项目相关报告/新系统配置多平台资产盘点.md` 为准，不从MacOS结果推定其它系统通过。

## 六、<span id="platform-gui-managers">八平台图形管理入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：2026-11-17用户明确要求核心脚本更新后同步更新新系统配置管理App，并认为各平台都应提供GUI；状态confirmed，适用范围为本项目八个平台。此要求补充前一节仅交付CLI的任务范围，今后维护本工具要核对对应GUI和包内资源，保留原终端入口。
- MacOS实际App当前路径为 `【MacOS】🆕新系统配置/MacOS/【MacOS】🧰新系统配置管理.app`，父仓 `安装面板/`保留AppKit源码和构建器；构建器默认输出同一路径。旧笔记中的“父仓根App”位置及“迁移后未重建”描述为历史状态，已由本节取代。源码、产物与目标系统实机分别验证，不能把修改源码等同已更新运行中的旧进程。
- 平台实现采用已有后端与原生桌面能力：WindowsOS使用PowerShell／WinForms管理器，六个Unix平台各有启动入口并共用Tcl/Tk管理器；无桌面服务器仍用CLI。主题／语言为用户偏好，组件勾选只属于当前会话；平台不具备的Apple能力不伪造成可安装项。
- 来源：用户于2026-11-17进一步明确交付不能只有App，要求新系统Mac管理器具备可读源码和至少可直接打开的Xcode工程；状态confirmed。工程在 `【MacOS】🆕新系统配置/MacOS/【MacOS】🧰新系统配置管理.xcodeproj`，直接引用父仓现行Swift源码，保留独立CLI发行构建；源码采用统一@main入口。Debug原生构建／ad-hoc签名／自检与控件冒烟通过，发行App同任务重建并核对源码摘要；无真实系统安装。环境子仓源码虽存在，旧App缺收据的未核实边界不由此任务覆盖。
- 用户于2026-11-17明确所有平台GUI都须源码＋成品双交付；已从原任务证实昨天新增两Mac面板，今天扩展7平台，共9套。当前有独立源码／产品ZIP、逐文件manifest与校验清单，工具在父仓安装面板/PackageGuiDeliverables.py；Windows新增真实AnyCPU/net472启动EXE及完整源码工程，依赖邻接GUI资源；Unix为Tk运行包。环境App也已补构建收据并重建，先前“旧App无收据、未核实”的限定不再作为当前成品状态；实际范围、证据和目标平台未验边界见项目根GUI源码与成品交付审计。
- 最新组件数量、GUI交互、授权、后台能力差异与验证结果统一查看项目根 `项目相关报告/新系统配置多平台资产盘点.md` 及 `新系统配置安装管理资产盘点.md`，不沿用历史计数或推断其它系统实机通过。

## 七、<span id="paired-platform-uninstall">八平台安装卸载统一目录</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源：2026-11-18 用户要求把根目录 MacOS 卸载包归入 `🆕新系统配置/`，并指出单一 MacOS 卸载不足以覆盖已扩展的操作系统；状态 confirmed。当前平台集合为 MacOS、WindowsOS、Ubuntu、Debian、RockyLinux、Alpine、AlibabaCloudLinux、FreeBSD，不扩大解释为任意 OS。
- 当前目录以实际 `🆕新系统配置/` 为准；前文 `【MacOS】🆕新系统配置/` 外层路径及根目录单独 MacOS 卸载包位置 superseded。MacOS 卸载与安装包同放 `MacOS/`，WindowsOS 沿用 PowerShell/CMD，六 Unix 平台各有原生 sh 专用卸载包，均转交各自唯一受管后端。入口不得用参数切换到安装或绕过原有收据／确认；无参或空组件不隐式全选。
- 外部构建／打包路径随当前目录更新，既有 Mac App 包内自包含的旧路径合同保留，不因 CLI 移动推断现成 App 失效。本任务不重建 GUI 或重打历史交付物，真实系统卸载亦未执行；实现与限定测试以根 `项目相关报告/新系统配置卸载入口资产盘点.md` 为准。

## 八、<span id="cohesive-bootstrap-layout-20261118">新系统配置源码与成品按功能收拢</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源：用户于2026-11-18指出仓根 `安装面板/` 与 `交付产物/` 显得散落，并明确接受收进 `🆕新系统配置/` 及同步工程／构建引用；状态：confirmed（目录边界），实施验收以本轮项目报告为准。适用仓库为 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS`，不自动改其它仓或环境子仓。
- Mac原生面板的目标源码／资源／构建入口统一位于 `🆕新系统配置/MacOS/安装面板/`，与同层App及Xcode工程对应；多平台源码与成品归档归 `🆕新系统配置/交付产物/`。功能目录内原有 `安装面板/` 是六Unix平台共享Tcl/Tk实现，保留其职责，不与Mac原生源码合并。
- 当前目录已按上述布局生效（2026-11-18，scoped-verified）；Xcode工程、资源准备和打包入口按新位置引用。现有发行App与历史ZIP保留原字节，不能据此推断已刷新为当前后端资源；当前构建、源／成品差异及验证边界集中到 `JobsConfigOS/项目相关报告/新系统配置卸载入口资产盘点.md#panel-paths`。
- 来源补充：2026-11-18 用户明确由本任务一起完成面板路径修正；状态 confirmed。按现有新布局收口构建／打包／Xcode与说明，14组归档夹具通过，当前App的179份资源、签名、源码摘要和只读自检通过；未修改GUI或重建App。无需等待其它任务，亦不把当前资源核验当作今日重新构建。
- 前面各节关于仓根 `安装面板/`、仓根 `交付产物/` 的位置描述为历史位置（superseded）；其中的旧验证事实保留，不代表迁移后的路径已验。实际迁移需一并修正相对寻址、Xcode输入、构建／打包器和文档引用，并核对Swift源码与既有成品原字节保全；不以整理执行真实安装／卸载或系统配置变更。

## 九、<span id="video-conversion-progress-20261120">终端视频转换显示进度</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-20 要求 `mp4 本地视频路径` 这类视频转换在耗时较长时显示实时进度。状态 confirmed，创建／更新 2026-11-20。适用仓库为 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs`，保留 `mp4` 短命令和共用转换入口。源码、本机终端副本及 App 随包状态见该仓环境安装管理资产盘点。

## 十、<span id="environment-panel-layout-20261123">终端环境安装面板目录</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-23 明确要求集中管理安装面板文件，适用仓库为 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs`（confirmed，创建／更新于 2026-11-23）。
- `安装面板/` 统一存放面板源码、翻译、构建入口、`【MacOS】🌍环境配置管理.app`、`【MacOS】环境管理后端.command/` 与 `【MacOS】卸载终端环境.command/`。`【MacOS】install.command/` 与 `scripts/` 继续作为仓库根的终端安装与命令入口。
- 路径变更需同步构建、资源打包与卸载入口的相对寻址，并更新项目说明及 `项目相关报告/环境安装管理资产盘点.md`。发行 App 使用包内资源。源码、成品及运行验收以资产盘点为准。

## 十一、<span id="macos-player-iina-20261123">macOS 环境配置播放器</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-23 确认将 JobsGenesis 内的 macOS 环境配置播放器由 VLC 换为 [**IINA**](https://iina.io/download/)，单独安装使用 `brew install iina`。范围包括新系统配置、终端环境安装与更新、Finder 桌面更新源码及软件下载入口（confirmed，创建／更新于 2026-11-23）。
- 用户于 2026-11-24 确认本机 macOS 常见本地视频的默认打开 App 使用 IINA（confirmed）。本机已核验 MP4、MKV、MOV 等格式的系统文件关联，MP4 测试文件由 IINA 实际打开。

## 十二、<span id="jobssoftware-file-parts-gui-20261124">JobsSoftware 文件拆分与合并 GUI</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-24 要求将 JobsSoftware 的两个文件分卷脚本收进同一个功能目录，同时保留可独立运行的两个 `.command`。状态 confirmed，创建／更新 2026-11-24；适用仓库为 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】⏬JobsSoftware`。
- 聚合 App 顶部切换「文件拆分／文件合并」，路径可手输、选择或拖入，下方提供「开始」和日志。拆分执行期间可以切到合并并启动合并。源码、交付成品和验证状态见该仓 `项目相关报告/文件拆分合并资产盘点.md`。

## 十三、<span id="download-cancel-cleanup-20261125">终端下载中断清理</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源为 2026-11-25 用户明确要求下载中止后删除未完成文件，并在自述写明停止方式。状态 confirmed，创建及更新于 2026-11-25，适用于 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs` 的终端 `download`。
- 下载中按 `Ctrl+C`，清理本轮未完成的媒体及分片，保留已有文件和同轮已完成项目。`auto` 收到取消后结束，普通失败可按现有配置兜底。脚本、自述与本机和 App 随包验证见该仓 `项目相关报告/环境安装管理资产盘点.md`。

- <span id="download-web-video-20261214">网页视频下载与归档</span>（用户于 2026-12-14 明确要求，状态 confirmed，创建及更新于 2026-12-14）。适用同一环境仓的 `scripts/【MacOS】download.command/` 与其中的 WindowsOS 独立命令包。两端 `download` 均应接受网页本身的地址，查找播放器中未明示的视频，包含页面动态载入的媒体。用户已在原网页登录时，优先复用浏览器已授权的现有标签页，保留登录和播放状态，避免另开无痕或临时窗口要求重复登录。默认单个视频直接保存，同页多个视频放进同一文件夹并各自保留。交互下载首次输入 `download URL`，每轮结束后询问是否继续，允许直接粘贴下一条网址，无须再次输入命令。用户于 2026-12-14 明确纠正网址输入规则，首次和后续均将空回车、纯空白及无效地址视为不合法，反复询问直到输入有效网址。用户主动退出用 `Ctrl+C` 或关闭终端。首屏脚本自述仍按回车确认。沿用上面的中断清理约定。

## 十四、<span id="tunnel-terminal-lifetime-20261126">终端内网穿透的编号与生命周期</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-26 确认。适用于 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs` 的 `list → 内网穿透`，状态 confirmed，创建及更新于 2026-11-26。
- 临时公网映射优先用可输入的短数字编号。在账号允许的域名下，编号可用作实际子域名。
- 关闭运行终端时提供结束共享或保留后台的选择。后台共享可从新的终端结束，关机或重启后需手动重新开启。当前实现及验证见该仓 `项目相关报告/环境安装管理资产盘点.md`。

## 十五、<span id="jshot-20261201">终端浏览器整页截图</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源为 2026-12-01、2026-12-06、2026-12-10、2026-12-11 及 2026-12-18 用户要求，状态 confirmed，创建于 2026-12-01，更新于 2026-12-18。适用仓库为 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs`。
- 用户于 2026-12-11 明确要求按浏览器实际可打开的内容确定截图范围，接受 `file:///` 等浏览器地址和对应本地页面，覆盖浏览器呈现的完整滚动内容。此前只接受 HTTP／HTTPS 的入口限制已被此要求替代。
- `jshot` 和 `list → 网页整页截图` 询问浏览器地址或本地文件，空输入或无法识别的格式继续询问。保存位置可以输入或拖入，回车使用当前用户的系统桌面，输出为 PNG 长图。
- 2026-12-18 用户确认交互截图保存成功后留在 `jshot`，直接等待下一个网页或本地文件，无需回到 `list` 或重复确认首屏。
- 用户于 2026-12-06 明确要求网址输入后使用 fzf 询问是否展开折叠内容。2026-12-11 确认「展开折叠内容」优先使用用户已经打开的 Chrome 标签页，保留登录与当前页面状态。经 Chrome 远程调试授权后展开原生 HTML `<details>` 并截图。用户同日要求远程调试尚未开启或首次连接失败时自动打开 `chrome://inspect/#remote-debugging`。交互运行每轮尝试打开一次，失败时提示手动打开，用户在 Chrome 中启用并允许连接。终端保持本轮，回车复检或重连，按 `Ctrl+C` 取消。
- 连接后优先采用唯一的完整地址匹配。交互运行没有完整匹配或存在多个匹配时，用 fzf 选择相同主机名的现有标签页或重新查找，候选隐藏查询参数和片段的值。已选现有页面沿用实际地址和当前状态。没有完整匹配时，还可进入「从其他已打开的网页选择」，在隐藏查询参数及片段值的列表中手动选择不同主机名的 HTTP 或 HTTPS 标签页。也可显式在同一 Chrome 会话中新开输入地址，待页面跳转并就绪后回车截图。非交互运行须连接成功且存在唯一的完整匹配。独立浏览器仍可单独选择展开。配置页支持逐层返回，实际验证与随包状态以资产盘点为准。
- 先前已同步本机命令及菜单，并用 Playwright 与本机 Chrome 验证实际桌面、中文空格路径、重问和页底懒加载。当前各入口与成品的部署及验证状态见该仓 `项目相关报告/环境安装管理资产盘点.md`。
- 用户于 2026-12-10 确认截图依赖版本要随实际工具链解析，避免升级中间件后还需维护脚本中的固定版本。`jshot` 通过实际 Node.js 和 npm 选择兼容的 Playwright Core，由该版本准备对应的后备 Chromium，记录本轮使用版本。
- 用户于 2026-12-10 确认 HTTPS 证书异常页面应支持截图，随后明确证书提示处直接回车继续，替代原大写 `YES` 确认。证书例外只适用于本次独立浏览器会话。局部加载区域先通过滚动触发并限时等待，全页持续加载仍会中止截图。回环及内网实测结果见项目资产盘点。

## 十六、<span id="environment-toolchain-upgrade-audit-20261210">环境仓工具链兼容</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 用户于 2026-12-10 将动态版本要求扩展到整个 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs`，状态 confirmed，创建及更新于 2026-12-10。沿用 [[30-工作流决策/工作流决策#tool-version-resolution|第三方版本解析规则]]。
- 私有工具先验证并复用本机兼容版本，冷启动从包管理器选版。Python Tk 随 Homebrew 当前 Python ABI，Java 默认安装候选随 `JAVA_VERSION`。显式 JDK 候选、业务兼容范围和工程版本锁按原配置处理。实际入口、随包版本及验证边界见环境仓 `项目相关报告/环境安装管理资产盘点.md#tool-version-upgrade-audit`。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
