---
type: project-memory
status: active
scope: flutter-demo-hub
repository: /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsFlutterBaseConfigDemo
source: 用户于 2026-11-14、2026-11-15、2026-11-16 明确提出的工程长期建设及首页骨架要求
created: 2026-11-14
updated: 2026-12-28
tags:
  - codex-memory
  - project
  - flutter
---

# Flutter 强 Demo 工程

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#%E5%89%8D%E8%A8%80)
- [一、确认的工程要求](#jobs-toc-heading-2)
- [二、实现定位与边界](#jobs-toc-heading-3)
- [三、当前实现与验证基线](#jobs-toc-heading-4)
- [四、四库功能与 UI 蒸馏](#four-repository-curation)
- [五、Flutter 目录以 Swift UIKit 为基准，原生能力按端实现](#flutter-swift-catalog-platform-20261130)
- [六、GetX 基座与三种原生通道](#flutter-getx-platform-interop-20261210)
- [七、公共目录、启动职责与主题 API](#flutter-common-bootstrap-layout-20261210)
- [八、目录、README 与源码注释](#flutter-directory-readmes-and-sdk-comments-20261210)

</details>
<!-- jobs-toc:end -->

---

## 🔥 <span id="前言">前言</span>

> 当前总行数：98（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

> 用户希望 Flutter 工程长期平行于 OC／Swift 原生强 Demo；需求 confirmed；功能实现与编译／交互验证见下方当前基线，真实硬件验收单独记录。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、确认的工程要求 <a href="#前言">🔼</a> <a href="#🔚">🔽</a></span><!-- jobs-toc:heading-end -->

- <span id="network-image-placeholder-20261124">Flutter 图片透明占位</span>：用户于 2026-11-24 明确要求图片加载使用 transparent_image，状态 confirmed，适用当前 Flutter 强 Demo 工程。网络图需要透明占位时使用 `kTransparentImage`，保留各入口的加载进度、缓存和本地失败回退。具体覆盖范围和验证以工程《Flutter-App骨架资产盘点》为准。

- <span id="standalone-terminal-and-menu-20261117">每Demo独立启动与两种简化入口</span>：来源为用户2026-11-17明确要求，状态 confirmed，适用本Flutter工程及其终端／右键启动工具。每个Demo实际源码必须独立可运行；新终端输入命令进入等待状态，再手动输入／拖入`.dart`，或右键该文件从终端运行。终端入口归`JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs`，系统右键归`JobsGenesis/OS@Extension`；命令采用`frun`，含main实际源码为目标，向上定位所属工程pubspec并使用工程SDK／依赖／平台宿主，不复制到临时工程、不改写主入口。辅助文件／part／生成文件不补无意义main。本聊天2026-11-17追加确认：只有一个可执行项的右键组展开为父级‘从终端运行 Flutter Demo’，设备选择每行仅名称，内部标识隐藏且重名精确回映；工具行为及平台门禁的当前事实查[[MacOS-Finder-扩展体系#flutter-unified-device-menu-20261115|双端运行器记录]]。两端菜单源码、隔离测试、已安装菜单与实际运行分别记录于工程`项目相关报告/Demo源码目录整理.md#file-launchers`，不把静态入口全覆盖当成所有Demo设备业务实测。

- <span id="flat-demo-source-20261116">Demo源码目录扁平化</span>：来源：用户2026-11-16明确要求，状态 confirmed，范围本工程lib/demos。删除全部入口.dart，独立main直接放真实实现；原“源码”目录内容上移一层并删除中间目录，维护import／export／part、登记、测试和文档，生成内容保字节、稳定ID及偏好不变。此前保留 lib/demos 内纯转发入口的做法已 superseded，当时的 lib/JobsDemoTools 兼容层保留决定由[[#single-demo-tree-20261120|唯一 Demo 目录]]替代。

- <span id="numbered-responsive-demos-20261120">Demo 编号、比例尺与明暗配色</span>：来源为用户 2026-11-20 明确要求，状态 confirmed，创建／更新 2026-11-20，范围为当前 Flutter Demo 工程。三位目录前缀已由[[#demo-topic-collections-20261121|Demo@专题与子项]]替代，源码引用、目录登记与独立运行命令随目录同步。可见布局尺寸和字体使用公共比例尺，颜色经名称明确的单一 Dart 色板函数按生效主题解析。白天与黑夜是两套配色，既有跟随系统选择其中一套。普通目录、置顶、最近和搜索均可进入实际页面；源码维护清理可替换的弃用导入与冗余导入。实现、默认值与实际验证见工程「项目相关报告/Demo源码目录整理.md」的编号章节。

- <span id="single-demo-tree-20261120">唯一 Demo 目录</span>。来源为用户 2026-11-20 明确要求。原 Demo 根为 `lib/demos/`，此路径于 2026-12-10 标记为 superseded，现行位置见[[#flutter-directory-readmes-and-sdk-comments-20261210|目录、README 与源码注释]]。每个 Demo 目录收纳实际入口、专属源码、生成配套文件、资源和说明。旧 `lib/JobsDemoTools` 兼容决定仍为 superseded，跨功能共用能力按职责维护。历史实现与验证见仓库 `项目相关报告/Demo源码目录整理.md`。

- <span id="demo-topic-collections-20261121">Demo@专题与子项</span>：来源为用户 2026-11-21 明确要求，状态 confirmed，创建／更新 2026-11-21，范围为当前 Flutter 工程及今后的 Jobs Flutter Demo 命名。沿用 Swift 的 `Demo@名字`，首页点击专题，进入按教学顺序重新编号的子项列表，再点击运行。GetX、Provider、Riverpod、BLoC、国际化、标签分页、组件互调、容器各有专题。GetX 容器随 Cupertino 与 Material 同收在容器专题，GetX 列表可打开同一个实现。子项稳定 ID 和独立 main 保留，搜索和旧置顶／最近归到对应专题。当前源码与验证见仓库「项目相关报告/Demo源码目录整理.md」。

- <span id="one-app-main-20261121">唯一主应用入口</span>：来源为用户 2026-11-21 明确要求，状态 confirmed，创建／更新 2026-11-21。当前 Flutter 强 Demo 工程定位为统一功能实验室，主应用只从 `lib/main.dart` 启动，`mainss.dart` 的可复用初始化与教学归入同一启动链或 `lib/demos/` 并移除备用入口。所有工程内 Demo 位于 [[#single-demo-tree-20261120|唯一 Demo 目录]] 内的中文功能目录。此前确认的 Demo 独立源码 main 与原生二引擎回调仍是调试和宿主能力。旧偏好迁移、入口和验证见工程「项目相关报告/Demo源码目录整理.md」的唯一主应用入口章节。 2026-11-22 补充确认：这是尽量展示 Flutter 特性的演示工程，迁移旧实现时要核对实际入口与可观察行为。系统栏等有独立演示价值的 API 落到真实启动链或目录里的可操作 Demo，文档说明作为索引和验收记录。与主题、路由和平台系统设置相关的效果按对应平台核验。

  2026-11-22 用户细化系统栏教学要求：可运行源码显式传入当前 `SystemUiOverlayStyle` 构造器的全部八个属性，并在对应参数处逐项写中文注释。Demo 同时展示实际取值，系统呈现按平台支持验证。

  2026-11-22 用户进一步确认：Flutter 强 Demo 也是未来起新项目的基座，参考 OC 新旧工程 AppDelegate 的启动编排，默认接齐可复用的公共能力，派生项目按需删减。唯一主入口用中文说明用途、执行时机和依赖，关键调用在入口可见，较大的配置可以封装成可定位的方法。已点名 Flutter 绑定、时区、语言、比例尺、横屏、Ping、全局加载以及使用中的数据库初始化。具体接入和实测范围查当前工程资产盘点。

  2026-11-22 用户补充确认：继续吸收旧入口的 EngageLab、根部点击收键盘和方向设置完成后启动无状态 `JobsApp`。同一主入口提供可选的 Material、Cupertino、GetMaterialApp 三种真实宿主，选项位置由实现安排，共用现有功能目录。具体入口、平台条件和验收范围查当前工程资产盘点。

- App 进入先开屏，结束移除开屏，再进入首页。首页是按功能分组的列表，每个 cell 对应实际可观摩功能，支持搜索。
- 搜索结果的匹配文字沿用[[40-项目记忆/Jobs-iOS-仓库族#search-result-highlighting-20261124|四类基础工程的关键词高亮要求]]，实际入口和验证见本工程资产盘点。
- 首页左向右滑出菜单，半开／全开可设置；其它能力以 OC 新旧／Swift 工程实际功能为蓝本，保留所有 Flutter 既有功能再补缺项。
- 2026-11-15 用户明确追加：首页不常驻搜索框，右上圆圈省略号下拉菜单进入独占搜索页；搜索期间临时抑制首页浮控／抽屉，取消还原。侧栏须可选择覆盖与跟随平移，平移时菜单右缘和首页左缘连接。组支持折叠／展开／拖动，置顶进入独立顶部区；用户要求提供记忆／重启还原选项（原生现状只有持久化，不应误写成既有开关）。补齐时间、左下“按”、右下旋转计时与长按隐藏／摇动恢复Bug入口；全局设置增加控件样式分组，区分Flutter效果和Jobs封装效果。状态 confirmed，具体实现／验证以根目录资产盘点当前条目为准，不由本条需求推断已完成。
- 本轮对齐流程改为先核查 OC 新旧／Swift 与 Flutter 的 App 骨架资产，排除具体 Demo 子页面；报告归 `项目相关报告/`。每次改 App 必须在同一任务更新资产表，规则主归 [[30-工作流决策/工作流决策#app-asset-inventory-sync|App资产盘点同步]]。OC 新旧需求完全同源，装配／代码写法差异不构成需求差异。
- <span id="home-menu-and-recent-scope">首页菜单视觉与最近使用范围</span>：来源为用户2026-11-15同轮确认，状态 confirmed；创建／更新2026-11-15，范围为本工程及对应原生骨架。用户满意 Flutter 右上下拉菜单的立体层次，并以其作为 OC 新旧／Swift UIKit 的UI参考；本轮采纳“收藏可去掉”的建议，保留置顶与最近使用。最近使用进一步明确辐射 OC 新旧／Swift UIKit／SwiftUI，原生限定实现与验证见 [[40-项目记忆/Jobs-iOS-仓库族#native-home-menu-and-recents|原生首页菜单与四工程最近使用]]。收藏移除限于本轮首页侧栏和行菜单收藏动作，不自动删除遗留 `hub.favorites` 数据，也不继续读写或发送收藏偏好；不外推为清理所有Demo子页的收藏功能。
- <span id="home-pull-follow-20261116">首页分组操作与跟手刷新</span>：来源为用户2026-11-16的两张截图及明确纠正，状态 confirmed；创建／更新2026-11-16，范围为本工程首页和普通刷新适配。移除分组头“三点→上移／下移”菜单，保留组折叠、数量及右侧拖动柄；条目行源码／运行命令菜单与右上全局菜单不在该移除范围。下拉刷新时列表必须像iOS一样随手势移动，配合阻尼、有界拉距及松手回弹；此前为限制过拉而将目录固定不动的Clamping方案已 superseded，不应以消除全部内容位移替代防止无限下拉。新行为的实现和验证以当批资产表为准，不能沿用下方旧31项回归当作新验收。
- <span id="refresh-interaction-20261116">Jobs刷新与加载合同</span>：来源为用户2026-11-16明确追加，状态 confirmed；创建／更新2026-11-16，范围为本工程公共Jobs刷新与分页包。参考OC的MJRefresh体验及Swift JobsByPods四边封装，横纵两端均可刷新／加载，按实际AxisDirection处理reverse／RTL并允许两端角色互换；达阈值松手请求、执行互斥、列表有界跟手、运行留区和完成回弹。上次刷新与上次加载分别显示，仅成功完成后推进，失败保留旧值、首次明确无记录，稳定业务键隔离且可跨启动恢复。有效用户触发带声音和触觉，各有默认开启的全局持久开关，自动首屏／静默预取不反复反馈，覆盖／后台／销毁停止。实际实现、音频资源与通道验证查当前资产表；模拟器与单元测试不代表真机听感／触感。
- <span id="demo-theme-entry-20261116">Demo公共动作与首页视觉</span>：来源为用户2026-11-16确认，状态 superseded（右上动作约定，见下条）；创建／更新2026-11-16。每个Flutter Demo右上有唯一动作入口，纯主题页切白天／黑夜，已有业务动作汇入同一菜单且保留回调／禁用／返回；全局设置仍支持跟随系统，独立源码main与首页进入共用。先同步需求和资产再改代码；不通过第二导航栏或修改外源页面实现。首页Section／Cell与OC新旧、SwiftUI共同向Swift UIKit卡片的层级、留白和文字靠齐，保留稳定ID、折叠／拖排／置顶／最近。浮钟不得遮开屏，按当前路由、前台及真正完成的转场恢复，长按全屏拖动范围不缩减；原生同一约束见[[40-项目记忆/Jobs-iOS-仓库族#native-home-behavior-20261116|首页行为合同]]。

- <span id="demo-teaching-catalog-20261121">三组 Demo 与说明页</span>：来源为用户 2026-11-21 明确要求，状态 confirmed，创建／更新 2026-11-21，范围为当前 Flutter 强 Demo 工程。早期三组目录与右上操作排列已由[首页分组与 Demo 风格预览](#flutter-section-preview-20261220)更新，控件教学和说明页要求继续保留。前两组每个 Demo 聚焦一个控件，实际构造参数以中文备注解释，外层保持轻量，样例使用本地数据。状态管理归功能组，项目使用的各状态工具分别演示，只有此类教学按需使用网络示例。所有 Demo 接入主目录并保留实际源码独立 main，尺寸和字号走公共比例尺。头部导入区下说明与 App 可滚动说明页共用内容。右上从右至左为直接切换全局明暗主题、问号打开独立说明页，业务动作如有位于两者左侧。旧右上唯一动作合同更新为此条，实现和验证见工程「项目相关报告/Demo源码目录整理.md」对应章节。
  2026-11-22 用户补充确认：原生组包含 `CustomPaint / CustomPainter` 自绘示例，Demo 内须明确解释名称相近的画布 Widget 与绘制委托的分工。覆盖入口及验收见工程的三组教学资产。

- <span id="flutter-pub-score-license-20261228">Flutter 组件官网与评分</span>。来源为用户 2026-12-28 关于 JobsByPubs 的明确要求与授权答复，状态 confirmed，创建及更新同日。JobsByPubs 下所有包均保留能独立运行的 `example/`，缺失时补齐并同步官网。JobsAdvancedList 的 Three.js 操作对照真实消息页。所有 Flutter 组件官网的交互集中在页首，代码区保留折叠和复制，去掉重复的「体验调用」和弹窗。逐包处理工程评分里可直接补齐的缺项，按实际证据同步 README 和官网。用户确认本批 10 个自维护包沿用 MIT 模板，署名 2026 Jobs，限于 jobs_adaptive_ui、jobs_advanced_list、jobs_contact_index、jobs_flutter_utils、jobs_getx、jobs_interactive_geometry、jobs_media_grid、jobs_media_source_sheet、jobs_profile_interactions、jobs_runners，不外推到其他组件或第三方资源。
- 公共能力按用途拆到 `JobsByPubs`，类似 iOS 的 JobsByPods；不要把业务 Demo 全堆进公共包。
- <span id="flutter-ui-platform-mapping-20261208">Material 与 Cupertino 双向 UI 自适应</span>。用户于 2026-12-08 明确提出，需求状态 confirmed。适用当前 Flutter 基础工程及其公共包。将无参数的 `.ui` 适配入口和两套 UI 的完整覆盖目标归入 `JobsByPubs`。组件可从 Material 或 Cupertino 写起，由设备平台决定呈现，在 iOS 使用 Cupertino 风格，在 Android 使用 Material 风格，共用业务状态和回调。本条登记需求，具体组件对端实现及验收以实际交付为准。
  2026-12-09 更新（source-implemented／scoped-verified）。首版公共包为 `JobsByPubs/JobsAdaptiveUIByPub`，目录入口 ID 为 `adaptive-ui`。两端适配保留原业务状态和回调，App 壳只处理自身及明确支持的入口。以主工程锁定的两个 UI 包为基线，89／249 个公开可实例化 Widget 类型可调用 `.ui`，其中有兼容保留及变体限制。公共包 70 项和主工程专项 14 项 Widget 测试通过。独立 Demo 在 iOS／Android 模拟器运行，Android 核对切换源码、草稿、开关和弹窗。全量覆盖目标仍保留，具体边界与验证见工程资产盘点。
  2026-12-11 更新（source-implemented／scoped-verified）。锁定版本共核对 249 个公开、可实例化 Widget 类，其中 194 类可用 `.ui`，55 类按主题／作用域／快捷键／桥接登记。以 `dart run tool/widget_inventory.dart --verify` 检查清单。控件级映射使用 Flutter 官方独立 UI 包，SDK App 壳有专门入口。公开类型计数包含换肤或兼容路径，具体构造变体和设备验证以工程资产盘点为准。公共包 139 项、主工程 31 项专项 Widget 测试通过。 两端最新独立 Demo 均在模拟器构建、安装并打开，Android 实测切换源码后保留开关、草稿和确认关闭弹窗。
- 每个功能统一放中文命名文件夹，不论一个还是多个 Dart 文件；尽量单文件，同时优先解耦。页面提供独立 main 入口，便于 VS Code 直接运行并观察效果，主 App 复用同一 Widget；入口与名称的具体合同见下条。
- <span id="source-head-entry-20261116">功能语义与源码头部入口</span>：用户2026-11-16进一步明确，范围为本工程Demo目录、首页与源定位，状态 confirmed。移除目录“旧例·”前缀、首页“原有功能”来源桶和“原有完整示例”副标题／标签，按实际功能语义统一，不靠运行时来源标签区分入口。源码定位直接到真实实现。用户在 2026-12-11 确认首屏顺序为导入等指令、含真实 `flutter run -t` 命令的文件自述、已有顶层 `main()`、其他声明，早期指令后直接接 `main()` 的表述已 superseded，见 [[10-用户画像/长期偏好#dart-source-layout|Dart 文件顺序、参数与键值排版]]。执行时先盘点、再按显式稳定ID归组，保持既有功能和偏好标识，迁移后重新验证；实现与验收另记，不能只用入口数量推断功能完成。
- <span id="world-clock-skeleton-20261116">世界时钟与首页统一标识</span>：用户2026-11-16确认，范围为Flutter与OC两工程／Swift UIKit／SwiftUI五端骨架；SwiftUI缺首页浮钟时须补齐。浮钟按实际文字／语言／字号／设备安全区自适应留白，短按push世界时钟、长按拖动吸边，当时取消长按隐藏，设置显隐保留。取消长按隐藏的决定现已 superseded，见[[#flutter-home-hold-20261213|首页条目和浮钟长按交互]]。世界页当前时区独立置顶、全球有效UTC偏移各选知名代表（巴黎／纽约优先、含30／45分钟），显示当地日期、星期、时分秒及偏移，按IANA／系统规则计算夏令时；前台可见才每秒刷新、恢复立即校时。世界页用“12小时制”开关切换24／12小时，默认关，立即刷新全部行、记住选择，明确AM／PM（午夜12 AM／正午12 PM），首页原24小时不变。五端首页主标题“功能实验室”、副标题项目来源（Flutter补JobsFlutterBaseConfigDemo）；世界时钟归骨架，不注册Demo、不增加Demo功能项或Demo最近记录。资产表先登记后实现，每次变更同任务同步；测试／构建／实际UI以当批报告分别记账。
- <span id="flutter-home-hold-20261213">首页条目和浮钟长按交互</span>。来源为用户 2026-12-13 的截图与追加要求，状态 confirmed，创建／更新 2026-12-13，仅适用本 Flutter 工程。首页所有分组的条目行尾统一只显示进入箭头，尤其第 19～23 组，不能按 Swift 映射状态恢复常驻图钉、更多按钮或拖动柄。现有操作由长按正文和长按箭头承接，最近使用按打开时间排列。「当前时间」沿用 `hub.showClock` 保存显隐，在设置的「悬浮时间按钮」恢复显示。长按关闭、短按进入世界时钟和标题居中按[[Jobs-iOS-仓库族#home-clock-action-20261213|跨端统一要求]]执行。
- Flutter 按下条平台规则使用最新稳定 SDK，每次修改核对版本和真实编译结果，避免升级后 API 漂移。编译、静态分析、交互、硬件验收分别记录，不把某一项代替其余。
- <span id="dynamic-stable-fvm">按平台动态选择 Flutter SDK</span>。用户于 2026-11-15 要求本项目用 FVM 跟随最新稳定版，2026-12-12 重申，2026-12-15 明确按平台区分（confirmed）。**鸿蒙始终使用 CPF-Flutter 推荐的最新稳定适配版，其他平台始终使用 Flutter 官方最新 stable**。鸿蒙基线不高于官方 stable，排除预览、测试与候选版。根 README 独立介绍选版与流程图。此前所有平台共用官方 stable 的口径在鸿蒙场景已 superseded，旧数字版本仅作当时的验证记录。
  - 2026-12-15 用户追加确认（confirmed）。`frun` 与 Finder 右键运行共享项目入口，保留所选 Dart 文件和设备身份。双 SDK 分流适用于主工程及其 JobsByPubs 独立示例。普通版继续使用所属工程，鸿蒙可在同源专版工作目录合并差异和编译，覆盖此前“不复制到临时工程”对鸿蒙构建副本的限制。保留原有插件逐项体检。
  - 本工程 JobsByPubs 内所有 Jobs 自建的 `jobs_` 包都要支持普通版和鸿蒙专版，新增或修改包时一并维护、验证。普通版 `pubspec.yaml` 与鸿蒙差异 `pubspec.ohos.yaml` 分开，原生插件需要真实鸿蒙实现。SDK 选择、依赖求解、HAP 构建与真机硬件能力分别记录，详见根 README 的 `flutter-sdk-routing` 和项目资产盘点。
  - 根 `.fvmrc` 保持 `stable`，编辑器指向 `.fvm/flutter_sdk`，CI 动态解析。项目入口 `Scripts/Tools/flutter.rb/flutter.rb` 每次查询发布并核验缓存。鸿蒙走按提交分隔的 FVM 自定义 SDK，不改默认绑定，独立验收宿主同样按此选版。保留共享 SDK 工作树改动，升级脱离业务目录，版本落后时保留工程和本地包约束。直接调用 FVM 仍复用已有缓存。
- 动态绑定限定验收（2026-11-15，scoped-verified）：真实 stable 缓存已从 3.41.6 升级到官方清单对应的 Flutter 3.50.0／Dart3.14.0，所需平台组件获取完成；FVM use、实际版本 JSON、SDK链接及 VS Code 入口对齐。依赖按原缓存执行离线 `pub get --enforce-lockfile`，业务 `pubspec.yaml`／`pubspec.lock` 未变；生成配置随当前SDK重新解析。CI 假命令 14 项／73 断言及初始化隔离片段通过，未跑真实远端CI或重新构建业务App；旧数字缓存保留。原项目声明3.50.0而链接指向3.47.7的日志不一致已修正，运行前体检已有频道支持，无需改OS菜单源码。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、实现定位与边界 <a href="#前言">🔼</a> <a href="#🔚">🔽</a></span><!-- jobs-toc:heading-end -->

- 主入口 `lib/main.dart`，目录框架 `lib/demo_hub`，唯一 Demo 目录 `lib/demos`，公共基础包 `JobsByPubs/JobsDemoFoundationByPub`。实际 Demo 与专属依赖位于 `Demo@名字` 目录。
- <span id="ios-native-build-cache-20261116">iOS直编的缓存与产物边界</span>：2026-11-16本机实际验证，状态 scoped-verified。优先沿用当前SDK官方Flutter构建流程；需要直接xcodebuild限制jobs时，先读当前工具的`fetchDependenciesAndGenerateXcodebuildArgs`，保留其Swift Package缓存参数。本次SDK使用`-clonedSourcePackagesDirPath <项目>/build/ios/SourcePackages`；漏传会在已有checkout情况下重新等待远程SPM解析，不能将等待冒称实际编译。直接Xcode构建的最新App可能在`build/ios/Debug-iphonesimulator/Runner.app`，而`build/ios/iphonesimulator/Runner.app`仍是旧Flutter副本；冻结／安装前核对实际Kernel、责任源码SHA及资源，不能只依路径名称认定最新。上述为当前SDK事实，频道升级后重查，不把本机绝对路径写入分发依赖。
- 原 `main.dart` 异形按钮已完整保留到 `lib/demos/异形按钮/异形按钮.dart`，回归测试引用功能文件而不是假定它仍是默认入口。
- <span id="flutter-feature-parity">功能对照资料</span>。按用户 2026-12-28 的归档要求，入口为 `.项目相关报告/README.md#feature-parity`。原生实际入口清单为 `.项目相关报告/native_feature_inventory.json`，对照见 `.项目相关报告/原生功能对照.md`。同日经 `test/native_inventory_test.dart` 核验，清单含 384 条跨工程登记，含重复及条件编译条目。2026-11-14 的 385 条为历史基线。ARKit、BLE、直播、Widget、Runtime、播放器及Unity有实际原生实现，平台条件、编译通过与实体设备验收分开记录，不用说明页替代设备功能。
- 2026-11-14 已验基线 Flutter 3.50.0／Dart3.14.0；当时数字版本配置与 CI 对齐的记录由上面的动态 stable 策略替代，不据历史记录恢复固定绑定。Material／Cupertino新独立包与历史GetX类型体系需成组迁移，不能局部替换造成Theme或Navigator类型分裂。

## <span id="jobs-toc-heading-4" data-jobs-toc="v2">三、当前实现与验证基线 <a href="#前言">🔼</a> <a href="#🔚">🔽</a></span><!-- jobs-toc:heading-end -->

- 创建／更新：2026-11-14；来源为本任务用户要求继续完成及实际本机验证，状态 implemented-and-scoped-verified。仓库 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsFlutterBaseConfigDemo`。
- 首页281个功能入口：189个旧能力／配置、14个平行交互、7个算法基础、16个数据／微应用、7个补充实验、34个UI、13个平台、1个真实iOS双引擎往返。原生385条注册记录对应245个独立类型，完整映射保存在工程JSON与对照文档。
- 历史迁移基线归并了 175 个旧 main 和 85 个专属依赖，119 个旧例目录使用具体中文功能名。该批兼容导出已由[[#single-demo-tree-20261120|唯一 Demo 目录]]替代。该批回归覆盖操作控件十语与主题响应、局部路由、取消和生命周期。
- 公共包：`JobsDemoFoundationByPub` 承接主题／十语／菜单／空态／输入／双向刷新／文字／队列／缓存／球形点选／冻结表格；`JobsLabRuntimeByPub` 承接隔离存储、白名单、编码加密、数据记录、计时；`JobsPlatformLabByPub` 承接原生硬件、媒体、Runtime／IMP回滚及引擎桥接。
- Flutter3.50.0／Dart3.14.0基线；主工程545测试与公共菜单5测试（共550）通过。全仓分析无error／warning，保留SDK弃用info；旧路径3个孤立生成part副本仅只读排除，中文目录活动生成库仍检查。Web release JavaScript、Android debug APK、iOS Simulator debug和iOS真机arm64无签名构建通过；模拟器安装启动到281项首页、原生宿主打开第二引擎、插件读写、回传与销毁均已实测（2个isolate恢复为1个）。
- 长按录制3–60秒与iOS滤镜真正写入带声成片、原生宿主打开第二FlutterEngine传参／回传、方法IMP替换与回滚、蓝牙／AR／传感器／录音／RTMP／PDF／PiP／Widget／动态图标／多窗口为实际实现。Unity只对iphoneos嵌入原生arm64 Framework和匹配Data。真实BLE外设、AR真机与推流服务的设备条件不以单测或编译冒充跑通；Web为JavaScript，不宣称旧依赖支持Wasm。
- 用户明确要求完成全量工作后再交付，不能把中间阶段完成当作本任务终点；若需要报告限制，区分实现缺口与实体设备／签名／服务条件。

- 2026-11-15此前App骨架批次基线：三原生工程各 `项目相关报告/App骨架功能盘点.md`（统一25项SKEL资产），Flutter同目录有本仓资产表、统一对照及帧错误排查；原生125处源码链接/行号、两OC同需求矩阵、6份根文档迁移正文/119入链复核通过。该批搜索/菜单/侧栏/分组置顶记忆/悬浮/刷新已接入，556＋15共571测试、静态无error/warning、iOS主入口debug及Androiddebug构建通过；模拟器限定实测入口与侧栏/设置已验，长组跨屏拖动/真机摇动声音触觉仍待验。帧时间clamping未稳定复现、未修复；候选调度实验未启用。其它骨架缺口及两OC6份巡检生成清单写入例外，以当前资产表和验收记录为准，不将本条扩写为完整四端等价。
- <span id="recent-scroll-validation-20261115">2026-11-15最近使用／收藏移除／下拉边界增量（历史批次）</span>：当批源码已移除侧栏收藏入口与行菜单收藏项，保留置顶；最近使用按稳定ID前插去重、最多30项，读取过滤未知ID。最近为独立始终展开列表，不受首页分组折叠／置顶排序影响，不手工拖排。首页与普通刷新适配当时采用 `AlwaysScrollableScrollPhysics(parent: ClampingScrollPhysics())`，保留Material和Jobs两种提示；该固定目录的滚动方案于2026-11-16被标为 superseded，当前要求见 [[#home-pull-follow-20261116|首页分组操作与跟手刷新]]。限定首页10项＋边缘组合6项＋公共15项共31项回归、iOS Simulator debug构建（276.6秒）通过，不等于重跑全仓或真机验收。新版重装启动后真实AX已确认侧栏无收藏、最近空态与重新加载，行菜单只有源码位置／复制运行命令。真实长拉未验，当时仅Widget持有1200px下固定目录的断言通过；一次drag返回成功仍无法确认事件落到手机内容，像素／逻辑坐标与 `noWindowsAvailable` 问题未排除，不能记为实际长拉或释放后的界面验收。该批状态 source-implemented／build-verified／scoped-ui-verified（仅前述AX）；实际结果由当次资产表和证据维护，旧批次验收不自动覆盖后续源码。
- 2026-11-16跟手刷新与组头简化阶段（source-implemented／scoped-tested／build-verified）：公共 `JobsRefreshScrollPhysics` 基于Bouncing阻尼与弹簧、默认最大越界120逻辑像素，在拖动与惯性阶段限幅；首页与普通Material／Jobs刷新适配均接入。组头三点移除、拖动柄及原布局记忆保留，不新增偏好键。首页10项＋边缘组合6项、公共组件19项，共35项通过；4文件分析0 error／0 warning、8 info，iOS Simulator debug阶段构建87.1秒通过。该结果早于功能语义与源码头部入口的追加迁移，不作为迁移最终验收；真实触控仍待验，后续当前结果以资产表为准。
- 2026-11-16功能语义与源码入口迁移（历史批次；本条保留175份兼容入口的目录形态已由flat-demo-source-20261116替代；source-implemented／scoped-target-ui-verified，整包待验）：119目录已去来源前缀，68项按稳定ID并入现有六组，189个相关ID序列不变；布局恢复只过滤废组键，不清空其它布局或最近。300个主／独立运行文件为175实现源码＋46带实现入口＋79独立或转发文件，main放到指令区之后并有带引号的头注命令；另175个纯兼容入口仅export＋main委托，88个helper不造main，三份生成part保留原字节。175个factory在实际源码，sourcePath／entryPath同源，独立运行仍依赖工程pubspec／资源／辅助库。胶囊源码 `lib/demos/胶囊按钮切页/源码/JobsSegmentTabs.dart` 的iOS构建49.0秒通过，实际启动后点击“7日内”使内容由1到3；仅该目标已实测，全仓测试／分析与最终首页包由当批验收记录回填。

## 四、<span id="four-repository-curation">四库功能与 UI 蒸馏</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 创建／更新：2026-11-16；来源为用户2026-11-15要求认真分析 `gsy_flutter_demo`、`gsy_github_app_flutter`、`Flutter`、`FlutterDemo` 并将有价值能力蒸馏到本工程。需求状态 confirmed；不能只交付建议或分析报告，也不能因来源私库缺失／SDK过旧就整份照搬旧依赖或用空壳冒充恢复。
- 当前源码已加入18个独立main入口（几何6、聊天／滚动／麦位／礼物5、工作流4、Shader／翻页／画廊3），目录从281增至299；已有播放器增量增强，不重复新增入口。公共数学与控件进入 `JobsByPubs/JobsInteractiveGeometryByPub`，业务fixture留在功能内；均为Jobs独立重写，没有来源运行时路径、品牌素材、OAuth材料、商业后台或丢失私库依赖。该蒸馏批次保留原有分组默认顺序、新分组追加；随后功能语义统一及实现源码头部入口遵循 [[#source-head-entry-20261116|现行源码入口合同]]，不继续沿用来源桶。
- 报告主入口为项目 `项目相关报告/四库功能与UI蒸馏盘点.md`，另三份来源盘点保留完整来源、已覆盖／实际采用／候选取舍、默认值、持久化、生命周期和验证。保留 FVM 动态stable策略；本轮实际 Flutter3.50.0／Dart3.14.0，依赖只增加本仓几何包，不批量升级旧业务依赖。
- 真正可观测的播放器就绪／进度／显式缓冲与首帧／掉帧须分开；按源隔离检查点、独立viewId和有限超时回退已实现。麦位与礼物为可操作UI／状态演示，不代表真实RTC／IM接入；真实解码、设备、服务与浏览器交互不能由Widget替身或构建成功推断。当前专项与最终全量结果以本轮资产盘点为准，旧281入口的历史多平台结果不自动覆盖新源码。
- 本批限定验证：主工程＋基础公共包＋新几何包完整673项通过，1项显式截图测试默认跳过（另已显式生成并查看真实字体图）；全工程analyze为0 error／0 warning、保留835条兼容与风格info。真实截图检出并修正霓虹主滑轨零宽，已补窄宽实际拖动回归；最终Web JavaScript release（217.0秒，含该修正与旧分组顺序保留）及随后iOS Simulator debug无签名构建（Xcode50.1秒）通过，未安装／启动；Web未开启Wasm。浏览器自动化两次超时，未记真实浏览器操作；原生视频解码、其它平台当前源码和真机结果不能从上述构建推断。

## 五、<span id="flutter-swift-catalog-platform-20261130">Flutter 目录以 Swift UIKit 为基准，原生能力按端实现</span>

- 来源为用户 2026-11-30 附 Flutter 与 Swift iOS 模拟器对照图后的明确要求。状态 confirmed，创建及更新日期 2026-11-30，适用本 Flutter 强 Demo 工程。
- 首页分组顺序及同类功能按当前 Swift UIKit 目录整理。既有可运行 Demo 归入对应原生组并保留稳定路由 ID、收藏／最近使用和独立调试入口。剩余 Flutter 自有 Demo 收在独立分组。原先三类首页分组记录保留为历史。
- iOS、Android 与鸿蒙按实际运行平台展示真实可用的对应能力。数据库分组展示该端可用的原生数据库。原生互调演示由 Flutter 主动调用 Swift、Android Kotlin／Java 或鸿蒙 ArkTS 并展示原生返回值。各端构建、运行和能力缺口以工程资产盘点的验证状态为准。
- <span id="flutter-carousel-section-20261206">轮播图统一首页 Section</span>。来源为用户 2026-12-06 对本工程首页目录的明确要求，创建及更新均为 2026-12-06，状态 confirmed。广告轮播、轮播封装用法、滑块图片轮播、卡片图片轮播、下拉头像为轮播图、跑马灯文字归入同一个「轮播图」Section。自研和第三方示例按功能同组，沿用既有 Demo ID、独立调试入口和首页布局记忆。此条是 Flutter 首页目录的例外，适用范围为本工程。

## 六、<span id="flutter-getx-platform-interop-20261210">GetX 基座与三种原生通道</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源为用户 2026-12-10 的明确要求，创建及更新日期 2026-12-10，状态 confirmed，适用 Flutter 强 Demo 工程。
- GetX 负责主 App 的全局状态、依赖和路由。真机与模拟器均按 Flutter 平台结果自动选择 iOS 的 GetCupertinoApp 或 Android 的 GetMaterialApp。JobsByPubs 的 `.ui` 适用于 GetX 和 Flutter SDK 的 Material/Cupertino App 容器。Provider、Riverpod、BLoC/Cubit 等同类工具收在独立状态管理分组作教学比较。
- 首页单独展示「Flutter和原生Native的交互」。BasicMessageChannel、EventChannel、MethodChannel 各有一页，分别演示 Flutter 打开 iOS 原生整页、原生推入 Flutter 整页，以及 UIKit 页内嵌 Flutter。原有多平台原生调用示例继续承担各端能力展示。
- 每个可选择的 Demo 在独立目录内保有自身 `main()`。跨功能资源以具名对象集中在公共目录，具体目录使用[[#flutter-directory-readmes-and-sdk-comments-20261210|最新确认的目录规则]]。公共依赖用职责明确的 `export` 入口。AI 新写或调整的业务页配对应 Widget 测试，检查可见内容和关键点击。实际覆盖与平台验证引用工程资产盘点。

## 七、<span id="flutter-common-bootstrap-layout-20261210">公共目录、启动职责与主题 API</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源为用户 2026-12-10 提供的 Flutter 学习项目目录与明确要求，创建及更新日期 2026-12-10，状态 confirmed，适用 Flutter 强 Demo 工程。
- 公共模块公开入口由统一索引汇总，公共目录名与 Demo 位置已由[[#flutter-directory-readmes-and-sdk-comments-20261210|最新确认的目录规则]]替代。主应用入口、启动状态、GetX 服务初始化和应用壳分别由 `main.dart`、`app_bootstrap.dart`、`global.dart` 和 `app.dart` 负责。
- <span id="flutter-getx-bindings-20261216">GetX 全局依赖集中注册</span>。用户于 2026-12-16 确认，状态 confirmed，创建／更新 2026-12-16。主工程的全局服务与控制器统一在 `lib/commons/bindings/app_bindings.dart` 声明，`global.dart` 调度启动依赖，页面直接 `Get.find<T>()`。异步懒加载扩展归 `JobsByPubs/JobsGetXByPub`。首次取用由启动流程或功能入口等待 `Get.findAsync<T>()`。设置监听随宿主释放，教学 Demo 保留独立运行能力。实现范围与验证见工程资产盘点第 20 节。
- 成功、失败、警告和危险色由主题提供白天／黑夜两对前景和底色。业务页通过同一个上下文 API 读取语义色。字体、圆角、尺寸、比例尺和跨页复用的视觉装饰由样式目录提供。启动、持久化和验证范围见本项目资产盘点。
- <span id="app-text-style-and-scale-20261211">全局文字样式与比例尺</span>。用户于 2026-12-11 确认，状态 confirmed。应用级具名文字样式落在 `lib/commons/style/app_text_styles.dart` 的 `AppTextStyles`。页面、主应用宿主和 Demo 的自定义视觉尺寸，包括字号，由当前视图的 `JobsDemoScale` 换算，独立包沿自身主题与比例尺。应用层文字样式已迁移，Foundation 和分页包装饰、字号与条目尺寸的专项验证通过。规范见 [[10-用户画像/长期偏好#flutter-text-styles-and-scale|Flutter 全局文字样式与界面尺寸]]，覆盖范围及整体验收见工程资产盘点第 21 节。

## 八、<span id="flutter-directory-readmes-and-sdk-comments-20261210">目录、README 与源码注释</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- <span id="demo-sections-20261212">Demo 按首页 Section 归档</span>。用户于 2026-12-12 明确要求，状态 confirmed。Flutter 的 `lib/pages/demos` 中每个首页 Section 对应 `Section@…`，内部保留独立 Demo 目录和说明。JobsBaseConfig 直属子仓及外部 OC 新工程按各自首页的实际 Section 组织，跨组共享实现保有唯一源码入口。Flutter「Builder教学」使用独立 `main()`、单点演示和通俗中文注释，说明参数、执行时机与通知来源。入口与实测范围见工程资产盘点。
- <span id="flutter-native-scroll-20261219">Flutter 原生滚动组件独立子组</span>。用户于 2026-12-19 明确要求，状态 confirmed，创建及更新均为 2026-12-19。适用 Flutter 强 Demo 工程。SingleChildScrollView 等 Flutter SDK 滚动组件的教学集中在「Flutter 专属 Demo → 原生滚动组件」，源码归 lib/pages/demos/Section@Flutter专属Demo/Section@原生滚动组件。首页和源码目录保持同一层级，实际教学内容与验证见项目资产盘点。
- <span id="flutter-section-preview-20261220">首页分组与 Demo 风格预览</span>。用户于 2026-12-20 明确要求，状态 confirmed，创建及更新均为 2026-12-20。适用 Flutter 强 Demo 工程。「Jobs 封装控件」在首页独立成组。「Flutter 专属 Demo」只显示其余 13 个组名，点组名进入二级示例列表。每个具体 Demo 右上提供切换入口，复用从底部弹出的面板。「Android风格」和「iOS风格」同组各占一行，「取消」单独成组。可反复切换。iOS 真机和模拟器默认 iOS 风格，Android 真机和模拟器以及鸿蒙默认 Android 风格。实现和验证见工程「项目相关报告/Flutter-App骨架资产盘点.md」。
- 来源为用户 2026-12-10 明确要求，创建及更新日期 2026-12-10，状态 confirmed。适用本工程及 Jobs 自维护 Flutter 工程的目录说明和源码注释。
- 本工程公共目录改用 `lib/commons/`，Core 移入并添加 `index.dart`，各公共分组由 `lib/commons/index.dart` 汇总，资源对象按职责归纳。业务 Demo 归 `lib/pages/demos/`，继续保留独立 `main()`，目录组织与演示登记代码归 `lib/pages/demo_hub/`。
- 每个自维护目录有 `README.md`，说明用途、文件归属和现有内容，结构或职责变化时同轮更新。自维护 Dart 文件在结构指令后简明说明文件用途。关键 Flutter SDK API 在代码旁讲清它做什么、何时执行、为什么在这里调用，按实际用法补充参数、返回值和生命周期。第三方及生成代码排除。文件顺序按 [[10-用户画像/长期偏好#dart-source-layout|Dart 文件顺序、参数与键值排版]] 执行。
- <span id="demo-decorations-20261211">Demo 共用装饰</span>。来源为用户 2026-12-11 的目录约定，状态 confirmed，创建和更新日期 2026-12-11，适用本工程。Demo 之间共用的 `BoxDecoration` 已归 `lib/pages/demos/demo_decorations.dart`，核对 59 个 Dart 文件的 71 处调用。各 Demo 传入实际主题、状态或比例尺使用公共装饰。覆盖范围及整体验收见工程资产盘点第 21 节。
- <span id="jobs-flutter-utils-20261211">可独立复用的 Flutter 工具归 JobsByPubs</span>。来源为用户 2026-12-11 的目录要求，状态 confirmed，适用本工程。安全区、视口和路由观察、图像占位及常用扩展集中在 `JobsByPubs/JobsFlutterUtilsByPub`，消费方从 `package:jobs_flutter_utils/jobs_flutter_utils.dart` 导入。绑定应用主题、提示或 Demo 生命周期的实现由应用层持有。迁移范围与验证见工程资产盘点第 22 节。
- 规则统一收口到用户级技能 `jobs-dart-flutter` 的 `Flutter目录与源码注释规范.md`。当前工程实现及验证见项目资产盘点。

<a id="🔚" href="#前言">返回首页</a>
