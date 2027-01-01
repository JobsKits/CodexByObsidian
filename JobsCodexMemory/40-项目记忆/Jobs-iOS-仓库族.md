---
type: project-memory
status: active
scope: jobs-ios-repos
repositories:
  - /Users/jobs/Library/Developer/Xcode/UserData/CodeSnippets
  - /Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🍎JobsCodeSnippets
  - /Users/jobs/Documents/GitHub/JobsProds/JobsIM
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftUIBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsFlutterBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsRNBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsUniAppBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsAndroidJavaBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsAndroidKotlinBaseConfigDemo
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsHarmonyOSArkTSBaseConfigDemo
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsHarmonyOSCangjieBaseConfigDemo
  - /Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods
  - /Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo
  - /Users/jobs/Desktop/JobsLanguageLearning
  - /Users/jobs/Desktop/JobsMosaicLab
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsVue3BaseConfigDemo
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsJavaScriptBaseConfigDemo
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsMacOSSwiftBaseConfigDemo
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsMacOSSwiftUIBaseConfigDemo
  - /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsMacOSOCBaseConfigDemo
created: 2026-07-15
updated: 2026-12-31
tags:
  - codex-memory
  - project
  - swift
  - objective-c
---

# Jobs iOS 仓库族

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [一、仓库映射](#jobs-toc-heading-2)
- [二、项目关系](#jobs-toc-heading-3)
- [三、格式化约束](#jobs-toc-heading-4)
- [四、Swift 主工程交互边界](#jobs-toc-heading-5)
- [五、三端控制器销毁提示](#jobs-toc-heading-6)
- [六、Swift 传感器 Demo 表达边界](#jobs-toc-heading-7)
- [七、OC 开屏退出边界](#jobs-toc-heading-8)
- [八、OC AppDoor 页面边界](#jobs-toc-heading-9)
- [九、三端 Demo 列表悬浮时间按钮](#jobs-toc-heading-10)
- [十、Swift / OC 刷新动画插件边界](#jobs-toc-heading-11)
- [十一、三端 Label Demo 独立分组](#jobs-toc-heading-12)
- [十二、三端 UI 属性化边界](#jobs-toc-heading-13)
- [十三、OC 事件 Block DSL 边界](#jobs-toc-heading-14)
- [十四、三端约束布局技术栈](#jobs-toc-heading-15)
- [十五、三端截屏能力落位边界](#jobs-toc-heading-16)
- [十六、三端 Excel 与 UILabel 滚动文字边界](#jobs-toc-heading-17)
- [十七、三端 switch / case 分支注释](#jobs-toc-heading-18)
- [十八、Jobs iOS 三仓 Demo 入口图标映射容错](#jobs-toc-heading-19)
- [十九、Swift 相机与照片滤镜入口](#jobs-toc-heading-20)
- [二十、OC 主 App 安装显示名](#jobs-toc-heading-21)
- [二十一、OC JobsAppDoor Pod 目录边界](#jobs-toc-heading-22)
- [二十二、Swift / OC JobsAppDoor 产物对齐边界](#jobs-toc-heading-23)
- [二十三、三端开屏内容设置边界](#jobs-toc-heading-24)
- [二十四、三端远程开屏视频预加载边界](#jobs-toc-heading-25)
- [二十五、三端 Demo 子页全局主题入口](#jobs-toc-heading-26)
- [二十六、三端双端功能对齐 Demo 颗粒度](#jobs-toc-heading-27)
- [二十七、OC 双工程 README 与 CodeSnippets 同步工作流](#jobs-toc-heading-28)
- [二十八、三端录音与录像快门视觉](#jobs-toc-heading-29)
- [二十九、三端同质 Demo 表现形式入口](#jobs-toc-heading-30)
- [三十、OC 老工程 CocoaPods 项目格式恢复](#jobs-toc-heading-31)
- [三十一、Swift 相册照片与桌面 AppIcon 边界](#jobs-toc-heading-32)
- [三十二、Jobs 导航栏主副标题语义](#jobs-toc-heading-33)
- [三十三、Swift / OC Demo 完整对齐与中性分组](#jobs-toc-heading-34)
- [三十四、OC 老工程文件同步组编译清单](#jobs-toc-heading-35)
- [三十五、Swift / OC 应用层点语法“一镜到底”](#jobs-toc-heading-36)
- [三十六、三端设置二级展开与 Demo 列表文字策略](#jobs-toc-heading-37)
- [三十七、三端 SceneDelegate 多场景边界](#jobs-toc-heading-38)
- [三十八、三端 Demo 架构智慧可发现性](#jobs-toc-heading-39)
- [三十九、OC 朋友圈 Demo 交互边界](#jobs-toc-heading-40)
- [四十、三端计时器机制与选型文档](#jobs-toc-heading-41)
- [四十一、OC 公共主题刷新边界](#jobs-toc-heading-42)
- [四十二、OC 0 / 1 入参功能方法 Block 化](#jobs-toc-heading-43)
- [四十三、OC 应用层 Pod 聚合头引入边界](#jobs-toc-heading-44)
- [四十四、三端系统类创建与实例 DSL 边界](#jobs-toc-heading-45)
- [四十五、OC 新项目 \*.m 双引号 import 排版](#jobs-toc-heading-46)
- [四十六、OC 新旧工程唯一差异与默认双向同步](#jobs-toc-heading-47)
- [四十七、自建 Pod 的中文架构说明](#jobs-toc-heading-48)
- [四十八、Markdown 构建脚本的 UTF-8 路径边界](#jobs-toc-heading-49)
- [四十九、五端 iOS 一次性构建产物](#jobs-toc-heading-50)
- [五十、语言学习 Demo 分类与迁移顺序](#jobs-toc-heading-51)
- [五十一、安装与构建挂载脚本的 README 归属](#jobs-toc-heading-52)
- [五十二、OC 新旧工程的 Git 仓库关系](#jobs-toc-heading-53)
  - [52.1、CodeSnippets 双副本分工与推送方向](#jobs-toc-heading-54)
- [五十三、四端 Debug 调试面板](#jobs-toc-heading-55)
- [五十四、OC / Swift 自建 Pods 所有权与演进目标](#jobs-toc-heading-56)
- [五十五、ScriptsByDevTools 的 command 包结构](#jobs-toc-heading-57)
- [五十六、OC 新工程的 GitHub 完整历史与 Gitee 零点快照](#jobs-toc-heading-58)
- [五十七、马赛克实验室 App 与后续双语言 Pod 规划](#jobs-toc-heading-59)
- [五十八、Pod Install 的 FVM 安装来源回退](#jobs-toc-heading-60)
- [五十九、Swift 与 OC 空壳清理](#jobs-toc-heading-61)
- [六十、CocoaPods 公共源网络测试模块](#jobs-toc-heading-62)
- [六十一、GitHub Actions 模拟器验收边界](#jobs-toc-heading-63)
- [六十二、三工程微应用教学 Demo](#microapp-learning-demos)
- [六十三、四工程挂载脚本的交互完整性](#jobs-toc-heading-65)
- [六十四、三工程设备越狱风险检测](#device-guard-integration)
  - [64.1、当前启动接入与预留接口](#device-guard-launch-gate)
- [六十五、四工程测试文件的展示与用途说明](#ios-test-visibility-and-purpose)
- [六十六、四工程各自独立的真机与模拟器自动巡检](#ios-crash-crawler)
- [六十七、三工程 ARKit 空间实验室](#arkit-demo)
- [六十八、四工程全局语言与原生 Demo 逐页整理](#native-global-language-ui-review)
- [六十九、OC／Swift Pod 随库 Stability 测试](#swift-pod-stability-tests)
- [七十、首页菜单视觉与四工程最近使用](#native-home-menu-and-recents)
- [七十一、四原生工程的真实 Core Data Demo](#native-coredata-demos)
- [七十二、五端首页浮钟与世界时钟骨架](#world-clock-skeleton-20261116)
- [七十三、首页返回、侧栏与开屏浮钟](#native-home-behavior-20261116)
- [七十四、四类基础工程的应用间跳转、首页图标与 Widget 命名](#demo-app-jump-and-widgets-20261123)
- [七十五、SwiftUI 首页、侧滑菜单与独立搜索](#swiftui-home-drawer-search-20261124)
- [原生 Demo 分组与交互合同](#ios-demo-interaction-20261124)
- [Demo 联调工具随工程独立交付](#ios-demo-tools-portable-20261124)
- [iOS WebSocket 双向通信 Demo 的固定地址](#ios-websocket-fixed-endpoint-20261125)
- [React Native、Vue 3／uni-app Demo 与 Swift UIKit 平行](#rn-demo-swift-parity-postinstall-20261127)
  - [React Native 私有工作区组件治理](#rn-workspaces-20261226)
  - [uni-app 私有工作区组件治理](#uniapp-workspaces-20261226)
  - [原生 JavaScript 与 Vue 3 Web Demo](#web-js-vue-demo-20261128)
- [Android Java、Kotlin 与原生 HarmonyOS Demo](#native-android-java-kotlin-harmonyos-20261128)
  - [鸿蒙双工程的本地组件治理](#harmonyos-local-packages-20261226)
  - [原生鸿蒙 Demo 动态选用 SDK](#harmonyos-demo-dynamic-sdk-20261202)
  - [仓颉 Demo 构建环境补齐](#harmonyos-cangjie-sdk-20261202)
- [大前端 Demo 双基准与本地私有公共包](#frontend-demo-dual-baseline-20261129)
- [JobsBaseConfig 各级官网主题与语言](#jobsbaseconfig-site-preferences)
- [JobsBaseConfig 父仓项目目录按平台链接](#jobsbaseconfig-platform-readme-20261201)
- [JobsAsyncUIKit 三端规划](#jobsasyncuikit-plan-20261203)
- [OC 新工程与 Swift 工程的本地 Swift Package 入口](#jobsby-pods-local-spm-20261207)
- [JobsBaseConfig 的三个原生 MacOS 桌面靶场](#jobsbaseconfig-macos-labs)
- [JobsBaseConfig 子仓脚本与项目级 Codex Skills](#jobsbaseconfig-project-codex-skills-20261207)
- [Swift UIKit 官网按变更增量同步](#swift-site-sync-20261226)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

> 当前总行数：591（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

> Swift 与 Objective-C 新旧仓库的固定映射与共享处理边界。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、仓库映射 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- Swift 侧：`/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo`。
  - <span id="swift-uikit-podfile-targets">Swift UIKit 目标配置</span>。用户于 2026-12-17 明确指定，状态 confirmed，创建与更新于 2026-12-17。主 target、嵌套测试 target、Flutter 接入与旧网络 Demo 的直接依赖放在 `Podfile`，`Podfile.deps` 仅定义依赖分组。复制工程时在 `Podfile` 修改两个目标名。
- SwiftUI 侧：`/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftUIBaseConfigDemo`。
- OC 新项目：`/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods`。
- OC 老项目：`/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo`。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、项目关系 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- OC 新项目由老项目升级而来，把主工程中的部分能力拆分为本地 Pods，大多数能在老项目主工程中找到来源或对应功能。
- 用户于 2026-12-27 确认 OC 双分支接入 [**Bazel**](https://bazel.build/)，2026-12-31 明确要求对齐 Swift UIKit 的模块目录与构建方式。状态 confirmed，创建于 2026-12-27，更新于 2026-12-31。上方路径表中的 OC 老工程 `main` 与同级新工程 `byPods` 均以 `JobsModules` 取代原根目录 `JobsByPods`。本笔记两套 OC 的旧组件根路径约定均已 superseded，历史快照保留原名。两个工作目录、分支名、Pod 名和 `Scripts/ScriptsByPods` 保持原状。老工程仍用主 target 集成，自建组件在 `//JobsModules:组件名` 下提供根目标别名。新工程在该包定义目标，保留本地 Pod、单包 SwiftPM、`JobsAllPods` 和根目标别名。两仓用 `./build-ios.command` 统一入口。完整宿主仍由 Xcode 工作区构建，Bazel 另提供独立批编、原生 objc_library、测试、头像示例及聚焦和全量验证工程。改目录时同步实际消费方、生成器、官网与 CI。详见各自的资产盘点。 ^oc-bazel-goal
- 2026-12-31 用户提出将上方仓库表中的 Android Java、Android Kotlin、React Native、Vue 3 和原生 JavaScript 五个独立工程接入 [**Bazel**](https://bazel.build/)。状态 confirmed，创建及更新于 2026-12-31。当前实现已在本机验证，统一从各自项目根目录运行 `./bazelw run //:prepare`、`./bazelw build //:assemble`、`./bazelw test //:tests`，依赖各自的 Gradle、Expo、Xcode 或 Vite 工具链。保留各自组件目录与原命令。两套 Android 默认导出调试 APK 和 AAR，RN 默认导出两端 Metro 资源，Vue 3 与 JavaScript 默认导出静态站点。RN 与 JavaScript 另有 `//:apk`、`//:ios_app`。 ^jobsbaseconfig-bazel-five
- 用户于 2026-12-27 确认 Swift UIKit 与 OC 的 `main`、`byPods` 工程根 README 用于介绍项目、传统构建和阅读入口，独立成章说明 [**Bazel**](https://bazel.build/) 在各自项目中的实践，用 [**Mermaid**](https://mermaid.js.org/) 绘制构建流程图，官网同步展示。白皮书 1.1～1.6 的操作、联调与巡检详述归各自的 `.项目相关报告/项目白皮书.md`。Swift 的 iPhone Duo 适配与验收归 `.项目相关报告/App骨架功能盘点.md`，语言特性与工程 FAQ 归 `SwiftDoc.md/Swift相关经验.md/Swift相关经验.md`。状态 confirmed，创建与更新于 2026-12-27。 ^ios-readme-scope
- 从 OC 新项目平移能力到老项目时，不照搬本地 Pod 形态，不新增 Pod 依赖；应把源码、资源、Demo 入口和工程引用平移到老项目主工程既有目录与 target。

- <span id="oc-widget-shared-store-20261120">OC 新旧工程的 Widget 共享存储</span>：用户于 2026-11-20 对照 Swift UIKit 的 `JobsWidgetShared/JobsWidgetSharedStore.swift`，明确要求 OC 新旧两侧具备对应的 Objective-C 实现。状态 confirmed，创建及更新 2026-11-20，仓库见第一节。宿主与扩展使用同一份 Foundation 存储实现，沿用现有 `group.com.JobsOCBaseConfigDemo` 与 OC 持久化键，WidgetKit 时间线和 SwiftUI 视图保留系统接口。当前集成及验证以各工程的资产盘点为准。

## <span id="jobs-toc-heading-4" data-jobs-toc="v2">三、格式化约束 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 执行范围和验证见 [[30-工作流决策/工作流决策#四、Jobs Swift / Objective-C 仓库族格式清理|仓库族格式清理决策]]。

## <span id="jobs-toc-heading-5" data-jobs-toc="v2">四、Swift 主工程交互边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-17 明确确认，且已由 Swift 主工程源码复核。演武堂根页面 `RootListVC` 是半屏抽屉边缘右滑的唯一打开入口；当页面被 push、present 或切换至其它 Tab 时，必须拒绝打开手势，但不影响已打开抽屉的关闭手势。通过 `JobsSideDrawerConfiguration.shouldBeginOpeningGesture` 注入页面判定，避免调用方散落特判。
- 来源：用户于 2026-07-17 提出开屏期间不得穿透触发抽屉，且已由本地 Pod 源码复核。`JobsSwiftSplash` 展示期间必须保存并暂停宿主根视图的既有手势；开屏结束或释放时恢复各手势原有启用状态。交互隔离由开屏组件负责，不让业务层或抽屉组件耦合该规则。

## <span id="jobs-toc-heading-6" data-jobs-toc="v2">五、三端控制器销毁提示 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-19 明确要求，并已在 Swift、OC 新项目和 OC 老项目完成源码复核。三个项目的设置页都要提供控制器销毁提示开关，并保持同一交互文案与默认行为。
- 开关使用持久化键 `com.jobs.debug.showsControllerDeinitTips`，未配置时默认开启；判断必须在实际销毁回调发生时读取，使已经创建的控制器也能立即响应设置变化。
- 关闭开关只隐藏 `deinit` / `dealloc` 的 Toast，包括专用内存释放检查页的“检查者出栈”；通知移除、调试日志、retain count 检查和其它清理逻辑继续执行。

## <span id="jobs-toc-heading-7" data-jobs-toc="v2">六、Swift 传感器 Demo 表达边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-19 针对 CoreMotion 陀螺仪页面明确确认。传感器 Demo 不能只展示三轴原始坐标；应把用户的持机、手腕和身体动作翻译成可见、可读或可触的实时反馈，保留原始数据作为辅助信息，让 Demo 体现人的参与感和能力语义。

## <span id="jobs-toc-heading-8" data-jobs-toc="v2">七、OC 开屏退出边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 已替代：本节早先关于“隐藏系统返回键”和“按导航栈退出”的记录不符合实际架构，不再作为实现依据。
- 来源：用户于 2026-07-19 结合 Swift 侧实现明确纠正。开屏页是直接覆盖在宿主页面上的子控制器，不创建导航栏或返回键，也不存在“隐藏返回键”的说法。
- 倒计时按钮在运行期间必须保持可点击；用户点击右上角按钮或倒计时自然结束时，都执行同一 `finish` 路径并移除开屏子控制器覆盖层。
- OC 全局导航默认 UI 只能对 `navigationController.viewControllers` 中的真实入栈成员生效；不能仅凭子控制器继承得到的 `navigationController` 属性判定。否则会给开屏覆盖层错误创建 GK 导航栏，产生本不存在的返回键和标题。
- `JobsOCSplashPresenter` 不能直接对 `UINavigationController` 调用 `addChildViewController:`，该容器会把子控制器纳入 `viewControllers`。传入系统容器时必须递归取当前可见内容控制器作为开屏父控制器，同时保留对原容器与内容页手势的暂停和恢复。
- 来源：用户于 2026-07-20 和 2026-07-21 结合 Swift 侧表现及 `UIButtonConfiguration` 管线再次明确确认。OC 新、老工程的右上角跳过 / 倒计时按钮不能先显示矩形再圆角化；按钮创建时先按默认 `36pt` 高度应用 `18pt` 圆角，布局完成后再按真实高度的一半校准。`UIButton` 的背景色与圆角必须调用方言自建封装的按钮专用 API：OC 使用 `jobsResetBtnBgCor` / `jobsResetBtnCornerRadiusValue`，在 iOS 16+ 写入 `UIButtonConfiguration.background`、旧系统回退传统管线；Swift 使用 `UIButton.byConfiguration(...)` 及 `UIBackgroundConfiguration` 的背景 / 圆角 DSL，或等价的更高层 Jobs 统一封装。不能仅使用通用 `UIView.byCornerRadius` / `UIView.byBgColor` 或直接修改 `button.layer`。

- <span id="oc-exclusive-splash-and-list-entry-20261124">新旧 OC 全屏开屏、首页列表与搜索框</span>。来源为用户 2026-11-24 明确反馈，状态 confirmed，创建／更新 2026-11-24。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo` 与 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`。开屏覆盖当前 Scene 的完整画面，跳过或倒计时结束后才显示首页。用户于 2026-11-27 明确要求首页在覆盖层后提前准备，开屏结束直接移除覆盖层，避免首页二次安装产生黑屏。首页默认参考 Swift UIKit 直接打开 Demo 列表，原有设置可切换的 TabBar 仅在进入主页后显示，底栏随生效主题配色。白天独占搜索的输入底色和边框应与页底清楚区分。实现与实测查两工程资产盘点。

## <span id="jobs-toc-heading-9" data-jobs-toc="v2">八、OC AppDoor 页面边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-19 结合登录态与注册态截图明确确认。`JobsAppDoorVC_Style2` 是全屏认证页面，不展示系统导航栏或 GK 自定义导航栏，也不保留导航标题和顶部返回按钮。
- AppDoor-2 的 Logo 只服务初始登录卡片；横滑切换到注册或忘记密码卡片时必须隐藏，返回登录态时才恢复。
- 登录态 Logo 使用正方形容器并保持原图等比缩放，禁止横向拉伸；用户名、密码、确认密码、短信验证码和图形验证码的占位文字与真实输入起点统一靠近左侧图标。手机号继续使用独立的国旗 / 区号复合布局，但号码占位文字、光标和真实输入统一使用 `4pt` 内部起点，避免与 `+86` 之间留出过宽空白。
- 注册卡片保持独立卡片横滑结构；提交按钮上移，下面固定放“返回首页”。完整注册表单使用紧凑字号、较小字段间距和按字段数动态计算的容器高度，避免内容被上下边缘挤压。
- 来源：用户于 2026-07-20 结合 AppDoor-1 / AppDoor-2 登录态截图明确确认。AppDoor-1 的“记住我 / 忘记密码”使用与 AppDoor-2 一致的 `12pt` 字号。iOS 16+ 必须把字体写入 `UIButtonConfiguration`，不能只修改会被配置层覆盖的 `titleLabel.font`。旧侧栏与“返回首页”共用 `15pt` 的约定已由下条 2026-11-04 要求替代（superseded）；返回首页字号不因此改变。
- 来源：用户于 2026-11-04 结合 OC 新工程模拟器截图明确要求，并要求 OC 新旧与 Swift 一并检查；状态：confirmed；适用范围：三工程 JobsAppDoor 两套样式。国旗与对应区号首次显示及国家回写均保持同行；音量面板点击外部立即收起，同一次点击继续响应原输入框／按钮；登录／注册侧栏与提交文字使用半粗体 `18pt` 设计基准、标题 `22pt`，OC Style1 保留既有 `JobsWidth` 缩放。
- 后续授权修复（2026-11-04 任务，scoped-verified）：AppDoor 真机通过原生 `MPVolumeView` 调系统媒体音量并观察 `outputVolume`，局部播放器保持增益1；模拟器仅由页面滑条调播放器。OC 入口故障的实际缺口为 `NSObject+Data.byRequestParams`、`UINavigationItem.byTitle`／`byLeftBarButtonItems`，已在真实所属层同步新旧；Input7 同步初值回调改用创建参数弱引用，Style2补齐真实国家列表路由。三工程两套Style已分别完成构建与国家回写、音量数值、外点传递的实触验证；不代表真机实体键或 Device Hub 侧键可听效果已验收。此前巡检章节记载的这几项失败属于修复前基线，原证据保留。
- 来源：用户于 2026-07-22 结合 AppDoor-1 倒计时截图明确确认。AppDoor-1、AppDoor-2 共用的验证码按钮必须单行完整显示；倒计时阶段使用 `还剩 %ld 秒` 语义的完整本地化格式文案，并在按钮内水平居中，不能只拼接一个本地化的“秒”单位。

## <span id="jobs-toc-heading-10" data-jobs-toc="v2">九、三端 Demo 列表悬浮时间按钮 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-19 明确要求。Swift、OC 新项目和 OC 老项目的 Demo 列表设置页都要提供悬浮时间按钮的显示开关，使长按隐藏后仍可在设置中重新开启。
- 三端共用持久化键 `com.jobs.demoList.showsSuspendTimeButton`，未配置时默认显示；原地长按直接关闭后持久化隐藏，列表页重新出现时按开关状态刷新。
- 悬浮时间按钮隐藏时同步暂停时间刷新定时器，恢复显示时重启定时器；不影响 Demo 列表其它悬浮按钮。
- <span id="floating-time-fullscreen-drag">2026-11-13 全屏拖动纠正</span>：用户明确指出头部区域限制背离原始用途，状态 confirmed；适用范围为 Swift UIKit、OC 新旧三个首页。时间按钮必须悬浮在首页可见全屏范围内自由拖动，只按可见屏幕边界防止离屏，不限制在头部、预留条或固定行；各端原有释放吸边规则沿用，不为扩展拖动范围改变磁吸语义。初始位置可以避开导航，用户拖动后不得因布局、计时、主题或语言刷新被强制拉回头部；默认显示、原点击、长按隐藏及设置恢复功能保留。本轮 UI 整理引入的“仅头部拖动”处理为 superseded，不能再以美观或避免遮挡为由恢复该限制。
- 2026-11-13 限定修复验证（scoped-verified）：仅改三端首页控制器，共 3 份 Jobs 源码，公共悬浮组件未改；三个 App 构建与 iPhone17Pro／iOS27.2 模拟器真实拖动通过。中下部、底部、左右吸边后，计时／滚动／刷新／主题／语言返回位置保持；短按、长按取消／隐藏和设置恢复验证通过。Swift 最终恢复原 nearestEdge；中间 none 版本证据另存并注明绑定未变的点击长按复用边界。完整证据为 `/Users/jobs/.codex/visualizations/2026/11/13/floating-clock-fullscreen/review.json`；没有重新全跑全部 Demo 或外推真机验收。
- 用户 2026-07-21 要求的系统隐藏确认弹窗已 superseded。现行交互见[[#home-clock-action-20261213|跨端浮钟手势]]。

## <span id="jobs-toc-heading-11" data-jobs-toc="v2">十、Swift / OC 刷新动画插件边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-19 明确要求，并于 2026-07-22 确认 Swift 侧也必须具备同等能力。`JobsOCRefresher` 和 `JobsSwiftRefresher` 只负责刷新状态机、触发距离、视图槽位和状态转译，不得写死单图、多图、GIF、Lottie 或品牌动画的具体渲染逻辑。
- 刷新表现统一由 Swift / OC 两侧的 `JobsFuseAnimation` 承载，并通过语义对齐的动画协议消费下拉进度与刷新阶段；系统菊花、单图、多图定时轮播、GIF、Lottie、今日头条风格和抖音风格均作为同级插件实现。
- 动画既可在配置阶段注入，也必须支持刷新槽位挂载后的运行时原位替换；替换动画不得重建或打断对应的 `JobsOCRefresher` / `JobsSwiftRefresher` 状态机。
- Swift 侧的协议、品牌动画和配置对象收口到 `JobsFuseAnimation`；`JobsSwiftRefresher` 仅保留 `JobsState` 到动画阶段的适配容器及原位替换 API。今日头条和抖音刷新动画必须可在同一已挂载 Header 上运行时互换，不重建刷新状态机。
- 来源：用户于 2026-07-20 用真实录屏纠正。今日头条刷新不是双三角整体旋转或交替呼吸，而是同一条红色闭合轮廓约用 `0.65s` 完成“蝴蝶结 → 左尖三角 → 四边形 → 右尖三角 → 蝴蝶结”的连续形变；后续以录屏轨迹为准，不再按静态截图臆造空间旋转。

## <span id="jobs-toc-heading-12" data-jobs-toc="v2">十一、三端 Label Demo 独立分组 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-20 明确要求。Swift、OC 新项目和 OC 老项目的 Demo 根列表都要为 Label 能力提供独立 `Label` section，不再混入 Timer 或通用 UI section。
- OC 新旧项目统一按 Demo 标题、副标题和控制器类名中的 `Label` 语义归类；Swift 项目在根列表数据源中显式维护 `Label` 分组。后续新增 Label Demo 继续收口到该 section。

## <span id="jobs-toc-heading-13" data-jobs-toc="v2">十二、三端 UI 属性化边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-21 以 `optionScrollViewByOptions:` 为例明确确认。创建后进入视图层级、绑定约束 / 事件 / 代理、参与页面生命周期或未来可能重配的 UI / 交互对象，必须保留所属类型可直接取得的引用；Swift 使用类型属性，OC 使用属性 + 懒加载 getter。
- 固定对象使用单一属性，重复动态生成的 UI 使用带元素类型的数组 / 字典属性统一持有。装配方法只编排属性，不把长期 UI 创建为局部变量后丢失引用。
- 该边界同步覆盖 Swift 主工程、OC 新工程和 OC 老工程的 Jobs 自维护代码；排除外援 / 生成代码、系统回调传入的复用对象、Jobs 工厂 / DSL 底层封装临时对象和纯计算临时值。

## <span id="jobs-toc-heading-14" data-jobs-toc="v2">十三、OC 事件 Block DSL 边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-21 结合 Swift 侧事件 API 明确要求。OC 按钮默认使用 `onClickBy` / `onClickAppendBy` / `onLongPressGestureBy` / `onLongPressGestureAppendBy`，分别承载点按替换、点按追加、长按替换和长按追加；业务调用保持 Block 化点语法链。
- 非按钮 `UIControl` 事件使用 `onJobsTap` / `onJobsChange` / `onJobsEvent`；生命周期内需要重绑或解绑时使用 `offJobsEvent`，避免重复注册。
- `byAddTarget` 作为 Apple Target-Action 兼容 API 保留，不删除，但不再作为 Jobs 自维护业务代码和 Xcode CodeSnippets 的推荐写法。
- 该规则同步覆盖 OC 新工程、OC 老工程及 `/Users/jobs/Library/Developer/Xcode/UserData/CodeSnippets`；排除手工引入的外部第三方原始码。

## <span id="jobs-toc-heading-15" data-jobs-toc="v2">十四、三端约束布局技术栈 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-21 明确确认。Swift 项目 Jobs 自维护 UI 布局统一使用 SnapKit；OC 新项目和 OC 老项目 Jobs 自维护 UI 布局统一使用 Masonry。
- 覆盖 Swift 主工程、OC 新 / 老项目主工程和三端 Jobs 自建本地 Pods；继续排除 `Pods/`、`JobsByPods/ManualBySwiftPods@Pods/`、`JobsByPods/ManualByOCPods@Pods/`、生成代码和确认的外援第三方源码。
- 项目代码禁止直接创建、激活或管理系统 `NSLayoutConstraint`，也禁止使用 `NSLayoutAnchor` 及 `topAnchor` / `leadingAnchor` / `widthAnchor` 等 Anchor API 生成约束。已有代码在被触碰或按范围整改时，Swift 改为 SnapKit，OC 改为 Masonry，并在同一归属工程反扫同类残留。
- 该约束持续写入并由 `jobs-swift` / `jobs-objective-c-pods` Skills 执行；Jobs DSL 底层也不得把系统约束包装后继续向项目代码提供。

## <span id="jobs-toc-heading-16" data-jobs-toc="v2">十五、三端截屏能力落位边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-21 明确确认。截屏提示与敏感区域截屏保护是两个独立 Demo，三端统一由 `JobsScreenCapture` 能力承载。
- Swift 项目与 OC 新项目以本地 Pod 形式接入；OC 老项目不新增 Pod，源码集中放入主工程 `OCBaseConfig/JobsMixFunc/JobsScreenCapture`，Demo、入口和工程引用直接加入既有 target。
- 截屏提示基于系统截屏完成通知，只能在截屏发生后提示；截屏保护用于让指定敏感区域在系统截图中不可见，不表述为禁止物理按键或阻止系统产生截图。截屏保护的最终效果必须在真机上复核。
- 来源：用户于 2026-07-22 进一步确认。截屏提示页和截屏保护页都提供主动截屏触发点；主动截屏渲染当前窗口并按相册 `add-only` 权限保存，拒绝授权或保存失败时必须明确反馈。程序主动截屏不伪造成系统截屏通知，Tips 页把系统截屏与按钮截屏分开计数；保护页用同一触发点对比保护开关前后的相册结果。

## <span id="jobs-toc-heading-17" data-jobs-toc="v2">十六、三端 Excel 与 UILabel 滚动文字边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-21 明确确认。Swift 侧通用表格能力命名为 `JobsSwiftExcel`，OC 侧命名为 `JobsOCExcel`；Swift 项目和 OC 新项目以本地 Pod 接入，OC 老项目不新增 Pod，源码集中放入主工程 `OCBaseConfig/JobsMixFunc/JobsOCExcel`，Demo、入口和工程引用直接加入既有 target。
- Excel 的冻结语义与 Office 一致：指定冻结到第 `N` 列时，`0...N` 列共同固定；未指定时不冻结。列宽、表头高和行高保持固定，横向滚动只作用于冻结列右侧的内容区，并允许 Excel 作为 `UITableViewCell` / `UICollectionViewCell` 内的独立组件复用。
- 每个表头格和数据格都支持独立文字策略：缩小字体、单行尾部省略、多行尾部省略、横向滚动；策略由统一的 `JobsLabelTextDisplayMode` 表达，不为四种显示方式派生四套 Cell。
- 滚动文字是 `UILabel` 的附加能力，不再公开 `JobsOCScrollingLabel` / `JobsSwiftScrollingLabel` 子类。源码与 API 统一命名为 `UILabel+Scrolling`：OC 使用 `UILabel (Scrolling)` 分类，Swift 使用 `extension UILabel`；由于 Pod 名不能使用 `+`，对应模块名分别为 `JobsOCUILabelScrolling` 和 `JobsSwiftUILabelScrolling`。
- 来源：用户于 2026-07-22 进一步确认。OC 的 `JobsLabelTextDisplayMode` 统一定义在 `JobsOCDefs` 的系统枚举区域，`JobsOCUILabelScrolling` 只消费该枚举；OC 新项目与 OC 老项目保持同一归属。
- `JobsOCUILabelScrolling` 的关联对象 Key 必须使用 `JobsKey`，读写使用 `Jobs_getAssociatedObject` / `Jobs_setAssociatedRETAIN_NONATOMIC`，不在功能模块内重复手写静态 Key 和 Runtime API。
- OC / Swift 两侧滚动文字实现中的 UILabel 配置都必须走各自 `JobsOCDSL` / `JobsSwiftDSL`。UILabel 文字阴影与 UIView 的 CALayer 阴影语义不同，Swift 侧使用 UILabel 专用 DSL，不借用 UIView 图层阴影接口。

## <span id="jobs-toc-heading-18" data-jobs-toc="v2">十七、三端 `switch` / `case` 分支注释 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-22 明确确认。Swift 主工程、OC 新工程和 OC 老工程中 Jobs 自维护的新增、修改及存量回归代码，只要使用 `switch`，每个 `case` 都必须在使用处写注释，说明对应枚举值、业务语义或处理目的；枚举定义处已有注释不能替代分支注释。
- 用户于 2026-07-22 进一步确认注释形态：分支说明必须独立成行，使用 `///` 放在 `case` 紧邻上方并保持同缩进；禁止 `case ...: // ...` 行尾写法。已有行尾业务说明上移时保留原语义。
- 多个枚举值合并在同一分支时可以使用一条合并语义注释；连续的多个 `case` 标签必须分别写注释，`default` / `@unknown default` 也要说明兜底或未知值处理语义。
- 2026-07-22 存量回填已完成：Swift 侧补 1578 条，涉及 172 个 Jobs 自有文件；OC 新工程补 903 条，涉及 117 个文件；OC 老工程补 616 条，涉及 77 个文件。第三方、他人署名和归属不明文件均未修改。
- 2026-07-22 独立注释形态回归已完成：Swift 侧 1689 个分支 / 185 个文件，OC 新工程 1023 个分支 / 117 个文件，OC 老工程 723 个分支 / 77 个文件，均已收口为紧邻上方的同缩进 `///`；普通行尾分支注释、缺失注释和缩进不一致均为 0。
- 该约束持续写入并由 `jobs-swift` / `jobs-objective-c-pods` Skills 执行。

## <span id="jobs-toc-heading-19" data-jobs-toc="v2">十八、Jobs iOS 三仓 Demo 入口图标映射容错 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 2026-12-04 用户确认 OC 新旧和 Swift UIKit 的 Demo 列表每行只显示一个前置图标。自带彩色 Emoji 的标题使用该 Emoji，纯文字标题使用语义图标。首页、置顶和搜索结果复用这一行策略。用户同日确认图标在统一的前置列对齐，长标题滚动时只移动文字。
- 2026-12-04 用户确认进度类 Demo 入口在 Cell 前保留独立的固定图案，充电式动效放在主标题内，保证整个动效可见。适用于 OC 新旧和 Swift UIKit 的进度入口（confirmed）。
- 来源：用户于 2026-07-22 先后在 `JobsSwiftExcelDemoVC`、`JobsOCExcelDemoVC` 因缺少入口图标映射触发崩溃后明确确认。新增或重命名 Demo 入口时，必须同步全量对账 Swift `RootFoldTableCell.demoIconSymbolNamesByVCType` 和 OC 新、老工程 `JobsOCRootFoldTableCell.demoIconSymbolNamesByClassName`，保持所有入口显式配置语义贴合且互不重复的图标。
- 图标缺项、重复或系统图标名无效属于展示配置问题，不得使用 `precondition` / `preconditionFailure` / `NSAssert` 中断 App。缺项或无效时使用明确兜底图标并输出一次诊断，重复时输出一次诊断；同时通过入口类型、映射类型和图标值的全量校验提前发现问题。
- 2026-07-22 OC 新、老工程已完成全量对账：两边各有 87 个根入口，入口集合一致；图标表各 88 项（含非根入口 `JobsOCCountryCodeCtrl`），入口缺项、重复图标和当前系统无效图标均为 0。

## <span id="jobs-toc-heading-20" data-jobs-toc="v2">十九、Swift 相机与照片滤镜入口 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-22 明确确认。视觉滤镜是相机 / 相册或录制场景的用户功能，不能只藏在“打马赛克”的 Core Image 实现中；Demo 根列表必须能通过“滤镜”搜索到真实可操作入口。
- 当前实现归入 `PhotoAlbumDemoVC`：相机拍照完成后直接进入照片滤镜工作台，相册图片可点击进入；工作台提供原图、黑白、铬黄、怀旧、鲜艳、漫画、强度调节、结果预览和相册保存。后续若增加实时视频滤镜，继续放在相机 / 录像链路，不另建脱离媒体输入的孤立占位页。

## <span id="jobs-toc-heading-21" data-jobs-toc="v2">二十、OC 主 App 安装显示名 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-22 明确要求。OC 新项目与 OC 老项目安装到设备后的主 App 显示名统一为 `OCDemo`。
- 显示名通过 `APP_DISPLAY_NAME`、`INFOPLIST_KEY_CFBundleDisplayName` 与现有 `InfoPlist.strings` 本地化链路保持一致；不连带修改 `PRODUCT_NAME`、Bundle ID、测试 target 或 Widget 名称。

## <span id="jobs-toc-heading-22" data-jobs-toc="v2">二十一、OC JobsAppDoor Pod 目录边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 已被“二十二、Swift / OC JobsAppDoor 产物对齐边界”替代。旧结论只覆盖目录改名和资源归位，遗漏了公共件真实归属与 Swift 侧生成树同步要求，不再作为完整执行依据。

## <span id="jobs-toc-heading-23" data-jobs-toc="v2">二十二、Swift / OC JobsAppDoor 产物对齐边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-22 检查实际产物后明确纠正，Swift 与 OC 侧不能只做到目录名称相似，必须对账 Xcode `Development Pods` 的真实生成树。
- 两侧 Pod 根层统一按 `Core / Pod / Resource / Support Files` 展开；OC 额外保留语言所需的 `JobsAppDoor.h`，Swift 可保留本地化 `JobsAppDoor.strings`，这类语言差异不改变公共骨架。
- `Core` 下固定为 `登录注册模块公共件`、`JobsAppDoorStyle1`、`JobsAppDoorStyle2`。`JobsAppDoorResource`、`BaseContentView`、`JobsAppDoorForgotCodeContentView` 被两套 Style 同时使用，必须归入 `Core/登录注册模块公共件`，不得因历史上位于 `Core/JobsAppDoor` 就整体塞进 Style1。
- `Resource` 与 `Core` 平级，统一收纳 `AppDoor.xcassets`、`Images`、`Videos` 和按需存在的本地化目录；输入框预览图片归入 `Resource/Images/登录注册模块公共件`。Swift / OC 资源包统一命名为 `JobsAppDoorResources.bundle`。
- Podspec 调整后必须同时在两边执行 `pod install` 并打印 `Development Pods > JobsAppDoor` 真实树；验收标准是源码不再散落根层、图片和视频不再摊平或重复显示，不能只看磁盘目录或 podspec 文本判断已对齐。

## <span id="jobs-toc-heading-24" data-jobs-toc="v2">二十三、三端开屏内容设置边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-22 明确要求。Swift 项目、OC 新项目和 OC 老项目的设置页必须完整展示开屏框架支持的五种内容类型：本地图片、本地 GIF、远程图片、本地视频、远程视频；不能只提供图片 / 视频二选一，也不能继续依赖启动入口里的注释切换。
- 三端内容类型使用持久化键 `com.jobs.splash.contentTypeForNextLaunch`，未配置或值无效时默认本地图片；“下次是否展示开屏”与“下次展示哪种内容”是两个独立设置，互不覆盖。
- 启动入口读取内容类型后再构造带实际资源名或 URL 的 `JobsSplashConfiguration` / `JobsOCSplashConfiguration`。OC 新旧项目复用现有 `1242x2688.png`、`GIF大图.gif` 和 `welcome_video.mp4`；Swift 复用“米老鼠 / 唐老鸭 / 迪斯尼”图片在临时目录生成本地 GIF，并复用 `welcome_video.mp4`，不新增无意义占位素材。

## <span id="jobs-toc-heading-25" data-jobs-toc="v2">二十四、三端远程开屏视频预加载边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-23 明确要求。Swift 项目、OC 新项目和 OC 老项目选用远程视频开屏时，只能播放已经完整落盘的远程文件；远程视频尚未缓存或下载失败时，本次开屏立即播放配置的本地视频兜底，不能等待远程请求阻塞开屏展示。
- 远程视频预加载仅允许非蜂窝网络，并在未缓存期间于倒计时按钮左侧显示本地化提示“仅在 Wi-Fi 环境下下载视频”。提示归开屏组件内部布局，Swift 使用 SnapKit，OC 新旧实现使用 Masonry。
- 预加载任务归缓存单例所有，不归 `JobsSplashVC` / `JobsOCSplashVC` 所有。倒计时结束、用户手动跳过、开屏覆盖层移除或控制器释放时，均不得取消远程视频预加载；页面持有的可取消任务只保留给远程图片。
- 下载失败后保留待办 URL 并使用退避间隔持续重试，下载完成前跨启动恢复；即使下次启动关闭开屏展示，也要先唤醒未完成的预加载。只有完整非空文件成功落入缓存后才清除待办，下一次开屏直接播放该缓存。
- 三端配置都要显式传入现有 `welcome_video.mp4` 作为本地兜底。Swift 能力归 `JobsSwiftSplash` 本地 Pod，OC 新项目归 `JobsOCSplash` 本地 Pod，OC 老项目同步维护主工程 `OCBaseConfig/JobsMixFunc/JobsOCSplash` 对应实现。

## <span id="jobs-toc-heading-26" data-jobs-toc="v2">二十五、三端 Demo 子页全局主题入口 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 明确要求。Swift 项目、OC 新项目和 OC 老项目从 Demo 根列表进入的每个导航 / 模态子页面，以及按约定命名的独立 Demo 页面，导航栏最右侧必须提供统一的全局主题切换按钮；按钮切换全部已连接 Scene 的 Window，不得只修改当前控制器或单个 Window。
- Swift 由 `JobsByUIKit` 的 `jobsSetupGKNav(...)` / `jobsEnsureNavigationDefaults()` 统一注入，识别 `RootListVC` 导航流及运行时类名以 `DemoVC` 结尾的页面；OC 新项目由 `JobsBaseUI` 公共分类注入，OC 老项目同步维护主工程对应分类，识别 `ViewController_1` 导航流及类名包含 `Demo` 的页面。三端都复用各自主列表已有的持久化主题状态，并保留页面已有右侧业务按钮。
- 2026-11-24 确认设置页例外。独立设置页遵循[[30-工作流决策/工作流决策#settings-page-controls-20261124|设置页导航与主题行]]，公共导航跳过右侧快捷入口注入。
- 专门演示系统导航栏的 `JobsNavigationDemoVC` 仍使用系统导航栏，但主题入口必须写入 `navigationItem`；其余 Demo 子页使用 Jobs/GK 导航栏。
- 各 Demo 不再重复声明月亮 / 太阳主题按钮或局部 `overrideUserInterfaceStyle` 切换。页面原有右侧业务动作继续保留，但图标必须与刷新、打乱、增删、翻页、播放等真实语义对应，避免和主题入口混淆。
- 三端项目 README、OC 本地 Pod README 与导航栏 [**Xcode**](https://developer.apple.com/xcode) CodeSnippets 必须传播自动注入规则，不再复制“取第一个 Window 并局部改主题”的旧示例。

## <span id="jobs-toc-heading-27" data-jobs-toc="v2">二十六、三端双端功能对齐 Demo 颗粒度 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-23 明确要求。Swift 项目、OC 新项目和 OC 老项目中的双端差异功能不能集中到单个 Workbench / 聚合 DemoVC；每项独立功能必须拥有一个独立 DemoVC 页面，并作为独立条目直接接入 Demo 根列表。
- 可以复用只负责公共布局、标题、状态提示和单一主操作装配的页面基座，但基座不得承载二级功能菜单、多个功能按钮、`switch` 分发或跨功能状态机；复用基座不改变“一功能一页面”的入口颗粒度。
- 新增、拆分或重命名对齐 Demo 时，必须同步维护 Swift 根列表与图标映射、OC 新旧工程的 `Demos.h`、根列表和图标映射；非文件系统同步工程还要同步 Xcode 文件引用及 target membership。

## <span id="jobs-toc-heading-28" data-jobs-toc="v2">二十七、OC 双工程 README 与 CodeSnippets 同步工作流 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 明确要求。OC 新、老工程是同一组能力的两种管理形态：新工程将相关功能拆为本地 Pod 管理，老工程将相关功能直接集成于主工程管理。
- 每次调整任一 OC 工程中的 Jobs 自维护能力，都必须同步检查并更新两份根 `README.md` 与 `/Users/jobs/Library/Developer/Xcode/UserData/CodeSnippets` 中的相关代码块；覆盖新增、删除、重命名、公开 API、固定写法、Demo、资源、依赖和行为变化。
- 2026-10-08 新确认：OC 新旧工程根 `README.md` 直接共用一份逐字相同的文档，数据库选型与高频 I/O 对比单元必须同步；README 不再保留“仅工程形态说明不同”的双版本差异。新工程使用本地 Pods、旧工程直接集成主工程的形态差异，统一写在同一份兼容双形态说明中。
- 同步验收时，以源码、公开头和可运行 Demo 为 API 权威源；工程形态说明归一化后，两份 README 的对应章节必须一致，相关 `.codesnippet` 必须通过 `plutil -lint`。

## <span id="jobs-toc-heading-29" data-jobs-toc="v2">二十八、三端录音与录像快门视觉 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 结合 Swift 现状与微信录制界面截图明确要求。Swift、OC 新项目和 OC 老项目的录音、录像 Demo 快门统一采用白色实心内圆、透明间隔和白色外圈，不再使用蓝色或红色实心按钮主体。
- 录制进行中保持内圆和基础外圈为白色；若展示录制时长进度，只允许进度描边使用红色，不把整个快门主体切换为红色。短录音、长录音和视频录制入口遵循同一视觉语义。

## <span id="jobs-toc-heading-30" data-jobs-toc="v2">二十九、三端同质 Demo 表现形式入口 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 明确确认。“一项独立功能一个根入口”约束只用于不同业务能力；同一核心能力仅因 `UITableViewCell` / `UICollectionViewCell` 等容器或表现形式不同，不得重复占用多个 Demo 根入口。
- 同质表现形式使用一个语义明确的根入口，并在二级列表中分别进入各自的独立 DemoVC。二级列表只能分发同一能力的表现分支，不能借此恢复跨功能 Workbench 或把多项独立功能重新聚合。
- 当前三端“按钮完全覆盖在 Cell 上”统一由 `JobsButtonCoverCellDemoListVC` 承接根入口，再分别进入 Table / Collection 具体 Demo；新增、重命名或平移同类入口时同步维护三端根列表、图标映射及 OC `Demos.h`。

## <span id="jobs-toc-heading-31" data-jobs-toc="v2">三十、OC 老工程 CocoaPods 项目格式恢复 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：2026-07-24 已在 OC 老工程实测。出现 `Unable to find compatibility version string for object version '76'` 时，失败点在 [**CocoaPods**](https://cocoapods.org/) 生成 Pods 工程阶段，不是依赖解析或下载。
- 工程包含 `PBXFileSystemSynchronizedRootGroup` 时不能盲目降到旧格式；当前 `xcodeproj 1.28.1` 支持 `77` 而不支持 `76`，因此把 `objectVersion` 与 `preferredProjectObjectVersion` 同步为 `77`，保留同步组结构。
- 修复后执行 `pod install --no-repo-update`，并验证主工程与 `Pods.xcodeproj` 根对象均为 `PBXProject`、`xcodebuild -workspace ... -list` 能列出 App 与 Widget Scheme；不能只依据 CocoaPods 最后一行判断成功。

## <span id="jobs-toc-heading-32" data-jobs-toc="v2">三十一、Swift 相册照片与桌面 AppIcon 边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 明确要求使用相册照片，并已按工程资源结构验证。iOS 公开 API 只能切换安装包内预置并声明的 AppIcon，运行时从相册读取的任意照片不能直接成为桌面图标。
- 相册照片复制功能只负责裁剪、预览和管理 App 内副本；真正的桌面图标必须准备无透明通道的 `1024×1024` 图片，替换 `Resources/AppIcons/*.icon/Assets/Front.png`，保持备用图标名与 `CFBundleAlternateIcons` 一致，再重新编译安装。
- 验证不能停在 `setAlternateIconName` 成功或中间资源产物；要确认备用图标已进入最终 `Assets.car`，并以重新安装后的设备表现为准。

## <span id="jobs-toc-heading-33" data-jobs-toc="v2">三十二、Jobs 导航栏主副标题语义 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 明确确认。导航标题包含 `@` 时，`@` 前为主标题、后为副标题；按第一个 `@` 拆分并上下展示，后续 `@` 保留在副标题中。没有 `@` 时继续使用单行标题。
- Swift 侧通过 `jobsSetupGKNav(title:)` 完成基础导航配置，再写入自定义 `gk_navTitleView`；OC 侧复用 `GKCustomNavigationBarExtra gk_navTitleViewBy:` 与 `textModel` / `subTextModel`，不修改第三方 `GKNavigationBar` 源码。
- 双行标题继续复用公共导航层自动注入的主题按钮，保留页面已有业务按钮；页面不得为标题修复重复创建局部主题入口。
- 来源：用户于 2026-10-27 要求三侧首页省略 `JobsBaseConfig@` 并点击进入各自仓库，随后用 OC 截图指出临时构建目录泄漏到副标题；状态：confirmed（显示与跳转要求）、verified（已安装 OC App 的目录元数据污染来源及两侧 SE3 / iOS 27.0 首页显示回归）；创建 / 更新：2026-10-27。首页仓库副标题使用稳定名称：Swift 为 `JobsSwiftBaseConfigDemo`，OC 旧为 `JobsOCBaseConfigDemo`，OC 新为 `JobsOCBaseConfigDemo@ByPods`；点击分别进入 Swift 仓库、OC `main` 仓库及 OC `byPods` 分支。`JobsProjectFolderName` / `SRCROOT` / `PROJECT_DIR` 等构建目录元数据可保留作诊断，不得再作为首页仓库显示名来源；只移除前缀仍会暴露任意临时目录。该首页规则独立于上文通用 `@` 主副标题拆分语义。本轮 OC 验证重编并重链接首页变更对象，复用其它缓存对象，不作为全部并行源码的完整重建验收；Swift 通过语法解析。

## <span id="jobs-toc-heading-34" data-jobs-toc="v2">三十三、Swift / OC Demo 完整对齐与中性分组 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-24 明确纠正。把 OC 能力平移到 Swift 时，不能只做极简单按钮壳；OC 页面的可见结构、交互入口、状态变化和完整能力在 Swift 侧也要达到同等表现，反向对齐同理。
- Demo 根列表按能力语义分组，不保留“OC 对齐”“Swift 来源”等来源语言分组或 Cell 标题；公开类名、标题和副标题使用中性业务命名。
- 本节补充“二十六、三端双端功能对齐 Demo 颗粒度”：前者约束页面完整度与命名，后者约束一功能一入口；两者同时满足，不能用完整聚合页替代独立 Demo，也不能用独立空壳冒充完整对齐。

## <span id="jobs-toc-heading-35" data-jobs-toc="v2">三十四、OC 老工程文件同步组编译清单 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：2026-07-27 已在 OC 老工程完成源码、workspace 构建和模拟器运行复核。当前 `PBXFileSystemSynchronizedRootGroup` 下新增或平移 Jobs 主工程 `.m` 时，只把文件落盘并让公开头可见不足以保证实现进入 App target。
- 在本工程当前项目格式下，必须同步把 `.m` 相对路径加入 `PBXFileSystemSynchronizedBuildFileExceptionSet.membershipExceptions` 的实际编译清单，并重新构建、运行验证；否则调用方可以通过头文件完成编译，但分类实现不会链接，最终以 `unrecognized selector` 崩溃。

## <span id="jobs-toc-heading-36" data-jobs-toc="v2">三十五、Swift / OC 应用层点语法“一镜到底” <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-27 先确认 OC“一链到底”，并于 2026-08-03 结合 Swift `UITableViewCell` 写法明确扩展为 Swift / OC 共用的“一镜到底”。规则覆盖三仓所有支持 Jobs DSL 的 View、Control、Layer、Cell、Model、配置对象、请求对象与业务基础对象；同一配置闭包或连续配置语义中，主接收者只作为链起点出现一次。
- Swift 子对象使用宿主级 `byXxx` / 配置闭包，OC 子对象使用返回主对象的 `byXxxBlock`。`UITableViewCell` 调用端从 Cell 级标题、副标题、图片、`contentView` 和选择状态 API 继续点出，不重新起 `cell.textLabel` / `cell.detailTextLabel` / `cell.imageView` / `cell.contentView`；缺少入口时先修真实归属层并保持返回 `Self`。
- 链序按具体类型到通用类型排列；值类型 mutating、同名异类型 DSL、返回父类和多个 `void` 终止动作必须按真实类型语义处理。查询、控制流、SnapKit / Masonry 构建器和第三方回调保留独立表达。全量审计只进入 Jobs 自维护源码，并以对应 workspace 真实构建验证，不能用强转、重复起链或裸系统 API 掩盖类型错误。

## <span id="jobs-toc-heading-37" data-jobs-toc="v2">三十六、三端设置二级展开与 Demo 列表文字策略 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-27 明确要求。Swift、OC 新项目和 OC 老项目设置页中的“开屏内容”“应用语言”“列表主/副标题”不能平铺全部选项；一级 Cell 展示当前值和展开 / 收起入口，点击后在同一表格中伸缩显示缩进的二级选项，再通过勾选完成设置。
- Demo 根列表二级 Cell 的主标题和副标题统一受同一持久化策略控制，键为 `com.jobs.demoList.cellTextDisplayStrategy`。策略顺序固定为一般裁切、单行省略号、缩小字体、连续跑马灯、左右来回滚动；未设置或值无效时默认连续跑马灯。
- 两级标题使用同一策略但保留各自既有字体与语义颜色。一般模式只裁切、不缩放和不补省略号；两种滚动模式只在文字真实溢出时启动，短文本继续走 UILabel 原生绘制。离屏、折叠和复用时暂停或停止滚动，重新可见时恢复。
- CoreText 滚动绘制前必须按 UILabel 当前 `traitCollection` 解析动态前景色和阴影色；无论是否溢出、使用哪种策略或处于深浅色主题，长文本颜色都要与同层普通短文本 UILabel 一致。

## <span id="jobs-toc-heading-38" data-jobs-toc="v2">三十七、三端 SceneDelegate 多场景边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-30 明确要求。Swift、OC 新项目和 OC 老项目都要提供可发现、可操作的独立 SceneDelegate Demo，覆盖新建、激活、关闭 Scene，会话快照、独立状态、状态恢复和 Scene 生命周期日志；不能只写静态说明。
- `AppDelegate` 继续负责进程级能力，`SceneDelegate` 与 `UIWindow` 按窗口会话独立存在。状态以 `UISceneSession.persistentIdentifier` 隔离，恢复与新 Scene 路由使用 `NSUserActivity`；禁止缓存全局 `SceneDelegate`，也禁止通过 `connectedScenes.first` 猜测当前窗口。
- 三端 `Info.plist` 必须声明 `UIApplicationSupportsMultipleScenes = YES`，运行时仍以 `UIApplication.supportsMultipleScenes` 判断环境能力；完整多窗口交互优先在 iPad 环境验证。
- Demo 中暂不支持、当前环境不可用或没有目标 Scene 的动作仍保持可点击，并通过 Toast 解释原因；真正调用系统能力后执行失败才使用 Alert。Swift 反馈必须绑定当前页面的 `view.window`，避免多 Scene 下把提示投递到错误窗口。
- OC 新工程保留主工程 Demo + 现有本地 Pods 基座；OC 老工程继续直接集成主工程，不新增 Pod，并把新增 `.m` 纳入文件同步组的 target 编译清单。
- 2026-10-15 用户明确要求：OC 新旧工程与 Swift UIKit 工程统一适配 Xcode 27 / iOS 27 SDK 的 Scene 生命周期要求，持续保留已有多窗口能力；`AppDelegate` 只做进程初始化，业务窗口、独立根控制器及开屏由所属 Scene 连接流程创建，不能仅保留 SceneDelegate 文件却继续复用全局窗口或根控制器。状态：confirmed；适用范围为本笔记三仓映射；创建 / 更新：2026-10-15。
- 同日确认文档交付：在 `JobsDocs/iOSDoc/UIKitDoc/` 下维护 `UIScene生命周期迁移与Xcode27启动适配.md/UIScene生命周期迁移与Xcode27启动适配.md`，用可编辑 Mermaid 时序图详细对照旧 AppDelegate 启动、新 Scene 冷启动，以及进程存活时的新建 / 重连 / 激活窗口；区分进程启动一次与每次窗口连接的执行边界。验证记录只写实际执行结果，不把配置或语法检查当运行验收。

## <span id="jobs-toc-heading-39" data-jobs-toc="v2">三十八、三端 Demo 架构智慧可发现性 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-07-30 结合时时彩多 Timer Demo 明确要求。Demo 除了真实可见、可操作和能辅助未来开发，还必须让关键架构判断可发现；复杂 Demo 应提供明确入口，以列表或等价结构展示其对象关系、所有权、状态真值、复用保护、竞态防护和生命周期治理，不能只让使用者从实现代码中自行猜测。
- 导航栏右上角继续遵守“有且只有一个入口”。页面存在业务动作时，由三端公共导航层把全局主题切换与页面业务动作统一收进该入口的操作列表，不得并排增加第二个右侧按钮。
- 时时彩 Demo 的统一解释是：一个 Cell 一次绑定一个 Model，每个 Model 以稳定 identifier 对应一个逻辑 Timer；Timer 由 TimerMgr 物理托管，VC 只持有整组 Timer 的 Scope，而不是只持有一个 Timer。`endAt` 是时间真值，`expectedTimer` 负责精准取消，Scope 负责页面级 pause、resume 和释放清理。

## <span id="jobs-toc-heading-40" data-jobs-toc="v2">三十九、OC 朋友圈 Demo 交互边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-01 明确要求，并已在 OC 新、老工程同步验证。朋友圈媒体区必须使用可见的真实本地图片和等比填充缩略图，点击图片可进入预览；不能只保留空白容器或用文字代替图片内容。
- 点赞与评论入口统一为图标加文字。点赞后图标切换为红色，长按显示点赞气泡；评论入口进入三种评论模式，默认模式一，评论模式与主题等页面动作统一收进导航栏右上角唯一操作列表，不并排增加多个入口。
- 页面背景、导航栏、主副标题、Cell、正文、次要文字和操作区都使用语义主题色，深浅色切换后可见内容必须整体同步刷新。

## <span id="jobs-toc-heading-41" data-jobs-toc="v2">四十、三端计时器机制与选型文档 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-01 明确要求，并已同步写入 `JobsOCTimer`、`JobsOCTimerMgr`、`JobsSwiftTimer`、`JobsSwiftTimerMgr` README 及 OC / Swift 工程经验文档。三端计时能力按四种系统内核说明和选型：`Timer` / `NSTimer`、`DispatchSourceTimer`、`CADisplayLink`、`CFRunLoopTimer`，不能把管理器或便捷 API 误写成新的计时内核。 其中关于 OC 老工程经验笔记介绍 Jobs 封装的部分已由[该笔记的内容边界](#oc-experience-scope)替代（superseded）。
- <span id="oc-experience-scope">OC 老工程经验笔记的内容边界</span>。用户于 2026-12-24 明确指定，状态 confirmed，创建和更新于当日。仅适用于 `JobsBaseConfig@JobsOCBaseConfigDemo/OCDoc.md/OC相关经验.md/OC相关经验.md`。该笔记只讲通用机制，计时章节只介绍系统 API，不再写 Jobs 封装、映射或管理器选型。RAC 独立成章，内存知识合并，长代码默认折叠，C / C++ / OC 关键字标红，强调用粗体。其他文档沿用各自规则。
- 选型先看调度语义、RunLoop 依赖、刷新节奏、生命周期和后台边界；一次性延迟另行评估 `asyncAfter`、`Task.sleep` / `Clock` 等语义。倒计时仍以目标时间作为时间真值，不能把回调次数当成真实经过时间。
- TimerMgr 的职责是用稳定标识完成去重、查询、精准取消、Scope 生命周期与复用保护；它只治理计时器，不改变底层内核的精度和系统限制。新增计时能力时，源码、四份 README、两侧工程经验文档和相关 CodeSnippets 按底层 API 传播规则一起核对。

## <span id="jobs-toc-heading-42" data-jobs-toc="v2">四十一、OC 公共主题刷新边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 设备信息联网状态更新（2026-11-06，用户要求 confirmed）：下文 2026-10-27“尚未接采集后端”属于历史状态，由 [[40-项目记忆/JobsDeviceInfo-设备标识采集站#native-ios-integration|OC 新旧与 Swift UIKit 接入采集站]] 替代；原有分组、主题、复制及公开 API 限制继续保留，网页历史真机结果不替代本次 App 验收。

- 来源：用户于 2026-10-27 对比三端交互及 OC 信息页截图提出；状态：confirmed（交互与界面要求）；适用范围：本笔记第一节三工程。OC 新旧左侧菜单选项沿用 Swift 的连贯跳转，抽屉收起与目标页面推入同步启动，不先等首页复位；用户与设备信息页三端统一内缩主题卡片、清晰文字层级和条目数，两组 section 整体可点击并独立展开 / 收起，保留全部用户属性、复制及系统隐私限制说明。
- 来源：用户于 2026-10-27 在本机信息模块任务中连续确认；状态：confirmed（布局与说明约束）；创建 / 更新：2026-10-27；适用范围：本笔记第一节三工程的用户与设备信息页。展开时，标题区与首行 cell 的交界须直角贴合，只保留整组外缘圆角；收起后独立标题恢复四角圆。状态、标题 / 计数 / 箭头、圆角、列表重载与同步布局须在同一局部禁动画事务内完成，不能出现先直角再变圆角的中间帧。根 README 用通俗说明区分普通 App 无直接读取 UDID / IMEI 接口、UDID 的设备确认描述文件与后端回传流程，以及 IMEI 无法保证同途径返回；当前尚未接采集后端，受限行只复制说明，不以 IDFV 冒充 UDID。重要限制保留红色加粗，纯排版整理不得改正文、代码、链接和锚点。
- 来源：2026-10-27 本地并行验收实测及用户授权分工；状态：verified（缓存行为）、confirmed（本次分工边界）；创建 / 更新：2026-10-27。同一信息页同时由多个聊天维护时，先按消息工具权限取得授权并明确单一写入方；各自使用独占工作副本、DerivedData、App 产物和明确 UUID 的模拟器，不能一边构建一边被另一任务恢复 / 替换产物。迁移旧 Xcode 缓存时，PCM / PCH 可能在压缩 AST 中绑定旧 ModuleCache 绝对路径，简单字节搜索不能证明可迁移；须在新目录重新生成这类预编译产物，对象文件是否复用由正常增量构建判断。保留依赖扫描元数据和失败日志，不为缓存问题改第三方源码、降低校验或继续写旧共享目录。
- 来源：用户于 2026-10-27 对比 OC 与 Swift 抽屉截图明确指定；状态：confirmed（视觉要求）；适用范围：OC 新旧与 Swift UIKit 基础工程。抽屉菜单统一保留系统 disclosure 指示箭头的自然比例，白天与黑夜均须可见，不再将箭头图片拉伸进固定正方形。公共 Cell DSL 为未显式指定外观的原生箭头局部绑定 App 主题；移除箭头或改用自定义附件时解除绑定，保留调用方显式外观，不把此需求扩大为 Window 或控制器树的全局外观覆盖。
- 来源：用户于 2026-08-01 连续完成 OC 新、老工程主题回归与崩溃修复。主题适配必须覆盖公共导航层的返回图标、返回文字、背景、主副标题，以及侧滑抽屉、左上角功能菜单、当前可见 Cell 和控件；不能只切换根 Window 或页面背景。功能菜单图标按普通、选中、高亮及组合状态使用语义主题色生成。
- 来源：用户于 2026-10-27 根据白天模式截图明确要求去掉全局导航栏左右按钮底色；状态：confirmed（视觉要求）；适用范围：本笔记第一节的 OC 新工程与 OC 老工程；创建 / 更新：2026-10-27。全局返回按钮、主题入口及右侧操作入口保持透明背景，图标与文字继续使用有效主题前景色；首次创建、页面返回和主题刷新不得重新叠加次级底色、背景图或系统共享底板。修复收口到 Jobs 自维护的公共导航层和对应实现，不在单个 Demo 页面局部补丁，不修改第三方导航源码；本条不记录尚未完成的视觉验证结论。
- 业务页面优先消费公共语义色和公共导航主题管线，不修改第三方导航库源码；页面已有动作与主题入口继续遵守右上角唯一列表入口。
- 主题中心广播绑定时，不能直接枚举可能被回调反向解绑的弱引用 `NSMapTable`。先快照有效键，再逐个执行刷新回调，避免回调期间集合变更触发 `Collection was mutated while being enumerated`；可见页面、抽屉和控件随后按当前主题即时刷新。

## <span id="jobs-toc-heading-43" data-jobs-toc="v2">四十二、OC 0 / 1 入参功能方法 Block 化 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-02 明确要求。范围覆盖 OC 新工程的全部 Jobs 自建 Pod、应用层和 Demo，并覆盖 OC 老工程直接集成在主工程中的对应功能。继续排除 `Pods/`、`ManualByOCPods@Pods/`、`PodsManual/`、生成代码、第三方和所有权不明源码；不能因为目录名含 `+3rd` 就排除 Jobs 自写适配层。批处理需检查前 100 行作者 / 版权，`.m` / `.mm` 存在同名头时联查头文件，冲突或不明即排除。
- Jobs 自定义的 0 / 1 入参普通功能方法统一改为无参 getter 返回 `JobsBlock` typedef，调用形态为 `object.action()` / `object.action(value)`。该迁移只改 API 表达：原方法体、入参 / 返回类型、默认值、提前返回、副作用顺序和异常边界均保持不变。
- 系统生命周期、协议 / delegate / dataSource、属性访问器、Target-Action、通知 selector、KVC / KVO、Runtime / swizzle 和其它固定 ABI 保留原 selector 薄 trampoline，内核收入不冲突的 `jobsXxx` Block 门面。`sharedManager` / `destroySingleton` 固定保留传统入口，Jobs 调用走 `jobsSharedManager()` / `jobsDestroySingleton()`；`AppToolsProtocol` 的 `getViewModel` / `getButtonModel` 因存在不可修改实现而固定保留原 getter，Jobs 自有实现另设 `jobsGetViewModel()` / `jobsGetButtonModel()`，通用协议接收者仍走原 getter；已以 `jobs` 开头但与旧分类冲突的 selector 使用 `...Block` 后缀门面。`dealloc`、`+load`、`+initialize` 与 `init` / `new` / `alloc` / `copy` 方法族不为形式统一而搬入捕获 `self` 的 Block。
- 实例 Block 统一使用 `@jobs_weakify(self)` / `@jobs_strongify(self)`，并以 `__has_include` 双通道导入 `JobsDefines.h`；`JobsBlock` 为避免对 `JobsOCDefs` 形成循环依赖，是保留显式 `__weak` / `__strong` 的唯一底层例外。验收必须包含 API 全量审计、Block typedef 覆盖、旧调用 / 弱引用反扫及 OC 新老 workspace 真实构建。
- 属性 getter、协议 getter、系统 / 跨模块固定 getter 必须保留原 selector 和返回类型，Block 形态收到独立 `jobsXxx` 门面；声明与实现的 ABI 必须一致。固定入口 trampoline 通过定义类解析 IMP，避免继承重写或 `NSObject` / `NSProxy` 分派形成递归。
- Block getter 发送给 nil 对象后继续直接执行 `()` 会触发空 Block 崩溃；对可空 receiver 要先做存在性保护，以保留 OC 原来的 nil-message 语义。`dealloc` 不得调用内部使用 weakify 的 Block 门面，析构路径保留不创建 weak 引用的传统清理方法。
- 最终验收不能停在编译成功：OC 新、老工程都要安装到模拟器并冷启动，检查进程存活和新增 `.ips` 崩溃报告，确认运行时 ABI、Block 调用及生命周期路径均正常。

## <span id="jobs-toc-heading-44" data-jobs-toc="v2">四十三、OC 应用层 Pod 聚合头引入边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-06 明确要求。OC 新、老工程应用层和 Demo 只要使用 Pod，不区分 Jobs 自建 Pod 或外源 Pod，都必须在调用文件的同名 `*.h` 中使用 `__has_include` 双通道保护性引入；`*.m` / `*.mm` 不得裸写 Pod 聚合头或内部子头。
- 调用方只引入 Pod 对外承诺的聚合 / 模块入口头，不因当前只用到某个分类、协议或类就直接引入内部子头。例如 `JobsBaseUI/UIViewController+BaseNavigationBar.h` 上提并收成 `JobsBaseUI/JobsBaseUI.h`，`JobsViewPush/JobsViewPush.h` 整体上提到同名头。
- 批量整理顺序固定为“新老应用层全量迁移 → 静态反扫清零 → 两边统一编译 → 集中修复问题 → 复验”；不每修一处就编译一次。继续排除 `Pods/`、`JobsByPods/`、手工第三方、生成代码和非 Jobs 源码。

## <span id="jobs-toc-heading-45" data-jobs-toc="v2">四十四、三端系统类创建与实例 DSL 边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-07 以 `NSUserActivity` / `NSDateFormatter` 为例明确确认为重要代码习惯。范围覆盖 Swift 主工程、OC 新工程 Jobs 自建 Pods 与应用层、OC 老工程 Jobs 自维护主工程和全部 Demo；继续排除外部 `Pods/`、`ManualBy*Pods@Pods/`、生成代码、第三方和所有权不明源码。
- 无入参系统类构造必须走“创建对象 + 配置 Block / closure”的 Jobs 创建 DSL，不在调用方保留 `Type.new`、`[Type new]`、`Type.alloc.init`、`[[Type alloc] init...]` 或 Swift 裸 `Type()`。带参构造由真实系统类型提供类级初始化 DSL：OC 使用 `Type.initByXxx(arguments)` Block 点语法，Swift 使用同类型 `Type.make(arguments, configure:)` 工厂；系统初始化器只允许留在对应底层实现。
- 实例创建后，当前类型自己的属性、0 入参实例方法和 1 入参实例方法全部进入 `JobsOCDSL` / `JobsSwiftDSL`，分别以 `byProperty(value)`、`byAction()`、`byAction(value)` 表达。除查询和明确终止动作外必须返回当前具体类型继续一镜到底；缺入口时先补真实所有者 DSL，再改调用方。
- `[super init...]` / `[self init...]`、Swift `super.init(...)` / `self.init(...)`、初始化方法实现本身、系统固定生命周期、系统回调已交付实例及 Jobs 工厂底层属于明确边界。全量整改先做所有权过滤和构造 / 实例审计，再补公共入口、应用调用、README / 工程文档和 CodeSnippets，并以三端真实构建验证。

## <span id="jobs-toc-heading-46" data-jobs-toc="v2">四十五、OC 新项目 `*.m` 双引号 import 排版 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-12 明确要求。OC 新项目 Jobs 自己维护的 `*.m` 文件中，每条 `#import "xxx.h"` 必须独占一行；行尾说明移到独立注释行，不与 import 共行。
- 相邻的双引号 `#import` 之间不得保留空行，必须紧挨排列。文件头注释与第一条 import 之间、最后一条 import 与正文之间仍各保留一个空行。
- 全量整理必须复用 `jobs_oc_ownership.rb` 过滤所有权，继续排除 `Pods/`、`ManualByOCPods@Pods/`、生成目录、第三方和所有权不明源码；使用 `normalize_oc_m_quoted_import_layout.rb` 先干跑、再 `--apply`，应用后二次干跑必须为零变更。

## <span id="jobs-toc-heading-47" data-jobs-toc="v2">四十六、OC 新旧工程唯一差异与默认双向同步 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-08-12 明确确认。OC 新工程与 OC 老工程的唯一架构差异是能力承载形态：新工程把 Jobs 自维护功能下沉到本地 Pod 集中管理，老工程把同一功能直接集成在主工程；两边不是不同产品，也不允许形成不同功能标准。
- 用户只点名任一 OC 工程时，同一任务默认必须定位并同步另一工程的对应实现，即使用户忘记补充另一工程。同步范围包括 Jobs 自维护源码、公开 API、Demo、资源、行为、入口、README、工程文档和必要的工程引用。
- 允许差异仅限集成形态：新工程使用 `JobsByPods/Pod名@Pods`、podspec、Podfile 和 Development Pods 装配；老工程使用主工程源码 / 资源目录、Xcode 文件引用、Build Phases 与 target membership。没有形态差异的对应文件应逐字一致；有形态差异的内容在归一化路径、模块化 import、聚合入口和工程引用后必须语义一致。
- 2026-10-08 规则覆盖本节旧的 README 差异表述：两份 OC 根 README 必须字节级一致；同步验收使用 `cmp` 或 SHA-256 校验，任何仅出现在一侧的 README 改动都视为未完成。
- 不把新工程 Pod 目录或 podspec 原样复制进老工程。一侧确实不适用时，只有第三方所有权、生成代码或语言边界等明确理由可以判定“无需修改”，并必须在交付中说明，不能静默漏掉另一侧。
- <span id="oc-demo-source-layout">OC Demo 与配对源码归档</span>：来源：用户于 2026-11-03 巡检新旧 OC 工程后明确要求并授权蒸馏到 OC Skill；状态：confirmed（目录与命名约束）；适用范围：本笔记第一节映射的 OC 新旧工程中 Jobs 自维护源码；创建 / 更新：2026-11-03。两侧 Demo 统一落入 `JobsOCBaseConfigDemo/业务逻辑/功能模块/Demo@功能名/`，包括 `JobsMicroAppLearning`、`JobsDeviceDescription`、`JobsDeviceGuardLaunch` 等演示及其配套类；每组 `.h` / `.m` / `.mm` 用完整基名文件夹统一管理，分类保留 `+Category`。该配对归档习惯覆盖主工程、Demo、测试支持及自建 Pod 的 `Core` / `Support`，Pod 根聚合头保留原位置约定。`Recovered References`、`Jobs Stability Support` 等恢复或临时分组中的文件要按职责归位，同步真实路径、工程引用与 target membership，不能只改 Xcode 展示。
- <span id="oc-app-resource-layout">主工程入口、图片与占位文件</span>：来源：用户于 2026-11-14 结合新旧工程截图明确要求，并确认目录为 `其他/libs`；状态 confirmed；适用范围：本节两侧 OC 主工程；创建 / 更新：2026-11-14。老工程目录名称与位置以新工程为准，正常入口为 `JobsOCBaseConfigDemo/入口/{AppDelegate,SceneDelegate,main.m}`，启动配置保留配置职责。参与 App 打包的主工程图片统一归入 `JobsOCBaseConfigDemo/其他/libs`；外侧说明图片可显示在 Xcode，但不属于任何 target 或构建资源，实际运行素材先归位再调整引用。Pod 自己的资源不受主工程 `libs` 限制。`.gitkeep` 不得显示在 Xcode 或参与构建打包；冗余与已无对应功能的旧空骨架占位清理，真实源码及资源保留。新旧只允许 Pod 下沉与主工程集成所需的形态差异，不能以资源整理覆盖已有内容；规则主归 `jobs-objective-c-pods` 的主工程图片与占位文件及项目映射附件。

- **2026-11-14 最终归档与自动化并集**：来源为用户在本轮逐项确认；状态 confirmed；适用范围为本节 OC 新旧工程，更新时间 2026-11-15。旧工程根目录使用 `Libs/`，集中承接 `JobsOCBaseCustomize3rdCore`、`JobsOCBaseCustomizeUIKitCore`、`JobsOCDSL`、`OCBaseConfig`、`PodsManual` 与 `🔨Manual_Add_ThirdParty（按需引入）`；本轮中间名 `JobsLibs` 已由最终 `Libs` 替代，不能继续按旧主工程内路径定位。第三方目录整体归档不改变其所有权与源码维护边界。
- <span id="oc-new-pod-layout">OC 新工程 Pod 归属与脚本蓝色目录</span>：来源为用户 2026-11-15 明确纠正；状态 confirmed。新侧 Ribbon Pod 统一位于根 `JobsByPods/JobsAppIconRibbon@Pods/`，新工程根目录不保留 `Libs/`，主工程导航不保留原 `Libs` 展示组；Ribbon 与其它自建 Pod 一样从 `Pods → Development Pods` 展开。旧侧继续使用 `Libs/构建工具/JobsAppIconRibbon/`，保留直接主工程集成形态。原“两侧 Ribbon 均归 Libs/构建工具”中对新侧的安排已被此条替代（superseded），不能再由迁移器反迁。新侧配置随 Pod 保留，Pod 承载生成器、脚本及 `script_phase`；路径由脚本／工程位置解析，不依赖启动工作目录。
- 2026-11-15 本次目录纠正限定验证（scoped-verified）：Ribbon 的五份生产文件字节及权限在搬迁前后不变，测试仅修正同工程兄弟资源路径；7 类生成器行为与中文空格工程迁移定位通过。新侧按现有锁定依赖执行 `pod install --no-repo-update` 成功，`PODS` 版本集合不变，Development Pods 实际路径已是 `JobsByPods/JobsAppIconRibbon@Pods`；目标 scheme 可列出、单独 Debug 模拟器构建与实际派生图标生成成功。两侧脚本兼容入口各两项 `--check` 通过，原 App 编译与资源成员保留，内嵌 Runner 子工程引用保留。老工程蓝色父目录及两个分类已在真实 Xcode 窗口确认；新侧模型已验证，CUA 界面连接连续超时，未声称新侧实屏验收。上述每侧 165 项 XCTest 为此前阶段记录，不代替本次目录变更后的全量运行。
- 两侧 `ScriptsByPods/` 的真实脚本只分 `自动化测试相关脚本/` 与 `Cocoapods相关脚本/`，根目录另保留两个共用 Behavior 的相对兼容链接（见[[#xcode-pod-classified-path-compatibility|菜单路径兼容]]）；原 `ScriptsByDevTools` 内容整体并入前者，同步真实调用、测试、CI、工程引用及文档。两侧主工程 `JobsOCBaseConfigDemo.entitlements`、`JobsConfig.xcconfig` 与整个 `配置info.plist/` 资料目录归 `JobsOCBaseConfigDemo/其他/`；新侧资料由旧侧补齐。实际 App `Info.plist` 仍按原 `INFOPLIST_FILE` 位于主工程原位置，不把说明／备份目录误当运行配置。老工程 Core Data 使用既有 `JobsOCBaseConfigDemo/其他/CoreData/JobsOCBaseConfigDemo.xcdatamodeld`；主文件同步组默认不加入 App 时，其 `membershipExceptions` 是启用白名单，保留模型这一唯一成员，不能反向当作排除项移除。 两侧 Xcode 中 `ScriptsByPods` 及其两个分类均使用蓝色文件系统同步文件夹，根为 `PBXFileSystemSynchronizedRootGroup`，由磁盘发现子目录；仅作导航，不加入任何 target 的同步目录列表或编译／资源阶段。
- 用户再次明确自动化能力取新旧双方完整并集：脚本、用例、fixture、断言、结果校验与 CI 门禁均对齐，只保留“新功能下沉自建 Pod／旧功能直接集成主工程”的差异，不得用旧工程新增 Pod 代替测试集成。2026-11-15 已限定验证：每侧静态 XCTest 并集 161 项（组件 144＋启动宿主 5＋主 App 12），默认矩阵加 Snowflake 的 4 项 Release 执行，每侧实际 165 项均零失败、零跳过；各 10 组 macOS 真实生产 harness、正常 arm64 Debug 构建及各 4 个实际 UI 场景（17 步）通过。范围为本机 Xcode 27.2／iOS 26.5 arm64 模拟器，除 Snowflake 外 XCTest 均为 Debug；不外推为真机、全部普通 Release 或远端 CI 已通过。旧最终源指纹 `ea172434…d144`，新 `109599de…9717`，已独立重读实际 xcresult、签名／准备链及当前源码。
- 旧侧导航与时钟的当前自有维护源码位于 `Libs/OCBaseConfig/JobsMixFunc/JobsNavigationTransitionMgr/JobsNavigationTransitionMgr/`、`Libs/OCBaseConfig/JobsMixFunc/JobsClockView/JobsClockView/`；原 manual 同名源码保留原字节并停用重复 App 编译成员。后续对齐优先修改这些维护版；2026-11-15 的有效 target／实际测试已核验，第三方目录共 521 项与移动前 SHA／大小一致。
- 用户于 2026-11-03 再次确认本节新旧工程平行要求，并点名 `JobsPodsStabilitySceneDelegate`：新工程至少由本地 Pod 管理，老工程需补齐同等功能并直接集成主工程；保留稳定性宿主与正常 App 启动用途的边界。状态：confirmed（用户要求）；此条不代表迁移、全量平行审计或构建已完成，最终结果以当次任务验证为准。规则主归属为 `jobs-objective-c-pods` 的“文件组织与类边界”及同级项目映射附件。

## <span id="jobs-toc-heading-48" data-jobs-toc="v2">四十七、自建 Pod 的中文架构说明 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- <span id="jobsbluetooth-public-readme">JobsBluetooth 的公开文档</span>。用户于 2026-12-16 明确要求，状态 confirmed，创建与更新于 2026-12-16。仅适用于 Swift UIKit、OC 新旧工程的 `JobsBluetooth/README.md` 及其本地 Pod 同名说明。面向公众采用通用学术表述，使用中性示例，省略个人口吻、个人背景和特定雇主信息。参考对话只提取技术内容。

- 来源：用户于 2026-08-31 明确确认并要求执行；状态：confirmed；创建与更新：2026-08-31。
- 适用范围：OC 新项目 `/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods/JobsByPods` 与 Swift 项目 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo/JobsByPods` 中的自建 Pod README。
- 每个库独立增加“架构脉络与关键设计”章节，用中文说明职责分层、主要运行关系、值得关注的实现细节与边界、阅读和重建顺序。目标同时服务人类快速理解和不同能力 AI 按框架重建，不追求逐行复刻或反复试生成打磨文档。
- 保留已有 README 的正文、章节顺序、示例与使用说明；已有流程图移入新章节，原位置保留跳转，避免重复放图。复杂关系按需补图，简单扩展保持精简。
- 说明以当前自维护源码为依据，明确区分已实现能力、兼容桥接、占位与第三方边界，不能仅凭库名或旧功能清单推断实现。文档单独携带时应能读懂框架，源码路径仅作为定位线索。
- 这类说明不保证与原实现完全等价，也不代替接收环境的数据与软件准入规则。当前文档任务只覆盖用户点名的两个 JobsByPods，不扩展修改 OC 老工程或源码。

## <span id="jobs-toc-heading-49" data-jobs-toc="v2">四十八、Markdown 构建脚本的 UTF-8 路径边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：2026-09-13 已在 Swift 与 OC 新工程的 Xcode 非交互构建环境中复现并验证；状态：confirmed。
- `JobsSwiftMarkdown` 与 `JobsOCMarkdown` 的 `JobsMarkdownPackager.rb` 不能依赖终端 `LANG` / `LC_ALL`。Xcode Build Phase 可能以 `US-ASCII` / `ASCII-8BIT` 标记中文文件系统路径，最终在清单 JSON 生成时触发 `incompatible character encodings: ASCII-8BIT and UTF-8`，外层仅表现为 `Command PhaseScriptExecution failed with a nonzero exit code`。
- 打包器必须在项目根路径、构建输出路径、扫描结果、相对路径和项目名进入业务逻辑前主动规范为有效 UTF-8，并用 UTF-8 模式写入 `manifest.json`；无效字节要明确报错，不能静默吞掉。
- 回归至少包含 `env -i PATH='/usr/bin:/bin:/usr/sbin:/sbin'` 下的打包器测试，以及对应 workspace 的模拟器构建；涉及真机失败时继续执行真实设备构建，不能只在带 UTF-8 locale 的终端环境验证。
- 补充来源：2026-10-06 OC 自建 Pod 升级的生产实现与实测；状态：verified；补充创建 / 更新：2026-10-06。适用工程：OC 新项目 `/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods` 与 OC 老项目 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo`；本次生成树隔离补充只覆盖这两侧。
- 两侧 `JobsMarkdownPackager.rb` 永久排除路径组件 `Products`、`Intermediates`、固定输出 `JobsMarkdownDocuments.bundle`，以及项目根相对生成前缀 `work/JobsPodsStability/full`，防止重新扫描既有构建产物或文档 bundle 而递归打包。文档扫描与引用资源拷贝共用同一 canonical 过滤规则；不能用一次性环境变量代替生产过滤。
- 仅排除上述明确生成树，不按 `work/` 名称泛排整个目录；其它位置的真实文档、JSON 证明资源、中文路径与本地图片继续保留。回归同时验证生成目录拒入与真实源留存、连续两次打包清单及资源字节稳定。
- 验证基线：44 项实际 Ruby 断言全部通过，OC 新旧主工程 Debug / Release 构建实际成功；新工程 D0 两配置文档重建均通过源文档字节一致性检查。

## <span id="jobs-toc-heading-50" data-jobs-toc="v2">四十九、五端 iOS 一次性构建产物 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 已替代（`superseded`，2026-10-01）：2026-09-25 的“四端仅筛选真机、以 App 产品名命名并同名覆盖、跳过模拟器”策略，由下述五端工作流替代。
- 当前决策：来源为用户于 2026-10-01 明确要求及同轮命名修正；状态：confirmed；适用范围为 Swift 工程 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo`、SwiftUI 工程 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftUIBaseConfigDemo`、OC 新工程 `/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods`、OC 老工程 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo` 和 `/Users/jobs/Desktop/JobsLanguageLearning`；创建：2026-09-25，更新：2026-10-01。
- 各自主 App 最后一个 `Save Build IPA` 阶段调用 IPA 留存脚本（2026-10-05 迁移范围与现行路径见 [[#五十五、ScriptsByDevTools 的 command 包结构|ScriptsByDevTools 包结构]]），保留标准 `Payload/<App>.app` 结构；真机固定输出 `build/真机.ipa`，模拟器固定输出 `build/模拟器.ipa`。不带项目名、`@` 或历史时间戳。
- 在 build 外的临时目录完成快照与压缩，成功后清空 build 全部内容（含隐藏文件、子目录和另一平台的包），再写入本次唯一产物；签名或压缩失败不提前清理旧产物。模拟器允许 `CODE_SIGNING_ALLOWED=NO`，其 IPA 仅是模拟器 App 快照，不能安装到真机或用于正式分发。
- build 仅保存一次性产物；DerivedData、源 App 和构建中间目录必须在 build 外。脚本拒绝清理软链接 build 或含当前构建工作路径的 build。主 App 阶段输入只声明脚本，输出声明 build 目录，避免整个 App 输入造成签名 / 扩展 / 测试依赖循环；clean、Tests 和 Widget 不独立输出，测试重建主 App 时仍更新主 App 产物。
- 五个工程根 README 必须同步完整工作流、命名、清理范围、签名、模拟器使用边界及日志；没有说明的工程补齐。语言学习工程的初始工程生成器也保留该 Build Phase，README 的 DerivedData 示例放到根 `DerivedData/`，并由 `.gitignore` 排除。
- 留存脚本必须校验 Xcode 提供的签名身份，并对临时 IPA 快照执行签名和 `codesign --verify --deep --strict` 校验；不能只把未经签名校验的 `.app` 复制到 `build/`。
- 如果 Xcode 产出的 `.app` 已通过完整签名校验，脚本必须原样保留其 `application-identifier`、Team ID、`get-task-allow` 等签名元数据，禁止无条件使用 `codesign --deep --entitlements` 重签导致安装校验失败；只有未签名快照才允许走保留元数据的补签分支。

- `Save Build IPA` 的整个 App 输入禁令沿用 2026-09-26 Swift 构建图排查结论，并于 2026-10-01 同步五端。验证：五份脚本一致、Shell / 工程语法通过，隔离夹具完成双平台切换、实际 Payload 压缩解包、隐藏项与子目录清理、失败保留及临时快照清理；真机分支使用 ad-hoc 夹具核验原签名保留，不代表开发者证书 / 真机安装验收；未执行五工程全量构建。

## <span id="jobs-toc-heading-51" data-jobs-toc="v2">五十、语言学习 Demo 分类与迁移顺序 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 历史决策：用户于 2026-09-25 确认在 Swift Demo 中先做俄语点读，之后再考虑 OC 新旧工程迁移。
- 当前状态（2026-10-03）：用户要求完全删除 Swift BaseConfig Demo 中的语言学习功能模块。已移除根列表入口、俄语课程与页面、语音播放器及专属图标资源；本节原有 Swift Demo 开发规划已被取代。
- 独立 JobsLanguageLearning 应用属于另一仓库，继续按 [[40-项目记忆/JobsLanguageLearning-独立语言学习App|JobsLanguageLearning 独立应用]] 维护；本次移除不涉及该仓库。

## <span id="jobs-toc-heading-52" data-jobs-toc="v2">五十一、安装与构建挂载脚本的 README 归属 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-09-26 明确要求；状态：confirmed；适用范围：本笔记仓库映射中的 OC 新工程、OC 老工程和 Swift 工程；创建 / 更新时间：2026-09-26。
- 各项目根 README 记录实际挂载的安装与构建脚本：Swift 放在“项目配置支持”，OC 新旧工程放在“特色一览”。用户进一步明确：以后凡新增或修改 `pod install` 外援脚本、Xcode 编译后挂载脚本及其调用配置，都必须在同一任务更新对应 README；移除挂载时同步修正说明，不能只更新脚本目录 README。
- 规则主归属为现行 JobsSkills 的 `jobs-podspec/SKILL.md` 1.6.2 节，`jobs-swift` 和 `jobs-objective-c-pods` 保留强制同步入口；交付前对账脚本行为、挂载配置、文档与相对链接。
- 按真实入口区分安装前置任务、安装完成后的钩子、Build Phases 与 Scheme 构建后动作，并记录行为、产物、日志和失败边界；各仓挂载差异据实说明，不把目录内未挂载的脚本写成自动执行能力。
- <span id="ios-script-packaging">ScriptsByPods 脚本包装与改名传播</span>：来源：用户于 2026-11-02 明确要求；状态：confirmed（规范与范围）、verified（本地目录与隔离回归）；适用范围：OC 新旧、Swift UIKit、SwiftUI 四工程。共 101 份自维护脚本均采用“完整同名含后缀目录 / 同名脚本 + README”；原生 Shell 使用 `【MacOS】`，Xcode 手动入口保留 `【MacOS@Xcode】`，Ruby 模块及测试脚本不加平台前缀。`codegraph_init.command` / `codegraph_export_md.command`、Swift 的四份 Flutter / Unity `.sh` 及两份 `.zsh` 测试入口已补前缀；嵌套 Ruby / 测试脚本同步包装。Podfile 的真实 require、脚本调用、子任务、相对寻址、测试夹具 / CI 发现、工程展示与文档登记一并更新；保留各项目实际的安装前置、`post_install` / `post_integrate` 顺序，不把全部入口改成安装后调用，Xcode 入口不加入安装钩子。结构与文档精确登记检查通过，42 套既有隔离回归通过；未为改名执行真实安装或构建，未提交推送。现行路径以工程内实现为准，本笔记其它日期条目中的无前缀旧路径作为历史保留；长期命名主规则归 `jobs-macos-shell#script-package-naming`。
- <span id="xcode-unified-pod-install">Xcode 当前工程通用 Pod Install</span>：来源：用户于 2026-11-01 要求“合并成通用入口”，于 2026-11-02 明确纠正外部脚本路径并已自行迁入工程；状态：confirmed；适用范围：OC 新工程、OC 老工程、Swift UIKit、SwiftUI 四工程；创建：2026-11-01；更新：2026-11-02。相关文件优先随工程集中于 `ScriptsByPods/【MacOS@Xcode】🫘当前工程Pod Install.command/`，主脚本与 README 同包，便于整体复制。四工程使用同一通用实现及唯一安装行为 `🫘当前工程 · Pod Install`，不为各工程定制不同逻辑或增加专属菜单；不得运行时依赖 JobsGenesis、兄弟工程或其它工程外脚本库。同步维护本地包、根 / 目录说明及纯展示引用，不加入构建动作。
- 当前定位优先使用本次 Xcode `XcodeWorkspacePath`、再用 `XcodeProjectPath`，显式 `--xcode-path` 可覆盖；仅在工程祖先及最近仓库边界内找 Podfile，不递归其它工程。无上下文、没有 Podfile、Pods / Swift Package 生成工程或明确非 iOS 声明时停止；不执行动态 Podfile 来猜平台。`--check` 不运行 pod、不写安装日志或工程文件。
- 私有一次性终端启动器显式传递本次目标，模式从 `/dev/tty` 读取：空回车默认仅基础 `pod install`，精确输入大写 `YES` 才走原完整流程；非空其它输入、Ctrl+C 或 EOF 均取消，无输入保持等待。基础模式不先执行 `pod --version`，只为本次 pod 子进程注入纯净 / 跳外援 / 禁附加网络与归档回退开关；完整模式保留原健康检查、辅助交互和用户已设置的环境开关。确认前不运行 pod 或写安装日志；两模式保留 CocoaPods 必要依赖声明、工程配置、可能的依赖下载与锁文件更新，基础不等于无钩子或离线。每次使用系统临时目录独立 `jobs-xcode-pod-install.log.*`，保留真实退出码；不修改父终端或全局环境。
- Xcode 安装 Behavior 的 `Run` 路径使用工程相对值 `ScriptsByPods/【MacOS@Xcode】🫘当前工程Pod Install.command/【MacOS@Xcode】🫘当前工程Pod Install.command`。本机 Xcode 的 DVTTask 先切换到工作区父目录再启动原始相对路径，四工程工作区均在根目录，因此切换、复制、移动或改名工程无须重新选择绝对脚本路径。用户级设置不随工程分发，换电脑首次仍需登记；手工 Choose Script 可能改写为绝对值，须保留相对值。不把普通 NSTask 的路径行为推断为 DVTTask 行为。
- <span id="xcode-pod-classified-path-compatibility">2026-11-15 OC 分类目录与共用 Behavior 路径兼容</span>：来源为用户报告 OC 新旧两侧菜单提示 `Failed to launch script`／`No such file or directory`；状态 verified（路径修复与只读定位），不代表真实安装／更新。两侧实际入口包已归 `ScriptsByPods/Cocoapods相关脚本/`，本机两个共用 Behavior 仍登记上文根目录相对路径；Swift／SwiftUI 尚保留原入口包，不能直接改全局路径而打断另外两侧。OC 各补 Install、Update 两个同名相对符号链接，指向本工程分类目录真实包；不复制脚本、不新增工程外依赖、不重复挂 Xcode 导航，保留现有事件、启用状态及快捷键。迁移须保留完整 `ScriptsByPods` 和链接。按实时用户偏好中的两条登记路径从四工程根直接执行 `--check` 共 8 项通过，OC 两侧含中文空格的复制迁移夹具共 4 项通过；假 pod 0 次、检查临时目录无日志／handoff 产物。此次没有启动真实菜单流程或执行真实 pod，项目、锁文件和主脚本字节保持不变。
- <span id="xcode-oc-terminal-color-restore">2026-11-15 OC 手动安装／更新终端配色恢复</span>：来源为用户粘贴 OC 新工程终端日志；状态 scoped-verified；范围仅 OC 新旧各 Install／Update 四个入口。用户那次 `pod install` 明确成功、退出码 0，随后配色收尾报错；日志缺少失败阶段，不能倒推出当次必然由延迟或分片引起。已用真实 PTY 复现原保护固定三次 `dd` 的缺陷：响应分四段、总计约 60ms 即错误失败。四入口现按完整 OSC 帧有界读取（3 秒截止、512 字符上限），收尾只跳过遗留换行及其它颜色的合法旧响应；启动噪声仍降级，非法 RGB 及缺帧闭锁，用户后续改色保留。保留显式非空 RGB 校验，避免 Zsh EXIT trap 中命令替换失败状态失真；失败提示包含阶段或颜色项／原因，业务与确认代码未改，配色失败仍使整个入口非零，不能误称 pod 安装失败。17 项隔离测试通过；真实独立 Terminal 的大量输出探针后 19 项配色逐项读回与启动前一致，未重跑真实 pod。仅本轮四入口保护字节一致，未据此声称 Swift 两侧或其它脚本保护已同步；旧恢复命令绑定已结束会话的 TTY，编号可能复用，不自动执行旧恢复文件。根、目录及包内 README 已同步。
- 2026-11-02 迁入阶段验证（verified；当时的 `INSTALL` 确认交互已由下条用户要求替代）：四份迁入主脚本与既有 47 项加固终态逐字一致，保留用户迁移及昨日已有改动；本轮 4 个真实工程只读定位与 4 个整包复制 / 移动 / 改名夹具均通过。另在真实 Xcode 的独立空工作区点击仅写路径的相对脚本探针，得到准确工作区与工程根目录；随后正常退出并只更新现有行为的相对路径，保留其它事件及快捷键。四工程展示引用与文档同步，本轮未调用 Terminal、未执行真实 pod 或构建。
- <span id="xcode-pod-return-confirm">2026-11-02 回车确认阶段（模式选择已由下条 superseded）</span>：用户澄清此前日志是在提示后直接按了回车，并明确要求“回车后启动 pod install，不要输入 install”；状态：confirmed（交互要求）、verified（本地隔离验证）。四工程主入口已统一为空回车确认，并同步包 / 目录 / 根 README；旧 `INSTALL` 口令要求为 superseded，不能由历史加固条目恢复。49 项隔离用例通过，含无输入延迟等待、空回车仅执行一次假 pod、非空输入 / Ctrl+C / EOF 取消、stdin 隔离及生成 handoff 启动器的等待与清理；四份脚本一致且语法通过，真实安装 / 构建未执行。
- <span id="xcode-pod-install-modes">2026-11-02 基础 / 完整两模式</span>：用户明确要求“简单运行 pod install，输入 YES 才走目前的复杂流程”；状态：confirmed（需求）、verified（本地隔离验证）；适用范围为上述四工程通用 Xcode 入口。PIF 可跳过的部分已由[[#ios-pod-install-pif-required-20261204|安装后必做的 PIF 恢复]]替代（superseded）。空回车运行基础模式；只有精确大写 `YES` 才走原完整流程。基础仅对子进程设置 `JOBS_POD_INSTALL_PURE=1`、`JOBS_POD_INSTALL_SKIP_EXTERNAL_SCRIPTS=1`、`JOBS_POD_NETWORK_ADAPT=0`、`JOBS_POD_GITHUB_ARCHIVE_FALLBACK=0`，复用 Podfile 既有 skip 判定，跳过可选报告、PIF / CodeGraph、Flutter / FVM 准备、Unity 清理解压及 SPM 门禁。四份公共源适配器新增 PURE / SKIP 时强制不启动探测，仍处理本地锁源与声明；正常终端 `pod install` 和 YES 分支保留原行为，已有显式禁用开关继续生效，YES 不替代子脚本危险确认。主入口、选源 helper 与相关 README 同步，Podfile 无需修改。60 项入口隔离用例、OC 两仓 60 条模式断言和 Swift 两仓 15 项实际方法隔离验证通过；基础跳外援但保留必要 Flutter Ruby 加载 / 工程配置。未执行真实安装、构建或网络调用，未提交推送。
- <span id="ios-pod-install-pif-required-20261204">安装完成后必做的 Xcode PIF 恢复</span>：用户于 2026-12-04 明确要求，状态 confirmed。适用本笔记路径中的 OC 新旧、Swift UIKit、SwiftUI，覆盖项目根目录的原生 `pod install`、Finder 右键 Pod Install 与 Xcode Behaviors。回车启动安装后，`post_integrate` 在工作区写入后同步恢复 PIF，基础和完整模式均执行，无二次确认。可选任务的纯净、只读、跳过和终端状态不控制这一步。自动恢复定向核验当前用户、所选 Xcode 的 GUI 构建服务和活动信号，工作区验证失败或无法安全恢复时命令返回失败。此项只改变 `pod install`，Finder 单独的[[MacOS-Finder-扩展体系#ios-pif-unlock-20261203|PIF 解锁菜单]]仍是独立恢复入口。
- <span id="xcode-unified-pod-update">2026-11-02 当前工程 Pod Update 对应入口</span>：用户要求在与 Pod Install 相同的位置增加对应更新脚本；状态：confirmed（需求）、verified（脚本与隔离验证）；适用范围为 OC 新旧、Swift UIKit、SwiftUI 四工程。各工程新增自包含 `ScriptsByPods/【MacOS@Xcode】🫘当前工程Pod Update.command/`，内含同名脚本与 README，与 Install 包并列且不依赖它。空回车仅 `pod update`，精确大写 `YES` 才检查 `pod --version` 并按目标 Podfile 现有 update 流程执行；其它输入、Ctrl+C、EOF 取消，确认前不写日志或运行 pod。基础复用 Install 的四个子进程开关跳过可选外援，完整保留显式环境设置和子脚本确认；不传 Pod 名，按 Podfile 约束更新全部允许依赖，锁文件可能变化。保留现有仅 install 触发 preflight 的 guard 边界，不为新入口扩大 update 的前置钩子；项目展示引用不加入构建动作。本机 Xcode 已登记唯一更新行为 `🫘当前工程 · Pod Update`，与 Install 并列；`RunScript` 使用工程相对值 `ScriptsByPods/【MacOS@Xcode】🫘当前工程Pod Update.command/【MacOS@Xcode】🫘当前工程Pod Update.command`。换电脑首次仍需登记用户级设置；后续新增对应 Xcode 入口应同时完成 Behaviors 的实际接入，并核验真实菜单及运行路径，不能用脚本落盘或工程展示引用代替。Update 独立日志 `jobs-xcode-pod-update.log.*`，独立一次性 handoff；四份脚本一致，60 项 Update 用例、60 项 Install 回归及四工程只读定位通过，既有 Install 脚本、选源适配器、Podfile 与锁文件保持不变。未执行真实安装、更新、构建或提交推送。
- <span id="xcode-pods-six-ios-20261215">六个 iOS 工作区的 Pod 安装与更新联动</span>。来源为用户于 2026-12-15 明确指定，状态 confirmed，创建于 2026-12-15，更新于 2026-12-16。修复 Xcode Behaviors 的 Pod Install 或 Pod Update 时，同轮覆盖两种操作及 OC 新旧、Swift UIKit、SwiftUI、Flutter 基础工程的 `ios/`、JobsIM 的 `代码/项目代码/项目代码/iOS/`。此前仅四工程的维护范围已由本条替代（superseded）。按各工作区父目录核对 `Scripts/ScriptsByPods/` 下的相对入口和 Podfile 接入，保留各工程已有的依赖和辅助任务边界。 入口先说明模式差异，仅在等待选择时显示一次按键说明。所有需要回车的步骤都要在输入前留下可见提示，使用 `vared` 时先换行。交互式「恢复 Xcode PIF 构建会话」直接回车执行，非空输入（含空格）或 EOF 取消，原先要求输入 `YES` 的确认已替代（superseded）。保留[[#ios-pod-install-pif-required-20261204|安装后自动恢复]]、入口大写 `YES` 选择完整模式和[[CodeGraph-安装与codemap命令#ios-pod-codegraph-enter-20261123|代码地图全量重建确认]]。 用户于 2026-12-16 确认四入口联动，修改任意一处同时核对安装与更新、Xcode Behaviors、项目根目录终端、Sourcetree 的终端与应用内动作（备灾库和运行库平行维护）及 Finder 右键菜单。实际路径见运行态 `jobs-codex-config-audit/维护结对索引.md` 与 `jobs-podspec` 的 `ios-pod-entry-pairing`。成功步骤和已安装 Skills 绿色，结论按失败红、跳过黄、成功绿区分。下载等待时行尾转动竖线，克隆独占一行绿色循环点。一次执行复用已通过的 Homebrew 体检，保留各项独立操作的选择。
- <span id="swift-brew-cleanup-confirm-20261215">Swift UIKit 的 Homebrew 清理确认</span>。用户于 2026-12-15 根据终端提示明确纠正，状态 confirmed，创建及更新于 2026-12-15。Pod Install 和 Pod Update 完整流程共用的 `Scripts/ScriptsByPods/【MacOS】清理Unity缓存.sh` 单独询问 `brew cleanup` 时，直接回车清理，输入任意字符后回车跳过，空格也算输入。旧的回车跳过规则在此处已替代（superseded）。EOF 或非交互不清理。Unity 清理按下条独立确认。
- <span id="swift-unity-cache-confirm-20261215">Swift UIKit 的 Unity 缓存确认</span>。用户于 2026-12-15 指出可再生成的缓存无需高危强确认，状态 confirmed，创建及更新于 2026-12-15。仅限 Pod Install 和 Pod Update 完整模式下的 `.DerivedDataUnity/Build/Intermediates` 和 Unity 脚本列出的 `Library` 构建缓存。旧的精确 `YES` 删除确认已替代（superseded）。展示实际路径后直接回车清理，任意非空输入、EOF 或无终端均跳过。保留路径检查与脚本返回重选，Xcode 入口的 `YES` 完整模式选择保持不变。
- 2026-11-02 Update 菜单接入（verified）：用户截图指出 Behaviors 中缺少 Update；原先仅提供新脚本与展示引用，尚未登记的状态已替代。本机精确新增一个 Update 事件，保留既有 New Behavior、Install 及快捷键；正常重开 Xcode 后，从真实 `Xcode → Behaviors` 菜单读回同时包含 Install / Update，并核对启用值及上述相对路径。Xcode 自定义事件有进程内缓存，外部写偏好不等于菜单已刷新；必须验证已运行实例的真实菜单。四工程相对目标均存在、可执行且相同；未触发脚本、Terminal、真实安装 / 更新或构建，未提交推送。
- 已替代（`superseded`，2026-11-02，仅上述四工程的文件部署位置）：2026-11-01 通用源码集中在 `/Users/jobs/Documents/Github/JobsGenesis/JobsCommand@iOS/Cocoapods/【MacOS@Xcode】🫘当前工程Pod Install.command/`，本地工程不存副本、Xcode 绑定共享库绝对路径的部署方案。保留“同一通用实现、唯一 Behavior”的目标，四工程现以本地独立包及工程相对挂载为准；未据此修改本轮范围以外工程。
- 2026-11-01 验证边界（verified）：Xcode Behaviors 菜单与 Shortcuts 均已观察到唯一通用 Pod Install 入口，原 `New Behavior` 保留。一次真实 UI 启动意外越过原回车确认并启动真实 pod，已精准发送 SIGINT，停止在 Podfile 第 15 行 guard 的离线 preflight 依赖扫描；已核对锁文件与工作空间内容未变，唯一新增隐藏生成器已备份、校验后精确移除，旧报告保留，工作区回到本轮预期改动。确认越过原因未知，不能写成“本轮未运行 pod”。随后加固为上述 `INSTALL` 口令，最终脚本的 47 项隔离回归（含独立终端输入通道实验）已通过，原 33 项基线不作为终态。终端界面读取被工具安全规则拒绝，不据此声称终端截图或真实完整安装验收。
- 已替代（`superseded`，2026-11-01，以[[#xcode-unified-pod-install|当前工程通用入口]]为准）：2026-10-05 用户明确将 [[啄木鸟维修平台#六、Xcode 手动依赖安装入口|啄木鸟手动安装入口]] 扩展到本笔记映射中的 OC 新旧工程、Swift 工程和 `/Users/jobs/Documents/Github/语言学习/原生iOS版本`，并要求相应根 README 写入合适章节；状态：confirmed。每个工程使用独立 `ScriptsByPods/【MacOS@Xcode】🫘打开终端运行Pod Install.command/` 包和工程文件引用，保留系统打开终端、回车确认、相对项目定位、现有 `pod` 检查、完整日志及真实退出码，不增加自动构建动作。
- 旧方案（`superseded`）：当时用户 Xcode Behaviors 分别为 `🫘OC 新工程 · Pod Install`、`🫘OC 老工程 · Pod Install`、`🫘Swift 基础工程 · Pod Install`、`🫘语言学习 iOS · Pod Install`；每项固定绑定对应工程脚本，与当前窗口无关。用户设置不随工程迁移，换电脑或移动路径后须重新选择脚本；四个入口日志名分别为 `jobs-oc-new-pod-install.log`、`jobs-oc-old-pod-install.log`、`jobs-swift-base-config-pod-install.log`、`language-learning-pod-install.log`，均在系统临时目录。
- 旧方案验证记录：现有工程对象和构建阶段保留、语法与相对链接有效、四工程隔离假 `pod` 接入验证通过，四个 Behaviors 已在实际 Xcode 菜单核验；未执行真实 `pod install` 或构建。OC 根 README 位于“特色一览”2.7，Swift 位于“项目配置支持”第 10 节，原生语言学习位于“运行方式”2.1；语言学习初始工程生成器同时保留这些展示引用。

## <span id="jobs-toc-heading-53" data-jobs-toc="v2">五十二、OC 新旧工程的 Git 仓库关系 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-02 明确确认，2026-10-16 再次确认现行路径与分支职责，并经只读 Git 核验；状态：已确认；更新：2026-10-16。
- `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo` 使用 `main`，功能集成主工程；`/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods` 使用 `byPods`，功能下沉本地 Pod。两处是独立 Git 元数据的本地仓库，在 GitHub / Gitee 各平台内共用同一远端仓库地址，以 `main` / `byPods` 区分形态，不拆成两个远端仓库；旧 `/Github/1/` 路径已替代（`superseded`）。职责映射不表示两平台当前提交已一致，不能据此自动推送或重建远端分支。
- 2026-10-02 确认两份 CodeSnippets 副本共用同一远端。旧约定中的同步方向于 2026-12-17 更新（superseded），以[[#52.1、CodeSnippets 双副本分工与推送方向|当前分工]]为准。

### <span id="jobs-toc-heading-54" data-jobs-toc="v2">52.1、CodeSnippets 双副本分工与推送方向</span><!-- jobs-toc:heading-end -->

- 用户于 2026-12-17 明确确认以下规则（confirmed，创建与更新均为 2026-12-17），仅适用于下列两份 CodeSnippets 副本。
- 以 Xcode 运行态 `/Users/jobs/Library/Developer/Xcode/UserData/CodeSnippets` 中的 `.codesnippet` 为基准。配置子仓 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsConfigOS/【MacOS】🍎JobsCodeSnippets` 提供根 `README.md`，复制到运行态。
- 配置子仓拉取后，由其 `【MacOS】💉双击安装JobsCodeSnippets.command` 从该本地副本向运行态注入代码片段、根 `README.md` 和 Git 仓库内容。两处保留独立的 Git 元数据，运行态可独立使用。
- 用户同日补充确认，本次所有改造（含安装器）仅在运行态完成。配置子仓保持原样，不向其回写片段或其他文件。由用户从运行态推送后，再从配置子仓拉取。此要求取代本次直接回写配置子仓和就地改造其安装器的原计划。
- 后续与远端同步时，配置子仓只拉取，推送只从 Xcode 运行态发起，避免两处同时推送。此分工不自动授权提交或推送。

## <span id="jobs-toc-heading-55" data-jobs-toc="v2">五十三、四端 Debug 调试面板 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-05 明确要求并追加 SwiftUI 工程；状态：confirmed；创建 / 更新时间：2026-10-05；适用范围：本笔记仓库映射中的 OC 新工程、OC 老工程、Swift 工程和 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftUIBaseConfigDemo`。
- `JobsDebugPanel` 在 OC 新工程与 Swift 工程下沉为本地 Pod；OC 老工程将同一源码、资源和 Demo 直接集成于主工程，保持同一功能标准。
- 历史入口行为（2026-10-05；对 Swift UIKit / OC 新旧三工程已被[摇动入口决策](#debug-panel-shake-entry)替代，`superseded`）：面板仅在 Debug 出现。最前方入口为圆形 UIButton，只用背景图；点击进入表格工具页，长按仅关闭本次运行的入口，重启 App 自动恢复。
- AppDelegate 配置默认环境功能，环境模型承载 URL 和备注，一级工具页进入二级环境选择页；切换必须连接到实际网络请求配置。
- 自定义功能用专用模型封装 Cell 标题、可选图片和点击行为，通过点语法链式 DSL 注册，按配置先后展示；四个 Demo 都要实现并完成编译验证。
- SwiftUI 工程使用独立的 SwiftUI 本地 Pod，界面和导航用 SwiftUI 实现，不能直接复用 UIKit 面板替代。
- 用户于 2026-10-05 追加确认：调试面板的主题与入口拖动问题必须同步修复 OC 新旧、Swift UIKit、SwiftUI 及啄木鸟 iOS 的五处副本。菜单、环境页和已打开页面都跟随宿主的有效主题；UIKit 宿主的 App 外观与系统外观可能不同，必须覆盖两者错配。入口可拖动且保持点击打开、长按仅本次隐藏和重启恢复，拖动不能误触这两种动作；不能为框架另造与宿主脱节的主题状态。
- 用户于 2026-10-05 再次确认：圆形 bug 入口点击打开调试面板，再次点击应退出本次调试导航并返回打开前的宿主页面；菜单、环境二级页及自定义工具详情统一遵循此行为。独立 Demo 也纳入宿主主题适配，检查原生 Cell 背景、文字、选中态和附件，不能仅适配框架菜单。发现一处同类缺陷时统一核查上述五处集成，并先从保留对话和本节核对范围；不把尚未集成框架的工程列为已修复。
- 2026-10-05 验证基线：四端 Debug / 原生 Release 模拟器编译成功，环境选择、冷启动持久化、真实 GET、功能顺序和长按恢复实测通过。Swift UIKit 既有 Flutter 模块在模拟器 Release 验证中使用 `FLUTTER_BUILD_MODE=debug`，不等同于完整 Flutter Release 或签名真机包；本轮未验证真机 Release。成品 Swift Pod 已另用于 [[啄木鸟维修平台#四、前端环境切换|啄木鸟 iOS 调试入口替换]]。

- <span id="debug-panel-shake-entry">2026-10-28 三工程摇动入口决策</span>：来源为用户本次截图与明确要求；状态：confirmed；创建 / 更新时间：2026-10-28；适用范围仅为本笔记映射中的 Swift UIKit、OC 新工程和 OC 老工程。黄色虫子悬浮入口启动默认隐藏，摇动手机后显示；保留长按隐藏，隐藏时不弹出 deinit / dealloc 提示，再次摇动可恢复，重复摇动复用已有浮层，重新启动仍等待摇动。环境选择继续持久化，普通页面的销毁提示开关不因隐藏入口而改变。本条替代上述三工程的“启动自动出现、长按隐藏至重启”旧交互；历史 SwiftUI 与啄木鸟维护范围没有在本次变更中同步，不据此记为已改或已验收。

## <span id="jobs-toc-heading-56" data-jobs-toc="v2">五十四、OC / Swift 自建 Pods 所有权与演进目标 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-05 分别在 OC、Swift 自建 Pods 审阅任务中明确确认；状态：confirmed；创建 / 更新时间：2026-10-05。
- 适用工程：OC 新工程 `/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods` 的 `JobsByPods/` 下除 `ManualByOCPods@Pods/` 外，以及 Swift 工程 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo` 的 `JobsByPods/` 下除 `ManualBySwiftPods@Pods/` 外的一级 Pod，均为 Jobs 自建维护；目录中的第三方依赖本体、供应商和生成代码仍按全局边界排除。
- 长期演进目标：程序向更强健、更稳定的方向发展；评估升级空间时以当前自维护实现与可验证行为为依据，区分必要修复、值得安排的加固和按需扩展，不因既往 AI 打磨记录推断实现已无缺陷。
- 初始两次任务均授权为审阅，并在各工程根目录与 README.md 平行交付报告。用户于 2026-10-05 随后分别在 OC、Swift 两轮任务中明确授权全部自建 Pod 升级，要求同步每个 Pod README，按每个 Pod 小工程先编译，再编译完整大工程；只有大工程编译成功才算成功。该授权适用于这两轮已明确要求的升级，不外推为任意未来审阅均获批量修改授权；审阅推断、一次性问题清单和未完成验证不写成永久通过结论。

## <span id="jobs-toc-heading-57" data-jobs-toc="v2">五十五、ScriptsByDevTools 的 command 包结构 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-05 明确要求将 OC 新旧、Swift 基础工程、啄木鸟原生 iOS 与语言学习原生 iOS 的 `ScriptsByDevTools` 下 `.sh` 整理为 `.command + README.md`，并放入与完整 `.command` 文件名一致的目录；状态：confirmed；创建 / 更新：2026-10-05。
- 适用工程：`/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods`、`/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo`、`/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo`、`/Users/jobs/Documents/Github/啄木鸟维修平台/iOS`、`/Users/jobs/Documents/Github/语言学习/原生iOS版本`。
- 五工程现行 IPA 入口均为 `ScriptsByDevTools/save_device_ipa_after_build.command/save_device_ipa_after_build.command`，同目录配套 `README.md`；主工程输入 / 调用、各根 README 和语言学习初始工程生成器同步此路径。该规则限定用户点名的 `ScriptsByDevTools`，不扩张迁移 `ScriptsByPods`、供应商或生成脚本。
- 保留主 App 最后构建阶段和原 IPA 留存业务：明确识别 `XCODE_VERSION_ACTUAL` 与 `TARGET_BUILD_DIR` 后自动执行；终端入口先展示自述，回车后输入 `YES` 授权清理，取消或无法读取确认时直接退出，确认前不初始化日志。脚本共享同一内容，语法、引用、结构与临时夹具验证通过；未为目录迁移执行真实工程构建、安装或真机签名验收。

## <span id="jobs-toc-heading-58" data-jobs-toc="v2">五十六、OC 新工程的 GitHub 完整历史与 Gitee 零点快照 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-07 明确要求同一工程文件夹中 GitHub 全跟踪，Gitee 以当前状态为零点；远端旧记录清理由用户处理，真实提交与推送由用户执行。状态：confirmed；创建 / 更新：2026-10-07；适用范围仅为 `/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods`。
- 2026-10-16 用户要求只读提炼原因并写入 Git Skill，不改当前代码；状态：confirmed。现有快照 README 记载旧历史与容量问题、Gitee 服务端 `Repo size ... exceeds quota` 拒绝，因此保留 GitHub 完整历史、Gitee 使用独立零点。未确认旧对象精确体积或当前平台配额，不作量化归因。
- 当前远端别名为 GitHub `Github`、Gitee `码云`（2026-11-05 用户说明并经本机只读核对，confirmed / scoped-verified），本节历史记录中的 `origin` / `gitee` 为已被替代的旧别名；仅适用于上述 OC 新工程，不推广到旧工程或其它仓库。职责保持 `byPods → Github/byPods`、`Gitee@snapshot → 码云/byPods`：GitHub 保留全部原历史；Gitee 首次快照无父提交，后续只延续快照父链，不合并两端的提交历史；保留现有跟踪文件和忽略范围，包括当前依赖报告与 PNG。
- 同日分支显示与命名调整（2026-10-07，confirmed）：用户要求去掉 Sourcetree 中的 `codex` 文件夹层，随后自行改名为 `Gitee@snapshot` 并明确要求维持该名，大小写和 `@` 必须保留，与 `byPods` 同级显示。旧名称 `codex/gitee-snapshot`、`gitee-snapshot` 均已取代（`superseded`）；改名保留已有快照提交，安装配置、推送映射与文档同步使用用户当前名称，远端目标仍为 `gitee/byPods`。
- 快照分支名称属于可调整配置：通过随 `git branch -m` 移动的本地分支标记识别现有名称，旧版本用唯一快照根标记识别；自动同步不得因旧配置而重建已改名分支。改名后重新安装会沿用用户当前名、保留快照链并更新默认推送映射。Sourcetree 显式推送须选择 `Gitee@snapshot → byPods` 并关闭标签推送，不能用窗口自动填入的同名远端目标。
- 工程当前入口为 `ScriptsByPods/自动化测试相关脚本/gitee_snapshot.command/`（2026-11-18核实；旧 `ScriptsByDevTools/gitee_snapshot.command/` 位置 superseded），tracked hook 源位于 `.githooks/`；安装将入口复制到 Git 元数据目录并备份本地配置。源分支提交、合并、改写后自动同步已提交文件树，推送前拦截原历史、标签和过期快照；不切换工作区、不改暂存区、不自动推送。新克隆或迁移电脑须重新安装本地配置。
- <span id="snapshot-hook-locale-path-20261118">Sourcetree 无语言环境的中文路径</span>（2026-11-18，用户报错与本机进程核实／隔离验证 scoped-verified）：实际进程未设置 `LANG/LC_ALL/LC_CTYPE` 时，zsh `${(%):-%x}` 会转义中文路径，旧入口 `cd` 失败后继续得到项目根 `/`。现行源码顶层保存 `ENTRY_PATH="${0:A}"`，以原生 `:h` 定位脚本包和工程，并校验 Git 根身份；不改系统语言、Git 配置或既有 hook。中文空格 fixture 从 `/` 在 unset／C／UTF-8 三环境中经实际安装 hook 预检通过：GitHub 开发历史放行，Gitee 原历史仍因快照门禁拒绝，预检不写远端。整套隔离回归通过；另使用 Sourcetree 实际自定义 Git、无 locale 环境与用户原参数加 `--dry-run`，真实 GitHub 预检退出0，全部 refs／索引／配置逐字节保持，未提交或实际推送。当前源码修复由已安装 hook 直接读取，无需重新安装；Sourcetree GUI 点击另验。
- 同日使用流程补充（2026-10-07，confirmed）：开发、提交与拉取 GitHub 都保持检出 `byPods`；Sourcetree 推 Gitee 只在窗口选择快照源分支，无须检出快照。仅删除本地 remote-tracking 记录不等于服务器删除成功。
- 同日删除权限纠正（2026-10-07，confirmed）：用户明确要求“只要是远端，我都要允许删除”。本工程本地 hook 放行所有远端引用的原生删除，包含分支、标签与多引用删除；纯删除不依赖工作区快照脚本，切换旧分支后也可执行。普通推送继续检查快照与目标。先前只允许删除 `byPods` 的本地限制已取代（`superseded`），不再按远端名、分支名或快照启用状态限制用户删除。远端实际操作仍由用户执行，Codex 不自动清理 `main` 或其它远端记录。
- 本工程不使用“逐层空白提交并Push”通用动作去整合全部远端；使用 Sourcetree 原生推送窗口或明确 ref 映射。双远端推同一最终提交的旧要求在本工程内已被取代（`superseded`），其它仓库继续遵循 [[SourceTree-脚本体系#七、逐层空白提交推送的递归范围|SourceTree 通用双线路策略]]。
- 2026-10-16 严格分支管理确认：旧工程工作分支 `main`，新工程工作分支 `byPods`；当时仅新工程允许发布分支 `Gitee@snapshot`，这一范围已由[[#^oc-main-auto-snapshot|老工程发布约定]]取代（superseded）。新工程继续使用原有发布分支。它复用已提交文件树、保留独立快照父链，远端目标仍是 `byPods`；不得套用通用 Gitee 目标 `gitee` 命名，也不新建同名远端分支或其它辅助本地分支。既有其它分支只读核验并报告，不擅自删除、改名或重写。规则归 `/Users/jobs/.agents/skills/jobs-git-repository/SKILL.md` 的“OC 双工作目录与 Gitee 独立快照例外”专节。
- 清空前同一 Gitee 远端还承载 OC 老工程的 `main`，不得由 Codex 默认列入清理范围。同日用户明确选择网页清空整个 Gitee 代码库并自行执行（2026-10-07，confirmed），该范围包含旧 `main`；重建时只推独立快照到 `byPods`，不自动把 GitHub 的 `main` 回推 Gitee。只读核对已确认 GitHub 的 `main` 与清空前 Gitee 的 `main` 提交相同，GitHub 原历史继续保留。操作已执行不等于服务端已成功恢复为空库，仍须核验实际结果。零点只切断以前历史，后续图像版本仍会累积容量。 其中仅重建 `byPods` 的范围已由[[#^oc-gitee-20261219|双分支重建决定]]取代（superseded）。
- 2026-12-19 用户明确确认（confirmed，创建及更新于当日），Gitee `JobsGo/JobsOCBaseConfigDemo` 以老工程 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo` 的 `main` 和新工程 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods` 的 `byPods` 各自当前文件树重建独立首次提交。全新克隆已核验两条历史分别起于 `1087b367df43`、`6ba9416f3595`，默认分支 `byPods`。GitHub 与本地开发分支保留原历史。新工程沿用 `Gitee@snapshot`，老工程本地 `main` 与 `码云/main` 历史已分离，不能直接把开发历史强推回去。父仓 `JobsBaseConfig` 的子模块指针需单独核对。本次 GC 与重建授权仅限本次，未授权自动更新父仓或以后重写历史。 ^oc-gitee-20261219
- 2026-12-22 创建并更新（用户授权本次续接，confirmed，远端实测 verified）。OC 老工程本地 `main` 与 `码云/main` 没有共同祖先。以码云当前快照为唯一父提交，复用本地已提交文件树，普通推送到 `码云/main`，不带标签。本次 `1087b367df43` 续接到 `2a698b361df5`，与开发提交 `45cf451016f5` 文件树一致。码云父仓 `JobsBaseConfig` 的 `692433c400f4` 把子模块固定在开发提交，按该提交单独克隆返回 `not our ref`，按快照提交克隆成功。递归克隆依赖所选平台确实能取到的提交号，文件树相同仍须验证。同日用户另行授权修复父仓。码云 `JobsBaseConfig` 的 `b0ace9323b67` 仅将 OC 指针换成 `2a698b361df5`，GitHub `692433c400f4` 保留 `45cf451016f5`。双方全新递归浅克隆均检出 12 个子模块，仅 OC 提交号不同，文件树相同。后续同步父仓应从码云当前父提交续接，保留平台对应指针，避免直接推送或合并另一端 `main`。未改 `byPods`，本次授权不延续。 ^oc-gitee-main-gitlink
- 2026-12-27 用户确认并要求参照新工程配置老工程，创建及更新于当日，confirmed / 本机安装与演练 verified。`/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsOCBaseConfigDemo` 在 `main` 开发，拉取和推送 `GitHub/main` 保留完整历史。本地 `Gitee@snapshot` 跟踪 `码云/main`，从码云既有快照续接。此条取代旧规则中“仅新工程允许快照”的限制。`Scripts/ScriptsByPods/自动化测试相关脚本/【MacOS】gitee_snapshot.command/` 提供安装、检查、手动补同步及撤回。四个本地 Git 钩子在提交、合并或改写后只同步已提交的文件树，同树跳过，推送前核对分支及历史。Sourcetree 推送到码云只选 `Gitee@snapshot → main`，取消标签，不检出快照开发，不合并双端历史，不强推。新工程仍是 `Gitee@snapshot → 码云/byPods`。首次克隆另装本仓钩子，不自动推送或更新父仓指针。首次安装复用 `446e2d228357`，与 `16b52d83f6fe` 同树，双端实际 Git 预演及隔离仓推送验证通过。 ^oc-main-auto-snapshot

## <span id="jobs-toc-heading-59" data-jobs-toc="v2">五十七、马赛克实验室 App 与后续双语言 Pod 规划 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-12 技术讨论、问答与实现请求明确确认；状态：confirmed（需求与范围）；创建 / 更新时间：2026-10-12。当前工程路径：`/Users/jobs/Desktop/JobsMosaicLab`，入口 `JobsMosaicLab.xcworkspace`。
- 早先“必须恢复真实原始内容”的保证口径已被同日甲方新需求更新（superseded）：只有单张已打码静态图，尽力重建、质量不保证、免费且不调用云端 AI 接口；用户明确允许本地开源模型，并确认不要求推理引擎开源，允许本地 Core ML。“无限逼近完美”保留为优化愿望，不写成已验收恢复率。
- 早先“当前只讨论、立即双语言 Pod”的阶段口径已更新（superseded）：先实现桌面独立 Swift App，OC 以后再做；图像能力暂留 App 内、不下沉业务 Pod。未来要求 OC 与 Swift 各自语言实现，不以桥接包装冒充双版本。
- App 第一组只有一个手动打码入口：相册选任意可解码静态图、画笔或矩形选区、生成打码图并新增保存相册；第二组演示多条传统 / AI 重建路线。用户看过蓝色选区后明确要求参考原 Swift 打码交互，功能一改为手势中显示真实像素化预览、块强度可调，不能让透明蒙层冒充打码结果。
- UI 复用指定 Swift 基础工程 JobsByPods 的最小原样源码闭包，使用真实工厂与链式 DSL、SnapKit；Podfile 与 Podfile.deps 解耦，Xcode 左侧 Ruby 红钻展示已实检。原基础工程只读。
- 已实现结构事实：两条传统方法（网格插值、保边平滑），一个真实 Real-ESRGAN compact 模型的完整 / 55%保守合成两策略；模型离线随包，不保留原图给重建入口回贴。输入长边最多2048 px，PNG新增保存不沿用源EXIF；这些是实验实现边界。
- 实现基线由本地构建与测试确认：Debug模拟器、Release模拟器、Release iPhoneOS无签名编译及模拟器相册往返 / 四方法流程通过。真机签名运行、机型功耗 / 峰值内存与实际业务图片效果仍待验收，不能把模拟器和数值验证写成真实原图恢复保证。
- 技术讨论文档继续保留三条条件不同的路线：原始资料精确恢复、单张 AI 重建、参考图或视频多帧辅助恢复；当前 App 只用单图，另两条仍是条件性方案。
- 2026-10-13 根据用户主题与字号截图修正桌面 App：先配置 `MosaicTheme.json`，以窗口有效外观同步已有 JobsThemeCenter；导航用原生 BarButtonItem，列表高亮背景与前景成对更新。UIButton 颜色 transformer 必须保留 Jobs 字体 transformer，不能覆盖后退回系统大字号；操作标题13 pt、单行、紧凑内边距及等宽主按钮。分段禁用标题使用同层文字避开系统淡化；小屏画布按可用视口预留工具空间，底部取消完整可见的坐标断言通过。原始基础工程与73份复用源码均未修改。
- 该整改已通过明暗 / 跟随系统真实入口切换、既有页面反复切换、iPhone 13 mini 最大系统字体下六个操作标题单行断言，以及完整相册往返 / 四方法回归。实际截图对比证据在桌面工程 `Tests/Validation/ThemeRuntimeContrast.json`；修复后的实体设备需重新Run验收，不将模拟器结果表述成真机验证。来源：同一用户任务，状态：verified（本地构建与模拟器验证）。

## <span id="jobs-toc-heading-60" data-jobs-toc="v2">五十八、Pod Install 的 FVM 安装来源回退 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-16 明确要求；状态：confirmed；适用范围：本笔记映射中的 OC 新旧、Swift 基础工程；创建 / 更新时间：2026-10-16。挂载到 `pod install` 的 [**fvm**](https://fvm.app) 安装逻辑须在 Homebrew 不可用或安装失败时自动回退官方安装方式，不能因 Homebrew 单一来源失败而放弃配置。
- 当前挂载事实：Swift 基础工程的 `Scripts/ScriptsByPods/【MacOS】配置Flutter环境.sh/【MacOS】配置Flutter环境.sh` 负责安装，`【MacOS】拉取Flutter侧三方资源.sh` 负责后续工具发现；OC 新旧工程的 Podfile、ScriptsByPods、构建阶段与共享 Scheme 均无 Flutter/FVM 安装调用，不为统一文案额外添加挂载。
- <span id="swift-flutter-stable-confirm-20261215">已有 Flutter stable 的更新确认</span>。来源为用户于 2026-12-15 在 Swift UIKit 工程的 Pod Update 终端明确纠正，状态 confirmed，创建及更新于 2026-12-15。配置脚本询问是否更新并绑定 Flutter stable 时，直接回车使用最新 stable 并设为 FVM 全局版本，输入任意字符后回车跳过，空格也算输入。仅此处替代原先回车跳过的默认值（superseded），不推广至 FVM 自身升级、`flutter pub get` 或无交互模式。
- Swift 实现复用健康 FVM；需要安装时尝试已有健康 Homebrew 的 `brew install fvm`，退出失败或 FVM 健康复检失败后运行官方 `https://fvm.app/install.sh`。不再拉取旧 `leoafarias/fvm` tap，也不为此强制安装 Homebrew。官方安装后精确验证安装目录的二进制，并让当前进程与后续独立脚本均能发现；`FVM_INSTALL_DIR` 与 Flutter SDK 缓存目录独立，保留 Podfile 辅助任务失败仅告警的边界。根 README 和两份脚本 README 同步维护。
- 2026-10-17 已修 Swift 换电脑生成配置检查：`Podfile` 与 `拉取Flutter侧三方资源.sh` 同时核验 module / SDK helper、Generated 与 export 的 SDK / module 真实路径，不能仅凭 `podhelper.rb` 存在而跳过。首次 `pub get` 成功仍不健康时，备份移出两份过期配置后再交给 Flutter 官方 `pub get` 生成；失败或中断恢复原配置并保留备份。不手改生成源码、不手动删除 `.ios` / Pods / 锁文件、不通过可能嵌套 Pods 安装的 `build ios --config-only` 修路径。脚本 34 项与 Podfile 检查 10 项隔离回归通过；本机健康入口实跑跳过，未执行真实依赖安装。换机排查先核对实际运行的 Podfile 是否包含 `JobsCocoaPodsSource.apply!`，迁移时同步 Podfile 与完整相关脚本包。

## <span id="jobs-toc-heading-61" data-jobs-toc="v2">五十九、Swift 与 OC 空壳清理 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-16 确认清理 Swift 工程中未使用的 JobsOCDSL，并要求排查 OC 新工程与 Swift 的其它空壳；状态：confirmed（清理范围）、verified（源码与集成检查）；创建 / 更新时间：2026-10-16。
- Swift 基础工程 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo` 的 `JobsByPods/JobsOCDSL@Pods` 是没有分类实现且未接入宿主的兼容入口，已删除；独立消费者验证特判、当前 README / SwiftDoc 和依赖报告同步清理。Swift 链式能力继续来自 JobsSwiftDSL，不能因 OC 同名模块存在而把空兼容层重新当作已交付能力。
- OC 新工程 `/Users/jobs/Documents/Github/JobsOCBaseConfigDemo@ByPods` 的 JobsOCDSL 有完整真实实现，保持不变；同名不代表相同交付形态。初轮“其它候选只报告”的执行边界已被同日用户后续明确要求“删除你查找/整理出来的空壳”取代（superseded）。
- 后续清理撤销 Swift 伪 setter、未实现至今选项、倒计时 Date no-op、旧 Timer 子规格及空文件/目录；OC 新工程撤销未完成 VPN，OC 新旧自维护侧同步撤销空动画附件与虚假发布链路。JobsPostVC 保留为图文草稿编辑，不把发布按钮无反应当成已交付网络能力。旧工程手工第三方 VPN 源码仍按维护边界保留，自维护公开头不再导出。
- 当前清理清单与验证边界记录在 Swift 工程根 `OC新工程与Swift空壳排查报告.md`；历史验收 JSON 保留，不替代本轮验证。该删除确认只针对已排查清单，不扩张为任意模块或手工第三方源码的删除授权。

## <span id="jobs-toc-heading-62" data-jobs-toc="v2">六十、CocoaPods 公共源网络测试模块 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-16 明确要求；状态：confirmed；适用范围：所有 Jobs 自维护、使用 CocoaPods 的工程与安装 / 更新入口（2026-10-17 扩大范围）；创建：2026-10-16，更新：2026-10-18。公共 Specs 源必须根据当前网络测试结果选择，不能只固定优先级或仅测试无关网站。该能力独立封装，和其它安装脚本统一放在各工程 `ScriptsByPods/`，不散落至业务目录；三处实现与说明同步维护。
- 独立包为 `ScriptsByPods/【MacOS】🌐CocoaPods源自动选择.command/`，同包保存 zsh 主脚本、Ruby 适配器、README 与隔离验证。Podfile 在声明 `source` 前同步调用；不是 `pre_install` / `post_install`，也不混入异步强制离线的报告与索引任务。每次真实 `pod install` / `pod update` 测试两源的同一锁定 podspec，Git 额外测试仓库协议，再根据有效响应与耗时选择；查询命令不联网。
- 公共源关联只在当前 CocoaPods 锁对象中适配，保留版本、校验与私源；磁盘锁文件由正常安装成功后写出，严格部署校验不绕过。网络探测不代表完整克隆或依赖下载已经成功；双源失败明确回用可用缓存源或 CDN 默认值，不自动删锁、删 Pods、升级依赖或递归重试安装。
- 2026-10-17 用户明确要求将 Swift 的真实网络选源能力移植到 `/Users/jobs/Documents/Github/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs/scripts/update.command/update.command`；状态：confirmed（迁移范围）、verified（实现与隔离验证）。工具本体按活跃 `pod` 归属选择 Homebrew / 当前 Gem，公共 Specs 另行实测选源并只刷新选中的官方本地别名；双源失败保留缓存并报告未刷新，自动模式无 Git 缓存且 CDN 可用时选 CDN，不冷克隆巨大 Specs。46 项隔离回归通过，本机命令副本已备份同步，未真实升级。换机日志中的 AMPopTip GitHub 源码连接失败与 Specs 选源属于不同下载层，不能通过换索引、删锁或升级 CocoaPods 声称已修复源码链路；当时远端受限网络实际安装尚待验，2026-10-18 的单次换机验收见本节末条。
- 同日用户明确第二项还须升级 Swift 安装实现，不能只停留在网络诊断；状态：confirmed（Swift 修复范围）、verified（本地实现与隔离验证）。Swift 独立新增 `ScriptsByPods/【MacOS】🌐CocoaPods网络适配.command/`，Podfile 在 Specs 选择前实测当前链路与已启用系统代理，代理只作用于本次进程并退出恢复；源码层只对白名单 AMPopTip 4.12.0 已审发布请求在 Git 网络失败后回退官方 codeload 精确 commit，保留原 spec/source/锁参数，不泛化到未知仓库或版本。CocoaPods 1.17.0 / downloader 2.1 实际 API 挂载、72 项隔离验证及本机只读 Git 链路通过；当时新电脑代理配置尚待用户回传只读诊断，未在该设备完成真实安装；该待验状态已由本节 2026-10-18 的用户确认更新。初轮仅 Swift 挂载的范围已被同日后续“凡使用 CocoaPods 均具备网络选择”的明确要求取代（superseded）；当前范围与验证见下述全工程条目。

- 2026-10-17 用户授权先在本机修复再写入日常 `update -t`，并明确原生扩展问题本机验证通过即可，不扩展其它电脑测试；状态：confirmed（范围与维护方式）、verified（本机实际重建）。本机 CocoaPods 绑定 Homebrew Ruby 4.0.7，当前平台为 arm64-darwin-27；25 个已安装 Gem 版本只有旧 darwin-25 扩展。已用当前 Ruby 逐版重编译并在新进程精确激活、实际加载，`pod --version` 的 Ignoring 从 75 条降到 0 条，Ruby 与 Gem 版本不变，144 个旧平台文件和 gemspec 指纹未变，第二次缺失为 0。该告警发生在 Podfile 加载前，不能归因于网络适配脚本，也不能以改名平台目录或复制完成标记修复。独立入口为环境仓库 `scripts/repair_gem_extensions.command/`；同一实现原样内嵌 update，Ruby / RubyGems 更新前后与 CocoaPods 本体升级后按当前运行时检测，仅对缺失项完整备份后重建，构建或加载失败恢复本目标，健康项跳过；失败必须报告，不能隐藏告警冒充修复。

- 2026-10-17 用户再次明确“但凡用到了 CocoaPods 的地方都要有网络选择”，并点名 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftUIBaseConfigDemo`；状态：confirmed（当前及后续自维护工程约束）、verified（实现与隔离验证）。新建、迁移或维护任何 Jobs CocoaPods 工程 / 模板时，必须同时携带网络适配与公共源选择两包，在 Podfile 依赖解析前按“网络 / 已有代理实测 → 已审归档适配注册 → 公共 Specs 选源”顺序执行，使后续 HTTP / Git 下载继承同次进程环境；不能只做 Specs 选源、只复制模块而漏挂 Podfile，或让生成器恢复旧模板。第三方、手工供应商、Pods、Flutter .ios 等生成物及所有权未确认工程继续排除。已覆盖 13 处主工程 Podfile：Swift UIKit / SwiftUI、OC 新旧，Flutter 主仓与 JobsFlutterBaseConfigDemo 的 iOS / macOS，语言学习原生 iOS 与 Flutter iOS / macOS，啄木鸟新旧 iOS。各项目自包含、按相对路径加载，不依赖另一仓的绝对路径；纯本地 Pod 工程也保留入口，不因此新增 AMPopTip 等依赖。
- 同轮闭环：JobsPodBinaryBuilder 为 PackagingHost / ConsumerDemo 两类临时工程复制运行包并生成同一前置顺序，App 资源随 `.command` 生成器打包；既有 Build App 未重建，下次运行生成器后生效。JobsCommand@iOS / @Flutter 的六个安装、更新、仓库刷新包装器取消缓存镜像对全局 trunk 的自动重建，仓库刷新为同一次 `pod install --repo-update`，保留 workspace / Pods / Podfile.lock；未接入目标只提示边界，不接管其源码。SourceTree 两类安装入口直接进入目标 Podfile，无需额外加载。环境仓 update 的独立 repo 命令不读取工程 Podfile，因此完整内嵌网络模块，通过 0600 NUL 受控键值载荷把验证后的配置交给同一 Specs / repo 子 Shell，父环境与 NO_PROXY / 原 Git 配置保留；禁止 eval 或将代理凭据写日志。更新副本已备份同步本机命令。
- 2026-10-17 验证边界：新增九处 Podfile 的 27 组隔离回归、核心实现副本对账、锁文件与原依赖 / hook 保留检查通过；SwiftUI 完整 Podfile 只读解析、OC 两侧、二进制生成器、六个通用包装器与 update 代理继承 / 原选源 / 原生扩展集成回归通过，该轮未执行真实安装、构建或全量 update。已有代理 / 探测成功不等于完整安装成功；官方归档回退继续只覆盖已核验 AMPopTip 4.12.0 请求，不泛化到任意仓库或版本。
- 2026-10-18 Swift 换机验收：来源为用户回传的 `report.txt`、`report 2.txt` 及随后明确确认；状态：verified（报告中的完整下载）、confirmed（用户确认完整安装）；适用目录：另一台 Mac 的 `/Users/wx996768/Documents/Gitee/JobsSwiftBaseConfigDemo`；创建 / 更新时间：2026-10-18。原终端没有代理环境变量，Git 未连接系统已启用的 `127.0.0.1:7990` 显式代理；原链路 Raw 握手被重置，两种 HTTP 协议的 Git 克隆均触及脚本 60 秒限时，其后的断包错误不能当作远端重置证据。显式使用 `http://127.0.0.1:7990` 后，Raw podspec 的 JSON / 身份校验通过，官方 codeload 归档 `8,701,761` 字节在约 `2.72` 秒完成且 tar 校验通过，同一 [**ESPullToRefresh**](https://github.com/eggswift/pull-to-refresh) `2.9.3` 浅克隆完整接收 `8.28 MiB` 并成功。用户随后确认，以一次性 `env` 代理环境执行完整 `pod install` 成功；该次原终端链路未使用 7990 显式代理的问题已验收。结论仅适用于这台电脑此次环境，不代表所有下载失败同因，也不代表全工程、全环境或后续构建均已验收；未变更全局 Git、未删除 Pods / 锁文件。

- <span id="env-update-unattended">环境 update 的无人值守语义</span>：来源为用户于 2026-11-04 明确纠正“`-t` 的目的就是无人值守，全员升级”；状态：confirmed；适用标准源 `/Users/jobs/Documents/Github/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs/scripts/update.command/update.command`，运行副本为用户 `.JobsMacEnv/Scripts/update.command/`。`-t` 自动执行全部已安装工具的维护和必要依赖修复，不能在 Python 分支悄悄退成只读或把打开网页算作升级；可恢复问题应有界自愈后复检。同日用户明确移除 JobsKits 仓库更新：普通与 `-t` 模式均不再检测、拉取或调整桌面 `JobsKits/` 中的 `JobsSoftware.MacOS`、`JobsMacEnvVarConfig`，菜单、自述及结果汇总不保留该更新项；旧的安装项全覆盖口径中仓库维护部分由此替代（superseded）。管理员授权集中在终端启动阶段并仅在本轮保活，后续非交互执行；后台必须已有系统授权，权限或网络仍不满足时如实报告未完成，不绕过系统授权。健康检查告警与升级失败分别汇总，Gem 检查与更新必须绑定同一 Ruby，不能混入系统旧 gem。该规则不授权提交、推送、删除证书或全局改代理，也不将隔离回归等同于完整真实升级验收。
  - 2026-11-06 本机排障补充（用户要求修复并真实完成升级 confirmed／限定实测 scoped-verified）：Homebrew 7 的工具选择可忽略 `HOMEBREW_GIT_PATH` 建议而优先系统 Git；`brew update` Shell 路径须同时按显式变量优先原则注入 `GIT_EXECUTABLE` 才能实际复用随包 Jobs Git 入口，不能把 curl 的 IPv4／IPv6 切换当成 Git 换路。更新锁冲突独立有界等待并补试，不删除锁或杀其它任务；本机实跑已覆盖释放后恢复。运行副本曾漏掉新版 Flutter 网络入口及依赖，部署更新时须同时核对 `_lib/` 下 `【MacOS】FlutterSDK网络入口.zsh/`、`【MacOS】FlutterSDK命令适配.sh/`、`【MacOS】FlutterSDK网络选路.zsh/`、`【MacOS】SDK获取重试.zsh/` 四目录，不能只复制主脚本。上述实现不代表所有 Homebrew Git 下载都强制经过 wrapper，也不授权持久代理变更。
  - 同日 CocoaPods 默认入口补验（用户回传再次失败日志 confirmed／限定实跑 scoped-verified）：本体与扩展健康，原日志将 `trunk` 刷新报为超过 120 秒；后续隔离回归确证两处看门狗回收时可提前误写超时标记，不能仅凭该文案断言实际耗时。已在被回收的 sleep 返回非零后立即停止计时器，正常回收与真实超时均有确定性回归及移除保护的负控制。仅 Git 包装器能联网不能证明 pod CDN 已继承代理，人工注入代理后的补跑也不能替代日常入口验证。update 专用交接策略改验真实 CDN JSON／Specs Git，自动选择已有系统代理并实际导出给后续子进程，保留显式代理、Git URL 代理与空值；共用工程网络模块原文不扩散修改。pod CDN 默认并发降至 8，显式值保留，刷新显示真实进度；自动模式在实际刷新超时或本次明确连接／传输错误时，才对另一已登记且重测可用的官方源再试一次；包含 GitHub API 连接失败返回 1，不再只识别超时 124。Git 候选另验证真实 GitHub API 的 HTTP 200 与 SHA，网络恢复只读取该次私有输出和退出状态，不能扫描全局旧日志触发。运行副本在无手工代理注入下，默认完整 CocoaPods 项和强制 CDN 的原 `trunk` 路径均已成功；原日志仍保留，健康告警不冒充升级失败。

  - 2026-11-13 收尾重试（用户明确要求 confirmed／限定验证 scoped-verified；创建／更新：2026-11-13）：升级汇总后，失败和部分执行组进入有序重试清单，终端直接回车执行一轮，仍未完成再次询问；任意非空输入（含空格）、EOF 或中断停止。`-t` 的逐项自动执行保留，但交互终端也提供收尾选择；后台无终端不等待、不自动循环。完成组和纯跳过组不重跑，组内允许重新检查维护；失败索引缓存清除、成功缓存及已升级 CocoaPods 标记保留，网络策略重新准备。最终统计替换旧失败／跳过／健康告警，原选择数量不累加，历史尝试保留日志。源码／README／结果测试已备份后同步至 `.JobsMacEnv/Scripts/update.command/` 并逐字节核验；四个 SDK 模块存在，原有业务版本保留。本轮五组隔离 101 项、运行副本结果 33 项、真实 PTY 多轮恢复／空格取消／EOF／17 项全流程替身均通过，未执行真实工具升级。此约定仅补充 update 收尾，不扩大到其它脚本或改动管理员／全局代理边界。

## <span id="jobs-toc-heading-63" data-jobs-toc="v2">六十一、GitHub Actions 模拟器验收边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 2026-10-26 Swift CI 的 Flutter 准备须在独立步骤直接调用现有环境配置与资源准备脚本，显式设置 `JOBS_FLUTTER_AUTO_SETUP=1`；Podfile 无 TTY 时仍跳过辅助写任务，不能依赖该标记绕过外层交互保护。资源准备只允许“无 TTY + 精确 1”自动执行，TTY 回车确认及 `check-only` / `skip` 优先级保留。第一次真实 `pub get` 可能因生成文件时间戳而保留旧绝对路径；沿用两份配置备份、移出后再次官方生成及失败恢复流程，不手改生成源码。CI 由 `podfile_readiness.rb --verify-project` 硬检查当前 SDK / module 路径、registrant podspec 及 iOS engine，准备失败不进入安装；安装步骤单独固定 `JOBS_SPECS_SOURCE=cdn`，本机交互默认自动选源不变。来源：用户此次要求修复并授权 GitHub 推送、真实临时目录迁移与 [run 40280564217](https://github.com/JobsKits/JobsSwiftBaseConfigDemo/actions/runs/40280564217)；状态：verified；创建 / 更新：2026-10-26。修复提交 `36b83b9855c00a0f13277b2670c2c31fa5c3c1de` 的完整工作流已成功，涵盖 64 个自有 Pod、主 App / 测试包、27 项宿主测试零失败与上传。实际下载产物为 167,153,753 字节，完整 SHA256 与 GitHub digest 一致；内外 ZIP 完整性、唯一主 App 身份、预期 Bundle ID、arm64 / IOSSIMULATOR、SDK 27.1、Debug 动态库与主资源均已核验。不扩展为真机或人工功能验收。

- 来源：用户于 2026-10-17 要求修复 OC 新旧与 Swift 的 GitHub workflow 失败，2026-10-24 要求父仓四工程的 iPhone Duo 适配包含远端 workflow 成功，2026-10-28 明确要求 OC 的 main / byPods 均成功并授权此次修复提交、推送及验证；状态：confirmed（覆盖范围）、verified（下述实现及明确列出的分工程验收）；创建：2026-10-17，更新：2026-10-29。工程绝对路径沿用本笔记第一节及文件头，不由历史通过记录推断最新提交整条 CI 已通过。
- 2026-10-18 用户明确验收标准：Swift 及 OC 新旧工程的 workflow 修复，必须以对应修复提交的完整 GitHub workflow 正常成功结束为任务完成标志；本地编译、局部回归或仅推送修复均属于中间验证，不能提前报完成。状态：confirmed；适用范围：本节的三处 iOS 工程。
- Swift 与 OC 新工程的测试设备按当前 Xcode Simulator SDK 主版本选择可用 arm64 iPhone，再按数字 runtime 版本排序；不让已启动的旧系统抢占。Swift 在依赖安装前，以最低 iOS 15.6 编译并实际运行 WebKit overlay 加载探针，不通过提高部署版本或弱化链接绕过问题。首次启动准备预算为 10 分钟。
- OC 新工程 CI 全 job 使用 `JOBS_SIMULATOR_ONLY=1`，两个 Jobs 自有 podspec 在该模式排除真机专用 IJK，保留 AVPlayer / ControlView；默认本地安装不设此变量，切换模式须重新 `pod install`。安装模式连同架构写入源码指纹和结果身份；此模式的通过结果不能作为真机 IJK 验收。旧工程依赖原本未启用 IJK，不照搬新工程的 Pod 装配方式。
- OC 新旧工程主 target 的 Debug / Release 均启用 `GCC_PRECOMPILE_PREFIX_HEADER=YES`，复用各自既有前缀头。旧工程两配置 Objective-C / C 的实际 PCH 与代表源码编译已验证；新工程只改主 target 的工程设置，不改 PCH 正文或第三方源码。2026-10-29 新工程 CI 的 App 每配置期限改为 3600 秒、外层步骤 125 分钟，整个 job 仍为 320 分钟；本地默认构建期限仍为 1800 秒。此设置替代原 CI 的 1800 秒 / 65 分钟预算：run 40775139975 的 Release 被 1800 秒期限终止，不能据其局部成功验收。新预算在下述 run 40799400287 完整通过。`-quiet` 日志未直接展示 PCH 编译命令，不据此声称已抓到该命令。
- Swift hosted 测试须避开首次通知授权弹窗：仅共享 Scheme 的 TestAction 配置 `JOBS_HOSTED_TESTS=1`，AppDelegate 在该环境跳过授权请求，正常启动沿用原流程；测试准备阶段等待真实 `UIApplication.applicationState == .active`，不以发送前台通知冒充实际前台状态，不削弱 Timer 的后台暂停行为或原有断言。来源：2026-10-18 同一任务的冷启动复现及完整 CI；状态：verified。
- Swift 与 OC 旧工程打包按 `${products_dir}/${SCHEME}.app` 精确取主 App，并核对 plist、非 `.xctrunner` Bundle ID、可执行名及文件存在；不能使用目录枚举到的第一个 `.app`。Swift 的 build-for-testing 会同时产生 UI 测试 Runner，workflow 绿灯仍须核对实际下载产物身份。来源：2026-10-18 错包实证及修复后的 ZIP 核验；状态：verified。
- Swift CI 使用 `.github/tests/JobsPodsUpgrade/validate_builds.rb --batch-pods` 一次构建全部自有根 target，默认逐 Pod 与 `--pods` 定向模式保留。系统 `plutil` 读取已安装 Pods 项目，按真实 UUID、native / aggregate 类型、产品类型和配置核对成员；临时 workspace / Scheme 仅写日志目录，不修改生成的 Pods 项目。批次真实成功退出后成员才通过，成员共享批次日志、独立耗时为 null；失败、中断、生成器失败均不得误报通过。`JobsAppIconRibbon` 的 macOS 生成器仍独立编译。来源：2026-10-20 用户授权提交推送的超时修复；状态：verified。
- 2026-10-20 Swift `477104b6` 的 [run 39406444088](https://github.com/JobsKits/JobsSwiftBaseConfigDemo/actions/runs/39406444088) 在 Xcode 26.3 完整成功：验收时 64 个自有根 target（63 native、1 aggregate），批次 549.67 秒、图标生成器 5.58 秒，整个 Pod 步骤 9 分 16 秒；182 项验证器断言及 27 项 hosted UIKit / Timer 测试通过、零失败，主 App / 测试包编译与产物上传通过。最终产物已下载，大小 177,176,631 字节且 SHA256 匹配 GitHub digest；内外 ZIP 完整性通过，唯一主 App 为 `JobsSwiftBaseConfigDemo.app`，Bundle ID 为 `com.jobs.JobsSwiftBaseConfigDemo.JobsSwiftBaseConfigDemo`，同名可执行文件、arm64 / IOSSIMULATOR、被引用的 Debug dylib、`Assets.car` 和 `JobsMicroAppLab.bundle` 均核实。此前两次已结束失败是逐 Pod 编译达到 60 分钟时限，不能归因于当时尚未加入的微应用 Demo。状态：verified；范围仅为上述提交与运行。
- OC 新工程 CI 的自有 Pod 编译按 Debug / Release 各启动一次批量构建；2026-10-29 已审清单为 110 个根 target（107 个 native、3 个 aggregate），包含新增 JobsOCDeviceGuard，两个配置共 220 份成员证据。三个 aggregate 为 JobsAppIconRibbon、JobsGetWindow、JobsOCProtocols；原 109 个清单属于 2026-10-18 基线。默认逐 Pod 模式保留。批次记录真实进程、退出码及耗时，成员记录共享批次证据且耗时为 null；校验当前源码指纹、成员、配置、Scheme / workspace / command 绑定，失败、超时、进程状态未收集或源码变更均不得接受为成功。清单必须与已审 `baseline.expected_pods` 精确一致，不以动态数量自动接受新增模块。来源：批量门禁回归及下述完整 CI 的真实 manifest；状态：verified。
- OC 新工程 CI 显式启用 `--separate-test-builds`：每套先 `build-for-testing`，构建期限 1800 秒；成功后再 `test-without-building`，实际测试期限仍为 600 秒。两阶段保持同 scheme、配置、模拟器、输出目录及签名策略，准备记录含真实 PID，测试必须绑定最新成功准备；后续失败 / 超时不能被旧成功遮蔽，分离 / 默认模式缓存不混用。官方 `.xcresult`、Keychain 实际宿主权限、Snowflake 双配置和 10 组 harness 保留，回归总步骤期限为 120 分钟。安装步骤固定 CDN，并只追加当前进程 Git HTTP/1.1 配置、保留既有 `GIT_CONFIG_COUNT`，不改全局 Git。超时测试夹具保留 5 秒有界启动及真实就绪证据，生产进程组与截止时间实现未因夹具修复而改动。来源：本轮修复、双 Ruby 回归及完整 CI；状态：verified；更新：2026-10-29。
- 2026-10-29 OC 两分支精确验收：`main` 的 `e0ca6e6c86ecc0b6da41a82576f3116b8f3f3e6d` [run 40724681100](https://github.com/JobsKits/JobsOCBaseConfigDemo/actions/runs/40724681100) 完整成功，本轮未修改 main；`byPods` 的 `9b111c14af10bd6a567e94c526128c368468b002` [run 40799400287](https://github.com/JobsKits/JobsOCBaseConfigDemo/actions/runs/40799400287) 完整成功，验收时两远端分支均与上述 head 一致。新工程为 Xcode 26.3 / Simulator SDK 26.2 / iPhone 16 runtime 26.2，110 Pods 双配置、49 Pods 共 50 套 Stability 配置、50 份准备绑定、10 组 harness、Keychain 产物权限审计均通过；逐份重读 `.xcresult` summary 与实际 test tree，142 个测试方法全部通过、零失败零跳过，JobsOCDeviceGuard 为 7/7。主 App Debug / Release 实际退出 0，分别为 1337.24 / 1405.58 秒，全部记录源码指纹一致。旧工程为 Xcode / SDK 27.1，不把两边工具链混为一致。来源：GitHub 最终结论、真实记录及独立产物审计；状态：verified。
- 上述两分支最终 App 均已下载并核验 SHA256 与 GitHub digest、内外 ZIP、唯一 JobsOCBaseConfigDemo.app、同名可执行及 arm64 / IOSSIMULATOR。main artifact `12834141861` 为 100430467 字节、Bundle ID `com.JobsOCBaseConfigDemo`、SDK 27.1；byPods artifact `12872209999` 为 151507808 字节、Bundle ID `com.JobsOCBaseConfigDemo.byPods`、SDK 26.2，主程序及引用的 Debug dylib 均匹配。此次为模拟器构建与自动回归验收，未启动最终 App，不代表真机 IJK、全部人工功能或 Duo 姿态体验通过。只向 GitHub origin 推送本次 CI 修复，未推 Gitee 或父仓。状态：verified；更新：2026-10-29。
- OC 新工程对 ReactiveObjC 的适配只写入 Jobs 维护的 Podfile：保留继承的头搜索路径，加入上游 prepare 后的 `ReactiveObjC/extobjc`，并仅对 ReactiveObjC target 的 Debug / Release 设 `USE_HEADERMAP=NO`。不复制或修改第三方头，不私有化 RACExtra 的公共宏头，不扩大到其他 target；旧工程独立完整 CI 已通过，不因新工程批量依赖图的现象追加该开关。来源：2026-10-18 的隔离双配置完整 ReactiveObjC 编译、公共模块 / 头消费验证及上述 CI Pod 构建；状态：verified。实际 CI 中异常 header map 的具体产生原因尚未证实，不记录为已知 Xcode 缺陷或已证实的同名头冲突。
- 2026-10-18 分工程验收基线：Swift `6606ecb3` 的 [run 39087121259](https://github.com/JobsKits/JobsSwiftBaseConfigDemo/actions/runs/39087121259) 完整成功，27 项 hosted UIKit / Timer 测试零失败；OC 旧工程 `main` 的 `f88cc0041` [run 39101054898](https://github.com/JobsKits/JobsOCBaseConfigDemo/actions/runs/39101054898) 完整成功。两者最终 ZIP 均核实为对应主 App、预期 Bundle ID、真实可执行文件、arm64 / IOSSIMULATOR 平台、Debug 动态库及主资源。状态：verified；范围仅为上述提交和运行。
- 同日 OC 新工程 `byPods` 的 `523997452` [run 39101036560](https://github.com/JobsKits/JobsOCBaseConfigDemo/actions/runs/39101036560) 独立完整成功：109 个自有 Pod 的双配置批次及 218 份成员证据完整，49 组 XCTest 共 135 项执行全部通过、零失败零跳过，10 组 harness 全过，主 App 双配置成功；源码指纹一致，Keychain 实际宿主权限审计与三份静态审计通过。ReactiveObjC 前后配置 / 宏头 SHA 一致，真实编译响应文件无 header map / VFS 入口且保留原始头搜索路径。最终产物完整 SHA256 匹配 GitHub digest，内外 ZIP 校验通过，唯一主 App 为 `JobsOCBaseConfigDemo.app`、Bundle ID 为 `com.JobsOCBaseConfigDemo.byPods`，同名可执行文件、arm64 / IOSSIMULATOR、Debug 动态库及主资源均核实。状态：verified；不代表真机 IJK 或人工 App 功能验收。

- 2026-10-24 四工程的新 SDK 验收基线：范围为 `/Users/jobs/Documents/Github/JobsBaseConfig` 下文件头所列 OC 老工程、Swift UIKit、SwiftUI 与 Flutter，不包含独立目录的 OC 新工程。四条构建 / 回归 workflow 均明确选择 Xcode 27.1 / iOS 27.1 SDK，保留原最低系统版本；验收时四个 GitHub `main` 均与下列完整成功运行的 head SHA 一致。父仓 [d2dd577e329accdfdbab01594460a041dbf9cfa3](https://github.com/JobsKits/JobsBaseConfig/commit/d2dd577e329accdfdbab01594460a041dbf9cfa3) 已发布，远端四个 gitlink 与成功 SHA 一致，README 保留精确运行链接及未验收边界。状态：verified；这是精确提交基线，不覆盖并行任务尚未提交的工作区改动。
- 对应成功运行：OC `9b4d51561ed1d15304fdcc735857edaf6ab1dc17` 的 [run 40054135112](https://github.com/JobsKits/JobsOCBaseConfigDemo/actions/runs/40054135112) 完整主 App 构建、打包及上传成功；Swift `80e7ec2f14ad83fe7599f767e0a2d1d09d573fa7` 的 [run 40049391857](https://github.com/JobsKits/JobsSwiftBaseConfigDemo/actions/runs/40049391857) 覆盖 64 个自有 Pod、主 App / 测试包及 27 项 hosted 测试，零失败；SwiftUI `17c8bba89bb2a084eee23d51c37842abd281e5ec` 的 [run 40050717252](https://github.com/JobsKits/JobsSwiftUIBaseConfigDemo/actions/runs/40050717252) 覆盖 Debug / Release 完整 App；Flutter `76f061460d9ccb1a454685c140174305c779a204` 的 [run 40049224954](https://github.com/JobsKits/JobsFlutterBaseConfigDemo/actions/runs/40049224954) 覆盖明确清单内的 Dart 分析、21 项回归与默认入口的完整 iOS Simulator App，不代表教学示例全仓分析或全部测试均通过。OC 另有 [协议图 run 40049466303](https://github.com/JobsKits/JobsOCBaseConfigDemo/actions/runs/40049466303) 成功，其全部触发输入至上述 OC 提交保持不变；四仓已提交且启用的 workflow 共五份，均有对应成功记录。来源：本任务 GitHub 运行、远端分支与独立只读复核；状态：verified。
- OC 老工程对 SDK 27.1 的依赖兼容只在 Jobs 维护的 Podfile 中，将 `ZFPlayer` 与 `AFNetworking` 两个 target 的 `CLANG_ENABLE_MODULES` 设为 `NO`，保留公共 modulemap / `DEFINES_MODULE` 及消费者模块编译；原版第三方源码不修改。两个完整 framework 与启用模块的消费者编译链接均已验证，最终由上述完整 App workflow 复验通过；不把此开关扩大到其它依赖。Jobs 自有布局代码若经过返回父类的 DSL 后调用子类方法，应从原有强类型对象分开调用，保留执行次序；不能只检查新加的相邻调用，须追溯整条链的已有前缀。来源：本任务 Xcode 27.1 的真实编译失败、原版依赖探针及修复后的 CI；状态：verified。
- 上述四工程最终 App 产物均已真实下载：外层 SHA256 与 GitHub digest 一致，内外 ZIP 完整性通过，预期主 App 身份、可执行文件、arm64 Simulator 架构及 Mach-O / plist 中的 SDK 27.1 均已核验；SwiftUI 的 Debug / Release 分别验包，Flutter 另含 x86_64。OC 主包为 `com.JobsOCBaseConfigDemo`，不能混同 OC 新工程的 `.byPods` 包；Swift 为 `com.jobs.JobsSwiftBaseConfigDemo.JobsSwiftBaseConfigDemo`，SwiftUI 为 `com.jobs.jobsswiftuibaseconfigdemo`，Flutter 为 `com.example.jobsFlutterBaseConfigDemo`。来源：2026-10-24 对应成功运行的原始 artifacts、校验摘要与实际解包检查；状态：verified。
- Duo 验收边界：上述构建 / 自动回归不等于闭合、半折、展开与左右分屏的实际姿态交互均通过；本地 Duo 模拟器启动曾报 `Data Migration Failed`，完整原生姿态体验仍未验收。折痕保留区、铰链特效、相机双屏及 App Store 截图 / 上架不属于本轮基础动态布局基线。来源：本任务实际运行与交付范围；状态：verified（失败现象及验证边界）。

## 六十二、<span id="microapp-learning-demos">三工程微应用教学 Demo</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-19 根据 iOS 招聘要求明确提出，2026-10-21 根据截图修复布局；状态：confirmed（教学范围与交付约束）、verified（下述各轮明确列出的编译及交互范围）；创建：2026-10-19；更新：2026-10-21。适用范围为本笔记第一节的 OC 新工程、OC 老工程和 Swift UIKit 基础工程。
- 三侧各提供 5 个独立 VC，分别展示微应用 / 微程序容器、多账户 / 多会话、[**mPaaS**](https://help.aliyun.com/zh/product/49548.html) 本地平台适配、逻辑沙箱和 [**PWA**](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) 离线资源。界面必须有可操作能力；定义、演进、用法、接入步骤和真实限制直接写在相关代码注释中，简明扼要，不另建学习 `*.md`。本项目后续新增这类教学功能沿用三侧同轮覆盖和完整主工程可编译门禁。
- OC 新旧 Demo 均在各自工程根下的 `JobsOCBaseConfigDemo/业务逻辑/功能模块/Demo@MicroAppLearning/`，随附资源为该目录的 `Resource/JobsMicroLearning.bundle/`。Swift Demo 在工程根下的 `JobsSwiftBaseConfigDemo/主业务流程/VC/SubVC/Demo@微应用学习/`，资源为 `JobsSwiftBaseConfigDemo/Resources/JobsMicroAppLab.bundle/`。沿用原有主工程集成方式，OC 老工程不为教学示例新增 Pod 依赖。
- 教学边界：mPaaS 页是本地协议 / 适配练习，未接商业 SDK；“多开”演示同一宿主内账户和 Web 数据隔离，不克隆或运行其它 App；命名空间子目录是宿主逻辑隔离，不新增系统级沙箱。`file://` 加载的是 Native 离线包，不代表 [**Service Worker**](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) 已注册；资源经同源可信 HTTP(S) 部署后才能另行验证真实 SW / Cache 行为。
- 2026-10-21 布局修复：微应用草稿表单明确保留 12 点间距并在窄屏换行；微应用和 PWA 自有本地网页按正文自然高度撑开，由外层页面滚动，不能用固定卡片高度裁切按钮。远程 PWA 保留独立可滚动视口；Swift 自动高度显式选择启用，不影响双会话容器。OC 新旧离线安装目录与两侧 Web 缓存版本更新为 v2，避免升级后继续加载旧布局。Swift 打开 HTTPS 前复用 `jobsDismissKeyboard()` 收起 URL 键盘，防止回退后的计数按钮被遮挡。此前交互 / 主题成功未覆盖这两处布局问题，不能据此替代控件完整可见与实际点击验收。状态：verified。
- 2026-10-21 复验基线：三工程完整 Debug、arm64、iOS Simulator 构建均成功，日志为 `/tmp/jobs-micro-layout-swift-final-build.log`、`/tmp/jobs-micro-layout-oc-new-final-build.log`、`/tmp/jobs-micro-layout-oc-old-final-build.log`。iOS 27.0 的 375×667 点最大辅助字号和 402×874 点正常字号下，三侧微应用 / PWA 均通过真实明暗按钮切换、表单间距 / 完整可见、草稿保存 / 非法参数拒绝及离线连续计数；三侧 HTTPS 实际失败后恢复本地包并继续计数通过，Swift 同时验证键盘已收起。OC 新旧 Demo 源码 / 资源一致，三份 App 的学习资源与源码校验一致。此轮只验收本地构建与 UI，Codex 未执行 Git 提交、推送或触发 CI；不扩展为 Release / 签名真机或商业 SDK 验收。
- 2026-10-19 最终验证范围：三工程 Debug、arm64、iOS Simulator 的完整主工程构建均为 `BUILD SUCCEEDED`，本机证据分别为 `/tmp/jobs-micro-swift-verified.log`、`/tmp/jobs-micro-oc-new-verified.log`、`/tmp/jobs-micro-oc-old-verified.log`；15 个 Demo 页面均启动成功。三工程均通过 Bridge 允许 / 拒绝、沙箱读写 / 越界、多账户数据隔离、mPaaS 打开路由及 Native 离线包状态检测的实际交互测试。
- 六组微应用 / PWA 页面通过实际按钮切换主题与截图复验，已修正 Swift 按钮配置背景未跟随主题及 OC 网页主题问题。两套 PWA Web 资源均在 [**Chrome**](https://www.google.com/chrome/) localhost 完成“在线注册 SW → 停止 HTTP 服务 → 普通重载并继续交互”验证；此结果只证明 Web 资源的真实 SW 离线行为，不表示 `WKWebView` 的 `file://` 模式运行了 SW。Release 构建和签名真机运行仍未验证；结论仅适用于本轮已列环境、页面与操作，不外推为全平台或所有功能保证，也不把此前 CI 成功提交的结论套用到当前未提交改动。

## <span id="jobs-toc-heading-65" data-jobs-toc="v2">六十三、四工程挂载脚本的交互完整性 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-24 发现 OC 的 `pod install` 挂载脚本交互减少，明确要求覆盖 OC 新旧、Swift UIKit 与 SwiftUI 工程整改；状态：confirmed（范围与交互要求）；创建 / 更新：2026-10-24。四工程绝对路径见本笔记第一节。
- 维护安装辅助脚本时必须逐项保护既有功能和用户选择，不能因为 Hook 标记、自动识别目录、默认离线或后台调度而静默绕过确认、安装 / 升级选择及危险操作授权。终端保留真实键盘输入；无 TTY、输入结束及取消不得默认为授权。自动化只读 / 跳过应明确可选，辅助任务失败必须如实显示，保留原 CocoaPods 安装结果。其中缺失 `dot` 仍需二次确认的旧约定已由[[#^ios-report-dot|报告脚本自动补齐 dot]]替代（superseded）。
- **报告脚本自动补齐 `dot`**。用户于 2026-12-17 以 Swift UIKit 安装日志明确要求修改脚本，找不到 `dot` 就安装。状态 confirmed，创建及更新于 2026-12-17。适用于本节 Swift UIKit 与新旧 OC 的同源依赖报告。回车确认生成报告后，在线且 Homebrew 可用时自动补齐 Graphviz，已装未链接优先恢复链接，损坏时定向修复，以实际渲染 PNG 复检。可选升级仍单独确认，跳过升级不跳过补缺。离线只复用，纯净、只读、取消、无终端或跳过均不安装。 ^ios-report-dot
- 按各工程真实集成维护：Swift UIKit 的 Flutter / FVM、SPM 和 Unity 功能继续保留；SwiftUI 原无这些挂载，不凭目录或其它工程清单擅自新增。自动定位已知工程路径可以保留，不为恢复确认强迫重复拖入目录。
- <span id="ios-homebrew-maintenance-network">Homebrew 维护网络</span>：来源为用户于 2026-11-03 要求规避依赖报告中 `brew update` 的 GitHub SSL 超时，并明确覆盖 OC 新旧与 Swift；状态 confirmed（范围）、verified（实现与隔离验证）；创建 / 更新：2026-11-03。OC 新旧、Swift UIKit 的依赖报告及四工程的 CodeGraph 初始化共七个实际入口内嵌独立网络函数，不依赖工程外环境库；SwiftUI 原无依赖报告，不新增该钩子。确认维护后才预检：保留显式代理（包括空值）及完整 Git URL 对应的路径代理，否则短时探测动态系统代理，失败回原链路，全失败不执行维护。只向当前命令及子进程注入，不改全局；系统复杂旁路按本次来源检查，不将短预检当作所有下载成功保证。安装器单独检查真实首请求来源，安装后重新按实际 Brew 源选路；真实业务只运行一次并保留失败码。报告分别说明 Homebrew 维护失败与已有 `dot` 仍可生成 PNG，离线保护按实际模式显示维护边界。配套 README 与网络回归随各工程独立保存；该轮未执行真实安装、全局升级或 App 构建。
- 用户同日明确补充 SwiftUI 真机 Run 构建后须在工程根目录创建 `build/真机.ipa`。沿用本笔记第四十九节的签名和唯一产物规则，主 App 的 `Save Build IPA` 必须位于资源复制等阶段之后；这属于主 App 构建阶段，不冒充整个 Scheme 或 App 运行结束回调。隔离脚本与工程配置检查不能替代真实真机 Run 验收。
- <span id="ios-device-build-verification-20261127">三套原生 Demo 的设备 SDK 构建验收</span>。用户提供 `Debug-iphoneos` 出错截图并要求 OC 新旧与 Swift UIKit 三套工程均能编译。按各自 `.xcworkspace` 主 App Scheme 完整构建 `iphoneos` arm64，核对 target 成员、资源复制和签名状态。说明文档放工程报告目录，防止同名 `README.md` 被同步组复制进同一个 App Bundle。验收命令用独立 DerivedData，可显式传 `JOBS_SKIP_BUILD_IPA=YES` 保护工程已有 `build/`，日常构建继续执行已有快照规则。来源与确认日期 2026-11-27，路径见第一节，实际验收见各工程资产盘点。

## 六十四、<span id="device-guard-integration">三工程设备越狱风险检测</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-27 明确要求将设备越狱检测分别用 OC、Swift 封装并接入对应项目，OC 老项目直接集成主功能、不增加 Pod；状态：confirmed（需求与集成形态）；创建 / 更新：2026-10-27；适用范围为本笔记三仓映射。
- Swift 独立组件为 `JobsByPods/JobsSwiftDeviceGuard@Pods`；OC 新工程为 `JobsByPods/JobsOCDeviceGuard@Pods`；OC 老工程对应源码集中于 `JobsOCBaseConfigDemo/OCBaseConfig/JobsMixFunc/JobsOCDeviceGuard`。OC 两侧核心与 Demo 同语义维护。历史挂载口径“旧工程显式补实现文件的 Sources 成员和同步组清单”已于 2026-11-02 标为 `superseded`，以[现行目录与编译归属](#device-guard-project-layout)为准，不能恢复双重纳管。
- <span id="device-guard-project-layout">2026-11-02 OC 老工程目录与编译归属</span>：来源：用户截图明确指出三个带完整路径的顶层文件夹放错；状态：confirmed（目录要求）、verified（本轮工程模型核验）；创建 / 更新：2026-11-02；适用仓库为本笔记第一节的 OC 老工程。启动门禁、Demo 和核心源码分别沿 `JobsOCBaseConfigDemo/入口/JobsDeviceGuardLaunch`、`JobsOCBaseConfigDemo/业务逻辑/功能模块/Demo@JobsDeviceGuard`、`JobsOCBaseConfigDemo/OCBaseConfig/JobsMixFunc/JobsOCDeviceGuard` 既有目录展示，不在项目顶层再挂完整路径分组；磁盘文件和源码不移动。
  - 主工程根为 `PBXFileSystemSynchronizedRootGroup`，主 App target 没有 `fileSystemSynchronizedGroups`，当前 `membershipExceptions` 是逐文件加入编译的清单，不能当作排除表。保留相关 9 个 `.m` 路径，删除三个冗余 `PBXGroup` 子图及其显式文件引用、BuildFiles / Sources；两份 README 未列入清单，继续只展示而不加入资源。修改后通过 `showBuildSettings` 导出的 PIF 模型核对，相关源码各仅一个 Sources 成员，全部唯一源码路径集合不变，README 不在资源复制阶段；工程语法、引用及文件内容校验通过。本轮未完整构建或运行 App，不能沿用历史构建结论作为本轮验收。
- 历史口径（superseded，启动行为已由[当前启动接入](#device-guard-launch-gate)替代）：用户于 2026-10-27 要求 README 说明当时仅输出检测报告与 `shouldRestrict` 限制建议，Demo 仅展示判定，没有自动拦截启动、登录、支付、下单或网络请求；当时“Demo 限制其演示敏感动作”的描述不准确。组件无法接管 iOS 安装流程、`isJailbroken == false` 不等同设备安全这两项边界继续有效。

### 64.1、<span id="device-guard-launch-gate">当前启动接入与预留接口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-27 提供启动检测截图，明确要求 Pod 接入 OC / Swift 宿主代码并预留未来接口；状态：confirmed（启动接入需求与三端实现形态）；创建 / 更新：2026-10-27；适用范围为本笔记三仓映射。
- Swift 使用宿主 `JobsDeviceLaunchGate`，OC 两侧使用宿主 `JobsOCDeviceGuardLaunchGate`。`AppDelegate` 在后续显式业务初始化前同步只读检测并冻结进程级报告和判定；默认只在 `report.isJailbroken` 为真时返回启动成功并跳过后续业务初始化，各 Scene 直接创建独立原生全屏拦截根页面，不创建正常业务根页面、开屏或 Flutter 引擎。现有生命周期、恢复和异步回调沿用冻结判定；Swift 保留原 `FlutterAppDelegate` 继承。
- 宿主提供首次判定前的同步策略配置与拦截页工厂；冻结后不允许重配。页面工厂每个 Scene 返回新原生控制器，不能初始化业务。默认 `suspicious`、`indeterminate`、`unsupported` 继续启动，和保守的 `shouldRestrict` 建议分开，不构成设备安全证明。检测核心仍只负责报告，Demo 仍只展示单次判定，登录、支付、下单与逐请求门禁尚未逐项接入。
- 启动接入说明分别位于 Swift 主工程 `启动入口/JobsDeviceLaunchGate/README.md`、OC 主工程 `入口/JobsDeviceGuardLaunch/README.md`；更新根 README、组件 README 与框架说明时须同步区分核心能力、真实启动阻断和未接入的逐业务检查。OC 老工程继续直接编译主工程源码，不新增 Pod 依赖。
- 2026-10-27 验证基线：三端 arm64 模拟器宿主构建及正常 / 隔离测试阻断启动分支通过；Swift 启动门禁 6 项 XCTest、OC 新工程正常与阻断各 5 项均为 0 失败、0 跳过，OC 老工程真实 Scene 活动恢复与前后台保持拦截根已验。隔离注入未进入 Release 运行开关，越狱真机和反检测检出率未验收。

## 六十五、<span id="ios-test-visibility-and-purpose">四工程测试文件的展示与用途说明</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-02 结合 `JobsUIKitRegression.swift` 截图明确要求，并确认同时覆盖 OC 新旧、Swift UIKit、SwiftUI 四工程；状态：confirmed；创建 / 更新：2026-11-02；适用仓库沿用本笔记第一节对应的四个绝对路径。
- 自维护测试在 [**Xcode**](https://developer.apple.com/xcode/) 中集中放入独立的“自动化测试”分组，原生 Tests / UITests 和 `.github/tests` 按原有目录结构整齐显示，避免仅一份测试散落工程根目录、其余同类文件不可见。显示分组与编译归属、运行入口分别维护：保留既有测试 Target、CI 和脚本运行机制，不因展示而将命令行测试、fixture 或探针加入主 App，不移动磁盘文件。
- 测试源码必须在 `#import` / `import` 导入区之后用简短中文注释说明本文件作用、如何运行及适用边界；明确区分测试用例、测试替身（fixture）、运行探针和生产代码，不能只凭文件名让读者猜用途。修改范围限 Jobs 自维护或已明确接管源码，继续排除第三方、生成代码及所有权不明文件。
- 本轮测试脚本维护权补充（2026-11-02，用户明确 confirmed）：此前因历史作者为 `P6115667` 而排除的这批四工程回归脚本，用户明确回复“是，也由我维护，可以统一补注释”。确认范围限本轮已盘点的 CodeGraph 初始化／交互、Pod Install 离线保护交互、工程依赖报告交互测试和 SwiftUI IPA 留存回归（`ScriptsByDevTools/save_device_ipa_after_build.command/Tests/run_regression.rb`），按各工程实际存在的清单补齐导入后的用途、运行入口与边界注释；保留原作者记录与执行逻辑。不据此推断该历史作者的所有源码均由 Jobs 维护，也不推断真实姓名、邮箱身份或扩大其它第三方修改权限。

## 六十六、<span id="ios-crash-crawler">四工程各自独立的真机与模拟器自动巡检</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-03 要求用自动操作替代逐页点击查找崩溃并附零基础教程，随后明确纠正 `ScriptsByDevTools` 必须位于各个独立工程内部，覆盖 iOS OC 新旧代码及 Swift 侧；沿用先前已确认的 Swift UIKit、SwiftUI 范围，排除 Flutter。状态：confirmed（范围、位置与教程）、verified（工具验证）；创建 / 更新：2026-11-03；适用仓库为本笔记第一节的 OC 新、OC 老、Swift UIKit、SwiftUI 四个绝对路径。
- 完整覆盖要求（2026-11-04，用户明确 confirmed）：用户拒绝把“没走到的入口、登录流程、自定义手势可能漏测”当作交付结论，并再次限定 iOS OC 新旧、Swift UIKit、SwiftUI 全部纳入。巡检须建立明确页面／子页／模式／文档及登录 Demo、手势场景清单，分别记录实际执行与缺口，不能用随机点击步数、控件签名或少量短测代替全量覆盖。真机与模拟器分别支持、分别留验证证据；组件层与真实触摸分层，真实业务缺陷保留失败，不给测试另装假回调凑通过。不存在的服务端实现不能伪造为已登录；未接入源码／基类与真实可达页须有逐项来源账本。现行确定性工具与源码接入已落地，执行与通过范围以逐场景证据为准，不能把登记清单等同全量实跑。
- 每个工程自己的 `ScriptsByDevTools/【MacOS】🧪iOS自动巡检.command/` 都保存完整脚本、Runner、`Target.plist` 和 README；运行不依赖父仓或兄弟工程。默认只操作当前配置 App，按用户进一步明确要求同时支持 iPhone 真机与 iOS 模拟器，选择流程为平台 → 设备 → 强度，不提供跨项目选择。Xcode 在“自动化测试 → 脚本回归 → ScriptsByDevTools”显示完整包，仅加展示引用，不加入业务 Sources、Resources 或 Target 依赖。
- 当前身份配置为 OC 新 `com.JobsOCBaseConfigDemo.byPods`、OC 老 `com.JobsOCBaseConfigDemo`、Swift UIKit `com.jobs.JobsSwiftBaseConfigDemo.JobsSwiftBaseConfigDemo`、SwiftUI `com.jobs.jobsswiftuibaseconfigdemo`。OC 新旧桌面均显示 `OCDemo`，不同 Bundle ID 可同台模拟器共存；运行前按工程和配置核对。
- `Target.plist` 保存 `Name / Project / BundleID / HostProject / HostTarget`，可选 `DevelopmentTeam / RunnerBundleID` 作为高级覆盖。按主 App＋Bundle ID＋Debug 精确读取本工程团队，排除 Widget／扩展／测试 Target，唯一候选自动复用、多候选菜单，不要求手填 Team ID；变量配置必要时只读解析，不构建业务 App。空 RunnerBundleID 默认派生为 App Bundle ID＋`.JobsCrashCrawler`，真实自定义值保留；旧通用模板值已迁为自动，不会把业务 App 身份用于 Runner。
- 真机在菜单选择已有签名、允许 Xcode 自动准备，或打开已预填团队与 Runner 身份的临时 `RunnerSetup` 工程；普通菜单方向键／Tab 移动，回车／空格确认，并提供取消行。签名后台更新默认取消，选择授权后仅空格复核，不再手打 YES；不自动注册设备。原业务工程和原始 Runner 不为准备副本而改写。主 App 已成功真机运行可复用团队，但不证明独立 Runner 的签名资产已存在。已替代（superseded，2026-11-03）：原来空配置就询问 Team ID、固定通用 Runner 身份及本巡检的文字 YES 门禁。
- 同会话签名恢复（2026-11-03，用户真机失败日志 confirmed／隔离实现 verified）：已有签名尝试退出 `65`，当前 Runner 的明确 `error:` 同行包含缺描述文件及自动签名禁用，且无其它错误、无 `started`，才提供准备菜单。自动准备须重新空格授权；原生副本准备后核对团队与 Runner 身份仍匹配原计划。最多额外尝试一次，首个完整 `app/` 移入 `SigningAttempts/attempt-1/`，后一次写新 `app/`，每次保存 `退出状态.txt`；旧证据与准备失败总览均保留。取消写未完成与会话日志并返回 `130`，选择器故障失败退出。已开始测试、非签名错误、初始已允许自动签名或第二次失败均不重试。该用户日志确认团队识别及主 App 安装查询成功，但 Runner 尚未进入自动点击，不能称为业务 App 崩溃或真机巡检通过。手动点 Xcode 的 ■ 只是减少断点干扰的建议，脚本本身也会终止并重启 App。
- `Reports/` 保留本包总览及 `app/` 结果；真机仅精确查询当前 App，不读取其沙盒或整机系统日志。两种模式的准备、运行、停止和诊断均按各包教程执行；截图中旧进程仍需空回车取消后重开新脚本，新代码不会修改已在等待输入的旧进程。
- 免费签名安装名额（2026-11-03，后续用户真机日志 confirmed／诊断实现 verified）：Swift Runner 已编译、开发签名成功，但手机已有三个免费签名业务 App，安装触发 `MIInstallerErrorDomain`／`Code: 13` 的明确最大 App 数量限制；没有 `started`，该次报告也未记录最终退出状态，不能说巡检已完成。Apple 当前 Personal Team 每台设备最多安装三个此类 App，见[官方账户说明](https://developer.apple.com/help/account/basics/about-your-developer-account)。取得最终非零退出状态后，新诊断仅在同一错误块完整匹配安装域、错误码、名额限制原因且未开始测试时，汇总为未测试并保持失败；不额外构建、不进入签名恢复、不自动删除 App。手动腾位需保留待测 App，按 Bundle ID 确认不再需要的测试 App／旧 Runner；删除会清除对应本地数据，两个 OCDemo 不能只按桌面名称区分。有效已有 Runner 签名可继续复用，工程覆盖不等于免费手机能同时安装全部主 App 与 Runner。附件中无关的疑似凭据不进入记忆。
- 真机发现兼容 CoreDevice 新旧 JSON，过滤 physical／iOS／iPhone、连接／配对／开发者模式与 iOS 17+，新 OS 版本对象使用 stringValue；仅用本次 Runner 报告的 PID 取消，不枚举手机进程。两模式的准备、参数、预算、停止、报告和限制均写在各包教程，普通正文步骤已应用小黑点。
- 真机系统浮层语言（2026-11-03，用户现象 confirmed／公开配置核查 verified）：用户确认手机系统为简体中文，但巡检时看到 `Automation Running`／`Hold both volume buttons to stop`。相同提示由[Apple XCTest 真机自动化机制](https://appium.github.io/appium-xcuitest-driver/latest/troubleshooting/#known-problems)显示；未找到公开、受支持的浮层文案或语言配置，不能把改 Runner 的 developmentRegion、测试语言或主机 LANG 当作已验证汉化方案，也不能承诺浮层一定跟随系统。四包启动提示及教程已加中文解释“自动化正在运行；同时按住音量加和音量减键可停止”，只改自有说明，未修改 Apple 组件或手机语言。用户报告出现浮层，不等于已完成有效操作或整轮测试，真实业务结果仍按事件和最终状态核验。
- 模拟器启动诊断（2026-11-04，用户日志 confirmed／实现及实跑 verified）：当前 Xcode 27.2 已无旧 `Developer/Applications/Simulator.app`，按活动 simctl 所属 Xcode 解析官方 Device Hub，保留旧 Simulator 回退；Device Hub 仅打开管理界面、不传旧窗口参数，测试始终绑定选择的 UUID。OC 新旧原失败均在 Runner 无障碍／XCTest 初始化阶段，未出现 `started`，不能认定业务 App 崩溃；两个设备不同，不归因为同设备并发。准备阶段每 30 秒中文心跳，仅从框架 `Running tests...` 起算 180 秒无开始事件等待上限，停止本次主机测试进程树并保留失败证据；收到 `started` 后不继续施加该上限，不自动清空或重启设备。
- 巡检引擎修正（2026-11-04，verified）：发现阶段用一次公开 `app.snapshot()` 离线生成候选及界面树，避免逐控件请求；点击前仍验证实时语义、可点击性和敏感词，无法确认时跳过。根折叠分类作为原地准备状态，子页保存独立前置分类上下文，减少无意义冷启动。操作间检查预算，单次系统 API 等待不能被预算检查强行中断；巡检开始后的启动／快照等等待计入探索时间。正常退出和 tearDown 开头幂等保存摘要；`actions` 是进入执行的尝试数，完成条数另看非 launch 的 completed。缺摘要时只显示有效已完成事件数量，不能补造汇总或把失败改成成功。
- 前序探索验证基线（2026-11-04，verified）：脚本当时累计 116 组隔离检查、引擎 117 项实际 helper／快照 fixture、iPhoneOS 与 iPhoneSimulator 双 SDK 类型检查通过。三个用户原 iOS 27.2 模拟器分别完成 OC 新 1、OC 老 1、Swift UIKit 2 次有效操作，均有 started、completed、summary、XCTest 通过及最终退出 0；另在独立 iOS 26.5 中完成 OC 新 2、OC 老 1 次有效操作。原环境短测证据保存在对应包 `Reports/20261104-修复验证-iOS27.2/`。独立 26.5 的一次 Swift 启动被系统 backboardd respawn 同时杀掉主 App 与 Runner，原因未证明；另一台已移除的临时 27.2 曾发生系统 MobileCal 启动超时，不能当业务崩溃。未修改 Apple 组件。该前序短测当时未验收 SwiftUI、真机及全页面；当前范围见下列确定性清单与实跑记录。此前 Swift 真机只确认 Runner 编译签名成功、安装受免费名额限制，不能声称真机通过。种子不保证严格复现，状态数不等于页面覆盖率，短测通过不替代业务验收。
- 确定性清单实现（2026-11-04，verified）：四个独立包新增 `Coverage/routes.json`、`Flows.json`、`SourceAudit.json` 与原生 `CoverageTool.swift`。默认 `coverage` 逐项执行页面、子页、模式、文档、本地认证及手势／组件；快速／标准／压力是补充探索。真实父链导航、原回调／状态变化、组件与实际触摸分别记账；每项生成独立 XCTest 方法，失败不会被重跑覆盖，批次中断只继续从未开始的项。源码／清单哈希漂移、未就绪、缺步骤、失败、pending 或非零批次状态均阻止全量通过。当前两平台计划均完成冻结验证：OC 新各 743 项、OC 老各 608 项、Swift UIKit 模拟器 603／真机 604 项、SwiftUI 各 43 项；平台不适用项单列，不计通过。以上为声明计划数量，不能等同实际执行数量。
- 本轮工具与构建验证（2026-11-04，scoped-verified）：四主 App 的当前模拟器 Debug 产物均已完整构建成功；公共 Runner 通过 iPhoneOS／iPhoneSimulator SDK 检查与 95 项原方法隔离状态验证，原生清单工具 94 项 CLI fixture、诊断归属 33 项文件 fixture 通过。完整清单每场景开始／步骤／结束均有证据，结束及失败时严格核对 App 状态，不自动激活掩盖退出。模拟器诊断按 Bundle ID 与可确认的设备归属过滤，同名 OC App 不混收；不能确认的候选放 `CrashReports/归属未确认/`。XCTest 无 started 的初始化超时明确为未测试，不能算业务崩溃；原设备或数据不会自动重置。
- 本轮模拟器证据范围（2026-11-04，scoped-verified）：SwiftUI 曾实跑完整 40 项，后对失败项及新增 3 个浮球触摸逐项复测；普通／Release 布局与原 Drop 挂载已恢复，当前 Gauge 实际拖动通过、列表排序实际顺序不变仍失败，当前 43 项未整轮重新跑完。OC 老当前 17 项为 9 通过／8 业务 App 退出失败；新侧评论模式／文档／球体、原浮球 3 触摸及修正后的九点锁真实短轨迹与 25 步组件闭环分别有通过证据。新增九点锁夹具曾发生初始化递归，已修并实跑通过，不能当成原业务缺陷。Swift UIKit 在原模拟器 Runner 初始化超时的 18 项均未开始；换另一现有模拟器后 18 项为 4 通过／14 失败，真实九点锁四点创建、确认及正误验证已通过，其余适配与业务失败分开，14 项修正重测为 8 通过／6 失败；最后 Style1 入口条件适配后 2 项独立实测均通过。仍保留 4 项业务失败：注册原校验时序、clone 原回调缺失、delegate／rightAligned 富文本原弹窗未出现；当前 603 项未整轮实跑。各包 `Reports/` 保留原始及修正后独立轮次；不得合并不同冻结版本事件伪造全量通过。用户于本轮明确“暂时只验证模拟器”，真机支持保留，当前版本真机执行未验收。
- 已确认的业务诊断边界（2026-11-04，verified）：OC 新 Style2 原导航 `UINavigationItem.byTitle` 与原 Input3 `textField.byRequestParams` 路径有 SIGABRT／方法转发异常；OC 老 Input7 原 `block:value:` 的 `byRequestParams` 返回值 nil Block 调用触发 SIGSEGV／0x10，不能混写成新侧的 unrecognized selector。相关方法与任务前基线逐字相同，二进制 UUID／对象反汇编与 IPS 对应；旧侧 nil receiver 来源仅列原因候选。原业务代码保留失败，不为绿改生产处理。调试浮球的触摸前置使用明确 Debug 巡检条件调用原显示入口，不伪造摇动事件；运动传感器证据不能由触摸通过替代。
- Swift 最终业务观测（2026-11-04，scoped-verified）：注册输入已完整、密码相同、当前验证码有效、无提交中状态，但原最近校验读取验证码长度 3、当前长度 4、按钮禁用，符合原 `onInput` 先于 UIKit 改文本的时序；未额外触发 refresh 求绿。跑马灯原模板真实长按为 `gr:ended;handler:present` 且完成原后置，clone 为 `gr:ended;handler:missing`，原 block 未复制得到实触证据。两种富文本真实 glyph 点击后原弹窗未出现已确认，移除系统 GR 后依赖原系统 delegate 的链路为与初始基线一致的静态原因候选，未追踪 runtime delegate 故不声称唯一因果。根目录原 UITableView 拖放换序、两样式实际音量调节、调试浮球三触摸、国家回写等修正后的独立场景已通过；不能把这些通过事件并入旧冻结计划伪造全量通过。
- 已替代（superseded，2026-11-03）：最初“父仓统一脚本包、`Targets.plist` 三工程选择且排除 OC 新工程”的方案；实际父仓工具目录已移出交付，后续维护只更新四个工程内的独立包。

## 六十七、<span id="arkit-demo">三工程 ARKit 空间实验室</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-12 明确要求在 OC 新旧与 Swift 工程增加兄弟 Demo，通过实际操作和页面文字介绍苹果官方 [**ARKit**](https://developer.apple.com/documentation/arkit)。状态：需求 confirmed，模拟器范围 scoped-verified；适用仓库沿用第一节三工程绝对路径，未扩展 SwiftUI。
- OC 新旧落点为主工程 `业务逻辑/功能模块/Demo@ARKit/`，控制器 `JobsARKitDemoVC`，旧工程直接编译，不增 Pod；Swift UIKit 落点为 `主业务流程/VC/SubVC/Demo@ARKit/`，同名控制器。三端根列表可搜索 ARKit，模块 README 记录入口和边界，OC 新旧对应源码及十语资源保持一致。
- 教学管线为世界追踪、水平平面、射线查询与锚点放置，使用 SceneKit 方便 OC / Swift 对照；页面明确说明 SceneKit 维护状态与 RealityKit 的现代方向。初版默认本地机器人三维预览（此初始状态已被下述[操作指引纠正](#arkit-guided-workflow)替代），不自动申请相机；预览不代表真实空间追踪。提供模型切换、缩放、旋转、清空、重置，沿用全局主题并提供十语。禁用离线相机 orbit，避免与外层滚动竞争。
- 三工程 arm64 模拟器构建及实际模型操作、英文／藏文／德文切换已验证；修正了 SceneKit 默认 1 米近裁面导致近处模型不可见、Swift 按钮配置覆盖标题、OC Masonry 安全区整体目标导致冷启动崩溃。实体相机权限、真实平面检测与世界追踪未验，不能由模拟器结果替代。
- 已替代（superseded，2026-11-13）：初版 ARKit 页内独立语言按钮与 Demo 私有语言偏好。当前语言入口及应用范围以[全局语言和逐页整理](#native-global-language-ui-review)为准；上述初版切换验证不代表当前全局词库已经完整验收。
- <span id="arkit-guided-workflow">2026-11-13 操作指引纠正</span>：用户明确表示不理解实验室的操作方式，指出 UI 有误导，并要求更明确的页面指引；同时要求移除页内“外观”按钮。状态 confirmed；范围为 OC 新旧与 Swift UIKit，不扩展 SwiftUI。页面需明确区分无需相机的“预览练习”和使用相机的“真实AR”，默认空场景且未选择模型；首屏先呈现“选模型 → 添加／放置 → 旋转或缩放”和当前下一步，不能靠底部说明让用户猜。选择模型只决定下一次添加类型，必须配合“待放置”状态和明确的添加按钮；添加后指出当前操作的是最后放置的模型，没有模型时禁用调整。多模型预览应分开排列并自动取景，不能让后加物体被默认物体挡住。真实 AR 中央准星命中已检测水平面且追踪正常后才允许放置；扫描、权限、追踪限制及不支持状态分别给出可执行的下一步。页内“外观”行与私有外观覆盖已移除，继续消费宿主全局主题；指引沿用全局十语。
- 2026-11-14 指引限定验收（scoped-verified）：三端模拟器构建、空场景未选模型时禁用添加／调整、先选后添加、连续添加多个不同模型、只操作最后模型、清空／重置与不支持真实 AR 时切回预览均已实触通过。OC 新旧各 7 个模型和 Swift 6 个模型分列换行清晰可见；新增 32 个提示键在十语中完整，三份资源总计每语种 72 键，格式占位符与最终审校值逐条一致。中文、英文、法文、德文、藏文的定向截图覆盖不同工程与明暗主题，不能推成所有语言／设备组合都实际遍历。三份模块 README 已同步使用流程和本地链接。证据目录 `/Users/jobs/.codex/visualizations/2026/11/13/arkit-guided-flow/` 沿用任务起始日期；真实相机授权、平面检测、锚点稳定和硬件中断回调仍未验，授权请求代际保护及追踪回调运行态门禁属于源码核查。

## 六十八、<span id="native-global-language-ui-review">四工程全局语言与原生 Demo 逐页整理</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-12～13 明确纠正语言范围，并选择“所有原生 Demo 逐页检查并整理”；状态：confirmed（要求）／scoped-verified（下述实现与有限验收）；创建／更新：2026-11-13。适用仓库为第一节 OC 新旧、Swift UIKit、SwiftUI 四个绝对路径，排除 Flutter。
- 应用语言由整个 App 统一管理，语言切换只在全局设置中提供。ARKit、设备信息及其它 Demo 不再保留独立语言按钮或私有语言偏好；已打开页面、再次进入页面、登录注册组件与开屏资源都应消费当前全局语言。完整覆盖简体中文、繁体中文、藏文、英文、日文、法文、西班牙文、德文、俄文、韩文，保留项目原有 Tagalog；主题继续支持白天／黑夜／跟随系统。
- 用户指定使用本机已安装的 UI 美观 Skills 整理全部原生 Demo；遵循既有原生组件和每个 Demo 的演示用途，逐页检查排版、文字层级、明暗对比、触摸目标、长文案、动态字号和空态重载，不把只整理设置页或共用基类当作完整处理。第三方、生成代码及所有权不明源码继续排除，OC 老项目保持主工程集成，不新增 Pod 依赖。
- 翻译资源需要检查真实静态键、参数占位符、API 名称、数字和长段落完整性；机器生成的资源数量或格式校验通过不等同语义审校完成。页面登记表不等同实际执行记录，文档条目共用的阅读器与独立原生页面分别记账，模拟器验证不替代真实 AR 硬件。
- 2026-11-13 限定实现验收：四工程构建通过；Swift UIKit 255 个可达场景实跑看图，另 2 个当前未接入／未编译入口排除；OC 新独立 244 场景中 243 通过、1 个外源崩溃排除，OC 旧独立 244 场景中 242 通过、2 个外源崩溃排除；SwiftUI 32 场景在 iPhone／iPad、明暗下共 128 张基础截图另验。范围内自有待修功能失败为 0，最终增量只重测受影响页，不宣称最后一包重新全跑全部场景。
- 全局十语真实设置点击与冷启动已在 Swift UIKit、OC 新旧分别通过；主界面文案每语种分别为 2226／1659／1704 键，SwiftUI 为 221 键。自有教学 HTML 与原生壳接入全局语言并验证草稿／计数保留，API、代码、用户输入和原始文档保留原文。已有权限用途说明已补语种入包，不新增权限请求；系统弹窗不保证 App 内改语即时刷新。
- 完整证据在 `/Users/jobs/.codex/visualizations/2026/11/13/native-ios-review/review.json`，逐页截图和运行记录分别链接四工程归档。历史 JobsExcel／ZMJ 外源崩溃、空网格及标签重叠按原作者边界保留；真实 ARKit、BLE／传感器、Unity、桌面 Widget 与远端服务可用性未被模拟器到页验证替代，也未宣称所有语种、字号、设备组合穷举通过。
- 上述 UI 整理中“时钟在头部独立区域”的旧布局验证已被用户指出不符合原始拖动用途；该交互结论部分 superseded，当前必须遵循[全屏拖动纠正](#floating-time-fullscreen-drag)，其余语言和页面记录保留原验证范围。
- <span id="native-home-search-polish">2026-11-14 三工程首页搜索增量</span>（用户指出搜索框不美观，confirmed／scoped-verified）：OC 新旧与 Swift UIKit 保留原生搜索控件，移除重复自加外圈、实心取消背景和本搜索字段的 IQ 重复附件，取消使用自适应文字按钮及至少 44pt 触点；不改变全局键盘设置或第三方。无匹配时显示完整可点击空态，清空关键词后保留搜索模式、键盘和历史，并显示完整 Demo 列表；恢复状态不应误跳回历史页。两条空态文案已严格追加到三端 35 份既有主词库（含十语及原 Tagalog），打包后完整词典与源码逐项相等，其余原有词条及字节前缀保留。6 组中／德、明／暗搜索及真实时钟拖动流程、3 项最终空态／恢复／历史与主题定向测试通过，证据 `/Users/jobs/.codex/visualizations/2026/11/13/native-search-polish/review.json` 保留前后版本边界和 53 张实看截图。30 个时钟相关方法体与搜索前逐字一致，搜索整理不能限制时钟全屏拖动或为截图更改默认位置；Swift 默认位置与导航遮挡、原生输入 58.67pt 与 OC 44pt 的平台差异如实保留，不将本次竖屏定向验证扩写为全部设备／字号穷举。

- <span id="native-search-exclusive">2026-11-14 搜索独占页与临时悬浮抑制</span>：用户明确纠正搜索只在首页上方插入输入框的实现；状态 confirmed，范围沿用第一节 OC 新旧与 Swift UIKit 三工程。搜索必须是独占页面／模式，显示搜索框和取消；空关键词只显示历史或无历史占位，输入后只显示匹配结果或无结果占位，不露原首页列表、导航菜单与其它首页控件。时间、左下长按按钮、右下旋转计时按钮和 bug 调试浮层在整个搜索模式中临时隐藏，收键盘、前后台、主题／语言刷新或摇动手机都不能解除；从左向右唤出抽屉菜单的手势同时禁用。取消后恢复首页原滚动位置、展开状态、控件显隐及菜单手势原值，不强开用户本来隐藏的时间／bug，不改临时抑制为持久偏好，非搜索首页继续保持原全屏拖动及磁吸。此前[搜索整理验证](#native-home-search-polish)中搜索仍显示悬浮控件、无结果清空后恢复全部 Demo 列表的行为为本次明确替代（superseded）；新清空动作回到搜索历史／无历史占位，原验证记录保留其版本边界。
- <span id="native-search-component-unification">2026-11-14 搜索能力统一到现有 Searcher</span>：来源为用户在确认首页搜索与已有组件存在重复实现后明确授权；状态 confirmed／scoped-verified（需求及三工程限定实现验收）；适用第一节 OC 新旧与 Swift UIKit。功能取首页搜索与现有 `JobsOCSearcher`／`JobsSwiftSearcher` 的并集，原推荐词、提交与选择回调、历史持久化／去重／容量／删除／清空等能力全部保留，同时包含独占页、搜索结果、空态、清空回历史和取消恢复；复用结构沿用现有 Pod，不另保留首页独立搜索实现。先完善 OC 新工程和 Swift 的原 Searcher Pod，让首页及组件 Demo 实际共用；OC 新工程完成后将同一搜索能力同步到 OC 老工程原主工程组件，老工程不新增 Pod 依赖。通用输入、历史及结果区域呈现归组件，Demo 数据匹配、结果路由以及首页浮控／抽屉原状态协调归宿主；语言与主题继续由全局设置控制。
  - 实现基线（2026-11-14）：首页及 Searcher Demo 已复用原组件，OC 老工程同源集成到原主工程目录与 target，不增 Pod；原公开入口保留，输入／提交／取消、推荐、历史去重／容量／删除／清空、账号隔离及仅内存历史、结果注入及空态均由组件管理，旧输入条只作兼容消费。空历史和无结果整体须按内容区宽度居中，键盘展开／收起均保持水平居中；推荐词按实际本地化字体测量并换行排列，取消按钮保留完整长语言文字；主题与语言仍只由全局设置切换。
  - 验收边界：OC 实际组件行为测试 6／6、Swift 真实组件源码测试 8／8；三个 App 最终构建、定向页面链与实际 Device Hub Shake 补测、取消后的浮控／菜单恢复以及 Swift 非零首页滚动恢复通过。OC 最后只对任务手写代码提行，17 文件 token 序列与已测源码一致并重建通过；未把格式后版本声明为重跑 UI。35 份主词库完整字典与最终包逐项一致，41 份最终源码指纹及 5 个二进制校验通过。原始历史失败／锁屏中断及后续定向补测均保留在 `/Users/jobs/.codex/visualizations/2026/11/14/native-searcher-unification/review.json`；运行范围为 iPhone 17 Pro／iOS 26.5 模拟器，Swift 实际 Shake 为 App6 同源门禁证据，最终 App9 另有 3 项 UI 及非零滚动专项通过，不外推真机／iPad／全部语言设备组合。
- <span id="native-settings-section-gap">2026-11-14 设置组间距减半</span>：用户明确要求设置页每个 section 之间的留白为原来一半，状态 confirmed；范围同为 OC 新旧与 Swift UIKit。行高、组内间距、首组到顶部的留白与末组底部原规则保留；OC 非首组头部原 `JobsWidth(12)` 改 `JobsWidth(6)`，首组 `JobsWidth(16)` 不变；Swift 按原同源截图量得 35pt 合成组间距，目标 17.5pt，避免头尾重复减半或压缩组标题。具体运行验收以当次证据记录为准。
- 2026-11-14 独占搜索／设置限定验收（scoped-verified）：三 App 最终构建通过；iOS 27.2 本轮出现 CoreSimulator server died／无 screen surface，相关准备失败未算 App 失败或通过，改用独立 iPhone17Pro／iOS26.5 串行验收。OC 新旧两条独立完整搜索链均绿色，实际 Device Hub Shake、搜索中不复显、原隐藏偏好、取消还原位置／展开／手势通过；Swift 实际完整功能断言、四次 Shake 与独立短 smoke 通过，但完整 Runner 末尾诊断读取隐藏控件失败，记录保留而未改写为整条零失败。Swift 另发现返回搜索的控制器销毁调试 Toast，已在 Jobs 自有 DebugTools 增加内存临时门禁，实际验证搜索内不显示、退出后恢复；其临时专项 Runner 定位／短提示重读问题与直接 UI／原始录屏证据分开，不宣称专项全绿。三设置页 3 项测试零失败，实测 OC 新旧组间 6.432pt（原同宽缩放 12.864pt）、Swift 17.5pt；首组顶部留白保留，跨 27.2 before／26.5 after 的边界已标明。四条新搜索文案在 35 份主词库及打包完整字典逐项一致，保留十语与原 Tagalog。汇总证据为 `/Users/jobs/.codex/visualizations/2026/11/14/native-search-exclusive/review.json`，非全部语言／设备／字号或真机穷举；原核心拖动／磁吸／计时逻辑、用户持久偏好及第三方源码未改，公开临时门禁已同步就近文档和命中代码片段。

- <span id="search-result-highlighting-20261124">搜索结果关键词高亮</span>。来源为用户 2026-11-24 明确要求，状态 confirmed，创建／更新 2026-11-24。适用 JobsBaseConfig 下的 OC 老工程、Swift UIKit、SwiftUI、Flutter，以及与老工程共用搜索行为的 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`。输入关键词后，结果中可见文字的每处匹配随当前生效主题着色，白天黄底白字，黑夜灰底白字。当前实现和验证查各项目资产盘点。

- <span id="native-search-cancel-20261204">三工程搜索取消按钮</span>。用户于 2026-12-04 明确要求搜索区的「取消」按钮带可见背景色和圆角（confirmed）。适用 OC 新旧与 Swift UIKit，替代 2026-11-14 无底色外观约定。

## 六十九、<span id="swift-pod-stability-tests">OC／Swift Pod 随库 Stability 测试</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 2026-12-04 用户明确要求补齐 OC／Swift 工程缺少的 `:testspecs => ['Stability']`（confirmed）。Jobs 自维护运行时 Pod 应同时交付随库 XCTest、`test_spec 'Stability'` 和根 Pod 的依赖选项。OC 老工程内置源码沿用原生 XCTest 入口；构建脚本模块与第三方依赖按各自既有测试入口维护。条件集成的运行时包装层在启用该根 Pod 时一同选入其测试规格。
- 来源：用户于 2026-11-14 在对照 OC 新工程后明确要求“Swift 侧也要有 testspecs，去补齐”。状态：范围 confirmed／本地模拟器实现 scoped-verified；创建／更新：2026-11-14。适用项目为 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo`。
- 2026-11-14 基线：64 个源码 Pod 各自声明 `test_spec 'Stability'`，提供 128 项真实 XCTest；`Podfile.deps` 以 `:testspecs => ['Stability']` 选择根测试规格。`JobsNetworking` 和 `JobsSwiftRefresher` 的测试选项放在根 Pod 声明，原有功能子规格独立保留，不能把选项直接附在子规格上，否则解析为不存在的 `子规格/Stability`。没有运行时模块的 `JobsAppIconRibbon` 保留既有构建工具验证；主工程宿主测试与命令行回归保留。
- 2026-11-29 用户再次要求新加的同类本地 Pod 随库补齐 `Stability` 规格、用例及 `Podfile.deps` 选项（confirmed，范围为 Swift UIKit）。本轮生成并核对 69 个测试 target。进阶消息、头像历史、照片来源、语音播放和联系人索引的新增 19 项在 iOS 27.2 模拟器全部通过。SwiftUI 对同源码的进阶消息、照片来源及联系人索引同步 10 项并独立实跑通过。JobsIM 共享引用按现有声明重新解析并同步 podspec 校验值。条件集成的 `JobsRustOCR` 继续使用随 Rust 核心交付的测试入口。
- 测试源码选择 `Tests/**/*Tests.swift`，避开既有 DeviceGuard `Tests/main.swift` 命令行入口；测试规格覆盖自己的 `exclude_files`，生产根／子规格继续排除 Tests。测试使用 Debug、iOS 15.6、hostless XCTest，不改变生产 Pod 最低版本；内部状态及调试组件的 `@testable`／Debug 边界不能写成 Release 已验收。测试导入的其它 Jobs 模块在测试规格中显式声明依赖。
- Flutter 的本地 Pod 是占位声明，框架由主 App 的工具链阶段嵌入；独立测试不能据链接成功就假定运行时框架存在。`JobsSwiftTools`、`JobsSwiftAppTools`、`JobsBy3rdTools`、`JobsLocalNotification` 的测试规格仅为模拟器把 Flutter helper 动态提供的 `FRAMEWORK_SEARCH_PATHS` 继承进 `LD_RUNPATH_SEARCH_PATHS`；不硬编码用户目录、不改生产配置或生成的 Flutter Pod。须有当前机器健康的 SDK 缓存；此配置不证明测试产物可搬运或真机引擎打包／签名通过。
- 入口为 `ScriptsByPods/jobs_swift_pods_tests.rb/jobs_swift_pods_tests.rb`，同包 README 说明全量／定向／`--audit-only`；读取真实 target UUID，在独立输出目录生成临时 workspace／Scheme，分开构建和运行。官方 `.xcresult` 摘要与测试树须逐 Pod 非零通过、零失败／跳过／预期失败且源码指纹一致；仅安装审计、子集通过或源码变化期间的旧结果都不能充当最终全量验收。进程组超时与有界输出排空仅结束本次命令，不误杀其它构建。
- 本地限定验收：CocoaPods 实际生成 64 个独立 test target／Scheme，生产源码隔离及 139 个根 Pod 版本不变；Xcode 27.2、iOS 26.5 arm64 模拟器最终完整一轮 128／128、零失败零跳过且源码指纹一致。执行器另有 7 组、44 条隔离断言通过。证据 `/Users/jobs/.codex/visualizations/2026/11/14/swift-pod-tests/full-3/results.json`；前序 Flutter 加载失败和并行修改导致指纹未放行的独立轮次保留，不混合计数。CI 已在源码中接入 Pod 编译之后、主 App 测试之前，并保存独立证据 artifact；本轮未提交、推送或触发远端 CI，未验证真机。

## 七十、<span id="native-home-menu-and-recents">首页菜单视觉与四工程最近使用</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于2026-11-15明确满意 Flutter 首页右上下拉菜单的凹凸立体感，要求 OC 新旧与 Swift UIKit 向其学习，并修正菜单位置偏差；同轮明确最近使用须辐射 OC 新旧／Swift UIKit／SwiftUI。状态：需求 confirmed；创建：2026-11-15，更新：2026-11-16。适用仓库为第一节四个原生工程；SwiftUI不纳入本次UIKit菜单外观修复范围。
- 菜单以 Flutter 的紧凑圆角卡片、表面层次与柔阴影为视觉参考；弹层锚点取真实右上按钮并换算到承载层坐标，处理屏幕边缘、明暗主题和长语言文案。实际外观、坐标与适配验收依当次资产表和证据，不由参照要求推定已一致。
- 最近使用以稳定功能ID记录实际进入的目标，前插去重、最多30项、持久恢复并忽略已删除注册项；普通目录、搜索和最近重开共用记录，完整空态／重新加载及真实功能路由保留打开来源，沿用全局语言和主题。SwiftUI沿用现有共享观察模型与 `NavigationStack`，不为最近页另造全局设置或强套UIKit容器。先盘点及每次改App同步资产表继续归 [[30-工作流决策/工作流决策#app-asset-inventory-sync|既有工作流决策]]，不另立重复规则。
- 本次源码与OC限定状态（更新2026-11-16）：四工程最近使用源码均已落地；OC新旧最终arm64模拟器构建及AX增量构建均通过，两侧中文浅色三项菜单的阴影、圆角、右缘锚定和下方间距均已实看。新OC从菜单搜索、关键词结果进入真实沙箱示例，`cls:JobsMicroSandboxDemoVC` 单项偏好落盘已验；最近页重启恢复／返回来源仍未验，不外推其它主题／语言或真机。
- Swift UIKit隔离限定验证（2026-11-16）：artifact副本最终完整构建成功，正常Flutter与Sourcery阶段通过，并已安装启动到首页；原工作树6份pubspec／lock／生成metadata哈希未变，7项依赖重解仅发生在副本。四个本轮责任源码与原工作树当前哈希一致，副本并发CoreData差异不纳入当前验收。原workspace旧SDK／锁不匹配仍未改变，不能写成原工程直接构建成功；菜单／最近页因CUA未暴露导航及 `noWindowsAvailable` 未能展开，实际交互仍待验。
- SwiftUI限定验证：最终App根共享模型注入版Debug Simulator构建通过，真实模型隔离测试13项断言通过；新安装无记录空态／重新加载、普通入口打开 `Text/Label/Image` 后最近为1条、从最近重开并返回仍在最近且无重复均已实看。最终版本重装、终止冷启动后仍恢复该记录，返回与去重再次通过。搜索／速览实际打开、全部语言／主题画面与真机未在本批实看；源码接线和模型验证不代替这些交互验收。

## 七十一、<span id="native-coredata-demos">四原生工程的真实 [**Core Data**](https://developer.apple.com/documentation/coredata) Demo</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户在核查已有模型后明确要求 OC 新旧及 Swift“要接入，要使用”；需求 confirmed，创建／更新2026-11-16，适用仓库沿第一节四个原生工程绝对路径。模型须接入可达菜单与真实 SQLite CRUD，不把模型占位或自动打印日志计作已使用；默认新库为空，新增、编辑、删除、重载与清空确认沿用全局语言和主题，写操作立即保存、失败回滚并可重试。
- 架构映射：两 OC 使用既有 `CoreDataVC`、`User(name, age)` 模型和 AppDelegate 的 `NSPersistentCloudKitContainer`，实际适配层为 `JobsCoreDataUserStore`，保留默认 `JobsOCBaseConfigDemo.sqlite`；移除进入即自动增删 Alice／Bob 的副作用。Swift UIKit 为 `Demo@CoreData/JobsCoreDataDemoVC` 与 `JobsCoreDataUserStore`，原空模型补 `User(name, age)`，存储位于 Application Support 下 `JobsSwiftBaseConfigDemo/Users.sqlite`。SwiftUI 保留上一轮 `DemoNote` 模型与对应 Demo，不强改成三端 User 模型。
- 构建与存储限定验证：两 OC 完整及最终增量构建通过，真实生产 Store 的 SQLite 集成测试27项通过；Swift 真实 SQLite、跨容器及跨进程恢复测试通过。Swift UIKit 本轮490文件同源的隔离 Flutter 整包构建 exit 0，原 workspace 仍因既有 Flutter metadata 问题失败且未修，不能写成原 workspace 直接构建通过。
- 界面边界：两 OC 有限冷读回记录1已实看，但通知授权遮挡；Swift App 创建实际数据库、由真实 Store 写入记录1已验。业务页完整显示、按钮 CRUD／清空取消与确认、全局十语三主题切换仍待 Mac 解锁后实测，不能把存储测试或受遮挡截图扩写为完整 UI 通过。源码位置、图标来源与逐项证据继续查各工程 `项目相关报告/`，不在永久记忆重复流水账。

## 七十二、<span id="world-clock-skeleton-20261116">五端首页浮钟与世界时钟骨架</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户2026-11-16新增并确认；状态 confirmed；适用本笔记第一节OC两工程／Swift UIKit／SwiftUI及相邻Flutter工程；创建／更新2026-11-16。五端首页统一“功能实验室”，保留原生项目来源副标题、Flutter补来源。SwiftUI核查缺首页浮钟时补齐，不能把缺失作为永久差异。
- <span id="home-clock-action-20261213">跨端浮钟手势</span>。用户 2026-12-13 明确要求，状态 confirmed，创建／更新 2026-12-13。覆盖 `JobsBaseConfig` 下的 12 个子 Git 工程和同级 `JobsOCBaseConfigDemo@ByPods`，包括 OC 新旧工程。Demo 首页浮钟短按进入「世界时钟」次级页面，页面标题相对整页居中。原地长按直接关闭，沿用设置开关重新显示。已有的长按拖动吸边继续保留，拖动或取消不触发关闭和跳转。旧确认弹窗和仅能拖动的方案均已 superseded。各端实现及实测范围见对应资产盘点。
- <span id="duo-home-layout-20261222">iPhone Duo 首页适配</span>。用户于 2026-12-22 明确要求，状态 confirmed，创建／更新 2026-12-22。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 下各项目的 iOS 端和 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`。已有的旋转计时按钮默认跟随当前窗口右下安全区。左上浮钟默认露出导航栏和菜单。折展、旋转及窗口变化后重新定位，保留用户主动拖动和吸边手势。实际验证范围以各项目资产表为准。
- 时间按钮按真实字体／语言／DynamicType与安全区自适应并留内边距，短按push世界时钟、长按拖动并沿既有四边吸附；原短按提示和长按确认隐藏明确 superseded，显隐仍从设置恢复。先前全屏拖动、计时／布局／主题语言更新保持落点等约束继续有效。
- 世界页当前设备时区独立置顶，其余按同一瞬间有效UTC偏移各一知名代表（巴黎／纽约优先，含30／45分钟），显示城市、时区、UTC偏移、当地日期／星期／时分秒，使用系统规则处理DST，前台可见才每秒刷新，后台／离开停、返回立即校时。格式开关默认关即24小时，开为12小时，记住选择、立即刷新全部行并保留滚动；大写AM／PM，午夜12 AM、正午12 PM。格式仅世界页，首页仍24小时。
- 用户同日追加：四原生当前时区向Flutter学习，放在格式开关下方的独立强调色卡片，突出当前时间并保留城市、IANA、UTC偏移、日期和星期；秒更新不能重建整个列表或丢失滚动。原生开关左标题须反映当前制式：ON显示12小时制、OFF显示24小时制；旧固定“12小时制”标题在四原生范围内 superseded，Flutter固定标签不据此一并改动。
- 此需求归App骨架，不注册Demo项或写入Demo最近；OC新旧需求一致、只保留代码组织差异；Timer优先沿用JobsTimer机制，SwiftUI可用主工程生命周期适配，不因此新增Pods。各端资产先盘点润色需求再实施，源码／专项／构建／实际设备交互分开记录，当前结果查当次工程报告。

## 七十三、<span id="native-home-behavior-20261116">首页返回、侧栏与开屏浮钟</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户2026-11-16明确要求；状态 confirmed；创建／更新2026-11-16，适用第一节四原生工程及相邻Flutter视觉／开屏约束。四原生设置增加“返回首页时收缩分组”，缺值默认开，只从具体Demo返回时收缩；关闭则保留离开前展开和滚动，即使旧返回刷新开关开启也不能重置。手动单组／批量操作仍有效，设置／世界时钟等非Demo返回不冒充Demo返回。SwiftUI补现有分组的手动收缩，不由此创造原本没有的侧栏或开屏。
- 设置选项使用各App沙盒UserDefaults，iOS实际文件为`Library/Preferences/<bundleID>.plist`；新收缩键分别为OC两侧`com.BSports.JobsOCDemoListCollapseOnDemoReturn`、Swift `RootList.collapseOnDemoReturn`、SwiftUI `JobsSwiftUIBaseConfigDemo.collapseOnDemoReturn`。分组展开集合和浮钟坐标仍可能只在视图内存，不能泛称全部首页状态持久化；卸载App或清理模拟器会失去其沙盒。
- Swift左菜单必须由真实导航按钮连接真实drawer owner，避免可选祖先查找无声失效，OC入口同时回归。五端时间浮钟不覆盖开屏，已有开屏的宿主在呈现前抑制、真实移除及首页可交互后恢复，不用固定延时；搜索／覆盖页及前后台沿用可见性门禁，原全屏拖动和位置保持继续有效。UIKit首页Timer按owner实例隔离，暂停／移除不能干扰其它Scene；真实多Scene画面仍须单列验证。
- 共同首页视觉以Swift UIKit为参照：圆角卡片、组头和条目主副标题层级、留白与内部划线，OC新旧／SwiftUI／Flutter向其靠齐；保留各端既有功能和稳定ID。具体参数、代码入口、构建与实际交互以当批骨架盘点为准，不把同源模型或历史截图算作全部设备／主题验收。

## 七十四、<span id="demo-app-jump-and-widgets-20261123">四类基础工程的应用间跳转、首页图标与 Widget 命名</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源为用户 2026-11-23 的需求确认。范围覆盖 OC 新旧、Swift UIKit、SwiftUI 和 Flutter 的 iOS 工程，仓库位置见第一节及元数据。
- OC 新旧对外表现为同一类 App，共用 `jobsocdemo://launch`。Swift UIKit、SwiftUI、Flutter 分别登记 `jobsswiftdemo://launch`、`jobsswiftuidemo://launch`、`jobsflutterdemo://launch`。四类 Demo 列表按产品类型提供其余 App 的入口。同一设备同时装有两个 OC 版本时，由 iOS 决定该 Scheme 的接收者。
- 原生工程在「功能实验室」标题前显示本 App 的图标。SwiftUI 分组标识向 Swift UIKit 的「实用UI@Sys」及数量、展开状态对齐。SwiftUI 源码根目录和 `ScriptsByPods` 在 Xcode 根导航使用蓝色文件系统同步文件夹。
- Widget 区分 Swift UIKit 与 SwiftUI。UIKit 使用 `JobsSwiftWidgetExtension`、`JobsSwiftWidgetShared`，保留既有 Widget 身份和共享持久化。SwiftUI 使用 `JobsSwiftUIWidgetExtension`、`JobsSwiftUIWidgetShared`。实现与验收范围见各工程资产盘点。

## 七十五、<span id="swiftui-home-drawer-search-20261124">SwiftUI 首页、侧滑菜单与独立搜索</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源：用户 2026-11-24 确认，适用第一节的 SwiftUI 基础工程。参考 Swift UIKit 首页视觉，居中显示主、副标题，分组标题与展开内容同宽并共用卡片。
- 主入口集中在 Demo 列表。组件速览在列表内独立成组，设置、关于和最近使用从左侧菜单进入，搜索由首页进入独立页面。
- SwiftUI 侧滑菜单和搜索各由项目自管本地 Pod 承载。侧滑组件参照 Swift UIKit 的配置与手势，项目页面和 Demo 数据由宿主负责。当前实现与实测范围见 SwiftUI 工程的 App 骨架功能盘点。

## <span id="ios-demo-interaction-20261124">原生 Demo 分组与交互合同</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="oc-demo-list-top-spacing-20261127">OC 同类 Demo 列表首屏对齐</span>。用户于 2026-11-27 确认，适用 OC 新旧项目，状态 confirmed。以「正计时/倒计时」为基准复用无标题分组列表的布局：内容锚到实际导航栏底边，顶部只留一层统一间距。修改时扫描同类页面并核对随机数测试及打马赛克首行位置。带真实分区标题、搜索栏或专门布局的内容按实际结构验收。

- 用户于 2026-11-24 明确确认，适用仓库 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 与 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`。启用 Excel 冻结时，冻结区与滚动区始终共享边界；拖动到边缘仍保持整张表由相邻矩形构成。
- 公共导航主题菜单使用图标加短标题，返回项跟随 App 语言。首页抽屉顶部显示 App 图标和 `yyyy.MM.dd HH:mm:ss` 格式的安装时间，菜单图标使用蓝色。Rust OCR 仅识别进行中允许取消。
- 用户于 2026-11-24 明确要求 OC 新旧工程从功能实验室首页「数据库」分组直达各示例，取代原独立列表。四项入口及内部分组以 [[#ios-database-demo-groups-20261126|2026-11-26 确认的规则]]为准。图片转字符串 Demo 的导航主标题为「图片 <==> 字符串」，副标题为「加盐」，各算法详情按钮的主标题为「点击按钮」、副标题描述实际操作。字符串压缩与解压各有一页，通过 Jobs 封装的 JXCategoryView 标签切换，保留各自的滚动容器、输入、输出和操作按钮。

- 首页区组序号以当前可见顺序实时生成，拖动落定后刷新，持久化只保存区组标识与顺序。OC 新旧使用蓝色圆圈包围蓝色阿拉伯数字，Swift UIKit 于 2026-11-26 确认对齐这套编号样式。功能实验室标题使用锥形瓶。首页右上菜单每行有图标，访问子页时使用同样紧凑的菜单布局。猿题库网络 Demo 用九种 HTTP 方法列表进入独立页面，各请求通过命名方法封装，并展示真实接力和并发，加载状态复用 Jobs 封装。

- <span id="demo-search-preserves-home-20261129">首页搜索沿用分组序号与 Cell</span>。来源为用户 2026-11-29 Swift UIKit 实机巡检，状态 confirmed，适用 JobsBaseConfig 仓库族与 OC 新工程。筛选时同一个分组沿用当时首页序号，例如「编辑个人资料」单项命中仍属于第 14 组。结果 Cell 沿用首页的图标、标题与真实副标题。控制器类名可以参与检索，普通行只有标题时，命中行也只显示标题。搜索高亮按既有约定。

- <span id="demo-history-and-crash-list-20261129">搜索历史和崩溃日志入口</span>。来源为用户 2026-11-29 巡检，状态 confirmed，适用 JobsBaseConfig 仓库族已有对应入口。搜索历史行删除只显示图标并保留读屏名称，清空先确认，左「清空」右「取消」。侧边抽屉里的崩溃日志按实际记录逐次列出，点行进入该次详情。


- <span id="demo-message-editable-list-20261129">两种站内信与可编辑列表</span>。来源为用户 2026-11-29 巡检，状态 confirmed，适用 JobsBaseConfig 的各端 Demo。「消息」列出「一般站内信消息」与「进阶系统消息页面」，普通页保留原列表并收紧顶部，进阶用模态显示。UIKit 框架可分别配置 UITableViewCell 与 UICollectionViewCell，Swift Demo 工具栏隐藏布局切换。普通与进阶站内信复用独立的左滑和长按组件，两个能力分别可开关。左滑默认删除只显示垃圾桶并保留读屏名，允许覆盖整组操作，过多时横向滚动。长按提供删除与置顶／取消置顶。编辑多选用方框和绿色勾。删除面板左侧红底白字「删除」，右侧「取消」，两项都关闭面板。侧栏崩溃日志以连续列表展示三条预置测试记录和真实日志两个逻辑组，关闭长按并保留左滑。各组删空即隐藏，全部删空时隐藏工具栏，只显示一处通用空态。应用默认占位副标题适配昼夜主题，头像轮播停用无业务用途的全局空态。

- <span id="demo-linkage-appearance-20261129">首页联动两页的外观约定</span>。来源为用户 2026-11-29 实机巡检，状态 confirmed。「首页联动」第二条入口只显示标题。两个目的页保留现有联动框架及操作，按明暗主题区分文字、背景及选中状态，长文案通过换行、自适应高度或滚动完整呈现。语音消息与倍速播放的内容区从实际 GKNavigationBar 底边开始。

- <span id="demo-avatar-color-and-refresh-20261129">联系人取色、导航副标题与刷新布局</span>。来源为用户 2026-11-29 巡检，状态 confirmed，适用 JobsBaseConfig 和 JobsIM 的对应联系人入口。按完整用户名为联系人圆头像分配稳定背景，已有真实头像继续显示。基础工程修复后同步 JobsIM。长导航标题用副标题承载，按钮语法糖的序号显示为圈数字。刷新示例合并重复闭包入口，内容顺序为说明、可折叠的动画选择、独立的横向及竖向演示，同一个动画选项应用到所有方向。真实相册选择的视频返回后应显示在轮播中。

- 用户于 2026-11-24 补充确认，侧栏用户信息首组与导航栏之间保留间距，仅复制、刷新或展示的采集结果行不显示向右的导航箭头。Core Data 的存储说明放在同页可阅读文本中。首页组标题遇窄屏或较大系统字号时随内容换行，数量保持单行。用户于 2026-11-25 进一步确认，组头行高须按实际内容和宽度容纳换行后的标题与状态副标题，并保留卡片底部留白。验收同时核对折叠与展开状态，覆盖窄屏和辅助字号。 同日确认数据库组内 Core Data 入口图标与相邻条目保持同等体量，手势解锁的选中滑块要在日间清楚可辨。

- 用户于 2026-11-25 确认，短下拉列表 Demo 的面板高度贴合三项内容，内容区不滚动。JX 专项示例在首页分区内逐行直达。站内信详情用当前消息的标题，Masonry 长标题用共用 GK 导航扩展复用 UILabel 滚动引擎并保留完整文案。

- 2026-11-25 的逐项复核补齐了原生实现。SwiftUI 首页支持从组头拖动整组，落定时重算序号，按稳定分组标识保存顺序。OC 新旧与 Swift UIKit 的压缩示例用带 `JobsZlib1:` 标记的 DEFLATE 与 Base64，读取时兼容曾生成的归档。

- 2026-11-25 补齐两项已确认的原生 Demo 差异。Swift UIKit 和 SwiftUI 的数据库目录均接入真实 FMDB 与 Realm。UIKit 中 FMDB 通过独立动态框架绑定系统 SQLite，宿主内 WCDB 绑定随附 SQLCipher。重新生成 CocoaPods 时保持两侧符号隔离。三套 UIKit 的 YTK CONNECT Demo 以仅绑定本机回环且目标固定的临时代理建立公网回显隧道，接力沿用实际回显，公网传输由系统 TLS 验证。

- <span id="ios-database-demo-groups-20261126">UIKit 数据库 Demo 分组与 WCDB 回显</span>。用户于 2026-11-26 明确确认，适用 Swift UIKit 及 OC 新旧项目，状态 confirmed。功能实验室首页「数据库」组展开后直接显示各示例，原生组只放 Core Data，第三方组按 FMDB、Realm、WCDB 排列。2026-11-27 用户确认 ObjectBox 同归首页「数据库」组，适用 OC 新旧和 Swift UIKit，入口位于第三方组 WCDB 后。FMDB／Realm 的记录数量使用 App 生效主题。WCDB 导航主标题为「WCDB」，副标题为「腾讯微信二开：SQLite+SQLCipher」的当期语言，内容区沿用全局语言，打印台无外框且明暗主题同时更新背景与文字，成功插入时立即回显该条实际记录。点击数据库路径复制完整路径，并显示当前语言的复制成功提示。插入与查询按钮左右等宽排列，清空按钮在下排横跨两列，三个按钮的文字及背景跟随 App 主题。验证状态见各项目资产盘点。

- <span id="ios-demo-menu-and-theme-20261126">原生 Demo 首页菜单与 Swift UIKit 外观</span>。用户于 2026-11-26 明确确认。OC 新旧、Swift UIKit、SwiftUI 的首页右上角菜单在文字前显示图标，按压末行时反馈延伸到卡片底边。Swift UIKit 设置页导航栏至首行的距离减半，主题行分割线同组一致。Swift UIKit 原生页面遵循 App 生效主题，含二级导航按钮和列表内容区。数字标签在停止后显示「继续」并从停留值续播，三角菜单出发位置与按钮文案一致，直播留言发送文案保持单行。各项目源码和实测范围见资产盘点。

- <span id="ios-demo-ui-regression-20261126">搜索历史、导航与计时 Demo</span>。用户于 2026-11-26 明确确认，状态 confirmed，适用本节的 OC 新旧、Swift UIKit、SwiftUI 工程。搜索历史的单条删除固定在行右侧，红色垃圾桶排在文案前。首页左缘右滑打开抽屉，Demo 子页侧滑交给返回导航。仪表盘数值位于表针中心下方，约束动画逐项封装。PDF 空态点击后由原区域展示文档，外链示例提供 Apple 快捷入口和 URL 输入。正计时暂停后可从原值继续。验证码倒计时 Demo 支持页内临时编辑前后文案及整数起止秒，默认 7 到 0，进行中不可重复触发。源码、应用构建及运行验证分别记入项目盘点。

## <span id="ios-demo-tools-portable-20261124">Demo 联调工具随工程独立交付</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-24 在 WebSocket 联调中明确要求把工具放进具体工程，支持换机使用，并在缺 Dart 时先询问是否安装。状态 confirmed，创建与更新 2026-11-24。适用仓库为第一节中的 OC 新旧与 Swift UIKit。
- 各工程自己的 `tools/` 随独立克隆交付启动入口、实现与说明。启动器按自身位置定位同包文件，父仓 README 提供导航。复用现有可用 Dart，缺失时先询问，确认后才安装并复检。通用路径规则沿用 [[10-用户画像/长期偏好#portable-project-paths|脚本路径可迁移]]。具体实现及验证以各工程资产盘点为准。
- 用户于 2026-11-24 补充确认 WebSocket 联调须绑定运行终端。关闭终端即结束本轮服务，启动确认后由 macOS 上的新实例接管同端口归属可核实的本工具旧实例，待释放后从原端口启动。遇无法核验的占用时报告冲突。沿用 [[30-工作流决策/软件项目开发与交付规范#temporary-terminal-lifetime|终端生命周期与同项目再次启动]]。

## <span id="ios-websocket-fixed-endpoint-20261125">iOS WebSocket 双向通信 Demo 的固定地址</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-25 明确要求现有 iOS WebSocket 双向通信 Demo 在页面显示固定联调地址 `ws://192.168.1.15:8765`。状态 confirmed，适用 OC 新旧、Swift UIKit 和 Flutter iOS 的对应 Demo。页面以只读方式呈现并使用该地址，联调说明与源码同步。状态、消息和操作日志使用 App 生效主题。具体构建与真机验证以各仓资产盘点为准。

## <span id="rn-demo-swift-parity-postinstall-20261127">React Native、Vue 3／uni-app Demo 与 Swift UIKit 平行</span>

- 来源为用户于 2026-11-27 明确要求补齐 React Native Demo 和 `scripts.postinstall`，并于 2026-11-28 要求核对 GitHub workflow、执行编译回归、按同一要求补 Vue 3／uni-app Demo。状态 confirmed，创建于 2026-11-27，更新于 2026-11-28。适用 JobsBaseConfig 父仓内的 RN 和 uni-app 工程。
- UI、Demo 功能与交互以 Jobs Swift UIKit 当前源码和 App 骨架资产盘点为对照。共用能力由各工程内 npm workspaces 私有包管理，禁止发布。根 `package.json` 的 `scripts.postinstall` 在安装后核验本地包解析路径、入口和资源。
- 父仓为各项目维护 GitHub Actions。RN 回归覆盖 iOS 与 Android 原生构建，uni-app 回归覆盖 H5、微信小程序及原生 App 离线资源编译。资产盘点和逐路由对照记录已接入功能、平台差异和验证状态，区分本机构建、平台运行及托管运行证据。
- 2026-12-01 用户明确要求 uni-app 的 UI 尺度以已运行的 Swift UIKit 工程为基准，首页目录和具体 Demo 都纳入对照（confirmed，仅适用 uni-app 工程）。核对同一逻辑宽度下的导航、字号、控件及间距，以模拟器实际页面、Swift 源码和 H5 渲染为证据。当前调整及验证范围见 uni-app 工程的 `项目相关报告/uni-app App 骨架资产盘点.md`。
- 同日用户补充，uni-app 的 UI 验收要从正常入口实际点进各目的页并操作，侧滑菜单与子页都纳入验收（confirmed）。数据库组按 uni-app 的 H5、App 和小程序可用能力维护专属演示。旧 iOS 数据库入口仅保留链接和数据兼容。数据库能力与已验平台见 uni-app 路由对照和资产盘点。

### <span id="rn-workspaces-20261226">React Native 私有工作区组件治理</span>

- 用户于 2026-12-26 要求参照「分析 Android 公共组件化可行性」对 JobsBaseConfig 下的 RN 工程开展同类治理，需求 confirmed，创建及更新于同日。适用于 `JobsBaseConfig@JobsRNBaseConfigDemo`。现有实现沿用 `JobsByRNPackages` 和 `@jobs-rn/*` 私有工作区，由真实页面调用公开 TypeScript API。项目、组件目录及各包分别维护 AGENTS.md。同步包说明、接入示例、独立官网和汇总官网。逐包隔离编译后验证宿主，模拟器、真机及托管结果分开记在本仓资产盘点。
- 2026-12-26 用户要求 RN 多语言回归覆盖全部 Demo，包括 JobsRemoteKits 的内嵌练习。2026-12-27 补充要求在 Chrome、Android 模拟器与 iOS 模拟器分别逐页核查，并逐项检查主题切换能否全局统一。2026-12-28 用户进一步要求将 RN 官网两部手机预览分别与 iOS、Android 模拟器在相同语言、主题和页面状态下逐页对照图标、颜色与布局，包括 JobsRemoteKits。发现问题直接修复后重新回归。确认状态 confirmed，创建于 2026-12-26，更新于 2026-12-28。适用于 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsRNBaseConfigDemo`。验收覆盖各级路由、正文、交互状态及无障碍标签，逐页记录入口与验证边界。2026-12-27 用户对照 Swift UIKit 明确要求RN 首页浮钟叠在列表上方，不为浮钟下推首组。侧滑菜单的每个单元格标题保持单行。使用模拟器复核。

### <span id="uniapp-workspaces-20261226">uni-app 私有工作区组件治理</span>

- 用户于 2026-12-26 要求参照 Android 公共组件化治理 uni-app 工程，需求 confirmed，创建及更新同日。适用于 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsUniAppBaseConfigDemo`。本机实现沿用 `JobsByUniPackages` 与 `@jobs-uni/*`，由实际页面接入公开 API。项目与各包维护 AGENTS.md，包的 README、独立官网、接入示例和汇总目录同步。分开记录逐包隔离编译、三端资源构建、H5 交互、真机与托管验证，详见本仓资产盘点。

### <span id="web-js-vue-demo-20261128">原生 JavaScript 与 Vue 3 Web Demo</span>

- 用户于 2026-12-26 明确要求这两套 Web 工程参照 Android 公共组件化治理，需求 confirmed，创建及更新于同日。独立维护 JobsByWebPackages（@jobs-web）与 JobsByVuePackages（@jobs-vue）。公共能力在本仓封装后接入实际页面，项目、工作区目录和各包分别维护 `AGENTS.md`。包的 README、官网、依赖、用例和资产盘点随变更同步。逐包验证公开入口及接入示例后构建宿主，官网与应用独立导出。现有入口及本地验证范围见各工程根 README。

- 用户于 2026-11-28 在各语言独立 Demo 的任务中明确补充「JS/vue3 的Demo」，适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig`，需求状态 confirmed，创建及更新日期 2026-11-28。
- 工程形态为 `JobsBaseConfig@JobsJavaScriptBaseConfigDemo` 和 `JobsBaseConfig@JobsVue3BaseConfigDemo`。各自维护 npm workspaces、私有本地包与 `scripts.postinstall`，父仓 workflow 分别构建。以 Swift UIKit 资产目录为对照，浏览器交互和功能差异以各工程当前逐路由盘点为准。
- 2026-11-30 用户结合首页与数据库截图明确了原生 JavaScript Demo 的长期定位，状态 confirmed，适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsJavaScriptBaseConfigDemo`。首页导航与分组参考正在运行的 Swift UIKit Demo。用户明确要求点目录抽屉外的遮罩即可收起菜单，该次点按由遮罩接收。实验展示移动设备上的 JavaScript 能力和 JavaScript 与两端原生 SDK 的互调，数据库按 Web API 实现。仅在 Swift/iOS 原生存在或未实现的能力移出 JS 运行目录，保留源项目逐项对照与适用的旧链接。网页 iframe 通信与真实 iOS／Android 宿主桥接分别验收。
- 同日用户指出 JS 首页缺少 Swift UIKit 的三个悬浮控件，确认 JS 首页对齐蓝色浮钟、紫色首尾跳转按钮和橙色旋转计时。按 Swift 的实际行为处理短按、长按、拖动和吸边；开屏、抽屉、搜索和离开首页暂时隐藏。浮钟默认开启，显隐由设置保存。世界时钟属于 App 外壳，沿用 [[#world-clock-skeleton-20261116|世界时钟交互基线]]，不纳入 Demo 目录。验收以 JS 工程资产盘点为准。
- 2026-12-01 用户结合运行中的 Swift UIKit 设置页确认 JS Demo 的三项界面基线，状态 confirmed，适用上述原生 JavaScript 工程。JS 首页 Cell 使用按功能区分的图标。左侧抽屉包含用户信息、日志、最近使用、设置和关于，移除全量目录和目录分组。点关于后收起抽屉并显示短提示。独立设置页按 Swift 的分组与设置项对齐。浏览器日志能力和本轮具体交互以 JS 工程资产盘点为准。
- 2026-11-30 用户以 Vue 3 数据库截图明确确认 Web 端以 JavaScript 和浏览器能力为实现边界。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsVue3BaseConfigDemo`，状态 confirmed，创建及更新日期 2026-11-30。Swift UIKit 用于对照导航、界面及可移植交互。运行目录按当前 Web 技术和真实行为命名，数据库使用 Web API，旧 Web 数据和兼容链接可迁移。原生宿主、未接入和浏览器受限功能在逐路由资产盘点注明。
- 2026-11-30 用户明确要求两个工程从右键「从终端运行项目」启动时，服务就绪后自动打开本轮实际 URL。需求 confirmed，创建及更新日期 2026-11-30，适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsJavaScriptBaseConfigDemo` 和 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsVue3BaseConfigDemo`。双端菜单调用项目 `dev` 脚本，由 Vite `--open` 使用实际端口打开页面，终端保持服务运行。已安装 macOS 运行脚本与本机 PowerShell 隔离回归均核对端口切换、浏览器回调次数和 HTTP 响应，系统菜单实点状态见各工程资产盘点。

## <span id="native-android-java-kotlin-harmonyos-20261128">Android Java、Kotlin 与原生 HarmonyOS Demo</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-28 明确要求原生 Android 分 Java、Kotlin 两个完全独立的项目，原生 HarmonyOS 同样每种应用开发语言各有一套独立 Demo，对应 ArkTS 和仓颉。状态 confirmed，创建及更新 2026-11-28，适用仓库见本笔记属性。
- 两个 Android 工程各有应用包名、Gradle Wrapper、源码、本地模块及资源。HarmonyOS 的 ArkTS 与仓颉各有独立 Stage 工程、包名、源码、资源及本地包。ArkTS 使用本地 HAR，仓颉使用工程内 CJPM 包。两个鸿蒙工程均保留 OHPM `hooks.postInstall`。
- 用户于 2026-12-26 确认上述 Android Java 与 Kotlin 两仓均使用 `JobsByGradle` 管理自建公共组件。组件名须体现语言，Java 仓按 `JobsJavaUI`、Kotlin 仓按 `JobsKotlinUI` 的格式命名，其他功能同理，目录与官网同步。两端分别封装并由各自宿主调用同语言 API，仅明确演示跨语言调用的 Demo 例外。各项目建立项目级 `AGENTS.md`，按功能细分组件，每个组件有独立文档和官网，参照 Pod、Pub 官网标准。组件与接入后的整个项目均须实际构建验收。状态 confirmed，创建及更新 2026-12-26。
- 四个 Demo 沿用 Swift UIKit 资产清单和可复用能力本地管理口径。实际功能、编译、模拟器或真机验证和待适配范围分别以各工程资产盘点为准。
- 用户于 2026-11-28 要求两个原生 Android Demo 使用最新 SDK，并反馈 Android Studio 内置 JDK 25 与旧 Gradle Wrapper 的导入冲突。用户随后确认各 Demo 用 Android SDK Manager 固定当前最新正式 SDK。每个工程的 `gradle/android-sdk-packages.txt` 同时供 SDK Manager、Gradle 和 CI 使用，独立管理平台与 Build Tools。分别核验 Studio 自带 JVM、工程模型和 APK。环境脚本的最高正式 SDK 规则见 [[40-项目记忆/JobsConfigOS-环境安装管理#android-sdk-highest-stable-20261128|Android SDK 升级]]。

### <span id="harmonyos-local-packages-20261226">鸿蒙双工程的本地组件治理</span>

- 用户于 2026-12-26 明确要求参照 Android 公共组件化治理上述两个原生鸿蒙工程。两工程保持独立，公共 API 按语言实现并由宿主直接调用。项目与组件使用 AGENTS.md，各自维护 README、组件官网和目录。按组件、应用和设备分别验收。状态 confirmed，创建和更新于 2026-12-26，适用路径见本笔记属性。
- 现有 JobsByHarmonyPackages 分别通过 OHPM 的本地 HAR 和 CJPM 的本地静态包管理。JobsMobileDB 保留原生产品包与各宿主接入边界。ArkTS 使用 `zsh Scripts/build.zsh --verify-components`，仓颉使用 `node Scripts/verify-packages.mjs` 与 `--ohos` 逐包验证，再单独构建 HAP。缺少仓颉 SDK 时，安装检查或脚本调度验证不能作为组件与 HAP 编译证据。具体包数和实测以各仓资产盘点为准。

### <span id="harmonyos-demo-dynamic-sdk-20261202">原生鸿蒙 Demo 动态选用 SDK</span>

- 用户于 2026-12-02 明确要求上述 ArkTS 与仓颉两个工程动态用最新 SDK。状态 confirmed，创建及更新日期 2026-12-02。DevEco 编译和目标 API 跟随当前工具链，终端构建按清单选本机已装的最新完整套件，可以显式指定已校验套件。应用最低运行系统由各工程的兼容声明控制，仓颉组件另外按自身清单选版。SDK 同步、构建、签名预检及设备安装分别以工程资产盘点为准。

### <span id="harmonyos-cangjie-sdk-20261202">仓颉 Demo 构建环境补齐</span>

- 来源为用户于 2026-12-02 确认的构建要求。状态 `confirmed`，创建及更新日期 2026-12-02，适用于上述原生仓颉 Demo。从 Finder 右键进入的终端运行与直接调用 `Tools/build.zsh` 共用构建前检查。脚本优先复用已配置且可用的仓颉 SDK，缺失时尝试补齐与工程匹配的 SDK 和 `@ohos/cangjie-build-support`，复检就绪后继续本次构建。下载沿用 [[30-工作流决策/工作流决策#huawei-toolchain-mirror|华为工具链固定镜像]]。
- 2026-12-02 实机排查确认已安装的 macOS 右键入口转交工程构建脚本。SDL 镜像当日所列普通 DevEco Command Line Tools 缺少所需仓颉构建插件。真实 SDK 补齐、HAP 编译和设备运行仍待验证，后续证据以工程资产盘点为准。

## <span id="frontend-demo-dual-baseline-20261129">大前端 Demo 双基准与本地私有公共包</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源为用户于 2026-11-29 在 JobsBaseConfig 巡检中明确给出的长期目标。状态 confirmed，创建及更新日期 2026-11-29。适用于 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 的前端 Demo 工程族及同级的 OC 新工程 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`。
- 其他前端语言与技术的 Demo 按 OC 新工程和 Swift UIKit 两套现行基准对齐，并保持各自独立的 Demo 汇总工程。沿用前述各语言工程入口和逐项资产核验。既有 Swift 目录快照是可用对照，后续同时覆盖 OC 新工程的实际行为及当前增量。
- 可复用功能在各语言或前端技术的原生依赖生态内提取，由本地私有源码管理。继续沿用 CocoaPods、Flutter pub、npm workspaces、Gradle 和 HarmonyOS 的本地依赖方式。日常维护保持源码私有及发布关闭，包结构保留未来可分发的条件。将来需要对外发布时单独授权。公开 Git 仓中的源码可见性和包 registry 的发布开关分别管控。

- <span id="jobsbaseconfig-bridges">工程交互与官网勾选项</span>。用户于 2026-12-31 明确要求，状态 confirmed，创建及更新同日。适用于 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 的各端 Demo 及配对的 OC byPods。各工程演示 Unity、网页和 Flutter 交互，复用已完成的入口，Flutter 工程不再嵌入自身。父站在各项目卡片内用绿色打勾方框标出实际接入的 Bazel、Flutter 交互、Unity 演示、fastlane、项目级 AGENTS.md、已开展的单元测试和 .codegraph，iOS 项目另分别标出 CocoaPods／Podfile、SPM。按工程资产和验证记录核对，接入不等于真机或引擎实测。用户同日确认父站各分类分开列出 PC 端和手机端，组合文案用斜杠，如 `AI/AGENTS.md`，状态用括号，如「鸿蒙平板（待实测）」。卡片勾选项按构建、AI/测试、外源工具、iOS 工具分行，空类省略。父站去掉「对照两个端的实现」步骤、对应导航和「查看工程指南」按钮。同日明确勾选框按表格列对齐，父站首屏同时展示 PC/WindowsOS、PC/MacOS，iOS、Android、鸿蒙手机和 iPad、Android、鸿蒙平板。

- <span id="jobsbaseconfig-tablets">移动端平板支持</span>。2026-12-31 用户明确要求并确认适用平台，状态 confirmed，创建及更新同日。适用于 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 仓内移动端及同级 `JobsOCBaseConfigDemo@ByPods`。Apple 移动端支持 iPad，覆盖 OC `main`、`byPods`、Swift UIKit、SwiftUI 各自的靶场与自研组件。四套组件目录统一叫 `JobsModules`，SwiftUI 原 `JobsByPods` 迁入该目录，工程也支持 Bazel。Android Java 与 Kotlin、鸿蒙 ArkTS 与仓颉分别适配各自平台的平板。父仓官网 `.官网/index.html`、各移动工程官网与相关 README 同步维护。

## <span id="jobsbaseconfig-site-preferences">JobsBaseConfig 各级官网主题与语言</span>

- <span id="jobsbaseconfig-hero">首屏与顶栏</span>（2026-12-27 用户截图和补充要求，confirmed，创建与更新同日）。13 个工程官网的顶栏显示对应完整工程名，如 JobsOCBaseConfigDemo。首屏去掉缩略图轮播及上一张、播放、下一张控件，保留上方可操作手机和下方交互体验区。

- 用户于 2026-12-27 明确要求，状态 confirmed，2026-12-27 创建，2026-12-31 更新。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 父仓及所有子 Git 仓库的官网。参照 JobsIM，顶栏并排提供主题和语言切换，工程首页、组件目录、单组件子站及可单独打开的接入说明均须覆盖。2026-12-31 用户补充确认，旧组件官网也须补齐十种语言和跟随系统，范围含同级检出的 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods` 和 `/Users/jobs/Documents/GitHub/JobsProds` 中实际维护的组件副本。按官网专项与 GUI 规则核对三态主题、十种语言和跟随系统。同改模板和导出清单，复查双击本地页面、刷新恢复、窄屏与实际导出物。
- 用户于 2026-12-27 确认，状态 confirmed，创建及更新同日。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 的 12 个直属子仓及单独检出的 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods`，OC 的 main 与 byPods 分开维护，共 13 个工程官网。参照 Swift UIKit，使用 Three.js 在首屏和正文交互体验区各提供一台可独立操作的手机，按各自工程的实际运行界面和行为逐项对齐。顶部操作留在机内。两处设备均不展示机外「返回、首页、复位」按钮。早先保留预览图与轮播控制的要求已 superseded，见[首屏与顶栏](#jobsbaseconfig-hero)。圆角下拉框给箭头留足右侧间距。桌面交互区由中间设备决定三栏高度，左右内容溢出时各自滚动。OC 两个分支的上下手机都按本分支原生悬浮按钮还原（紫色「按」和橙色旋转秒数）。

## <span id="jobsbaseconfig-platform-readme-20261201">JobsBaseConfig 父仓项目目录按平台链接</span>

- 2026-12-28 用户确认（confirmed，创建及更新于当日）。`/Users/jobs/Documents/GitHub/JobsBaseConfig` 父仓及直属子仓的根 README 封面用仓内相对路径引用本地 GIF。父仓沿用同系列像素夜景，以 `JobsBaseConfig` 为标题，展示父仓管理 12 个直属子项目的关系。用户同日要求列车驶过时，对应的项目图标随车身位置依次响应。子仓标题取目录名 `@` 后的完整项目名。仅此范围内[[10-用户画像/长期偏好#project-readme-header|通用封面规则]]的 Picsum 随机图来源失效（superseded），头部顺序保留。用户同日认可 `JobsAndroidJavaBaseConfigDemo` 样稿并明确推广到所有直属子仓。子仓沿用像素夜景、列车、代码屏幕和咖啡杯的构图，按技术栈区分配色与图案。

- 用户于 2026-12-26 确认（confirmed，创建及更新 2026-12-26），`/Users/jobs/Documents/GitHub/JobsBaseConfig` 的父仓官网统一接入各子仓自己的工程官网。在 `.官网/index.html` 保留源码入口，按子仓维护工程官网链接。OC 同卡分别列出 `main` 和 `byPods`，组件目录不能替代工程首页。新增或改名子仓时同步核对父仓官网和子仓声明的公开地址。

- 2026-12-01 用户进一步确认：两站的父仓 README 项目表只保留项目名和本地目录／README 两列。GitHub 页面只包含本站内容，Gitee 页面只包含本站内容，由 Git 过滤器生成。对外用 OC 的 `main`、`byPods` 分支名。新增工程按真实运行平台交付自动巡检和 WebSocket 联调，并按证据记录目标与验证范围。

- 用户于 2026-12-01 明确要求维护 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 根 README 的直属子仓清单，显示名称取本地目录 `@` 后的项目名，链接使用 GitHub 或 Gitee 的实际仓库地址。状态 confirmed，创建及更新日期 2026-12-01。维护时核对父仓登记和实际子仓远端。Gitee 的 OC 仓库默认分支为 `byPods`，本父仓目录链接到 `main`。
- 2026-12-27 用户明确要求参照 OC 老工程，取代原先“仅保留本地 main、只用自定义动作”的约定（创建 2026-12-01，更新 2026-12-27，confirmed / 本机安装、GUI 映射与演练 verified）。`/Users/jobs/Documents/GitHub/JobsBaseConfig` 父仓在 `main` 开发，跟踪、拉取并推送 `GitHub/main`。本地 `Gitee@snapshot` 跟踪 `码云/main`，由 `.Scripts/ReadmeLinks.mjs/GiteeSnapshot.mjs` 管理，提供 `--install`、`--check`、`--sync`、`--uninstall`。新克隆单独安装。提交、合并、改写后的三个钩子只处理已提交的文件树，转换根 README 与目录并用同树的 OC 码云快照替换开发指针，内容不变则复用。与 [[#^oc-main-auto-snapshot|OC 老工程快照]] 不同，父仓两站有历史共祖。只沿码云既有发布历史单亲续接，保留上次 Source-Commit、Development-Commit、Gitee-Snapshot。pre-push 校验方向、快照内容和 OC 远端。Sourcetree 原生推送选码云时仅勾选 `Gitee@snapshot → main`，取消推送所有标签，不检出快照开发，不强推、不合并两边历史、不自动推送父仓或子仓。保留 [[SourceTree-脚本体系#universal-push-repair|修复 Git 无法 Push]] 作为备用入口，共用同一快照。用户此前自行发布的 `a6ac8ff` 来源是 `a5a017e`，此次直接复用。已核验真实 GUI 勾选、双端远程演练和隔离仓推送，未执行本次真实发布。 ^jobsbaseconfig-gitee-publish
- 2026-12-19 用户确认（confirmed）。`/Users/jobs/Documents/GitHub/JobsBaseConfig` 各子仓根 README 以 JobsOCBaseConfigDemo 和 JobsSwiftBaseConfigDemo 为样本，开头依次为标题、徽标、封面图和独占行 `[toc]`。各端介绍同一套项目能力，写清本端的入口、运行方法、主要模块和实际差异。每个子仓单列持续集成 [**GitHub Actions**](https://docs.github.com/actions) 章节，逐仓依据工作流说明触发条件、检查内容和产物。
- 2026-12-19 用户补充确认（confirmed）。父仓和直属子仓根 README 的徽标在同一行用空格分隔，交给阅读器按宽度换行，不插入 `<br>`。工程信息用 `- ` 无序列表逐项展开。正文不放资产盘点、目录结构、Git 历史与统计边界，独立报告仍在项目报告目录维护。SwiftUI 前言简述项目用途和上手示例，不写历史记录、盘点或验证批次。
- 父仓和子仓都遵循 [[30-工作流决策/工作流决策#十五、Markdown 动态目录过滤器|Markdown 动态目录过滤器]] 规则。用户再次明确覆盖 `/Users/jobs/Documents/GitHub` 中自维护且包含有效 `[toc]` 的 Markdown。工作区保留标签，Git 暂存时生成可折叠目录，检出时还原。父仓双站发布须保留各站链接并按该站正文更新目录。

## <span id="jobsasyncuikit-plan-20261203">JobsAsyncUIKit 三端规划</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源为用户于 2026-12-03 明确提出并在查阅 Texture 评估后授权执行。状态为首版开发需求已确认，创建及更新日期为 2026-12-03。覆盖本节仓库映射中的 OC 新工程、OC 老工程和 Swift UIKit 工程。
- 先评估 Texture（原 AsyncDisplayKit），经用户审阅后启动 JobsAsyncUIKit 开发。OC 新工程使用 Objective-C 本地 Pod，OC 老工程将同套 OC 能力集成到 App 主 Target。Swift UIKit 工程使用 Swift 本地 Pod。OC 接入 Masonry，Swift 接入 SnapKit。
- 三套 Demo 的 JobsAsyncUIKit 入口沿用各自 Texture 所属分组。进入后第一项展示 JobsAsyncUIKit 各控件的完整公开配置，第二项演示朋友圈式复杂信息流。
- 2026-12-04 用户将「控件全配置」明确为三端 UIKit 类型目录，每行独立单控件或控制器页面，包含 `UITableView`、`UIScrollView`、`UICollectionView`、`UINavigationController` 与 `UIViewController`（confirmed）。
- 2026-12-04 用户确认列表按真实目录逐级组织，代码和资源归入最小可独立运行的 Demo，可用页面名称作为中文目录。导航栏只保留通顺的功能标题。JobsAsyncUIKit 的两个 Demo 按「控件全配置」「朋友圈」归档，页面使用框架公开渲染和原生控件封装。规则已归入 Swift／OC Skills。
- 2026-12-04 用户确认「控件全配置」的每个 Section 可点按标题来收起或重新展开该组 Cell。适用于 OC 新、OC 老和 Swift UIKit 的目录（confirmed）。
- <span id="swift-texture-controls-20261205">Swift 朋友圈与控件目录验收</span>。2026-12-05 用户确认，Swift UIKit 的「朋友圈 (Texture)」媒体九宫格透明，间隙、空格和单视频周围透出帖子卡片底色。「控件全配置」收起时，Cell 不得在组标题附近停留或叠字。列表、集合等主滚动控件用满导航栏下方的可用屏幕，`UICollectionViewController` 必须显示可操作内容，`UICollectionView` 示例需有规整的列宽和间距（confirmed）。
- 2026-12-04 Swift UIKit 朋友圈交互依用户验收意见收口（confirmed）。折叠文本的「展开」同字号跟在省略号后，点赞用可撤销的空心／实心爱心和同排计数，评论点按唤出键盘编辑条，九宫格复用随包视频。头像逻辑与联系人索引共用 `JobsAvatarInitials`，昵称首个完整字符支持字母、汉字与 Emoji。Swift 与 OC 新工程采用本地 Pod，OC 老工程共用模块进入主 target，并记录 README。
- <span id="jobs-media-grid-20261204">三端九宫格与朋友圈浏览</span>。用户于 2026-12-04 确认在不同语言分别封装 UIKit 和 JobsAsyncUIKit 两套组件。Swift 与 OC 新工程各用本地 Pod，OC 老工程直接加入主 Target。三列最多九项，编辑用加号、系统相机／相册来源面板、长按换位和底部拖删，上一轮约定加号回到释放格位，现已由本条后续约定替代（superseded）。只读统一用黑底横向分页、空心／实心圆点、图片缩放、默认静音视频及上下拖退场。每套有独立示例。朋友圈媒体下方左侧显示 HH:mm，右侧省略号含点赞与评论，零赞省略数字，下拉及上拉复用既有刷新组件。
- 用户 2026-12-04 复验后确认，首页「基础功能与导航容器 → 九宫格」集中两个网格。编辑模式删除后同顺序动画补齐，添加格在尾部，长按编辑有反馈和轻晃，删除区有垃圾桶。长按阅览由组件承接，沿用 Jobs 已封装的手势。朋友圈透明省略号的操作条横排，正文在截断点后显示蓝色「显示／收起」，空正文不占位。
- 2026-12-04 用户确认，OC 新旧与 Swift UIKit 的两套九宫格和 JobsAsyncUIKit 朋友圈，预置的本地视频统一复用各宿主开屏模块的 `welcome_video.mp4`。这里指随 App 打包的开屏视频，与用户当前开屏内容设置无关。
- 2026-12-04 用户确认，朋友圈点赞／评论浮层点外部或上下滚动时关闭，已赞操作标题用「取消」，浮层更宽、更矮，动作图标缩小。九宫格两种模式的有效资源格长按均有触觉反馈，非编辑长按打开预览，编辑长按可继续拖动换位和删除。
- <span id="jobs-cross-platform-media-grid-20261204">跨端媒体九宫格与双示例</span>。2026-12-04 用户确认，`JobsBaseConfig` 内 SwiftUI 和其余基础工程均需可独立接入的媒体九宫格，分别提供「九宫格」和「朋友圈」的运行入口。九宫格承接媒体布局、编辑和预览，朋友圈持有正文、点赞与评论等页面状态。预置视频继续使用开屏视频。JobsIM 的移动端好友申请与确认采用相同交互规则，按对应工程资产盘点验收。
- <span id="ios-draft-media-source-sheet-20261204">iOS 图文草稿媒体来源面板</span>。用户于 2026-12-04 确认，以「图文草稿编辑」资源按钮原有底部面板为样式重新封装。拍摄前显示 📷，相册和独立的取消区沿用参考布局。「图文草稿编辑」自身也使用共享组件，朋友圈、九宫格、其他同类 Demo 和 JobsIM iOS 同步替换。OC 新与 Swift 使用本地 Pod，OC 老工程按主 Target 方式集成。媒体类型、权限和上层业务保持各入口自身语义。生效范围内的旧视觉由本条替代。
- 2026-12-05 用户确认该媒体来源面板的转场以 Swift 为准。点加号时，仅底部面板和安全区上滑，铺满屏幕的背景遮罩在原位淡入。关闭时面板下滑，遮罩原位淡出。OC 新旧工程共用这一交互（confirmed）。
- 同日 OC 朋友圈截图里的昵称、正文与背景同色，Emoji 和内联链接仍可见。原因是异步 Core Text 标签保存旧 Jobs 色板的具体颜色。OC 新旧宿主共用主题绑定，重新提交颜色并重画位图，覆盖朋友圈与控件目录内同类标签。回归按浅色→深色→浅色验证第 3 条昵称与正文的位图实际发生变化。
- 首版包含测试模块，围绕评估中已识别的 Texture 问题验证新实现。性能优势以同负载实测确认，各工程的实现与验收状态见其项目资产盘点。
- <span id="oc-xcode-synced-sources-20261204">OC 新工程同步目录的编译验收</span>。2026-12-04 用户抽查 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods` 真机 Debug，报告 `JobsOCThemeAwareDemoVC.h` 找不到。旧 Xcode 工程快照遗漏主题基类和九宫格新目录。重新读取工作区生成的快照已包含缺失的头和实现文件。真机 Debug 实际编译、链接及签名通过，重开工作区后在 Xcode 对同一台 iPhone 执行 Build 也显示成功。模拟器 App 与测试 Target 都已编译通过。以后遇到同步目录中新文件已在磁盘却报找不到，先比对原失败目标的 Xcode 构建快照及头文件映射，再按该目标复验。

## <span id="jobsby-pods-local-spm-20261207">OC 新工程与 Swift 工程的本地 Swift Package 入口</span>

- 用户于 2026-12-07 明确要求在 OC 新工程和 Swift UIKit 工程由真实 `pod install` 启动 `ScriptsByPods` 内的生成器。两套工程共用转换规则，各自从 `JobsByPods` 的自维护 Podspec 生成同目录的 `Package.swift`，工程根清单通过本地路径提供 `JobsAllPods` 汇总产品。单库和汇总两种入口都保留。状态 confirmed。范围为 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods` 和 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo`。
- 保留手写清单和第三方源码。转换无法表达的依赖、构建阶段和资源加载行为按项目生成清单记录，需要单独验收。检测到缺少构建依赖的包仅生成诊断清单，汇总包只引用当前可生成产品的模块。通过清单解析不等于通过完整构建或资源验收。
- 按用户后续要求以实际编译、链接及对应功能为验收口径。补齐第三方依赖时优先使用 CocoaPods 沙盒锁定版本，在独立、Git 忽略的生成目录内建立本地适配包。`pod install` 成功退出后用新锁文件再生成一次，兼顾首次安装和版本变化。未锁定或缺少真实平台切片的能力要明确披露。OC 的 IJK 保留显式真机配置，默认走支持模拟器的 AVPlayer。Swift 的 Flutter 使用对应构建配置的本地产物。
- 2026-12-08 限定验收通过。两套工程完整汇总产品均在 Xcode 27.2 的 arm64 iOS 模拟器配置成功编译并链接到独立 App。首装时的双阶段生成用隔离 CocoaPods 工程验证。Swift 验收使用相同锁定版本的临时 RxSwift 与 PromiseKit 源码镜像。IJK 和 Flutter Release 另有隔离真机编译及链接证据。完整产品 App 的实体设备运行不在此次已验证范围。
- 2026-12-08 用户指定两套工程在 `SPMSupport/README.md` 说明汇总入口、各生成目录的用途及如何重建缓存。生成器路径以各工程的 `Scripts/ScriptsByPods/` 为准（confirmed）。

- <span id="swift-jobsmodules-bazel">Swift UIKit 的三种入口</span>。2026-12-27 用户明确确认，状态 confirmed，创建与更新同日。当时上述目录约定仅在 Swift UIKit 更名为 `JobsModules`，OC 两仓后续按 [[#^oc-bazel-goal|2026-12-31 约定]] 跟进，保留 Pod 名、单模块 SwiftPM、根 `JobsAllPods`、原工作区与 Xcode 工程。自维护模块同时支持 CocoaPods、SwiftPM 和 Bazel。增量接入本机与 GitHub 工作流，覆盖 Podfile 安装前后脚本及宿主 Build Phases。用户同日要求用一个 Shell 脚本编排本地构建，日常说明优先提供工程根 `./build-ios.command`，保留分步命令便于排障。同步检查直接引用方和锁文件。其它模板自己的目录名保持不变。OCR 按 [[40-项目记忆/JobsProds-产品工程总览#jobsocr-ai-sync|双向维护约定]]。 2026-12-27 用户确认按重复编译、原生 Swift 目标与缓存、独立 Xcode 工程的顺序推进。完整宿主由 Bazel 调度 Xcode，一次构建核验自有模块，保留独立批编。原生验证 App 使用单独的 `JobsSwiftBazel.xcodeproj`，聚焦和全部原生模块两种视图共用文件。根 README 和官网同步维护 Mermaid 架构路线及 Bazel、CocoaPods、SPM 三枚支持徽标，明确完整宿主和原生子集的边界。

## <span id="jobsbaseconfig-macos-labs">JobsBaseConfig 的三个原生 MacOS 桌面靶场</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 来源为用户于 2026-12-31 明确选择三套技术栈并两次强调独立性，状态 confirmed，创建与更新同日。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 下的桌面 Demo。Swift + AppKit、SwiftUI、Objective-C + AppKit 各有完全独立的项目文件夹、Xcode 工程和 App 入口。每个工程独用自己的 `JobsModules`，从实测的桌面功能中提炼可复用组件。单独移走任一工程，仍应能够构建和运行。
- 三个工程分别维护模块源码和依赖声明。禁止合并成同一工程的三个 target，禁止共用模块目录、软链接或跨工程相对路径。此项不改变已有移动端工程的模块组织和 Git 子模块关系。
- 用户于 2026-12-31 进一步确认，状态 confirmed。依照[[30-工作流决策/软件项目开发与交付规范#jobsbaseconfig-scope|JobsBaseConfig 全目录例外]]，三个桌面工程均沿用 iOS Swift 工程布局。根目录并列放同名 Xcode 工程、同名源码目录、`JobsModules/` 和 `Scripts/`，宿主分为启动入口、业务逻辑和其他。父仓 `.官网/index.html` 将三个桌面工程归入 Apple，不单列同级 MacOS 分类。桌面工程不参与 iPad 适配。
- 用户于 2026-12-31 明确要求，状态 confirmed。三个桌面工程分别作为 JobsBaseConfig 的同级独立子模块。GitHub 使用 JobsKits 下的公开仓库，Gitee 使用 JobsGo 下的同名私有仓库。用户明确 Gitee 新建仓库只能选私有。两站同步各子仓的 main 和 About 简介、项目官网链接。每仓独立维护根目录 `AGENTS.md`、`Scripts/fastlane/`、工程官网和 `JobsModules` 组件官网，父站可分别直达。CocoaPods 沿用 iOS Swift、SwiftUI、Objective-C 的解耦方式，`Podfile` 负责平台、工程、目标及安装钩子，`Podfile.deps` 单独声明依赖组。保留原生工程和各自的组件源码。父仓本次仅本地登记。后续提交与推送按当次授权范围办理。
- 用户于 2026-12-31 纠正桌面工程入口，confirmed。传统构建参照 iOS Swift，只从原同名 `.xcworkspace` 进入。CocoaPods 直连主工程，保留组件级 SwiftPM，不再生成或维护额外的 `*Pods.xcodeproj` 与 `*Pods.xcworkspace`（先前派生宿主方案 superseded）。允许独立的 Bazel 构建模式，可按需生成 `*Bazel.xcodeproj`，其生成物不提交。

## <span id="jobsbaseconfig-project-codex-skills-20261207">JobsBaseConfig 子仓脚本与项目级 Codex Skills</span>

- <span id="jobsbaseconfig-fastlane">JobsBaseConfig 各子工程的 Fastlane</span>。用户于 2026-12-28 明确要求，创建和更新同日，状态 confirmed。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 的全部直属子工程。用户同日补充，独立的 `/Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods` 也一起维护。总菜单中 `OC` 与 `OCByPods` 分别对应主工程源码版与同级的本地 Pod 版，后者独立检出，不改子模块关系。各端接入 Fastlane，在同一功能目录集中配置、依赖清单、macOS 原生 Shell `.command` 和说明，避免工程根目录散落。用户同日明确要求，除 iOS 工程外，所有直属工程同时维护 WindowsOS 原生 Fastlane 脚本，双击 `.cmd` 启动同包 PowerShell `.ps1`。Windows 总入口只列非 iOS 工程，当前包括 Android Java、Android Kotlin、Flutter、React Native、JavaScript、Vue3、UniApp、鸿蒙 ArkTS 与仓颉。使用入口按工程组织，子仓 `Scripts/fastlane/` 可独立运行，父仓 `.Scripts/fastlane/` 先选工程再选任务。与 JobsGenesis 中独立 iOS 打包脚本的无 Fastlane 依赖约定分开。

- 来源为用户于 2026-12-07 的明确要求，状态 confirmed。适用 `/Users/jobs/Documents/GitHub/JobsBaseConfig` 的 12 个直属 Git 子仓。子仓工程级脚本仍在各自根目录 `Scripts/`。用户于 2026-12-22 确认，父仓原可见路径约定 superseded，该父仓使用 `.项目相关报告/`、`.Scripts/` 和 `.子Git配置.md`，突出各直属子工程。仅父仓使用 `.官网/` 的规则由[[30-工作流决策/软件项目开发与交付规范#hidden-website-20261227|GitHub 工作区官网目录]]替代（superseded）。项目级安装入口为 `Scripts/ScriptsByAI.command/ScriptsByAI.command`，可独立执行，并可由自维护 Podfile 在常规安装收尾调用。移动后同步引用、工程和工作流。
- 安装源为 [JobsSkills](https://github.com/JobsKits/JobsSkills) 默认分支。安装目标选 Codex，全体子仓启用 `jobs-github-actions`、`jobs-git-repository`、`jobs-markdown-docs`、`jobs-macos-shell`，各仓再依所用语言和平台选装，iOS CocoaPods 场景加入 `jobs-podspec`。分别验证 `npx` 和它实际启动的 `skills` CLI。项目级安装产物由各仓 Git 忽略。

- 2026-12-07 追加确认：本范围内仓库根目录禁止保留指向 `Scripts/` 的历史软链接。Xcode、Finder 及 CI 调用同步指向现行脚本。Android Java／Kotlin、HarmonyOS ArkTS／仓颉四个设备巡检入口统一使用原生 zsh `.command`，保留原 CLI 参数与产物格式。状态 confirmed。上述约束替代本节早期保留根目录兼容链接的做法。
- 2026-12-08 用户抽检后明确要求 OC 新工程也采用 `Scripts/ScriptsByPods/`。Android Java／Kotlin、HarmonyOS ArkTS／仓颉的 `【MacOS】🧪设备巡检.command/` 直接放在各自工程的 `Scripts/`，移除原承载巡检的 `tools`／`Tools` 层（confirmed）。

## <span id="swift-site-sync-20261226">Swift UIKit 官网按变更增量同步</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 2026-12-26 用户明确要求，状态 confirmed，创建／更新 2026-12-26。适用 /Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsSwiftBaseConfigDemo。用户于 2026-12-26 更正命名。项目与各组件均以各自目录的 AGENTS.md 直接承载 AI 规约。原入口与正文分设的约定已 superseded，迁移见 [[30-工作流决策/软件项目开发与交付规范#component-sites-20261226|组件规约]]。官网项目名使用完整的 JobsSwiftBaseConfigDemo。用户同日明确要求全名单行展示，窄屏自适应，不折行。交互体验嵌入正文，顶部 Three.js 手机也能独立完整操作，点菜单、分组、时钟或下级示例均在机内切换，不下滚、不另开页面。依赖关系以官网下独立目录的数据为唯一底稿，供人通过网页、AI 通过结构化数据读取。pod install 成功后自动创建或同步，避免根目录重复长报告。该仓 AGENTS.md 为跨工程推广基准。每次改项目代码，同轮依据 Git 差异及新增项定位对应官网内容，只更新受影响的说明、评分、图表、交互或截图并验证，不全量审查重写。官网放在该 Swift 子仓的 `.官网/`，由 Git 属性筛选发布范围，GitHub main 推送触发 Pages。此约定不授权以后自动提交或推送。

- 用户同日已明确要求将上述目录治理推广至 /Users/jobs/Documents/GitHub/JobsBaseConfig 下全部 12 个独立子工程和 /Users/jobs/Documents/GitHub/JobsOCBaseConfigDemo@ByPods，状态 confirmed，创建／更新 2026-12-26。各仓根 README.md 导航，AGENTS.md 按实际技术栈规定每次修改依据差异增量同步，工程官网与组件官网共存，专题盘点归 .项目相关报告/，依赖底稿统一在 `.官网/Dependencies/graph.json`。按实际依赖管理器的项目安装成功或构建入口离线更新，分清声明与解析，不虚构锁定关系。OC 的 main 与 byPods 保持不同集成边界和独立发布路径，合并同一 Pages 制品。推广不包含提交、推送、修改父仓指针或改变已发布分支的授权。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➔点我回到首页</a>
