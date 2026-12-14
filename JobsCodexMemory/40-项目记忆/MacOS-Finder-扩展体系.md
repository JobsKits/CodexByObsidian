---
type: project-memory
status: active
scope: macos-finder-extensions
repository: /Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension
created: 2026-09-13
updated: 2026-12-13
tags:
  - codex-memory
  - project
  - macos
  - finder-extension
---

# MacOS Finder 扩展体系

![Jobs出品，必属精品](https://picsum.photos/1500/400)

<!-- jobs-toc:start -->
<!-- jobs-toc:source {"v":2,"token":"[toc]"} -->
<details>
<summary>📚 目录（点击展开 / 收起）</summary>

- [🔥 前言](#jobs-toc-heading-1)
- [一、功能与工程边界](#jobs-toc-heading-2)
- [二、安装与文档约束](#jobs-toc-heading-3)
- [三、验证基线](#jobs-toc-heading-4)
- [四、IDE 打开入口与 Pod 合并](#ide-project-menu)
- [五、更新目标文件夹代码地图](#jobs-toc-heading-6)
- [六、Windows 平行工程](#jobs-toc-heading-7)
- [七、双端 Flutter SDK 版本管理](#flutter-version-manager)
- [八、Git 拉取与 Flutter 依赖提取子仓关联](#git-pull-dependency-submodules)
- [九、双端 Flutter 第三方依赖提取](#flutter-dependency-extractor)
- [十、十个扩展工程统一单仓管理](#single-repository)
- [十一、Windows 安装与卸载面板对齐](#windows-selection-panel)
- [十二、双端 Flutter 项目右键运行](#flutter-project-runner)
- [十三、桌面右键新建 iOS 模拟器](#ios-simulator-creator)
  - [13.1、沙盒桌面识别与实测验收](#ios-simulator-desktop-verification)
- [十四、双端 Flutter 打包右键入口](#flutter-packager)
- [十五、双端 Flutter 项目体检与自动化生产代码](#flutter-doctor-codegen)
- [十六、单文件运行授权右键入口](#single-file-run-authorization)
- [十七、双端桌面 Git 动态代理配置入口](#git-dynamic-proxy-menu)
- [十八、双端桌面右键新建 Android 模拟器](#android-simulator-creator)
- [十九、双端桌面右键新建鸿蒙模拟器](#harmony-simulator-creator)
- [二十、统一 Flutter 功能归集与清理入口](#flutter-tools-consolidation)
- [二十一、双端桌面 Android 模拟器检测与修复](#android-simulator-repair)
- [二十二、桌面与文件夹空白处切换隐藏文件显示](#hidden-files-toggle)
- [二十三、单个 IPA 文件免编译重签右键入口](#ipa-resigner)
- [二十四、iOS 工程辅助菜单与安装面板分组](#ios-tools-and-installer-groups)
- [二十五、双端桌面 Harmony 模拟器检测与修复](#harmony-simulator-repair)
- [二十六、双端 Git 文件夹提交回退右键菜单](#git-commit-rollback)
- [二十七、双端菜单图标与运行权限状态](#menu-icons-and-execution-state)
- [二十八、桌面固定顺序、动态隐藏动作与 IDE 打开约束](#desktop-order-ide-scope-maintenance)
- [二十九、Git 分组 Sourcetree 入口退役与历史](#git-sourcetree-opener)
- [三十、双端安装与卸载合为管理入口](#unified-feature-manager)
- [三十一、双端单文件终端查看与大文件确认](#file-content-viewer)
- [三十二、双端文件拆分与完整分卷合并](#file-volumes-context-menu)
- [三十三、macOS 背景菜单新建文件](#macos-file-create)
- [三十四、macOS 安装位置双路线](#macos-install-location-choice)
- [三十五、双端独立清理、停止安装与 App 管理授权](#dual-route-cleanup-cooperative-stop)
- [三十六、Flutter 私库优先的一键跨机迁移](#flutter-one-click-migration)
- [三十七、单文件指纹与精确执行位菜单](#file-fingerprint-and-execute-bits)
- [三十八、Finder 侧边栏真实文件夹菜单](#finder-sidebar-folder-menu)
- [三十九、双端同名脚本包的相对快捷入口](#script-package-launcher)
- [四十、Windows 11 ARM64 初轮固定快照回归](#windows11-native-20261115)

</details>
<!-- jobs-toc:end -->

---

## <span id="jobs-toc-heading-1" data-jobs-toc="v2">🔥 <font id=前言>前言</font></span><!-- jobs-toc:heading-end -->

> 记录 `MacOS@Extension` 中 Finder 右键功能的工程粒度、安装选择和文档表达约束。

- <span id="mermaid-export-sources-20261213">双端 Mermaid 导出入口</span>（2026-12-13，用户明确确认）。`JobsGenesis/JobsCommand@Others` 与 `JobsGenesis/OS@Extension` 同时维护 MacOS 和 WindowsOS 版本。右键 `.md` 文档直接读取选择，桌面空白处右键或直接运行脚本时必须询问数据源，接受输入或拖入 Markdown 文件、递归目录。所有交互入口都询问输出文件夹，支持输入或拖入，回车默认当前用户系统桌面。独立工具和菜单随包资源保持同一行为。

- <span id="os-extension-fzf-keyboard-cancel-20261202">系统右键终端选择器用按键取消</span>（2026-12-02，用户明确确认，适用整个 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。macOS 和 Windows 的 fzf 不提供「取消本轮」候选，按 `Esc` 或 `Ctrl+C` 取消，子层按 `←` 返回。保留真实的返回、刷新和跳过当前阶段，危险操作继续显式确认。后续维护同时查独立入口、聚合包和随包副本。实现及验证见项目 `项目相关报告/终端选择器资产盘点.md`。

- <span id="harmony-terminal-run-20261202">鸿蒙右键运行承接实际模拟器与业务 HAP</span>（2026-12-02，用户要求修复，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。DevEco 图形启动留在后台，终端在所选实例经 HDC 核验就绪后继续编译、安装和启动。CLT 自动端口可能在清单中显示为 `notset`，核对实例本地监听及 HDC 返回的实例名。真机保留签名要求，模拟器可安装本轮未签名调试 HAP。已用 `JobsBaseConfig@JobsHarmonyOSArkTSBaseConfigDemo` 完成构建、安装并验证 `EntryAbility` 前台状态。其它平台和安装验收范围见 `项目相关报告/大前端右键工具资产盘点.md`。
  - 同日 14:19:30，DevEco 快照超时并自行冷启动同一实例。右键入口于 14:19:33 将原启动进程的退出码 137 判为失败。官方日志于 14:21:42 记录开机完成，随后 HDC 回读同名实例。双端入口现在于原等待时限内核验实例身份及 HDC，恢复失败时保留原退出码及日志。隔离回归通过。MacOS 已部署本次等待逻辑并完成签名与登记核验，使用已安装脚本复用已恢复实例，接续到真实仓颉工程的 SDK 预检。Windows 实机和真实仓颉 HAP 待验。

- <span id="harmony-download-network-route-20261201">鸿蒙下载需要可切换网络链路</span>（2026-12-01，用户确认需求并授权实施，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。MacOS 右键运行获取鸿蒙工具包时，默认对同一 SDL 制品进行限量 Range 测速，比较当前链路和已有系统代理。支持显式覆盖，断流或持续低速后重选并仅在 ETag 一致时续传。官方系统镜像使用独立链路，代理仅传给对应命令。仓库下的独立与随包脚本已同步，已安装大前端工具更新了两份入口脚本并通过签名、登记与配置比对。各验证范围见 `项目相关报告/大前端右键工具资产盘点.md`。[[30-工作流决策/工作流决策#huawei-toolchain-mirror|华为工具与 SDK 固定镜像]] · [[40-项目记忆/Jobs-iOS-仓库族#六十、CocoaPods 公共源网络测试模块|iOS 依赖获取选路]]

- <span id="uniapp-run-h5-browser-20261201">uni-app 右键运行 H5 自动打开浏览器</span>（2026-12-01 用户明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。「从终端运行项目」启动 H5 后，等待开发服务就绪，由默认浏览器打开实际地址。端口冲突时使用本次监听地址，终端保留前台开发服务。双端实现与验证状态见 `项目相关报告/大前端右键工具资产盘点.md`。

- <span id="browser-run-terminal-notice-20261201">浏览器开发服务的终端温馨提示</span>（2026-12-01 用户明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。JavaScript、Vue 3 和 uni-app H5 从自定义右键菜单启动时，在终端启动开发服务前说明浏览器依赖此窗口内的服务、可最小化、关窗会停止、可用 `Ctrl+C` 主动结束。双端对应行为及验证见 `项目相关报告/大前端右键工具资产盘点.md`。

- <span id="android-gradle-refresh-feedback-20261128">Android 右键依赖刷新回车确认与终端反馈</span>（2026-11-28 用户明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。无自动升级任务和依赖锁时，直接回车按当前版本声明刷新，任意非空输入加回车、EOF 或 Ctrl+C 取消。macOS 与 WindowsOS 同步提供开始、等待用时、完成或失败说明，保留 Gradle 原始错误及退出码。两端验证和实际安装状态查项目 `项目相关报告/大前端右键工具资产盘点.md`。

- <span id="frontend-mobile-device-choice-20261128">大前端右键运行先选设备类型</span>（2026-11-28 用户确认，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。RN 在 macOS 先选 iOS 或 Android，随后选真机或模拟器。原生 Android 和鸿蒙按各自平台直接分流，Windows 的 RN 走 Android。模拟器列表包含现有未启动实例，末项为「新建模拟器…」，并将本轮选择交给实际运行命令。相关提示与菜单选项使用中文。实现与验收范围见项目资产盘点。

- <span id="context-menu-terminal-leaf-title-20261128">右键终端自述显示所点菜单名</span>（2026-11-28 用户明确修订，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。由自定义右键转交终端时，自述首行显示点选动作的可见菜单名，支持样式时使用红色粗体。按菜单当前语言与图标原样展示。验收范围见项目资产盘点。

- <span id="terminal-run-project-heading-20261130">从终端运行时先标明项目</span>（2026-11-30 用户明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension` 的双端项目运行入口）。终端自述开头醒目显示本次实际运行的项目，所有项目类型与独立、聚合入口同步。单个 Dart Demo 的项目名称来自所属工程。

- <span id="run-ios-simulator-confirmation-20261130">从运行菜单新建 iOS 模拟器的确认</span>（2026-11-30 用户明确要求，confirmed，2026-12-02 根据原生 Swift 工程截图确认同样适用于原生 iOS 工程右键工具）。MacOS RN 与原生 iOS 工程的新建模拟器流程中，fzf 列表去掉「取消本轮」，按 `Esc` 或 `Ctrl+C` 取消，子层按 `←` 返回。最终创建确认前在 fzf 上方以绿色显示已选机型和系统。Flutter 于 2026-12-13 改用[[#flutter-simulator-naming-20261213|命名后直接创建]]。实现与验证见项目资产盘点。

- <span id="native-ios-project-tools-20261130">原生 iOS 工程右键开发工具</span>（来源：用户于 2026-11-30 在当前任务明确要求，confirmed，创建／更新：2026-11-30，范围：`/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension`）。Swift、Objective-C、SwiftUI 的原生 iOS 工程目录提供 MacOS 专属菜单，含 Pod 安装、更新、当前项目构建产物清理、创建模拟器、终端运行及打包。运行时选择真机或模拟器，模拟器可复用或新建。打包默认选真机，无可用真机时走模拟器，须经健康体检的 fzf 明确选定具体设备。产物目录可手输或拖入，回车默认系统桌面。此条更新[原 iOS 菜单范围](#ios-tools-and-installer-groups)，实现及验证状态查项目 `项目相关报告/iOS开发辅助工具资产盘点.md`。

  - <span id="ios-main-app-schemes-20261202">运行菜单的主工程 App Scheme</span>（2026-12-02，用户根据 Swift UIKit 工程的实际右键选择框确认）。从终端运行 iOS 项目时，fzf 只提供主工程可运行的 iOS App Scheme，过滤 Pods、测试和扩展 Scheme。运行与打包共用筛选，原 Workspace 继续负责构建和依赖解析。
  - <span id="ios-pif-unlock-20261203">原生 iOS 项目菜单的 PIF 解锁</span>（用户明确要求，confirmed，创建 2026-12-03，更新 2026-12-04，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension/【MacOS】JobsIOSTools`）。在「iOS 开发辅助工具」中单独勾选 `ios-pif-unlock`。Terminal 显示当前用户与所选 Xcode 的唯一 GUI 构建服务及影响范围。最后直接按回车确认，输入任意字符（含空格）再回车、遇到 EOF 或按 `Ctrl+C` 取消。仅在确认且重新核对服务与父进程身份后，向该服务发送 `SIGTERM` 并核对退出。原有缓存、工程和独立命令行构建保留。恢复后在 Xcode 重试原操作，部署和验证状态见项目资产盘点。

- <span id="run-device-refresh-20261128">运行设备详情始终可刷新</span>（2026-11-28 用户明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub` 下自有的交互式运行设备选择脚本）。真机和模拟器详情列表在没有设备及已有设备时均提供「刷新设备」。每次重新发现设备并留在同一选择层。原有「新建模拟器…」放最后。工程规范见 `jobs-macos-shell#run-device-list-refresh`。

- <span id="context-menu-terminal-script-title-20261128">右键终端自述显示实际脚本名</span>（2026-11-28 用户明确要求，已被 [[#context-menu-terminal-leaf-title-20261128|所点菜单名规则]] 替代，superseded，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。自定义右键动作转交终端执行业务脚本时，自述开头醒目显示实际脚本文件名和扩展名。支持样式的终端使用红色粗体，重定向等纯文本场景保留文件名。转交使用临时脚本时，显示它实际承载的业务脚本名。实现、分发和验证边界见项目资产盘点。

- <span id="frontend-context-tools-20261128">双端大前端工程右键工具</span>（2026-11-28 用户明确要求，需求 confirmed。适用 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`）。按 Flutter 右键工具的组织方式，为 RN、Android、鸿蒙、Web 和 uni-app 提供各自一级子菜单，仅在右键单个对应工程目录时出现。涵盖环境和依赖准备、运行、打包、依赖提取／导入／升级、自动化与清理。MacOS 和 WindowsOS 都纳入维护，RN 的本地 iOS 路线由 MacOS 承担。后端工具另行安排。同日用户用安装／卸载面板截图明确分组粒度。RN、Android、鸿蒙、Web、uni-app 在管理面板各为一个一级组，组下直接列出运行、环境、打包、依赖、自动化、体检和清理等实际可勾选子项。选择、状态、安装、卸载和右键显示均按具体子项。当前实现和已验范围统一见项目 `项目相关报告/大前端右键工具资产盘点.md`。

- <span id="context-menu-shortcut-target-20261124">双端右键解析替身与快捷方式</span>（用户于 2026-11-24 明确要求，需求 confirmed。适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。对 macOS Finder 替身及 Windows 文件系统快捷方式使用 Jobs 自定义菜单时，按背后的真实文件或文件夹筛选和执行动作。实现覆盖、部署与验证见项目 `项目相关报告/右键真实目标资产盘点.md`。

- <span id="time-capsule-context-menu-20261121">时间胶囊共享目录中的自定义右键</span>（用户于 2026-11-21 明确要求，需求 confirmed、实机菜单 scoped-verified）：在 Finder 进入已挂载的时间胶囊共享目录后，背景和所选项应提供适用的 Jobs 菜单。联合扩展默认按可浏览的网络卷登记，监听挂载、推出和改名，聚合模块不覆盖主扩展的登记。实际安装、实机交互及验证范围查 `OS@Extension/项目相关报告/右键菜单顺序资产盘点.md`。

**现行 Git 归属（2026-10-20）：** 十个工程统一由本仓直接跟踪，详见[单仓管理](#single-repository)。第四、七、八节关于独立子仓、远端、gitlink 和缺失下载补齐的历史状态已被该决策替代（`superseded`）；工程独立安装单元及产品行为继续有效。

## <span id="jobs-toc-heading-2" data-jobs-toc="v2">一、功能与工程边界 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- <span id="platform-feature-directory-prefixes-20261122">双端一级功能目录前缀</span>（来源：用户 2026-11-22 明确要求，需求 confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）：`MacOS@Extension` 的独立功能目录统一采用 `【MacOS】Jobs*`，`WindowsOS@Extension` 统一采用 `【WindowsOS】Jobs*`。目录改名时同一任务更新总管理面板从功能到源码目录的寻址、两端启动链、构建及测试引用和文档。功能标识、产品名、已安装路径和设置键沿用各自原协议。旧无前缀路径仅作为迁移前或历史证据，当前路径及验证见扩展总说明和管理面板资产盘点。

- <span id="clean-wait-for-xcode-and-cache-focus-20261120">磁盘清理等 Xcode 退出与缓存全选焦点</span>（来源用户 2026-11-19 日志及明确要求，需求 confirmed，2026-11-25 更新）：macOS 终端 `clean` 在扫描和执行前检查 Xcode／xcodebuild。2026-11-24 用户在核对后台 xcodebuild 后明确改为先列出进程路径和 PID，回车主动结束已确认的本用户进程并复查，任意字符加回车跳过 Xcode 清理，EOF／Ctrl+C 中止。再次发现进程需重新询问。此前 Finder 同样在扫描前检查的规则已 superseded，见[[#finder-live-derived-data-20261125|Finder 运行中清理 DerivedData]]。终端与双端右键的用户缓存默认焦点均为首行“全选”，第二行保留跳过，仍需检查并确认实际删除范围。先前默认聚焦“跳过”已失效。源码、隔离验证、成品及安装状态见 JobsGenesis 根的 `项目相关报告/磁盘空间信息资产盘点.md`。

- <span id="finder-live-derived-data-20261125">Finder 运行中清理 DerivedData</span>（用户 2026-11-25 明确要求，confirmed；限定 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension`）：Finder 右键磁盘清理允许在 Xcode 和 iOS 模拟器保持打开时清理已确认的 DerivedData，沿用目录身份和内容清单复核。进程检查只在最终选中其他组时触发，跳过其他组仍可处理已选 DerivedData。终端 `clean` 与 Windows 右键沿用各自流程。实际 Finder 安装状态和限定验证见 JobsGenesis 根的 `项目相关报告/磁盘空间信息资产盘点.md`。

- <span id="macos-clean-live-xcode-parity-20261205">两处 macOS 清理与运行中的 Xcode</span>（2026-12-05，用户确认）：Finder「磁盘剩余」和终端 `clean` 的清理功能保持对称。Xcode 六组均可在 Xcode 与 iOS 模拟器保持打开时选择并清理。已运行或状态转换中的设备保留，停止中的设备待稳定后另行选择，清理流程不主动结束上述应用或设备。开发范围覆盖 iOS、Android、Flutter、React Native 的派生构建与可重建依赖。以此覆盖前两条历史记录中终端预扫要求退出、Finder 只允许 DerivedData 的旧范围。

  - 2026-12-11 用户确认 Finder「清理磁盘」的开发构建产物和可重建依赖阶段直接回车扫描。非空输入后回车跳过，清理前仍需选择并核对实际清单。适用项目 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension` 的 macOS Finder 分支。源码和已安装联合 App 的脚本通过隔离终端回归，签名与原扩展登记核对通过。

- <span id="clean-confirmation-left-return-20261123">清理确认页用左方向键返回重选</span>（用户于 2026-11-23 明确要求，需求 confirmed）。双端右键清理及对应 MacOS 终端 clean 在选完并展示实际范围后，按 `←` 回到相应选择列表，重新核对和确认后才执行。既有确认与取消键沿用所在平台流程。入口和验证查 JobsGenesis 根的 `项目相关报告/磁盘空间信息资产盘点.md`。

- <span id="permanent-delete-confirmation-20261118">双端右键永久删除与确认按钮</span>（来源用户2026-11-18明确要求，需求 confirmed；适用仓库 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）：MacOS／WindowsOS 增加独立 `JobsPermanentDeleter`／`permanent-delete`，对所选文件／文件夹跳过回收站直接删除，每次二次确认后才执行。确认框左侧“确认”红底白字，右侧“取消”蓝底白字；默认取消，关闭／Esc不能删除，不保存免确认授权。此配色和顺序限定本功能。用户于 2026-11-21 明确要求精简永久删除确认框，去掉语言、主题选择和标题栏三个系统按钮。确认框每次读取既有管理面板偏好，直接回车或 Esc 仍可取消。本条于 2026-11-22 更新，当前源码、成品与实测见 JobsGenesis 根的 `项目相关报告/永久删除资产盘点.md`。

- <span id="send-to-network-directory-reconnect-20261118">发送到网络卷内目录与重复操作续传</span>（来源用户2026-11-18截图及同轮追加，需求 confirmed／源码与本机部署 scoped-verified）：已挂载时间胶囊应在Finder菜单可见；GUI除选择卷外，还需选择卷内目的文件夹，例如本机 `/Volumes/Data/JobsMacStorage`，实现不得写死该名字。Finder扩展只读沙盒不能以自身W_OK判定宿主无法写入，菜单预览与执行前严格复核分开。网络中断时GUI重连原共享卷，身份与断点校验通过才继续；认证／权限／磁盘满／源变化不可混作断网盲重试。App退出或断电后，再次对相同源与目标发起发送时，提示“继续上次传输／从头开始／取消”，不再只依赖手动恢复中心；从头按明确范围处理旧断点，源件及已完成副本保留，未知归属临时数据不清。当前源码、成品、安装、真实菜单和网络设备验证分别查 `OS@Extension/项目相关报告/发送到设备资产盘点.md`；不为验收断开用户NAS或向真实设备批量写入。

- <span id="single-terminal-fzf-confirm-20261118">单执行终端与clean空格确认</span>（来源用户2026-11-18反馈update多空终端、clean无勾选空格失败；需求 confirmed／源码与本机部署 scoped-verified）：update每次只创建一个业务执行窗口；MacOS磁盘清理同类终端启动也核对，保留用户既有工作窗口。Windows当前没有同款update入口，不能推断已出现同类故障。clean按[[10-用户画像/长期偏好#fzf-space-current-20261118|必选菜单空格确认当前项]]维护终端与双端右键三份独立实现；原默认缓存焦点“跳过”已由[[#clean-wait-for-xcode-and-cache-focus-20261120|新默认焦点]]替代，跳过仍只跳过，全选仍按冻结候选展开，选择不取代最终准确范围确认。当前实现、已安装副本和限定验证分别查项目根 `项目相关报告/update桌面菜单资产盘点.md` 与 `项目相关报告/磁盘空间信息资产盘点.md`，不以代码检查冒充真实更新／删除或Windows原生验收。

- <span id="ordered-menu-principal-relay-20261118">固定顺序菜单必须由principal接收动作</span>（来源用户2026-11-18反馈点击磁盘clean无效；修复 scoped-verified）：SDK要求principal提供所有菜单action，原四模块仅在辅助协调器实现selector，导致菜单可见但动作进不了业务。四包现显式传principal为target并由其转发tag快照；192项协调器断言与四真实principal19动作／1例16断言通过，四包双架构构建通过。已备份后定向更新本机四扩展，15登记31次／60秒稳定，357文件仅14个程序／签名变化，343项及宿主业务指令保全；临时构建登记撤销，不重启Finder／Dock，不运行真实clean。实际Finder点按因cgWindowNotFound未验，不能沿用原直接call helper的测试推断。回执见OS@Extension项目根 `项目相关报告/磁盘空间信息资产盘点.md`，备份 `finder-ordered-action-relay-20261118.MOkM6j`。

- <span id="send-to-desktop-alias-20261201">发送到系统桌面快捷方式</span>（2026-12-01，用户明确要求，confirmed；适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。在 macOS Finder 的「发送到」组为当前目标制作原生 Finder 替身，替身保存到当前用户的系统桌面，保留原项目。此动作属于 `JobsSendTo`，平台范围限定为 macOS。

- <span id="send-to-mounted-device-20261118">MacOS发送到已挂载设备</span>（用户2026-11-18明确要求，需求 confirmed／实现 scoped-verified）：文件／文件夹右键增加“发送到”，将所选项目复制到外接U盘、移动硬盘或时间胶囊等已挂载目的卷，源保留。Windows已有系统功能按用户例外跳过。独立工程 `JobsSendTo`／`send-to` 已具备后台卷快照、principal菜单派发、十语和三主题，首次发送先由系统挂载设备，已建立任务的中断重连与重复操作提示见[[#send-to-network-directory-reconnect-20261118|网络目录与重连合同]]；后续暂停与恢复合同见下一项。普通复制阶段的Core70／Transport146及双架构／签名、网络Data卷只读UI为此前限定基线，不能用旧计数代表新续传路径。此前交付时未安装，续传任务中已只读观察到安装容器内的JobsSendTo扩展，本轮新成品与实际安装分开记账。真实外部／网络设备写入、exFAT／FAT行为仍待目标验收。具体源码／成品／验证以 `OS@Extension/项目相关报告/发送到设备资产盘点.md` 为准，不把模板副本或临时APFS夹具外推为真设备验收。

- <span id="send-to-crash-resume-20261118">发送到须支持死机自动重启后续传</span>（用户2026-11-18刚遇到死机自动重启后明确要求，需求 confirmed／实现 scoped-verified）：继续维护同一 `JobsSendTo`，本机Application Support保存持久任务，目标卷保存本任务私有暂存；4MiB块校验及目录逐项记账，数据同步后才记检查点。默认暂停／关窗／退出／失败保留断点，重启后重新挂载原卷并手动打开App，在未完成任务中显式继续；不添加开机自启、不自动接管同名新设备。继续须核对稳定卷证明、源基线、块数据与nonce，坏尾块可回退；源改变、清单损坏或归属不明则保留并阻塞。明确放弃只清已证明归属的未发表数据，源及已发表副本保留，完成／放弃仅留小收据与原锁inode。原取消即清理未完成暂存合同 superseded；旧版无journal的中断复制不能自动领养并承诺恢复。生产路径36断言、独立进程22场景122断言（其中21次SIGKILL后新进程恢复）、恢复界面31及Transport211断言通过；SIGKILL保留内核缓存，不能当作真实整机重启、设备断电或NAS介质持久性验收。最终构建与部署以本功能资产盘点为准，未重启用户机器或向真实外盘／NAS写测试数据。

- <span id="update-desktop-menu">update 桌面入口与终端低打扰统一</span>（来源：用户2026-11-17先要求接入桌面菜单，确认“已经出现”后明确要求去掉 `update -t` 的 `-t`，终端直接 `update` 与右键同效果，尽可能减少打扰、最多密码；需求 confirmed；适用 `OS@Extension/MacOS@Extension/JobsEnvironmentUpdater`、`JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs` 与已安装终端副本；创建／更新：2026-11-17）：两独立实现默认自动维护全部适用更新项，自述只展示、不等待开场／逐项／收尾回车；移除 `-t`、`--trust`、`--unattended`，仅保留帮助参数。启动阶段可能一次系统密码授权并本轮保活，后续 `sudo -n`；已知确认定点处理，普通子命令关闭标准输入并限定本进程非交互环境，需要额外账号、路径或权限时记录未完成而不重复询问，收尾汇总后非零退出，需要重试再直接运行 `update`。不自动打开下载页；不保存密码、不改 sudoers、不盲目给任意未知提示输入 yes。此前菜单“回车执行／非空含空格跳过”、终端保留交互及 `-t` 仍询问收尾重试的约定均 superseded，只保留其既有验证作为旧基线。终端实际 wrapper 透传至 `.JobsMacEnv/Scripts/update.command/update.command`，和维护源存在既有业务及样式差异，按函数局部补丁维护，不整份覆盖。`JobsEnvironmentUpdater`／`environment-update` 仍是独立安装单元，随包完整 update 和 `_lib`，不依赖 alias 或跨仓路径；桌面显示曾经仅凭登记推断，已被截图推翻，随后根观察＋精确桌面过滤及用户确认才验证出现。当前源码／成品／安装同步、隔离测试与签名证据以 `OS@Extension/项目相关报告/update桌面菜单资产盘点.md` 为准；不把隔离无输入测试或登记稳定声称为真实升级、密码或第三方安装器交互已验。
  - 2026-12-01 用户确认的交互补充见 [[40-项目记忆/JobsConfigOS-环境安装管理#update-pub-cache-opt-in-20261201|Pub 缓存默认保留]]，两侧按同一规则选择修复，直接回车继续更新。

- <span id="disk-space-registration-loss-20261116">磁盘空间单项安装后登记延迟撤销</span>（来源：用户2026-11-16反馈单项安装后桌面菜单缺失；诊断与定向恢复 scoped-verified；适用 `OS@Extension/MacOS@Extension`）：安装文件／签名正常，实际PlugInKit却无目标登记；安装日志曾确认启用并报告成功，系统日志显示约44秒后LaunchServices整理旧App节点时异步撤销当前插件，Finder随即退出目标扩展。登记库残留事务`previous.app`旧节点，但没有证据区分旧副本与构建路径清理谁首先触发整理，不能把某一路径写成唯一已证实起因。已仅恢复精确安装目标登记，66.57秒／34次连续观察稳定，另12项登记逐字保全、目标进程重启；CUA无法读取Finder窗口，实际菜单目视待验。安装编排须在提交、清理及最终刷新之后核验精确路径稳定，短暂出现一次启用不能当最终成功；2026-11-17源码修复及本机原位资源同步完成：旧副本删除前精确注销，提交／清理／刷新后共享稳定核验，取消原码停止；平台33项242断言、独立14项366断言、两库后验专项各20项26断言通过。发布后59次／60.659秒精确路径稳定，无补登记写入，App／宿主目录节点、其它12项与原元数据保全；平台运行态保留519行既有终端保护缺省差异，其余9项资源全文同源。备份为`~/.codex/backups/disk-space-registration-health-20261116-235816-10x7u4ah/receipt-final.json`，细节查资产盘点；不冒充人工菜单验收。不得通过全局重置登记库、重装全部菜单或改容量查询来掩盖此问题。

- <span id="clean-generic-cache-scope">clean 通用清理范围与完整自述</span>（来源：用户2026-11-16提供右键／终端日志后明确要求对齐完整自述，深入核查删除失败，确认保护开发环境并补充“放到其它电脑也能用”；状态 confirmed；适用原终端及双端右键清理；创建／更新：2026-11-16）：不能因对象位于 Caches 就整片当垃圾，也不把 `JobsSoftwareEnvironments` 或本机用户名写死为保护黑名单。按目标机器标准用户目录发现候选，默认不选、明确选择后预检和确认；通用开发依赖／源码标记、只读、链接、异盘或无法完整检查的候选保留，保护项不进入失败重试，不靠提权或改权限强删。终端与Mac右键提供相同完整功能和风险自述，既有常规确认差异单独声明。Windows保留本平台类别／范围／确认合同并补齐同义保护，不伪造Apple功能。源码实现、当前隔离验证和已安装入口状态分别查磁盘空间信息资产盘点；用户随后明确授权本机同步，两处终端脚本及右键清理资源已备份定向更新，内容／元数据和内外签名核验通过，另12模块及公共管理资源保全。Windows仅源码／MacOS pwsh隔离验证，原生另验；本任务未运行真实清理。
  - 2026-11-25 补充启动顺序（用户明确要求，confirmed）。终端先显示内置自述并等待空回车，随后才进入开发阶段选择和扫描。首屏的 EOF、非空输入或 Ctrl+C 取消本轮。Finder、终端 `clean` 与 Windows 右键各自维护此顺序，开发阶段的跳过选项及后续执行确认独立处理。源码、成品和已安装副本的验证状态见 JobsGenesis 根的 `项目相关报告/磁盘空间信息资产盘点.md`。

- <span id="disk-space-system-available-20261116">磁盘菜单与系统可用空间口径对齐</span>（来源：用户2026-11-16再次提供“关于本机”37.11GB、菜单36.19GB截图并要求一致；需求 confirmed，限定验证 scoped-verified；适用 `OS@Extension/MacOS@Extension/JobsDiskSpaceInfo`；创建／更新：2026-11-16）：前轮只计原始 `f_bavail` 的口径已 superseded。现在同次 Foundation 查询取 `volumeTotalCapacity` 与 `volumeAvailableCapacityForImportantUsage`，包含系统预计可清除的缓存；每轮新建URL，缺值／异常／负数显示不可用，不回退原始空闲或旧值。镜像先排除、APFS去重、Data完整样本优先继续有效；不写死截图差额，不要求不同刷新时点逐字相同。源码回归、双架构构建与同Finder原样entitlements的真实签名沙盒3轮通过；本机定向更新与最终菜单验收按本轮资产表记录。清理业务及Windows接口未改，不将本次Mac接口核验外推为Windows或同屏UI验收。

- <span id="clean-failure-retry">clean 失败后回车继续重试</span>（来源：用户2026-11-16在 clean 命令任务中明确要求；状态 confirmed；适用原终端及双端右键清理；创建／更新：2026-11-16）：常规清理未完成时，终端与日志文件都须给出具体失败原因及路径，不能只给日志位置；列出失败步骤／项目并询问；回车继续，非空输入停止，EOF／取消不当继续。重试保留本轮日志，成功步骤出队；保留既有路径、身份、备份与权限保护，不把重试理解为自动提权。用户同日补充：Xcode 最终准确范围不再手输 YES，回车确认执行，任意非空字符加回车仅取消本次 Xcode 清理并进入常规阶段；Xcode 普通失败也不能阻断常规清理，最终保留未完成状态，EOF／Ctrl+C 仍中止整体。此前 Xcode 最终 YES／非空结束整体语义仅在此阶段 superseded，常规阶段既有独立门禁保留；Windows 对应开发组行为联动，平台差异仍明确。不把前置开发失败加入常规重试，具体源码、已安装入口差异及当前验证查磁盘空间信息资产盘点，不把需求确认写成真实清理验收。
  - 2026-11-30 用户反馈回车后的重试结果误导。已确认项目复检后受保护保留时，最终仍计未完成。只把仍符合原确认范围的失败项列为可重试，重新处理变化项目须再次选择和确认。原终端和双端右键源码及隔离回归已对齐。本机安装状态和验证见 JobsGenesis 根目录的 `项目相关报告/磁盘空间信息资产盘点.md`。
- <span id="clean-enter-and-select-all-20261118">clean常规回车确认与缓存全选</span>（来源用户2026-11-18明确要求，confirmed）：两Mac常规阶段仅空回车执行，任意非空／EOF取消，替代此前右键YES差异；缓存列表首行全选、次行跳过，默认焦点仍跳过。全选展开本轮完整冻结候选，搜索不缩小范围，仍逐项预检并最终范围确认；空选／取消／失败不隐式全选，开发依赖、源码、只读、链接、异盘及检查不全保护不变。Windows按适用能力补同类选择，保留既有最终危险确认。三处独立源码、内置自述／README和原环境配置分发App文本已同步；用户同日确认后两终端脚本／README及已安装菜单资源已备份更新，终端三文件原inode／权限／扩展属性保全、bin无末尾LF保留，语法与右键只读帮助通过。终端回执clean-enter-all-runtime-20261118-20261118-16462-1bsmcct；真实用户清理未执行，实际Finder点击另验。

- <span id="disk-space-clean-symmetry">磁盘描述点击清理与 clean 对称维护</span>（来源：用户于 2026-11-15 在同一聊天后续明确要求；状态 confirmed；适用仓库 `JobsGenesis/OS@Extension` 及 `JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs`；创建／更新：2026-11-15）：容量汇总及百分比两位小数保留，点击进入独立终端清理。原终端 `scripts/【MacOS】clean.command/【MacOS】clean.command`、macOS 菜单的 `JobsDiskSpaceInfo/Scripts/【MacOS】清理磁盘空间.command/【MacOS】清理磁盘空间.command` 与 Windows 菜单 `JobsDiskSpaceInfo/Scripts/Clean.ps1/Clean.ps1` 各自携带完整实现，运行不相互引用。以后 clean 增删功能或调整范围、默认、保护与失败处理，同任务核对三处并同步双端右键代码、说明、资产对照表和受影响回归，不能再割裂。Cleaner for Xcode 六组开发清理先于旧 clean；先问回车继续／任意输入加回车跳过，继续后才扫描，每组 fzf 第一行及默认焦点为清理本组全部，其下支持单选／多选真实子项，最终范围确认才执行。Windows 无对应 Apple 能力时明确差异，取消或未选不被后续通用清理绕过。主规则已收口现行 `jobs-macos-shell/系统右键菜单双端与独立安装规范.md#clean-menu-symmetry`；功能及限定验证记录在 `OS@Extension/项目相关报告/磁盘空间信息资产盘点.md`，不把源码验证等同于真实清理或已安装菜单验收。
  - 源码命名补充（2026-11-17，用户明确 confirmed）：终端清理目录与主脚本统一命名为 `【MacOS】clean.command`，完整源码路径为 `JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs/scripts/【MacOS】clean.command/【MacOS】clean.command`；终端短命令仍为 `clean`，安装器、命令注册和列表引用同任务更新。源码迁移不代表已安装终端副本或 App 资源已部署。

- <span id="disk-space-live-20261116">磁盘空间逐次实时取值与镜像排除</span>（来源：用户2026-11-16截图反馈；需求 confirmed，源码与沙盒限定验证 scoped-verified；适用 `OS@Extension` 双端容量描述）：每次右键必须重新读取系统，不沿用首次或上次成功值，失败显示不可用。Mac实际误差为NAS上的可写ASIF被MNT_LOCAL纳入；按公开DA／IOKit Virtual Interface+File/RAM排除，保留真实磁盘APFS合成卷，不硬编码卷名、路径或容量。先识别镜像再statfs，防NAS镜像阻塞；同池采用完整样本，等容量Data优先，不能取其它卷较大的旧free。最终同Finder原样entitlements的真实签名沙盒三轮读取和通用构建通过。Windows现生产已每次QueryContextMenu重读，同COM对象变化／失败／恢复82条隔离断言通过；VHD仍按现有可写本地卷计入，未凭未经普通用户原生证明的权限／API猜测更改。原始空闲量与系统可清除空间口径区分，不能因窗口刷新时点不同写死截图数字。清理业务未改变。本机已整App备份并定向更新已安装磁盘模块，双架构与内外严格验签通过，另外12模块共371项及公用管理资源保全；候选清理资源属组差异曾触发完整回滚，保留原内容和完整元数据后重试成功，新扩展已载入、未重启Finder。CUA无法连接Finder窗口，人工菜单显示未验；运行态证据与边界见项目资产表。

- <span id="finder-menu-capacity-budget-20261204">Finder 已登记但整组菜单偶发缺失</span>（来源为用户 2026-12-04 反馈及同目录 Finder 实测，状态 scoped-verified，适用本笔记所列 macOS Finder 扩展）：安装成功且进程存在时，同一本地目录仍可只出现系统菜单。排查应实点并对照生成菜单时的系统查询延迟。排序扩展曾同步等磁盘服务 14.478 秒。当前容量查询移到后台，单任务在途，菜单只接收本次 30 毫秒内的结果。失败或超时沿用可点击的容量不可读提示，既有[[#disk-space-live-20261116|本次取值口径]]保留。终端清理不参与该查询。已部署排序扩展，同目录实点确认容量超时后其他菜单仍显示。构建、安装与验证范围见 `OS@Extension/项目相关报告/右键菜单顺序资产盘点.md#finder-menu-capacity-timeout`。

  - 同日反馈普通右键容量长期不可读。首版 30 毫秒小于本机常规实际耗时，上限已校准至 150 毫秒。每次新读、失效不沿用旧值和单在途继续有效。部署及回归见磁盘空间信息资产盘点。
- <span id="finder-clean-emulator-all-back-20261204">多 DevEco 来源全选及逐页返回</span>（2026-12-04 用户截图与明确纠正，需求 confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension` 及对应终端 `clean`）：多 DevEco 来源页和模拟器清理目标页首行提供全选、次行显式跳过。左方向键逐页返回，macOS 来源页回扫描确认。全选来源只逐项扫描，去重日志后再显示明确文件范围，单独确认后才执行。已运行阶段不回退。源码、真实 fzf 回归及各平台部署见 JobsGenesis 根的 `项目相关报告/磁盘空间信息资产盘点.md#emulator-source-select-all-back`。

- <span id="finder-disk-manager-label-20261124">磁盘安装项标明附带磁盘清理</span>（用户于 2026-11-24 明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension`）：Finder 总管理面板、磁盘随包面板与联合 App 管理资源中，`disk-space-info` 的简体安装项称为「磁盘空间总览（附：磁盘清理）」，取代旧「磁盘空间总览」。同一条目承载容量查看和清理入口。右键容量行及 Windows 安装项分别沿用本端名称，源码与安装状态见 JobsGenesis 根的 `项目相关报告/磁盘空间信息资产盘点.md`。

- <span id="disk-space-readonly-summary">双端只读磁盘空间汇总（superseded）</span>：用户最初要求不可点击，已由[[#disk-space-clean-symmetry|点击清理与对称维护]]替代；保留汇总本地可用存储余量／总量、两位小数、不分盘展开及独立 `JobsDiskSpaceInfo`／`disk-space-info` 边界。旧版 Mac 核心与本机查询曾通过，只读菜单断言不适用于点击版。Mac 管理名“磁盘空间总览”、Windows“磁盘剩余空间”，Windows 11 使用传统“显示更多选项”；容量口径不等同于整块裸设备或未挂载分区标称总量。

- 来源：用户于 2026-10-29 明确要求记入系统右键菜单规则；状态 confirmed；适用范围：系统右键菜单功能及 `OS@Extension` 双端工程；创建 / 更新：2026-10-29。默认同时支持 macOS / WindowsOS，只有用户特别说明的例外才只介入一端。每项功能解耦为可独立安装的子工程；面板只是便利的集合入口，macOS 与 WindowsOS 均有安装 / 卸载面板，每侧只能管理本侧的功能集合。不能把一个大包内的勾选开关等同于独立安装单元。本次“新建文件”明确仅加入 macOS，WindowsOS 使用系统已有能力。主规则归 `jobs-macos-shell/系统右键菜单双端与独立安装规范.md`，文档布局附件只作引用。
- 来源：用户于 2026-09-13 明确确认。一个 Finder 右键菜单功能应视为一个独立安装单元；新增能力优先采用“一项右键功能对应一个工程”的结构。
  - Flutter 的菜单粒度已由用户于 2026-10-23 明确调整，旧独立顶层入口策略在 macOS Flutter 场景为 `superseded`，以[统一 Flutter 功能归集](#flutter-tools-consolidation)为准；其它功能边界不因此扩大。
- 现有 `JobsTerminalOpener` 是兼容例外：同一 App + Finder Sync Extension 暂时承载 `用终端打开`、`pod install`、`flutter pub get`、`CodeGraph 代码地图` 和 `空白 Commit 并 Push` 五项功能，但必须把五项分别展示为复选框，不能只提供整个工程的总开关。
- 已替代（2026-09-13）：功能组合只在构建时固化、变更必须重新安装的旧方案不再使用。构建值只作为首次运行默认值；安装器和已安装 App 共用持久化配置，Finder 扩展每次生成菜单时读取当前选择。
- `空白 Commit 并 Push` 只对普通文件夹提供菜单；Git 命令健康、当前文件夹是否位于 Git 工作树、当前分支、暂存区和推送远程必须全部在 Terminal 内校验。暂存区非空时不允许创建所谓空白 Commit。

## <span id="jobs-toc-heading-3" data-jobs-toc="v2">二、安装与文档约束 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-21 根据 Flutter 运行扩展独立安装日志明确要求；状态：已确认；适用范围：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension` 下全部子功能目录的独立安装 `.command`；创建 / 更新：2026-10-21。统一在自述后直接回车安装，任意非空输入（包括空格）后回车跳过，Ctrl+C 或输入结束停止；没有可交互终端时拒绝安装。旧“回车跳过、非空输入安装”已替代（`superseded`），脚本头部、运行提示及就近 README 必须一致。总安装器仍先进入原生功能选择，空选门禁及卸载的精确 `YES` 确认继续保留，不将本约定扩大到其它业务确认。
- 来源：用户于 2026-10-21 明确要求；状态：已确认；适用范围：`OS@Extension` 下 macOS 总安装 / 卸载及独立功能目录中的安装 / 卸载入口；创建 / 更新：2026-10-21。`MacOS@Extension` 根目录的 `【MacOS】🧩安装Finder扩展.command`、`【MacOS】🧩卸载Finder扩展.command` 直接放置；各功能目录中的安装 / 卸载入口同样直接放置，与本目录 `README.md` 平级，不额外套脚本同名文件夹。各功能保持物理目录解耦；例如 `JobsAndroidStudioOpener` 的两个入口共用该功能 README。具体路径清单与验收统一维护在 README Skill 的同级附件，不把例外推广到其它独立脚本包。
- 来源：用户于 2026-10-19 明确要求并在预览后修正；状态：已确认；适用范围：根安装器的功能选择窗口；创建 / 更新：2026-10-19。使用原生复选框 UI，提供“全选 / 全不选”，选好后点击“安装”，没有勾选时安装按钮置灰且回车不能绕过；同一工程中的多个已选功能只构建、注册一次。中间选项区固定，不允许滚动，按内容确定窗口尺寸，较矮屏幕使用两列保证选项和底栏完整可见。旧“全部安装”直通按钮与中间滚动方案均已替代（superseded）；取消或关闭窗口停止后续安装。
- `JobsTerminalOpener` App 必须在主窗口提供本工程全部功能的复选框，一项功能独占一行并显示适用条件，同时提供保存、全选和全不选；保存后重新打开 Finder 右键菜单即可生效，不要求重新编译。
- `JobsTerminalOpener` 主窗口必须允许拖动缩放并设置合理最小尺寸；内容从顶部开始排布，高度不足时使用垂直滚动承接，标题、功能项和底部说明均不得被标题栏或窗口边界裁切。
- 仓库根 README 与多功能工程 README 的前言区域必须醒目、简洁地列出所含右键功能，并明确哪些功能可以独立勾选。
- 安装器收到未知功能标识时立即停止；功能选择、工程去重、构建参数、扩展菜单过滤和安装结果汇总必须保持同一映射。

- <span id="manager-app-icons">管理 App 的本地图标</span>（来源：用户于 2026-11-14 提供根管理 App 桌面替身的默认图标截图，明确要求 App 有图像；需求 confirmed／限定验证 scoped-verified；适用范围：本仓 macOS 管理入口、原生面板及联合 App；创建／更新：2026-11-14）：复用仓库既有 `MacOS@Extension/icon.png`，通过系统 `sips`／`iconutil` 生成 16–1024 多倍率 `JobsFinderManager.icns`，随 `Scripts/【MacOS】AppDeployment.zsh/Resources/` 打包并设置 `CFBundleIconFile`，不引入外部素材或运行时网络图片依赖。原生面板用独立 `IconSource.sha256` 处理图标更新，保留二进制哈希语义与签名失败恢复；实际 GUI 启动拒绝缺失、无效或链接图标。34 份部署库／图标及 13 份 GUI 支持库、34 份快照已同步；部署／GUI 身份／管理后端／随包资源回归合计 84 项 1202 断言通过，含资源搬移与源码移走后的启动。根静态 App、仓库 work 原生面板及已安装联合 App 图标已更新，严格深度验签通过；桌面替身按原目标设置图标并由 NSWorkspace 导出核对，替身箭头保留。已安装 224 份业务文件哈希未变，未重装扩展或执行真实构建清理。备份分别在 `~/.codex/backups/finder-app-icons-20261114-20261114-80105-wplq0g/` 与 `~/.codex/backups/finder-installed-icons-20261114-20261114-81063-1pnmxqm/`；未提交或推送。

  - 中文路径与语言环境（2026-11-14，用户安装失败反馈与修复要求 confirmed／根因复现及实现 scoped-verified）：本轮实际日志显示各安装单元构建成功后，统一报“管理器图标资源缺失或含链接”，图标文件实际存在。已精确复现 `LC_ALL=C` 或未设置 UTF-8 环境时，zsh 提示符展开 `${(%):-%x}` 将 `【MacOS】` 文件名转义为 `\M-...`，导致后续相对资源路径失效。部署库、联合管理库及私有会话入口改从原始 `funcsourcetrace` 来源栈取得文件路径，保持中文路径原字节，不修改进程或系统 locale；资源错误列出准确源与目标。`AppDeploymentTests` 61 项 122 断言、`CombinedManagerResourcesTests` 7 项 83 断言均通过，覆盖 C locale、NO_UNSET、中文／空格／百分号路径搬迁、真实联合资源准备、实际私有会话入口，以及 C locale 下以相对路径 source 后切换工作目录仍可装配资源；68 份两库 zsh 语法与同源核验通过。上述自动回归均为临时夹具限定验证；此前真实安装待重试状态已由下述本机日志验收替代，仍未逐一手点全部 Finder 业务菜单。

  - 本机真实管理流程（2026-11-14，用户自行重试的实际会话日志 scoped-verified）：北京时间 17:26～17:30 的安装会话 `EEFE6456-6672-4511-A090-EB53DDCAA302` 记录 86 项成功、0 失败、退出码 0，用时 `00:04:17`；日志有 12 次自动清理请求且无 `✖`，该次图标资源寻址阻断已通过完整安装管理流程复测。随后用户自行卸载，会话 `296ADE50-FF0F-471A-A908-3B37482F3E2E` 记录 86 项成功、0 失败，用时 12 秒；再执行独立清理，会话 `3FD0DAF9-4B83-497D-B925-63CF231DC4B8` 记录 86 项成功、0 失败，用时 3 秒。以上仅证明日志中的实际管理流程；用户后续已卸载，不能把先前安装成功写成最终仍安装。所有业务菜单尚未逐一手点验收。完整会话日志位于系统临时目录中对应的 `JobsFinderManager-<会话ID>/manager.log`。

## <span id="jobs-toc-heading-4" data-jobs-toc="v2">三、验证基线 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 当前 `Scripts/SelectFinderExtensionFeatures.swift` 选择器使用 `swiftc` 编译，并验证全选 / 全不选、空选禁用与普通 / 矮屏完整显示；旧 AppleScript / `osacompile` 验证已替代（superseded）。单独预览只返回选择结果，不运行安装器。
- 根安装脚本使用 `zsh -n`，并分别验证全选、部分选择和未知标识解析。
- `JobsTerminalOpener` 使用部分功能集合隔离构建，随后读取宿主 App 与扩展产物的 `JobsTerminalEnabledFeatures`，确认首次运行默认值与勾选项完全一致；共享配置读写还要同时进入两个 target 并通过真实构建。
- 普通验证不得运行完整安装流程，避免注册扩展、重启 Finder 或触发真实依赖安装。

## 四、<span id="ide-project-menu">IDE 打开入口与 Pod 合并</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="harmony-open-deveco-20261202">鸿蒙项目右键直接用 DevEco Studio 打开</span>（来源用户 2026-12-02 明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。在已有鸿蒙管理组独立勾选 `frontend-harmony-open-deveco`。单选原生鸿蒙工程目录时，「用 DevEco-Studio 打开」与鸿蒙辅助工具并列，直接提交该目录给 IDE。普通目录和其他项目沿用原判定。旧精确勾选保留，旧鸿蒙整组 ID 展开为当前整组。macOS 已更新本机联合 App，通过扩展稳定登记与 Finder 点击打开仓颉测试工程的实测，使用 DevEco 安全预览核对路径。双端代码、行为和验证范围见大前端右键工具资产盘点。
- 来源：用户于 2026-10-18 明确要求；状态：已确认（产品行为）；适用范围：本仓 Finder 右键扩展；创建 / 更新：2026-10-18。增加“用 Xcode 打开项目”“用 VSCode 打开项目”“用 Android Studio 打开项目”。用户同日后续修正：开发 / 安装扩展已经以 Xcode 为前提，Xcode 入口直接打开，不再检查安装或跳下载页；最初要求三个 IDE 统一判空的 Xcode 部分已被本条替代（superseded）。VSCode、Android Studio 仍先自检，缺失时停止项目打开并转官方下载页。Pod 最终以本节后文“Pod 原生命令”约定为准；早期安装 / 升级合并方案已被替代（superseded）。
- 来源：用户于 2026-10-20 通过 Finder 截图明确要求，并补充 Flutter 约束；状态：已确认（产品行为）；适用范围：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension` 下三个 IDE 扩展；创建 / 更新：2026-10-20。Xcode 项目目录只显示 Xcode 打开入口，隐藏 VSCode / Android Studio；非 Xcode 目录及普通文件不显示 Xcode 入口。Flutter 根目录只保留 Android Studio / VSCode，Flutter 判定优先于同层原生工程；单独选择其 `ios/` 原生目录或有效工程包时仍按 Xcode 处理。不递归把 Flutter 子工程误认为根项目。
  - 当前实现：三个独立子仓各自携带相同的 `XcodeProjectDetector.swift` / `FlutterProjectValidator.swift`。Xcode 检查当前目录 / 有效工程包的 `project.pbxproj`、`contents.xcworkspacedata` 或当前层普通文件 `Package.swift`；Flutter 复用 SDK 管理器的 `dependencies.flutter.sdk: flutter` 清单解析。菜单生成与执行均复核，编辑器在应用查找 / 下载前拒绝 Xcode 目标；独立扩展须一同重新构建安装才能更新真实菜单。源码隔离验证与真实 Finder 安装验收继续分开记录。
- 当前源码分别位于 `JobsXcodeOpener`、`JobsVSCodeOpener`、`JobsAndroidStudioOpener`，每项保留独立宿主、扩展、Scheme、Bundle ID 和卸载入口。来源：用户于 2026-10-18 后续自行建立三个独立 Git 仓库，并明确要求与 `MacOS@Extension` 父仓绑定；状态：已确认并完成本地关联。三个子仓以 `../<同名仓>.git`、`branch = main` 登记，父仓 gitlink 指向各自 HEAD，本地元数据通过官方 `absorbgitdirs` 归集到父仓实际 Git 目录的 `modules/`；保留各自 GitHub / Gitee HTTPS 远端及工作分支。此前“父仓直接维护、无独立远端或登记”的状态已被本条替代（superseded）。原有四个子模块保持独立管理，总计七个子模块、十一个可勾选菜单；Terminal 工程仍为五项。下载清单与安装器缺失工程补齐流程须同步覆盖七项；本地关联不等于父仓已提交、推送。
- 来源：用户于 2026-10-18 要求为 `work/`、`Scripts/` 分别补 README；状态：已确认并完成本地文档。`Scripts/SelectFinderExtensionFeatures.applescript` 是统一安装器调用的原生选择界面，目录说明与根 README 保持链接。`work/<工程名>DerivedData/` 保存构建缓存及 Debug App / 内嵌 appex，安装器直接从该路径注册，因此清理前须先通过对应卸载入口停用并注销扩展，再按需重装；不能按纯缓存直接删。统一卸载仅覆盖六个宿主，`JobsGitRemoteCopier` 用子仓专用卸载入口；该专用入口自动清理子仓内部 work，不清理父仓对应目录。父仓只保留 `work/README.md` 可跟踪，其余 work 产物通过 `/work/*` 忽略，保留 `!/work/README.md` 例外。
- VSCode、Android Studio 通过 LaunchServices 查找应用并核验 Bundle ID、App 目录和可执行文件，缺失分支打开官网下载页后立即返回。Xcode 直接用 `/usr/bin/open -a Xcode` 打开，路径作为独立参数传递，无 Shell 拼接；当前目录优先 workspace，其次 project，同优先级多个候选时明确选择，不递归猜测子工程。
- VSCode 点击链路：来源为用户于 2026-10-19 反馈菜单可见但无法启动，并在修复后明确确认“功能OK了”；状态：已实测确认；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsVSCodeOpener`；创建 / 更新：2026-10-19。纯代码宿主以 `main.swift` 强持有并显式挂接 AppDelegate，不能仅依赖 `@main`；`applicationWillFinishLaunching` 提前注册 URL AppleEvent。Finder 的选中项与空白目录使用独立菜单动作，在点击时查询 `selectedItemURLs()` / `targetedURL()`，不依赖转发中可能丢失的 `representedObject`。扩展仅用 `jobsvscodeopener://open?p=<base64url 路径>` 转交宿主；宿主完成应用健康检查和目录打开，异步回调后自动退出，手动运行仍显示配置窗口。Debug ad-hoc 构建、签名深验、请求编解码和主线程完成回调回归通过；真实 URL 冷启动已打开用户截图中的 Flutter 项目并正常退出，Finder 右键功能经用户确认。本地已更新原注册产物，未提交或推送。
- <span id="native-pod-install">Pod 原生命令</span>：来源为用户于 2026-10-20 明确指出入口过于复杂，并授权完全重写；状态：已确认；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsTerminalOpener`；创建 / 更新：2026-10-20。菜单标题为 `pod install`，资格只有两个同时满足的条件：目标同层存在 `*.xcodeproj` 目录与 `Podfile` 普通文件；无需 `.xcworkspace`，不递归补齐。Finder 与宿主共用验证器。点击后在 Terminal 原生交互 Shell 中直接执行物理单行 `cd -- <安全引用目标路径> && pod install`，不添加确认、升级选择、Ruby / Bundler 预检、Gem 环境切换、专用脚本或业务日志包装；Podfile 自身提示和错误由原生命令负责。保留 `pod-install` URL / `pod_install` 配置标识兼容既有启用选择。菜单及宿主改动须重新构建安装后生效。
  - 真实终端验收（2026-10-20，用户明确要求运行安装）：OC 新工程在独立 Terminal 分开执行 `cd` 和 `pod install`，与右键一样不出现 Flutter / FVM / SPM 提示并成功安装 229 项依赖 / 188 个 Pods；该 OC Podfile 未挂载这些交互。Swift 工程通过右键使用的同一宿主 URL 链实际启动，出现挂载脚本、FVM、SPM 确认，最终安装 121 项依赖 / 139 个 Pods。交互由目标 Podfile 的实际挂载决定，不能用不同项目的日志判定菜单是否保留交互；启动器本轮未再修改。
  - 已替代（superseded，见本条）：旧三件套门禁、安装/升级合并及任意输入选择 update、Gem/Bundler 环境分流、Pod 专用 `action.zsh`、`tee` / `script` 录制与确认自述均不再用于 Pod 入口；此前 48 项 / 473 断言为旧实现历史基线，不作为重写后的验收结果。旧实现曾出现隐蔽输入等待和 Gem 锁误判，现以原生直发方式收口。CodeGraph 和 Git 等其它复杂动作继续使用自己的载体及既有流程。
- 已修复的交互边界：将整段多行脚本塞入 Terminal 的交互 `do script` 会显示大量 `quote>` 续行提示，即使最终语法正确也会源码滚屏。CodeGraph 和空白 Commit 使用每次独立的私有 `.zsh` 载体（目录 0700、文件 0600），Terminal 只接收物理单行的安全启动命令；目标参数写入载体，含引号或换行也不变成交互输入。调度成功不能立即删除载体，因 AppleScript 返回不等于业务结束；由脚本最外层退出 / 信号处理精确清理本次文件及空目录，调度失败由宿主清理，不扫描其它会话。
- 验证边界：构建时使用 `JOBS_SKIP_FINDER_EXTENSION_BUILD_PHASE=1` 跳过脚本注册和 Finder 重启；Xcode 自带 `RegisterWithLaunchServices` 仍可能登记临时 App，隔离构建完成后按本次临时 App 的精确路径注销。源码 / 隔离构建通过不能代替真实 Finder 菜单与签名加载验收，不应在普通验证时运行宿主或完整安装器。

## <span id="jobs-toc-heading-6" data-jobs-toc="v2">五、更新目标文件夹代码地图 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 来源：用户于 2026-10-18 明确要求；状态：已确认（入口、目标范围、Homebrew 安装链与回车确认）；适用范围：`JobsTerminalOpener` 的 CodeGraph 菜单；创建：2026-10-18，更新：2026-11-23。入口统一为“更新代码地图（.codegraph）”，保持单项及 `codegraph-bootstrap` 标识兼容；按 [[#codegraph-menu-rebuild-20261123|索引状态]]选择创建、同步或重建。缺失组件时调 Terminal，回车确认后才安装，并体检实际依赖链。
- 当前官方仓库没有可确认的 CodeGraph Homebrew formula / tap，不能使用未落地的提案名。实现通过 Homebrew 准备 Node/npm，再安装官方 `@colbymchenry/codegraph` 到用户独立前缀；保留 Homebrew 系统 `YES` / 用户目录选择。健康 CLI 仅更新地图，不主动升级工具；安装分支复用健康依赖，只修缺失或损坏层，修复一次后立即复检。
- 安装来源、路径、失败命令和每次独立日志在终端可见；环境与 PATH 仅作用于当前子进程，不写 Shell 启动配置，不改变网络代理。CLI 自检禁止 shim 隐式下载，地图操作关闭遥测；不调用 `install`、`watch`、`serve`。
- 已核实发布版 1.6.2：`CODEGRAPH_NO_WATCH=1` 配合 `init --yes` 会进入自动 Git hooks 分支，当前入口使用 `CODEGRAPH_NO_WATCH=0` 避开。`init` 使用明确目标；`status` 可能回退父级，因此先用系统 SQLite 只读检查精确 DB 的 `nodes` 表（禁用用户 `.sqliterc`），异常 DB 直接停止；地图及直属条目符号链接也拒绝。
- 最终 JSON 核对项目 / 输出路径、索引时间、完成状态和必需待处理计数，兼容发布版 1.6.2。新版 `filesNeedingReindex` 非零时核验失败，索引状态为 `complete` 时可单独报告 `filesWithParseErrors` 的文件覆盖告警。真实工具安装和用户业务目录建图不作为普通测试执行。
- <span id="codegraph-menu-rebuild-20261123">右键代码地图回车更新与旧索引重建</span>。用户于 2026-11-23 报告 Finder 对旧索引只做增量同步后失败。Finder 直接回车更新，任意非空内容后回车跳过。更新前检查目标身份及状态，旧引擎或已知未完成索引交给 CLI 的 `index` 重建，普通地图用 `sync`，首次用 `init`。Windows 右键已有直接更新流程，采用相同的重建判断。源码和实际部署验证查代码地图资产盘点。
- <span id="codegraph-node-runtime-discovery-20261124">Finder 代码地图按真实能力选择 Node</span>。用户于 2026-11-24 确认，适用范围为 MacOS Finder「更新代码地图」。系统 Node 更新后按实际可用性复用，禁止在该入口固定当前或未来 Node 主版本。先验证现有 CLI，再从 PATH 与 Homebrew 活动和已安装版本化公式逐个试跑。只有既有工具仍不可用才进入安装，补齐 Node/npm 后再次检查现有 CLI。模拟 Node 28、真实 Node 26、连续两次临时项目运行及本机登记已验证。菜单实际点按状态见代码地图资产盘点。
- <span id="codegraph-terminal-status-20261119">CodeGraph 最终状态与上游来源</span>（来源：用户 2026-11-19 根据实际右键输出明确要求；需求 confirmed；右键入口为双端 `codegraph-bootstrap`）：同步前核对项目身份，更新后核验索引且只展示一次最终状态。Finder 使用系统解析器分层展示，预检与最终原始 JSON 在纯文本日志中有独立标记。双端右键和 [[CodeGraph-安装与codemap命令|MacOS 独立安装器]]均在终端与日志记录 [**CodeGraph 上游仓库**](https://github.com/colbymchenry/codegraph)。Finder 在可着色交互终端中为 URL 加绿色下划线，体检健康 `✔` 为绿色、非阻断诊断 `⚠` 为黄色、真正失败 `✖` 为红色；纯文本模式不输出 ANSI。前一版已完成本机登记核验，本次更新通过隔离回归、Finder Debug 构建和临时项目真实 CLI 验证，已安装扩展与 Explorer 原生验收见项目资产盘点。

## <span id="jobs-toc-heading-7" data-jobs-toc="v2">六、Windows 平行工程 <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a></span><!-- jobs-toc:heading-end -->

- 目录层级决策：来源为用户于 2026-10-20 将两端工程移入 `OS@Extension`，并明确选择“仅分类目录，JobsGenesis 直接管理两端”；状态：已确认；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`、`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`；创建 / 更新：2026-10-20。`OS@Extension` 不建立独立 Git，顶层 `.gitmodules` 使用 `path = OS@Extension/MacOS@Extension` / `OS@Extension/WindowsOS@Extension`；section 名、两端远端、分支和原 gitlink 提交号保留。两端 `.git` 指向 `../../.git/modules/<原 section 名>`，实际元数据继续归顶层 `JobsGenesis/.git/modules/`。旧的顶层直属工作目录位置已替代（superseded）；下列适用路径按新位置维护，macOS 内部仍按第十节十工程单仓约束，不恢复历史子 Git。
- 命名决策：来源为用户于 2026-10-20 明确要求“改为 WindowsOS@Extension，关联性的都改”；状态：已确认；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`；创建 / 更新：2026-10-20。旧目录名 `Windows@Extension` 已替代（superseded），下列适用路径按现名维护。父仓 `.gitmodules` 的 section / path、本地注册、gitlink 及 `.git/modules/WindowsOS@Extension` 已同步；源码头、两端文档、下载清单和 SourceTree 收藏路径一并更新。远端真实仓名仍为 `WindowsOS_Extension`；原有提交、分支、远端与未提交内容保留，未创建提交或推送。
- 来源：用户于 2026-10-18 明确要求；状态：已确认（双端范围与目录命名）；创建 / 更新：2026-10-18。Windows 开发人员同样需要开发右键菜单，工程固定放在 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`，与 `MacOS@Extension` 平行；不能把 Windows 源码塞进 macOS 子工程。
- 已替代（superseded，2026-10-18）：初版仅将十项功能做成独立开关，但运行代码、安装与状态仍属于整体；用户明确指出这不符合 macOS 侧的功能解耦思想，不能将“独立勾选”当作“独立工程”。
- 当前约束：用户于 2026-10-18 明确确认，Windows 每个右键功能必须有独立工程目录、业务源码、安装 / 卸载入口和运行状态；总入口只展示安装面板、选择若干功能并编排各自的安装器。单个功能目录可完整拷走独立安装，不依赖总入口或其它功能；纯基础设施可以受控内嵌，不能把集中业务脚本复制十遍冒充解耦。共十包，保留 PowerShell 5.1、当前用户注册和 Windows 11“显示更多选项”边界；Visual Studio 承接 Xcode，CocoaPods 不提供。十个功能包尚未分别登记独立 Git 子模块或远端，Windows 真实桌面验收仍待执行；最新实现与验证以工程 README 为准。
- 来源：用户于 2026-10-18 明确要求新增 Gitee `main`、保留 GitHub `origin` 并关联父仓；状态：已确认，远端推送及本地关联已验证；适用目录：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`；创建 / 更新：2026-10-18。本仓保留 `origin = https://github.com/JobsKits/WindowsOS_Extension.git`，新增 `gitee = https://gitee.com/JobsGo/WindowsOS_Extension.git`，本地 `main` 继续跟踪 `origin/main`，Gitee 目标为 `main`，不另建本地分支。父仓 `JobsGenesis` 以 `path = OS@Extension/WindowsOS@Extension`、`url = ../WindowsOS_Extension.git`、`branch = main` 登记子模块，使用官方 `absorbgitdirs` 将元数据归集到父仓 `.git/modules/WindowsOS@Extension`。原先整个 Windows 目录未登记的状态已被本条替代（superseded）；父仓关联及配套说明当前仅在本地，尚未提交或推送。
- 已替代（superseded，2026-10-18）：原“仅处理根 README、19 项回归、不推广其它仓库”的实验范围，在用户实测确认后被授权推广方案替代；现行跨仓工作流见 [[30-工作流决策/工作流决策#十五、Markdown 动态目录过滤器|Markdown 动态目录过滤器]]。
- 当前状态：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension` 使用 `.jobs-markdown-toc/` 的自包含工具和精确清单，共管理 22 份含标签说明（2026-10-21 按实际清单复验）；`Scripts/MarkdownToc.mjs` 保留同源码兼容入口，CI 继续用此入口核对清单全部原始索引内容。根 README 和 `Scripts/README.md` 说明动态目录、首次接入、日常暂存和安装 / 卸载边界；用户要求的 `Scripts` 目录用途说明已补齐。最初接入时转换器 38 项、部署器 8 项隔离回归通过，真实索引未改、未创建提交或推送；后续 CI 修复与发布见下条，远端折叠与 Windows 真实桌面仍按各自环境单独验收。

- <span id="windows-ci">Windows CI 验证基线</span>：来源为用户于 2026-10-21 明确授权修复并提交推送至 GitHub，持续到 CI 通过；状态：已实现并验证；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`。目录过滤器及兼容入口以 `bigint dev/ino` 比较目录身份，解决 Windows 路径大小写误判，保留父仓 / 嵌套仓保护；PowerShell 参数探针显式 UTF-8 输出，5.1 JSON 数组先赋值再展开；FVM 测试用字面路径 API 创建真实文件 / 目录及悬空链接，保留特殊字符覆盖。工作流未取消时继续执行全部独立检查，任一步失败仍整体失败。历史提交 `f11ce70` 已推送 GitHub，[运行 39457788523](https://github.com/JobsKits/WindowsOS_Extension/actions/runs/39457788523) 在 Windows PowerShell 5.1 下全部 16 组检查成功，用时 3 分 9 秒；22 份目录索引与工作区往返通过，本地 40 项 TOC 回归通过。Windows 桌面菜单及 FlutterRunner `-Native` 验收仍独立执行，不由此 CI 结果替代。创建：2026-10-21；更新：2026-11-15。

  - <span id="windows-ci-20261115">最新远端通过基线（2026-11-15；需求 confirmed／GitHub Actions verified）</span>：用户本轮明确授权提交推送 CI 修复并继续验证；适用仓库仍为上述 WindowsOS@Extension。8 个提交、54 个 CI 修复相关文件从 `3a23ede` 收口至 `dacaeaf72376ef5c9faed84d248e52a153343be7`，仅推送 GitHub `main`，未推送 Gitee 或父仓；SDK 路由、目录过滤器等既有／并发未提交内容保留。原失败运行 43673958394 的历史记录见下项。

    - 最终实现包含实际 Label 首选尺寸、语言夹具隔离、UTF-8 BOM、绘图程序集显式加载、远端 Invoke 严格白名单、本包私有依赖及 CMD UTF-8 夹具；fzf 改用显式 Process、严格 UTF-8 和取消状态处理；环境恢复按存在性区分空值与未设置；双端候选读取使用局部值并在单一 catch 中识别被包装的取消；ZIP 成员路径显式使用斜杠。工作流把 Runner 回归拆为独立 `runner-tests` job，逐脚本使用 `-File` 并核验退出码，避免负向控制用例的 LASTEXITCODE 泄漏。

    - [运行 43712724170](https://github.com/JobsKits/WindowsOS_Extension/actions/runs/43712724170) 对应最终提交，状态 `completed/success`；`runner-tests` 用时 28 秒，Windows PowerShell 5.1 实际完成 457＋54 条断言；`test` 用时 254 秒。工作流 45 个命名运行检查步骤全部成功，0 失败、0 跳过；页面 Summary 为 Success、总用时 4 分 18 秒。证据保存在 `/Users/jobs/.codex/visualizations/2026/11/15/01a1ddc3-cde4-7302-b0ec-2ddabe1e4009/windows-actions-ci/` 的 `run.json`、`verification.json`、`workflow-success.jpg` 和 `delivery-audit.json`。该基线只证明工作流实际执行的 Windows 5.1 脚本、WinForms 和 MSVC 自动检查通过；不表示各脚本可选 `-Native`、真实 Explorer 注册／右键菜单逐项操作、Windows 11 ARM 桌面或真实 SDK 业务已验收，既有实机待验边界保留。

  - Actions 后续运行 43673958394 的初轮排查（2026-11-15；日志 observed／本机 scoped-verified）：用户报告[运行 43673958394](https://github.com/JobsKits/WindowsOS_Extension/actions/runs/43673958394) 的 `b97d22f` 仍失败。上轮 MSVC 构建与原生菜单探针已在该运行通过，剩余 8 步涉及新增自有脚本缺 BOM、面板实际 Label 高度／系统语言夹具、远端选择专用 Invoke 未登记覆盖、新快捷入口包夹具依赖、CMD 测试输出代码页、fzf stdin BOM 及虚拟设备跨场景函数代理。已分别补 BOM；标题按 Label.GetPreferredSize 测量并同步 36 份副本；选择计数测试隔离英文并按当前语言核对；严格白名单仅保留 Git 远端 Invoke；补本包私有依赖；以 UTF-8 子进程记录实际 cwd；fzf 保存／恢复输入编码并去 BOM；用真实临时配置变化代替身份函数代理且精确校验失败原因。本机 workflow 对应 43 份 PowerShell 测试全部通过，494 份脚本 Parser／BOM、25 包基础设施一致，96 份文档往返通过。该初轮阶段 Windows PowerShell 5.1 原生验证尚未完成：既有 Windows 11 ARM 虚拟机经用户解锁，但剪贴板不可用；拷贝粘贴选项已开启，Tools 无正常安装记录且宿主安装镜像校验附件缺失，官方 ARM Tools 光盘已准备，安装／重启／原生回归仍待完成。该阶段未提交、推送或修改远端；检测到目录过滤器并发改动，已保留。后续发布及远端验收以本节最新基线为准，初轮验证边界保留。

  - Actions 运行 43390408228 的本地排查（2026-11-13；需求 confirmed／日志 observed／本机 scoped-verified）：用户报告[运行 43390408228](https://github.com/JobsKits/WindowsOS_Extension/actions/runs/43390408228) 失败；对应 `934e146` 有 12 个失败步骤。已修 19 份原生 `Build.ps1` 的响应文件物理行边界（`/link` 只接收同一行后续参数），修复面板动态闭包访问模块私有函数并同步同源副本；测试补齐 SDK 依赖、机器版本字段／菜单数量及 .NET Framework stdin 无 BOM 编码，父编码恢复。工作流 checkout／setup-node 升至使用 Node 24 的 v6，接入 `Tests/NativeBuild.Tests.ps1/NativeBuild.Tests.ps1`。本机 PowerShell 7.6.9 下 workflow 对应 43 份 PowerShell 测试、43 项 Markdown 回归、94 份文档往返、483 份脚本 Parser／BOM 及 24 包基础设施一致性通过。虚拟设备启动测试另加强真实临时文件身份替换与场景诊断；原 Windows PowerShell 5.1 失败具体根因尚不能在本机复现，不能将此项或 MSVC／WinForms 表述为 Windows 已通过。未提交、推送或在 GitHub 重跑，历史远端通过基线继续独立保留。

  - 当前回退与本地修复（2026-10-30，日志 / Git 历史及本机回归 verified）：用户报告工作流失败；`ce3494b` 的[运行 40994050697](https://github.com/JobsKits/WindowsOS_Extension/actions/runs/40994050697) 首项目录测试失败 4 项，后续检查跳过。历史 `08e4178` 将目录身份判断及其测试回退为路径字符串比较。当前已在 `Scripts/MarkdownToc.mjs`、`.jobs-markdown-toc/MarkdownToc.mjs` 恢复身份判断，测试覆盖两入口和父仓保护；工作流 43 个独立步骤仅在 checkout / Node 成功且未取消时继续收集结果，失败仍整体报错。本机 Node 26 的 43 项测试、73 份文档索引 / 往返、YAML 与条件检查通过，368 份 PowerShell Parser / BOM 和 23 包基础设施一致；不等同 Windows 5.1 / MSVC 全量验收。本轮未获提交推送授权，修复尚未提交、推送或在 GitHub 重跑，旧 `f11ce70` 仅为历史通过基线。

- <span id="windows-local-regression">Windows 本地回归基线</span>：来源为用户于 2026-10-21 要求安装 PowerShell 后测试 Windows 侧右键菜单；状态：本地修复及自动回归已验证；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`。Homebrew 当前使用 `brew install powershell`，本机为 `7.6.7`。当前十五包（含独立 `JobsFlutterSdkInspector`）；已补齐包数断言、SDK 入口模拟与专项 CI 入口，修复 `^0.x` 上界、重复环境约束取值和十五项短屏布局。13 组 PowerShell 回归共 1,322 断言、98 份 Parser / BOM、十五包基础副本一致性、28 个 C++ 项目识别夹具、38 项目录回归及 23 份文档往返通过。该结果来自 macOS，不覆盖 Windows PowerShell 5.1、WinForms、真实注册表 / argv、Explorer COM 菜单或 CMD 后台生命周期；原 Windows CI `f11ce70` 基线保留，本轮改动未提交推送。创建 / 更新：2026-10-21。

## 七、<span id="flutter-version-manager">双端 Flutter SDK 版本管理</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-19 先要求 macOS 右键功能，随后明确要求同步实现 Windows 并放入平行仓库；状态：需求已确认，实现已落盘；适用范围：本仓与 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`；创建 / 更新：2026-10-19。两端功能目录均为 `JobsFlutterVersionMgr`，入口“安装/切换 Flutter SDK（FVM）”；保持一项功能一个独立安装单元，包含独立安装 / 卸载并接入总选择器。macOS 当前八工程十二项功能，八个工程均为独立子模块；Windows 当前十一包，新包尚未建立独立远端或子模块。
- 命名决策：用户于 2026-10-19 明确要求更名为 `JobsFlutterVersionMgr`；原名 `JobsFlutterVersionManager` 标为 `superseded`，以本节现行目录为准。两端目录、macOS 工程 / Scheme / 产品 / Bundle ID / URL scheme、安装映射、测试和文档同步更名；稳定业务标识保留。未安装的运行态与远端不作迁移。
- 用户确认的功能：先验证精确所选文件夹自身是 [**Flutter**](https://flutter.dev/) 项目，在终端体检实际工具链，查询官方历史及最新 SDK，通过 [**fzf**](https://formulae.brew.sh/formula/fzf) 单选，由 [**FVM**](https://fvm.app/) 安装或切换项目精确版本。macOS 通过 Homebrew 准备所需工具；Windows 复用健康工具，缺失 Git / fzf 经 WinGet，FVM 使用官方架构 ZIP 并校验 SHA-256。Windows 注册表菜单可见性不能据清单解析动态隐藏，运行第一步严格拒绝无效项目；保留当前用户注册及 Windows 11“显示更多选项”边界。
- 实现约束：只认根 `pubspec.yaml` 的 `dependencies.flutter.sdk: flutter`，排除注释、description、flutter_test-only、链接与非普通目录。官方清单失效时明确最新未知，仅提供已初始化缓存。健康工具复用，缺失 / 损坏层确认后只修一次并复检；fzf 按 Esc 取消，不设置全局 Flutter、不改变代理。版本操作跳过 pub get，成功需核对项目配置、SDK 链接和实际 Flutter / Dart。
- 交互决策：用户于 2026-10-19 在 `/Users/jobs/Documents/Github/JobsBaseConfig/JobsBaseConfig@JobsFlutterBaseConfigDemo` 实测后，明确要求去掉 macOS 独立管理 GUI，所有 SDK 操作在 Terminal 内进行。宿主仅作为 `LSUIElement` 后台 URL 转发与扩展初始化进程，不创建窗口、项目选择器或 Dock 图标；等待初始化与所有终端派发返回后自动退出。用户同时明确最终确认对调为直接回车执行安装 / 切换、任意非空输入（含空格）取消，EOF 停止；旧“最终回车跳过”已替代（superseded）。两端仅本功能同步此默认值，不改变依赖安装、fzf 取消和其它脚本的确认习惯。已打开的终端使用启动时的脚本副本，须重新右键启动才采用新交互。
- 点击链路：纯代码宿主没有 nib，入口 `main.swift` 显式强持有并挂接 AppDelegate；在 `willFinishLaunching` 注册 URL AppleEvent，再共用严格请求解码。Finder 动作在点击时重新查询所选项目或当前目录，不依赖菜单 `representedObject`。宿主启动、项目接收、Terminal 派发及退出状态追加到 `/tmp/JobsFlutterVersionMgr.log`；业务日志仍由终端脚本在首屏确认后建立。
- 配置保护：在私有 inspection 影子配置目录查询目标自身的 FVM context / cache，防止继承父项目缓存；精确根 `.fvmrc` 合并保留字段，迁移时去除旧 `flutterSdkVersion` 别名并关闭 `updateMelosSettings`。写前快照和并发校验，拒绝 FVM 已知写入位置的外部链接；FVM 成功后先核验真实版本，再补回其序列化剥离的原字段。失败保留现场和快照，不伪称事务回滚。
- 仓库关系：用户随后明确要求新增 Gitee、推送并关联父仓。macOS 新工程原先由父仓作为普通目录维护的状态已被替代（superseded）；现子仓位于 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsFlutterVersionMgr`，保留 HTTPS `origin = https://github.com/JobsKits/JobsFlutterVersionMgr.git`，新增 `gitee = https://gitee.com/JobsGo/JobsFlutterVersionMgr.git`，本地及两端均用 `main`。父仓登记 `path = JobsFlutterVersionMgr`、`url = ../JobsFlutterVersionMgr.git`、`branch = main`，已用官方 `absorbgitdirs` 归集元数据。子仓 `e0b4b5c`、父仓 `a259b48` 已按子先父后推送两平台；未发布 Windows 此次改动或提交更上层 JobsGenesis。
- 目录边界：本地 `[toc]` 是正常编辑形态。原普通目录曾由父过滤器接入；交付后初始化独立 Git，不会继承父仓的 local 配置，须按新 Git 根独立接入。现子仓自带 `.jobs-markdown-toc/`、精确属性与五份清单，父仓只管理自身四份文档，真实原始暂存 `check` 与工作区字节往返 `verify` 均通过。父安装器测试移至父仓 `Tests/FlutterInstallerIntegrationTests.rb`，保证子仓测试可独立运行；目录渲染的平台实测不由这些检查替代。
- 验证基线：初始 macOS Debug / Release、签名深验、资源字节一致、原生路径 / 载体权限 / 退出清理及五项父安装映射回归（27 断言）通过。2026-10-19 点击修复与后台化后重新构建 Debug、深验签名和资源一致；在用户指定项目通过真实 Finder 右键确认请求送达 Terminal，后台宿主派发后正常退出，原生隔离测试和二十二项业务（169 断言）通过。用户已自行安装并进入终端操作，原“未安装扩展”的初始状态已过时；本轮更新已有 App，本轮修复未提交推送。Windows 最终确认对应 69 条夹具断言、修改文件 Parser / BOM / CRLF 与目录往返通过，真实 Windows 桌面仍待实机验收；SDK 下载、选版与项目兼容性不由这些检查替代。

## 八、<span id="git-pull-dependency-submodules">Git 拉取与 Flutter 依赖提取子仓关联</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-19 已建立两个独立子 Git，并明确要求关联父仓、补齐 README 目录过滤器；状态：已确认并完成本地接入；创建 / 更新：2026-10-19；适用根目录：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`。`JobsGitPuller`、`JobsFlutterDependencyExtractor` 均以同名 `path`、`../<真实仓名>.git`、`branch = main` 登记，元数据经官方 `absorbgitdirs` 归集。此前父仓普通目录的描述已替代（superseded）；父仓现有十个独立子模块、十四项功能。
- 两新仓保留本地 `main`、HTTPS GitHub `origin` 及 HTTPS Gitee 远端；Gitee 远端别名实际均为 `main`，与本地分支同名但职责不同，不自动改名。父仓只记录固定提交，不重复跟踪源码；原有八个子模块的提交指针保持不变。
- 目录分别归实际 Git 根管理：Git 拉取子仓五份、依赖提取子仓六份（均包含工具 README），各自携带 `.jobs-markdown-toc/` 与精确属性；父仓移除原跨界 Git 拉取条目，仅管理自身四份。工作区往返、临时索引整文件暂存 / 原始 blob 检查 / 检出字节还原通过；真实子仓索引保持接入前版本，首次发布须由用户整文件暂存全部清单文档及工具后运行 `check`，不能把临时索引通过等同于已发布。
- 总下载清单、安装器与原生选择器同步十工程 / 十四功能，缺失子工程走统一下载补齐；总卸载覆盖九宿主，复制 Git 地址仍用子仓专用卸载。九项隔离集成回归（50 断言）、三个入口语法与 Swift typecheck 通过；本轮未执行真实安装、注册、提交或推送。

## 九、<span id="flutter-dependency-extractor">双端 Flutter 第三方依赖提取</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-19 明确要求；状态：需求已确认，实现已落盘；创建 / 更新：2026-10-19；适用范围：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsFlutterDependencyExtractor` 与平行 Windows 仓库同名独立包。右键入口为“提取 Flutter 第三方依赖”，各自独立安装 / 卸载并接入总面板；菜单注册与原有功能分离。
- 用户确认的交互：提取终点支持输入或拖入，直接回车采用系统桌面；macOS 另交付桌面同名脚本文件夹 `【MacOS】提取Flutter第三方依赖.command/`，包含同名 `.command`、`ExtractFlutterDependencies.dart`、`README.md`，整体复制后可脱离 Finder 扩展运行。
  - 导入目录输入（2026-10-28，用户根据真实 Terminal 输出确认）：空回车必须持续重新询问，不得退出；此要求替代导入入口原“回车取消”行为，仅适用于依赖目录输入阶段。`Ctrl+C` 或真正 EOF 仍退出，不能 EOF 忙循环；最终 `YES` 写入确认保持原语义。Finder 载体会复制当次脚本，更新后已打开的旧终端须退出并从菜单重新发起。
  - 跨机同项目恢复（2026-10-28，用户真实快照实证）：目录粘贴末尾可能带 ASCII 空格、NBSP / 窄 NBSP，先保留真实存在的原路径和转义文件名，再尝试清除外侧粘贴空白，不能误判为缺少清单。目标 `pubspec.yaml` 已有覆盖仅在整个原始覆盖区与导出证据逐字一致（包含嵌套 Git URL / ref / path）时允许恢复为本地 path；原 pubspec 不改，不同覆盖及独立覆盖文件中的同名项仍拒绝。真实 313 包快照在临时目标完整导入并逐文件核验 26,564 个文件 SHA-256；已安装入口针对真实项目预检和取消通过，原项目未写入。证据在本仓 `work/AitoDependencyImportValidation-20261028/`。
- <span id="flutter-dependency-import">导出与导入配对（2026-10-28，用户需求 confirmed）</span>：双端统一 Flutter 工具组在提取后增加“📤 导入Flutter第三方依赖”（动作 `import-dependencies`），终端 / CMD 手输或拖入完整导出目录，完整识别清单、包目录、名称、版本及目标声明后才显示计划，精确 `YES` 执行。实现只为独立 Flutter 项目恢复已声明且与快照一致的依赖，原样复制到 `vendor/flutter_dependencies/<本次目录>/packages/`，增量合并 `pubspec_overrides.yaml`；原文件逐字备份，同名覆盖冲突拒绝。目标 Pub workspace 根和成员均暂不支持，不自动 pub get、不改全局缓存或第三方源码。双端聚合入口对导入允许没有 `lib/` 的合法 Flutter 根目录，其它动作原范围保留；只测 worker 会漏掉这类“菜单可见但分发拒绝”的故障。
  - 当前验证与部署：Mac 已在现有 `MacOS@Extension/work/JobsFlutterToolsDerivedData` 原路径构建、签名校验、登记并启用；原十九项按原顺序保留，仅追加导入。四份已安装资源与源码逐字节一致，使用已安装 App 内的分发器、完整 wrapper 和真实原生 Dart 跑五组 / 122 断言整链回归全部通过，覆盖真实导出、无 lib、拖入路径、确认、备份和取消零写入。安装前 App / 配置 / 登记备份在系统临时目录 `JobsFlutterImport-before-20261028-65282-14qcwgo`。Finder UI 工具间歇性 `cgWindowNotFound` 且 Terminal 控制被工具禁止，真实点击和终端输入整段画面仍未验收，不能把部署 / 脚本整链等同于 GUI 全通过。
  - Windows 使用真实 release→聚合入口→worker 的交互与参数回归通过；未完成 PS5.1 / CMD 拖入 / Explorer 实机验收。新增原生动作须安装并勾选，旧驻留 DLL 不认识新 token 时还需重载 Explorer，稳定指针只支持旧 DLL 已知动作。原导出行为保持，本入口补充本节“导出不生成覆盖配置”的后续导入步骤。
  - 用户于同日要求独立重新回归后，发现独立 / 聚合提取副本漂移：初检独立 35/35、聚合 33/35。现六份提取源码统一告警跳过链接策略，并保留 `excludedRelativePaths` 与新字段等值兼容；导入预检显示提取告警数量和原清单路径，保留源清单原字节。Mac 已重新原路径构建部署，配置逐字保留。修复后各提取引擎 37/37、源码 / 已装导入各 35/35、完整脚本链路各 5 组 / 122 断言、三上下文 Pub 离线解析各 8/8，真实复制权限失败保护通过；初检失败日志与修复后结果分开保留。
  - 本轮整体状态为部分通过：`SingleFeatureManagerTests` 的管理入口数量仍预期 30 / 实际 29，`JobsFlutterDependencyExtractor` 尚保留旧安装 / 卸载两入口；该测试未被 HEAD 跟踪，不能声称已证明历史基线，也不能把其它专项通过写成整体全绿。报告与原始命令 / 退出码 / 日志 / 哈希位于本仓 `work/FlutterDependencyRegression-20261028/REPORT.txt` 及 `summary.json`；Windows 结果来自 Mac / PowerShell 7，GUI 与 Windows 原生验收边界保持。
- 现行实现：两端共用无额外包依赖的 Dart 引擎，交叉核对 `pubspec.lock` 与 `.dart_tool/package_config.json`，复制 hosted / Git / path 的实际锁定 Pub 源码、资源、包内平台源码与许可证，包含直接 / 间接 / 开发依赖。Workspace 核对真实成员声明及嵌套成员链，支持标准块 / 行内列表与 `*`、`**`、`?`，仅选中项目依赖闭包；不将 Flutter / Dart SDK 或 CocoaPods / Gradle 另外下载的原生缓存包含在源码归档内。
- 保护边界：只读项目和缓存，不自动 pub get / 下载工具；解析缺失、陈旧或版本不匹配时停止。输出每次独立命名，包含 `packages/`、`manifest.json`、原始项目 YAML / 锁文件及 README，完成后原子改名；失败不报告完整成功。目标不能落在项目或包内，包内有效链接物化。2026-10-28 根据用户另一台 Mac 的失效插件链接日志完成修复并隔离验证：排除 `.plugin_symlinks` 与三桌面平台的 Flutter ephemeral 生成目录（含嵌套与链接别名），无法解析、包外、循环或指向排除目录的链接跳过并记录终端及 `manifest.warnings`；旧“包外 / 循环链接整批拒绝”行为已替代（superseded）。真实包根、普通源码或特殊文件错误仍失败。原始配置可能包含私有地址或本地路径，分享前检查。
- 资源部署与当前验证（2026-10-28，代码本机已验、另一台电脑待验）：Mac 独立引擎、三件套、聚合菜单及 Windows 独立 / 聚合共五份引擎逐字节一致；Mac 主源与聚合副本各 37 项回归通过，Shell 49 断言与 Dart 静态分析通过。当前右键使用已安装 `JobsFlutterTools` 的资源，另一台 Mac 需取得当前源码并安装 / 更新，再从 Finder 发起新请求，旧临时 `launch.zsh` 不刷新资源；独立运行可整体复制三件套。本次未安装扩展、提交或推送，未执行 Windows 原生回归。
- 验证基线：33 项隔离提取回归、macOS 交互 49 断言及总安装映射 50 断言通过，独立 `.command` 经真实本地 Dart 完整运行；macOS Debug 隔离构建与深度签名验证通过，Windows 脚本 / 打包夹具通过，真实 Windows 桌面和本功能 Finder 签名加载仍待实机验收。本轮未执行真实扩展安装、提交或推送；子仓关联状态以前一节为准。

## 十、<span id="single-repository">十个扩展工程统一单仓管理</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-20 明确表示已删除本仓名下全部子 Git 远端，并要求将工程归为一起管理、完成剩余收尾；状态：用户决策已确认；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`；创建 / 更新：2026-10-20。
- 现行结构：十个扩展工程都是本仓普通源码目录；不再登记本仓内部 `.gitmodules`、gitlink、各工程 `.git` 和本仓 local 的对应 `submodule.*`。原第四、七、八节的十子仓关系标为 `superseded`，不得再初始化、下载或重新关联那些已删除的独立远端。
- 一个功能一个独立安装单元的约束继续有效；宿主、扩展、Scheme、Bundle ID、独立构建 / 安装 / 卸载入口均保留。总安装器只使用随本仓取得的源码，工程缺失时提示重新取得完整仓库并停止。用户已移除本仓三份子模块维护入口，不恢复这些入口。
- 文档目录过滤器收口为仓库根的一套工具、精确清单和 local 驱动，各工程含有效 `[toc]` 的说明归根清单管理；不再按旧子仓边界漏管，也不在普通工程目录安装独立 Git 过滤器。构建产物及个人 `xcuserdata` 留在磁盘并忽略。
- 迁移保留旧历史、索引、配置及未提交源码；旧子仓元数据已完整归档至 `/Users/jobs/.codex/backups/MacOS-Extension-single-repository-20261020-Ycdgru`。通过导入旧索引 blob / mode 将源码归本仓跟踪，原未暂存修改与六份未跟踪 Swift 文件保持各自状态。未授权提交、推送或改变本仓对外层 `JobsGenesis` 的既有关联。
- 验证：内部关联均为零；198 份迁移索引与旧 blob / mode 一致，171 份非文档业务文件字节不变，十份旧历史完整性通过。31 份文档本地标签 / 往返及隔离索引检查通过，完整源码导出后十工程配置齐全，安装器 11 项 / 71 断言与语法检查通过；README 折叠目录和单仓章节已作本地渲染预览。未运行真实扩展安装或远端发布。

## 十一、<span id="windows-selection-panel">Windows 安装与卸载面板对齐</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-20 明确要求 Windows 文件夹对标 MacOS@Extension，提供安装面板和安装 / 卸载两份脚本；状态：需求已确认；创建 / 更新：2026-10-20；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension`。
- 根目录中文入口为 `【Windows】🧩安装资源管理器扩展.cmd`、`【Windows】🧩卸载资源管理器扩展.cmd`；保留英文兼容入口与 `Configure.cmd`。总入口继续只编排十三个独立包，各包安装、卸载和状态边界不变。
- 原生面板提供全选 / 全不选，固定无滚动，按工作区使用单列或双列；安装每次默认全选，空选安装 / 卸载按钮禁用且回车不能绕过，取消或关闭不执行操作。Install 只安装所选并保留未选的已有功能，Configure 保存完整启用状态、允许全不选关闭全部，Uninstall 仅移除选中的已安装项。
- 所有根 `.cmd` 支持 `-Preview`：标题标记仅预览、按钮返回选择，不部署、不写状态或注册表；卸载预览可展示全部十三项，真实卸载仍只列已安装项。Windows 实际桌面显示、键盘及注册表行为须单独验收。
- 验证基线：macOS 便携 PowerShell `7.4.6` 下，面板布局 / 操作计划、包架构、清单与注册计划合计 620 个断言通过，84 份 PowerShell 语法 / BOM 检查和十三包模板一致性通过；38 项文档目录回归、20 份工作区文档往返通过。WinForms 控件事件、原生参数及真实注册表分支尚未在 Windows 执行，不把本地结果等同于 Windows PowerShell 5.1 桌面验收；本轮未提交或推送。

## 十二、<span id="flutter-project-runner">双端 Flutter 项目右键运行</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="flutter-unified-device-menu-20261115">Flutter 统一虚拟设备菜单、逐行体检与运行展示</span>：来源：用户于 2026-11-15 在本聊天明确要求并持续补充；状态：需求 confirmed／源码隔离验证 scoped-verified，真实运行验收单列；创建／更新：2026-11-15；适用仓库：`/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`，覆盖 MacOS／WindowsOS 独立 `JobsFlutterRunner` 与聚合 `JobsFlutterTools` 的运行入口。

  - 菜单：根层使用“目前已有的真实移动端设备”“移动端虚拟设备”及包含桌面／Web 的“其他运行目标”，真实设备组按设备证据排除模拟器。新建和启动合入虚拟设备入口，按 iOS／Android／Harmony 分系统下钻；Windows 不显示 iOS。各系统内先列已有实例，最后一项为“新建对应系统虚拟设备”；已有实例直接复用／启动，新建成功按本轮有效回执承接同一设备并运行。移除“取消本轮运行”行，保留 Esc／Ctrl+C 取消、子层左键逐层返回和列表重新加载；新建不是空清单下未经选择就执行。
  - 体检与准备：逐项换行展示环境检查，成功前置绿勾、失败前置红叉，缺失原因保留正文。同轮首查完整展示，后续真实复检只展开状态或详情有变化的平台；未变化的鸿蒙插件清单不重复，工程、SDK 身份或 FVM 声明切换后重新完整展示。仅缓存展示快照，不复用健康结论或省略所选平台门禁（2026-11-15，用户日志反馈 confirmed；Mac 33组254断言及包内5组29断言、Windows体检126／鸿蒙准备98断言通过；本机资源已备份同步并严格验签，Windows原生另验）；本次目标必需项在当前流程自动准备并复检，就绪后继续当前工程。其它平台的准备是独立可选项，回车可后台准备、其它输入跳过；后台任务保持单独日志和环境边界，不切换当前运行平台、不改选设备、不阻塞已就绪目标。取消、明确许可／权限问题和不可修复失败仍按原边界停止，不能以后台启动或目录存在冒充环境通过。
  - 2026-11-17菜单与运行补充（来源：本聊天用户截图及失败日志，需求 confirmed／限定验证 scoped-verified）：macOS 最终只剩一个业务叶子时移到 Finder 父菜单，直接暴露‘从终端运行 Flutter Demo’；多动作仍分组。Windows Dart 入口保持既有父级直达。设备行只显示人类可读名称，隐藏传输标识，并以选中序号映回完整设备 ID，重名不得串选。首次平台体检前先校验并用所选 SDK 修复公共依赖索引，修好后重做体检与指纹，不因旧 SDK 索引错误而误装无关平台；公共修复失败停止。Android 许可校验要求命令退出 0 及官方末尾成功行，兼容有／无句点、CR／ANSI；不能自动代答许可或只凭退出码放行。多条体检原因使用真实换行，不输出字面 shell 引号。Mac已安装菜单实屏确认Demo顶层叶子；同一BoxDecoration.dart在原AVD无窗口受控运行、短时连接、热重载和app.stop／退出0已验，原窗口AVD退出原因及长期稳定性另列待验，不能沿用旧iOS结果推断。当前源码与验证分界见仓库‘项目相关报告/Flutter-Demo独立运行资产盘点.md’及Windows对应盘点；永久证据位于本机Codex备份目录flutter-demo-menu-20261117。
  - <span id="flutter-create-and-run-20261120">新建设备直达原 Dart 入口</span>：来源为用户 2026-11-19 的右键反馈和失败日志，2026-11-20 接续核对，状态 confirmed。运行菜单的固定返回由共用选择器提供，分组省去同义返回与“取消本轮”，保留 Esc／Ctrl+C。选定机型及系统后按[[#flutter-simulator-naming-20261213|现行命名规则]]创建，按本轮回执和设备就绪状态交接同一 Dart 目标，平台许可沿原流程。双端 fzf 查找与准备使用局部 PATH，体检仍复核工程、SDK 和所选平台。用户于 2026-11-20 明确 Windows 按已实测的 macOS 交互对照落实。Windows 新建设备就绪后跳过其它平台的可选准备，并校验原 Android AVD 名称与 serial 后交接。双端实现、部署和验证范围见 Flutter Demo 独立运行资产盘点。
  - 版本上下文：并列展示官网发布信息、本机实际 SDK 版本和工程 FVM 声明／绑定版本，并清楚标出它们的来源与未解析情况；本地只读记录、官网查询与工程约束各自核验，不靠执行未初始化 Flutter／Dart 来探测目标版本，也不为展示上下文升级或切换项目 SDK。官网暂不可达不能编造“最新”或误报本机／项目版本。
  - 展示：从运行入口到 SDK 下载、模拟器准备、构建运行的里程碑统一红色；URL 按[[10-用户画像/长期偏好#script-url-display|绿色下划线偏好]]展示；错误全文红色，日志标签前加合适 emoji 并保留原 `[会话]`／`[依赖]`／`[警告]`／`[错误]` 等可检索标签。下载进度与拆分写入继续可见，原始日志／机器输出保持纯文本且不回写展示样式。
  - 验证边界：设备菜单、精确回执与实例身份、返回／取消、体检准备分支、版本上下文和终端样式已做源码／隔离替身／PTY 回归；这些证据不等同真实 SDK 安装、原生模拟器启动或业务 App 运行。真实 iOS 已补验：原工程 `/Users/jobs/Documents/GitHub/JobsBaseConfig/JobsBaseConfig@JobsFlutterBaseConfigDemo` 与原模拟器 `88AD269D-2D0B-4A34-A49D-B121B74527DC` 收到 `app.started`，按本轮 app.stop 结束后 Flutter 与独立运行器均退出 0；原故障为 CocoaPods 拉取 HaishinKit 2.0.9 时 curl 18／early EOF，已补仅网络型依赖恢复且保留版本，未修改第三方源码。本机 `/Applications/Jobs自定义右键菜单.app` 内 FlutterTools 已备份更新，21 项资源与源码一致，包内 5 组 46 断言及内外严格深度签名通过；备份与独立实跑证据在 `~/.codex/backups/flutter-menu-environment-20261115.zhoXV2/`。Windows 源码 1038 条隔离断言、真实 fork／停止／锁／PID 保护及 AST／Job 编译通过，但 Windows 原生菜单、kernel32 Job、SDK 安装与设备运行仍未验。原有实例、数据、镜像及工程约束保全规则继续有效。

- <span id="flutter-virtual-device-launch">已有虚拟设备独立启动组与环境更新</span>（2026-11-12，用户截图及明确要求 confirmed）：**菜单布局已于 2026-11-15 标为 `superseded`，改用[[#flutter-unified-device-menu-20261115|统一虚拟设备菜单]]；本条环境更新、精确实例身份与数据保全约束继续有效。** 以下保留历史要求与验证：已有设备列表只展示已连接／已启动目标；“启动虚拟设备”独立为根菜单分组，子层提供启动已有 iOS／Android／鸿蒙模拟器，Windows 不显示 iOS，不把启动动作混在已有目标列表内。各层上下方向键选择、回车确认，非根层左键退真正上一层；搜索无结果时仍可返回。启动前在当前流程体检所选平台的宿主环境，有兼容正式更新先更新、缺失先获取配置，复检成功才列出／启动原实例；保留已有实例、数据与系统版本，真正运行 Flutter 时再做项目 SDK／平台／插件门禁，不为启动模拟器预先改业务工程。此条替代旧[[#flutter-device-groups|已有／新建两组及已有组内混启动动作]]的菜单布局。通用导航及虚拟设备环境规则已补强到 `jobs-macos-shell`，即时同步备份；官方许可、账号、权限或不可核验目录明确阻塞，不能把固定已知工具版本或认证错误当作已最新／就绪。

  - 鸿蒙漏显证据（同日，scoped-observed）：本机未发现可用 HDC／DevEco／CLT；残留运行日志记录官方 Flutter 3.47.8 无 HAP、工程无 ohos/。源与安装包原有三份发现资源一致，未发现这三份资源部署落后。代码有可复现漏显：HDC 定位依赖整套 SDK 预检、USB 查询失败时丢弃已有 HDC 结果；双端独立寻址及失败取证须分别处理。手机已拔，残留 USB 快照只有 Hub，不能证明当时手机的连接、调试开关或授权状态；开发者模式不代替 USB 调试及 HDC 授权，不把软件层修复当作真机复验。

  - Mac 实施与限定验收（同日，scoped-verified）：独立／聚合携带相同11文件启动包，原生JXA精确实例身份、SDK更新获取、iOS官方安装等待、fzf能力检查及错误／取消分类均接入。Runner85组537断言、聚合定向11组92、Android12组60、环境包两份各19组141、官方元数据基线两份各9组73及最后网络／授权／取消各4组49通过，真实fzf PTY与中文／空格／引号路径搬迁验证通过；所有实际SDK／Xcode安装及start动作均由fake和hostguard拦截。真实只请求官方公开版本说明与下载目录：兼容CLT公开版本6.1.1.300，匿名下载目录返回90910011；明确67停止且空收据，无SDK归档获取。Mac联合App先完整备份至 `~/.codex/backups/flutter-virtual-devices-20261112-20261112-19284-bwksz5/`，更新15项运行／发现／启动资源，字节、实际包内模块加载及内外严格深度签名通过；不重启Finder、不改业务工程，旧终端须重新从右键发起。当前版本是本轮观察值，程序通过官方正文接口动态核验，不把此数值硬编码为最新。

  - Windows 实施与限定验收（同日，scoped-verified）：已有／启动虚拟／新建分组，启动子层仅 Android／鸿蒙；精确 AVD／实例身份、正式更新、HDC 独立寻址及异常证据均接入，宿主准备不先改工程FVM。VirtualStart166、DeviceGroups221、Architecture785、Prepare92、Preflight76、Android30、Runner54断言、37份AST／BOM、93份文档及4项真实fzf PTY通过；最终HTTP临时失败自动重试与交互fzf拒绝默认文本降级的两份定向64断言通过。旧架构总量断言已按公共动作与内部闭包分层校验，此轮通过，替代前次只记录旧数量失败的状态。PowerShell5.1、Windows原生ACL／设备及模拟器交互未验；不把Mac上的PowerShell隔离测试当作Windows实机验收。官方账号／许可仍由本人完成，不读取浏览器Cookie；真实SDK下载安装、虚拟设备启动和业务App运行未执行。

  - 追加回归与修复（2026-11-13，用户要求再次检查；scoped-verified）：交叉基线通过后，独立边界探针又复现并修复四类缺陷：Android正式目录仅标题／截断／畸形及stderr错误误当无更新；菜单等待或长Flutter识别期间同名实例重建与serial复用误接；鸿蒙长项目准备后未重新核对原UUID／完整配置／HDC；Mac漏用ANDROID_EMULATOR_HOME。现双端校验完整目录，结构错误停止、不假绿；Windows在菜单前绑定卷号＋原生File ID，避免NTFS创建时间复用导致同路径同内容重建漏判；Mac补正确目录优先级。长等待结束后重核原实例与原serial映射，鸿蒙准备后再核原实例及原HDC目标；正常端口等启动期配置变化仍可通过。Mac独立／聚合共244组1644断言，Windows五套773断言均通过；独立探针确认异常拒绝、正常路径通过，鸿蒙上层长准备后六种异常全部拒绝。Windows文件ID提供器仅编译，未在真实NTFS调用；SDK与设备操作全部使用隔离边界替身，不当作真机／真实模拟器或Windows原生验收。

  - 本机交付（同日，scoped-verified）：先完整备份联合App到 `/Users/jobs/.codex/backups/flutter-regression-20261112-20261112-10635-avsbag/`，精确更新聚合Runner、启动环境主模块／JXA／README四份资源；15份运行资源与当前源码一致、内外严格深度验签通过，实际已安装包环境24组204断言及Android长等待1组21断言通过。变更源码20文件哈希与各作者清单一致，Shell Skill两态仍一致。验证记录为备份目录内 `regression-report.json`，证据在 `regression-evidence/`；旧终端仍须重新右键发起。未改业务工程，未下载SDK、启动真实模拟器或业务App，未提交推送。

- <span id="flutter-harmony-inline-preparation">鸿蒙选中后在当前运行流程准备环境</span>（2026-11-10～11，用户明确 confirmed／源码与隔离流程 scoped-verified）：用户拒绝只显示未就绪后引导另找入口。选中鸿蒙诊断设备或未就绪真实 OH 目标后，当前流程直接准备兼容正式 Flutter OH SDK、仅工具的 CLT、JDK、缺失 ohos/ 与依赖；项目 SDK 绑定先备份、核对本地 SDK 身份及 pubspec Dart／Flutter 约束，不改全局 SDK。平台生成在私有临时工程进行，只原子发布新 ohos/，已有残缺目录与业务源码不覆盖；官方许可由本人确认，不下载无关模拟器镜像。完成后复检，并按原 HDC／USB 身份只选择同一授权设备；失败／取消停止，不重放整个准备或改选其它设备。公司／第三方插件缺鸿蒙实现仍按逐行清单停止，不编造平台能力。此条 supersedes 旧“诊断项只查看后返回／另找配置入口”的行为，诊断标识本身仍不可当作 Flutter 运行 ID。SDK 获取保留有界单次及持续自动重试。准备内核随独立与聚合包分发，不能依赖开发机其它源码路径；本任务隔离验证，不等于已在真实工程下载／切换 SDK 或启动业务 App。

  - 运行准备验证（2026-11-11）：Mac准备13组80断言、Manager23组148断言、CLT工具模式及原设备精确匹配通过；Runner独立79组478断言、聚合定向10组56断言、体检／JXA／Hvigor21组153断言通过。Windows Prepare88、DeviceGroups191、Preflight76、Android30、Runner54断言及24个PS AST、88文档往返通过。Mac已安装菜单的完整准备资源闭包更新、差异及严格签名核验通过；最终备份同面板验收记录。未由本任务实际下载SDK、改业务工程或运行App；许可／设备授权／私有插件适配仍按实际检查。

- 插件缺项展示（2026-11-10，用户明确 confirmed）：鸿蒙诊断中的未适配原生插件按“一行一个”展示，不用逗号或顿号连成长串。双端独立／聚合运行前体检及手动体检已统一为逐行列表，检测逻辑保持；Mac 已安装资源更新及验签通过，Windows 隔离检查通过、原生未验。

- <span id="flutter-harmony-connected-visibility">鸿蒙已连接设备的独立发现与诊断展示</span>（2026-11-10；用户持续反馈未显示的需求 confirmed／实现 scoped-verified）：运行前健康门禁不能代替设备发现。双端独立／聚合已有设备列表额外读取 HDC 和宿主 USB 调试证据；当前 Flutter SDK 不支持或工程未适配时仍显示“鸿蒙 USB 设备（HDC Device）— 已连接，环境未就绪”。仅明确 HDC 产品／接口证据识别，普通华为外设与单纯品牌匹配排除；物理设备与已显示可运行目标按精确身份去重。诊断项选择后显示缺项及配置入口并可返回，使用独立动作标识，不设置或传递 Flutter 运行设备 ID，不启动 App。Mac 两份 Shell 各75项449断言、USB／门禁18项126断言；Windows发现门禁76、设备分组149、Android30断言及AST／文档往返通过。真实 `aito_ie` 列表由7项变为8项并包含当前手机诊断行；本机联合 App 已在 `~/.codex/backups/flutter-harmony-visible-20261110-MgpqDq/` 完整备份后更新4份资源，字节及内外严格深度签名核验通过。新右键请求才加载新脚本，旧窗口的重新加载只刷新旧实现的数据；鸿蒙工具链仍缺失，未宣称可运行，Windows原生USB／Explorer未验。实机标识只临时读取，仓内测试全部合成。

- <span id="flutter-run-health-gate">Flutter 运行前环境健康门禁</span>（2026-11-10；用户需求及目标平台策略 confirmed）：用户由鸿蒙手机未出现在设备列表提出，授权在 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 修改运行流程。设备选择前展示 iOS／Android／OpenHarmony 三端环境状态；仅本次所选运行平台的全部检查必须通过，其它平台缺项不阻断，Windows 上 iOS 标明不适用。实际 `flutter run` 前按目标复核，失败、超时或无法解析必须停止，不能只显示体检结果后继续；独立、聚合及一键配置的最终运行验证均适用。SDK／公共缓存准备与只读健康检查分开；检查本身不安装工具、不切换 SDK、不生成平台工程或接受许可证。实现与限定验证结果另记，不将体检通过当作业务构建、签名和真机启动已验收。

  - 实现与限定验证（2026-11-10，scoped-verified）：双端运行器及一键配置的最终运行已接入门禁，复用同源 SDK 的本地官方验证器并仅接受完整 JSON，避免公网诊断拖住健康平台；不修改 SDK／第三方源码。Mac Shell、JSON、Android、Swift 运输、配置运行及专项门禁隔离回归通过；Windows 门禁60、设备分组139、Runner54、Android30、配置58条断言及AST／文档往返通过。当前 `aito_ie` 的官方 Flutter 3.47.8 实测 iOS／Android 环境通过、鸿蒙缺项被拦截，未启动业务 App；3.38.4 本机源码依赖缓存不全时明确停止，不能宣称该 SDK 已验证兼容。本机联合 App 已备份至 `~/.codex/backups/flutter-run-health-20261110-o2QDGx/` 后精确更新7份资源，字节与内外层严格深度签名核验通过；安装资源的 iOS 正向门禁及鸿蒙反向门禁已验，新点击生效，旧终端仍用旧快照。Windows 原生桌面、完整业务构建／签名及鸿蒙设备启动未验，未提交推送。

- <span id="flutter-created-device-autostart">新建设备后自动承接原 Flutter 工程运行</span>（2026-11-06；用户明确需求 confirmed／源码与隔离验证 scoped-verified）：本条替代下条“创建后重新显式选择目标”的旧行为。用户以 `/Users/jobs/Documents/GitLab/flutter@aito_ie` 日志明确要求，缺模拟器时创建并启动后继续运行原工程，双端同步。Mac 独立／聚合与 Windows 独立／聚合现使用本轮私有回执交接精确设备标识，等待同一目标被 Flutter 识别后自动运行；取消、失败、无有效回执、平台不支持均不误选其它设备。Android 按 AVD／serial，iOS 按 UDID，Harmony 校验唯一实例端口、同实例 SDK 与实际 HDC 目标。Mac 两份 Runner Shell 各64项397断言、Android各12项60断言、JSON34项466断言、日志9项130断言通过；Windows专项321断言、导入内核双端各49断言通过，真实业务App及Windows原生菜单未验。本机 `/Applications/Jobs自定义右键菜单.app` 内 FlutterTools 五份脚本资源已先备份再更新，资源逐字核对与深度严格验签通过；备份为 `~/.codex/backups/flutter-run-handoff-20261106-20261106-92820-z20kqc/`，旧终端仍用旧快照。依赖目录确有 push-seres AAR/POM/module，导入器误过滤 descriptors 已修；工程 SNAPSHOT TTL 为0且私库返回502仍会使构建失败，不把导入文件数或 Gradle dependencies 的退出码0当作可完整离线运行。未提交推送。

- <span id="flutter-device-groups">运行设备按已有／新建分组并复用桌面创建器</span>（2026-11-06；用户需求 confirmed／源码与限定验证 scoped-verified）：用户以 `/Users/jobs/Documents/GitLab/flutter@aito_ie` 右键运行菜单为例，要求 fzf 区分目前已有设备与可新建设备，并补鸿蒙入口、复用桌面创建逻辑。双端独立 Runner／聚合 Tools 根菜单现分“目前已有的设备／新建设备”，子层支持返回；已有 iOS／Android 只启动现存设备，空清单不隐式创建。Mac 新建始终列 iOS／Android／Harmony，Windows 列 Android／Harmony；创建本机模拟器不以工程平台目录为门槛（该样本无 `ohos/`），实际运行设备继续按工程平台过滤。桌面原创建脚本及最小资源随包携带、同终端调用并保留原许可和确认；旧行为（superseded，2026-11-06，见[[#flutter-created-device-autostart|新建后自动运行]]）：流程返回后重新发现并显式选择目标；不将退出码0当作新设备已就绪的约束继续保留。Mac Shell 独立／聚合各59项341断言、Android各12项60断言、JSON34项466断言及Swift资源运输隔离验证通过；Windows374条隔离断言及29份PS语法通过，Windows原生与真实模拟器创建／业务运行未验。本机已启用的 `work/JobsFlutterToolsDerivedData/Build/Products/Debug/JobsFlutterTools.app` 已精确更新选择器与鸿蒙资源，深度严格验签、资源cmp及安装资源7项35断言通过；完整旧App备份在 `~/.codex/backups/flutter-device-groups-20261106-2vrXCx/`。新右键请求读取新版，旧终端仍使用旧快照；未提交推送。

- <span id="flutter-device-discovery-universal">设备查询前先准备公共SDK制品</span>（2026-11-05；用户故障排查授权 confirmed／源码与本机识别 scoped-verified）：`gsy_flutter_demo` 声明的 Flutter 3.38.4 在 `devices --machine` 之前隐式获取 sky_engine、flutter_gpu 和 patched SDK，机器模式隐藏进度，被运行器30／120秒查询超时反复终止；并非模拟器未启动。独立／聚合及 SourceTree 双位置的双端运行器现先以可见进度、原有选路及持续重试执行 `precache --universal`，再短时枚举设备；完整本地缓存检查通过时复用，未扩成全平台预缓存。Mac本机已补齐3.38.4公共缓存，真实设备查询识别原目标 iPhone 18 Pro；原3.47.9后台会话保留。Mac Shell 50项／273断言与JSON 34项／466断言、聚合关键路径及Windows PowerShell隔离回归通过；Windows原生、业务App完整构建未验，已安装Finder App未重建／重注册；不把源码修复当成已部署菜单。

- <span id="simulator-orphan-clean">iOS 模拟器实体与登记分开清理</span>（2026-11-05；用户要求 confirmed／限定验证 scoped-verified）：用户报告 Cleaner for mac 清理后运行器仍列出设备，要求接入 `/Users/jobs/Documents/Github/JobsGenesis/JobsConfigOS/【MacOS】🌍JobsMacEnvVarConfigs/scripts/clean.command/clean.command`。现场六台历史测试设备均缺 `device.plist`、其中五台目录已不存在；CoreSimulator 仍列出记录。Device Hub 同时处于仅真机过滤且分组折叠，不能用界面空白判断登记清空，尚无证据归因为系统升级。此前已按精确 UUID 关闭／注销六台，保留 Runtime。`clean` 现只处理默认设备集中的 iOS 残留：目录或定义确证缺失才进入；先保存清单和残留数据、复检并逐 UUID 注销，再确认登记消失。正常设备、仅 data 缺失但定义仍在、仅 Runtime 失配的设备均保留；不用 `delete all`／`delete unavailable`，不杀 CoreSimulator 服务。27 项假工具隔离验证、真实只读保留核验通过，源码与本机 `~/.JobsMacEnv/Scripts/clean.command/` 已备份同步；未执行真实完整 `clean` 或清空用户缓存／历史。

- <span id="all-sdk-acquisition-retry">双端右键所有 SDK 持续自动获取</span>（来源：用户于 2026-11-04 明确要求；状态 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建／更新：2026-11-04）：覆盖直接 SDK 下载、FVM、Flutter 首次调用补齐 Dart、平台组件及模拟器镜像等实际拉取路径；失败后无须干预持续重试，直到成功或用户强制结束，不以旧的 45 秒健康检查超时终止准备流程。环境验证成功前不得进入业务，许可证、权限和确定的本地错误单独处理。通用语义见[[30-工作流决策/工作流决策#sdk-acquisition-retry|SDK 获取规则]]，真实进度沿用下条要求；只使用已装 Runtime 的菜单不据此强制新增下载能力。源码更新不代表签名 App 资源已部署，管理面板安装／更新和实际菜单另验。 实现状态（2026-11-04，限定范围 scoped-verified）：双端已接入SDK获取、版本清单、首次补齐及目标平台预缓存；恢复、超时、主动中断、续传／摘要和关键文件就绪已做隔离验证。官方异步安装器保留许可／权限并自动复检；该前一阶段未重装已安装菜单或执行真实 SDK 安装，Windows 原生环境另验。同日后续全库选路及授权 SDK 恢复见下条记录。
- <span id="flutter-sdk-network-routing-coverage">GitHub 全库 Flutter SDK 网络选路与恢复</span>（2026-11-04；用户需求 confirmed，源码及限定验证 scoped-verified）：已按 `/Users/jobs/Documents/Github` 核对 64 个 Git 工作根、317 项候选（242 项自维护、75 项测试／生成／第三方排除），139 项实际 SDK 路由／委派目标已分类并给出调用证据。覆盖 OS@Extension 双端、SourceTree 双位置、JobsCommand@Flutter、JobsMacEnvVarConfigs、FlutterDemo 的 SG／Lym、Flutter 自维护 setup、Flutter／Swift 基座脚本、自有 macOS CI 及工程生成启动器。只做菜单、计划、导入改写或已验证原生 Dart 本地 IO 的路径不新增 SDK 下载。
  - 统一按[[30-工作流决策/工作流决策#flutter-sdk-network-routing|当前网络检测规则]]执行；不把本次较快 CFUG 固化为全局最优。28 份 Mac core 与 README、22 份共享命令适配及受控运行副本已核对；SDK 失败重试不新增业务重放，原项目恢复流程保留。首个 FVM 查询前的管理器 Dart、当前 SDK 与目标 SDK 分阶段准备；追加日志不继承外层“日志被替换”标志，取消先冻结完整自有子树防下载者重生，已有其它写者只等待。
  - 新增 SDK／入口／生成器／CI 隔离回归、语法和副本校验通过；核心 34 组 172 断言，自有 CI 本地 9 组 51 断言，原生 Dart 本地提取边界 14 断言。旧 Mac 全主体文本 parity 与旧 Windows 菜单计数断言的遗留差异另列，不能称全仓所有旧检查都绿。未执行真实 Windows 桌面或远程 CI；已安装 Finder App 本轮未重建／部署，需管理面板安装／更新，SourceTree 运行双副本已同步。未提交／推送。
  - 慢下载排查发现遗留写者与 SDK ZIP 损坏；经用户明确批准，已停止核验过的下载树、保留坏包，再在子进程临时 CFUG 环境恢复 `/Users/jobs/fvm/versions/3.38.4`。Flutter 3.38.4／Dart 3.10.3 及 engine stamp 已核验，原生日志约 198M／31 秒；这是该次网络观测，不是永久镜像偏好，未改系统代理或全局下载源。
- <span id="flutter-platform-doctor-repair">Flutter 按平台体检与补齐</span>（来源：2026-12-12 用户在 OS@Extension 任务中确认，适用于 Flutter 项目体检菜单，confirmed）。Android、iOS、Web、macOS、Windows、Linux、OpenHarmony 各有独立入口。先完成目标平台的检查，基础环境缺项在同一终端汇总并立即询问，直接回车执行补齐，然后重新检测真实状态。第三方插件适配等代码问题列为项目待办。

- <span id="flutter-sdk-visible-progress">Flutter SDK 下载必须可见</span>（2026-11-04，用户明确 confirmed）：适用于 `OS@Extension` 的 MacOS / WindowsOS 全部 Flutter 项目自定义右键菜单，包括独立入口、聚合菜单及一键配置中间接调用。凡涉及 Flutter / 鸿蒙 Flutter SDK 下载、FVM 安装和首次调用补齐 Dart / SDK 组件，都须在终端或既有 GUI 实时显示工具提供的下载详情 / 进度，同时保留日志；不得只把输出写入日志后让界面长期空白。保留真实退出码、超时、取消和机器输出解析；工具未提供百分比时不伪造。已打开的启动脚本快照与已安装资源不等同于源码已更新，源码验证与真实菜单部署分别说明。 用户于同日明确补充：下载前显示 Flutter 声明／实际版本、目标 Dart 的可信身份、engine 与系统架构，不能只显示 engine 哈希；共享 SDK ZIP 已有写者时等待并可取消，退出／超时清完整自有子树。网络选路统一遵循[[30-工作流决策/工作流决策#flutter-sdk-network-routing|当前网络检测规则]]。
- 来源：用户于 2026-10-20 明确要求；状态：需求已确认、源码已实现；创建 / 更新：2026-10-20。适用目录：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsFlutterRunner` 与 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/WindowsOS@Extension/JobsFlutterRunner`。两端都是独立安装单元并接入各自总面板；菜单为“运行 Flutter 项目”，只在精确 Flutter 根目录显示。
- 用户确认的交互：macOS 在 Terminal、Windows 在 CMD 选择运行设备并显示日志；关闭终端不影响后台 Flutter。macOS 选择 iOS 模拟器而没有可用设备时，直接内置原 `【MacOS】📱双击初始化iOS模拟器.command` 的型号 / Runtime 选择、创建及启动逻辑，不依赖原脚本的绝对路径。无 Runtime 时提示先在 Xcode 安装；不删除或关闭其它模拟器。
- 实现约束：按真实 `dependencies.flutter.sdk: flutter` 识别根目录，拒绝链接与普通 Dart / flutter_test-only；按项目已有平台目录过滤设备。复用项目已配置的 FVM SDK，否则使用 PATH Flutter，不静默切换已声明的 FVM 项目到全局 SDK。旧“已有 Android AVD 可启动、不自动创建”约束已由下条 2026-10-29 用户需求替代（`superseded`）。
- 来源：用户于 2026-10-29 根据 Finder 运行截图明确要求，并点名 SourceTree 双端入口同步；状态：需求 confirmed；范围为 `OS@Extension` 双端独立 / 聚合运行器及 `JobsCommand@SourceTree` 双位置。Android 与 iOS 使用“启动已有 / 缺失时初始化”交互：已有 AVD 可选，没有时内置型号、系统镜像选择与确认创建，不覆盖已有设备；按目标 AVD 名称 / serial 等开机并被 Flutter 识别后继续。Mac 复用已装 SDK / 命令行工具，确认后下载所选镜像与缺失运行组件；Windows 经确认沿既有内核准备工具链。源码与隔离回归、Mac 聚合 App 原路径构建及深度签名已验证，Windows 原生桌面和真实模拟器创建 / 运行另验。SourceTree 的项目 `setup.command` 优先策略保留，标准回退才进入随包运行器。
- 后台与控制：macOS 使用当前桌面会话的 launchd、私有 FIFO 和会话脚本快照；Windows 使用原生 detached 监督进程与专属 Job 持有 Flutter 子树。Flutter machine 协议支持日志、热重载、热重启、明确停止及重新右键连接；注销 / 关机不承诺继续运行。日志和状态保留在各功能的用户数据目录。
- 菜单边界：Windows 采用原生 C++ `IShellExtInit` / `IContextMenu`，非 Flutter 目标不插入菜单项，不能降级为静态菜单全目录显示后再拒绝。首次安装需已有 MSVC / Windows SDK 与系统 .NET Framework 编译器；编译成功后才注册，缺少工具明确停止，不自动安装编译器。Windows 11 经典菜单的“显示更多选项”边界保留。
- 验证边界：macOS 原生构建、深度签名、资源一致性、项目与路径隔离检查及终端 / JSON 测试通过；真实 launchd + 假 Flutter 已验证入口退出、HUP 后存活、日志增长、异常崩溃后重新启动、重连、热重载及停止。Windows 隔离 / 静态验证与真实 Windows 编译、Explorer 加载及 CMD 关闭后的实机验收分开记录；不能把当前 macOS 主机上的验证等同于 Windows 实机通过。未安装启用本功能、提交或推送。

## 十三、<span id="ios-simulator-creator">桌面右键新建 iOS 模拟器</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-20 根据真实桌面菜单截图明确要求，状态：已确认；适用范围：本仓全部 Finder 扩展。系统桌面空白菜单只加入“新建 iOS 模拟器”；该模拟器入口不加入普通文件夹背景或任何选中项菜单。其它功能保留文件 / 文件夹 / 项目的原条件菜单，桌面上选中的项目不受空白菜单排除规则影响。此前模拟器同时出现在普通目录与选中项的初版范围标为 `superseded`，按本条收口。桌面按系统目录与目录服务真实 Home/Desktop 的规范路径比较，兼容沙盒与链接，不按目录名猜测。

- 来源：用户于 2026-10-20 明确要求将 `JobsCommand@iOS/其他/【MacOS】📱双击初始化iOS模拟器.command` 逻辑写入 macOS 桌面右键扩展；状态：需求已确认，源码、隔离验证与真实桌面菜单显示验收完成；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`；创建 / 更新：2026-10-20。
- 独立普通源码目录 `JobsIOSSimulatorCreator`，菜单“新建 iOS 模拟器”，含宿主、Finder 扩展、独立安装 / 卸载并接总面板，不建子 Git。仅系统桌面空白可用，不要求 iOS 项目；普通目录与选中项不显示；唯一 `jobsiossimulatorcreator://simulator/create` 动作转交 Terminal，派发后后台宿主退出。宿主 / 扩展 ID 为 `com.jobs.iossimulatorcreator` / `com.jobs.iossimulatorcreator.findersync`。
- 自包含业务 `Scripts/CreateIOSSimulator.zsh` 随 App 打包，不依赖原目录；先选完整 iPhone / iPad 型号，再选去重后的可用 iOS Runtime，健康 fzf 优先、编号回退，秒级时间 + PID 和已有名称检查防同名。自述回车继续，最终回车创建、非空取消，无交互停止。右键入口省去旧清场，不关闭 / 删除已有设备，不装工具 / Runtime、不改代理或 xcode-select；失败保留新 UDID。`--help` / `--check` 只读。初版“先选系统再按兼容白名单筛机型”的策略于 2026-10-21 标为 `superseded`，按下一条平行核心决策收口。
- 来源：用户于 2026-10-20 反馈另一台 Mac 右键只显示 Duo、独立脚本正常，2026-10-21 确认独立脚本封装良好并要求与右键入口平行；状态：用户决策已确认、双侧核心已统一；适用范围：`JobsCommand@iOS/其他/【MacOS】📱双击初始化iOS模拟器.command/【MacOS】📱双击初始化iOS模拟器.command` 与 `JobsIOSSimulatorCreator/Scripts/CreateIOSSimulator.zsh`。独立脚本为规范源，两份完整脚本的 `Jobs iOS simulator core` 标记块逐字节一致，运行时各自独立，不 `source` 另一仓库或外置公共库；一致性回归防止分叉。独立入口保留既有清场 / Homebrew / fzf 封装，右键保持现有设备与调试会话；两侧只读入口都在前置写操作前分流。型号列表只取 Xcode 完整 `devicetypes` 中具名 iPhone / iPad，不按某个 Runtime 白名单、版本边界或家族字段提前隐藏，组合由 `simctl create` 最终判定，明确不兼容才回选。已观察本机 iOS 27.1 支持名单只有 Duo、27.0 有 62 种设备；完整名称清单有 45 种 iPhone / 43 种 iPad，不能将显示机型等同于全部组合可创建。目标机器需重新安装以更新 App 资源；未实际创建模拟器、未提交推送。
- 本机 Xcode 27.1 使用 `Contents/Applications/DeviceHub.app`，Bundle ID `com.apple.dt.Devices`；同时兼容同一 Xcode 的旧 Simulator 布局，不能只查旧 `Developer/Applications/Simulator.app`。Device Hub 打开后按设备名选中，不用未知深层 URL 参数。
- 平行核心验收（2026-10-21）：同一套隔离回归对两侧分别通过 33 项 / 206 断言，核心块字节一致，覆盖独立入口前置顺序与失败停止、只读绕过前置，以及完整文件复制到中文 / 空格 / 单引号 / `$` 路径后真实执行帮助。两侧真实 `--check` 都列出 88 种 iPhone / iPad；没有真实安装、清场、创建设备或重新部署右键 App，目标机器仍需取得新源码并重装以更新资源。
- 单次选择约束（2026-10-21）：来源为用户新电脑最初反馈“确认创建后再次弹出型号 / 系统列表，终端没有错误”；正常只应选择一轮。双侧核心已有显式重选门禁：泛化 `Unable to create a device for device type` 不判为不兼容，明确 `Incompatible device` 后也只有精确输入 `r` / `R` 才重选，回车 / 其它输入 / EOF 停止。宿主 `AppDelegate` 每次运行只接受首个合法创建请求，重复 URL 回调不再次派发，派发完成后也不重置。该阶段两侧各通过 38 项 / 279 断言、真实 AppDelegate 配假 Model 通过 26 条断言，生产宿主 Swift 类型检查通过。此前“现场根因待日志确认”的状态已被后续日志与默认组合决策取代（`superseded`）；门禁与去重保护保留。
- 回车默认组合（2026-10-21）：用户随后提供真实日志，确认默认 iPhone 18 Pro / iOS 27.1 返回 403 / `Incompatible device`，并明确要求一路回车能够创建。现仍完整保留型号，仅将存在确认支持的已装系统的型号优先，其次未知、最后全部明确不兼容；选定型号后排除明确不兼容的 Runtime，确认支持的版本优先、组内最新优先。有效非空 `supportedDeviceTypes` 匹配结论优先于机型通用版本范围，缺失 / 空 / 不完整名单不猜测为不支持，仅用有效上下限排除越界项。编号模式改为回车第 1 项，q / Esc / EOF 取消；fzf 仅对子进程移除默认选项环境变量，防止外部反转或筛掉推荐首项。旧“两个独立清单首项直接组合、编号回车取消”的策略标为 `superseded`。两侧真实只读体检完整保留 88 个型号，首选 iPhone 18 Pro / iOS 27.0；仅装 Duo 专用系统的夹具默认 Duo 且传统机型仍显示。验证：两侧各 53 项 / 376 断言通过，核心字节一致；包含外部 fzf 默认选项隔离及父 Shell 配置保留。状态：用户需求与现场原因已确认、源码与隔离验证完成；目标机器需重装后验证实际创建成功，未真实创建设备或部署、未提交推送。
- 注册成功必须对应当前 appex 精确路径，旧路径 `+` 不算成功；独立安装清旧 LaunchServices / PlugInKit 登记但保留旧 App 文件，注册新 App 后显式初始化。总安装映射支持小写宿主 ID 覆盖，原功能保留产品名推导；源码当前 16 功能 / 12 工程（含第十二节 Flutter 运行），总卸载继续保留复制 Git 地址的专用入口。
- 初版验证记录：Xcode 27.1 / 27A9275、arm64 Debug 双 target 构建、ad-hoc 深签和资源字节一致通过；业务 25 项 / 140 断言、原生 60 断言、独立安装 10 项 / 66 断言、父映射 19 项 / 108 断言通过，真实只读清单 / Device Hub 核验通过。未启用扩展、未重启 Finder、未真实创建模拟器；Xcode 自动登记的隔离产物已精确注销，真实菜单 / 权限 / 创建待安装验收；未提交推送。

- 桌面范围修复与部署验收（2026-10-20）：7 个原 container 扩展均屏蔽真实桌面，Simulator 隐藏全部 items / 普通目录菜单；其中“仅监控桌面”的中间方案已被后续实测推翻（`superseded`），以[沙盒桌面识别与实测验收](#ios-simulator-desktop-verification)为准；原 4 个 items-only 扩展不改。初轮 `Tests/DesktopFinderMenuTests.rb` 3 项 / 49 条 Ruby 断言及 165 条真实 Swift 菜单 / 点击 / 路径断言通过，Simulator 原生回归当时为 65 断言。8 个已安装工程已在原 `work/<工程>DerivedData` 增量构建、深签、精确路径注册启用，统一刷新 Finder 一次；其余 4 项 Jobs 注册与启用状态与操作前一致。此前“未启用、待安装”的初版状态已被本次用户安装及更新取代；尚未执行真实创建设备。更新前 App 与注册状态已保存在系统临时目录 `JobsDesktopMenus-before-20261020-63125-1pv3szu`，含激活审计；源码未提交推送。

### 13.1、<span id="ios-simulator-desktop-verification">沙盒桌面识别与实测验收</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-20 反馈真实桌面缺少入口后的本机诊断与 GUI 验收；状态：已实测确认；适用范围：`JobsIOSSimulatorCreator` 的 Finder 扩展；创建 / 更新：2026-10-20。扩展进程初始化日志证实，`FileManager` 的 `.desktopDirectory` 与 `NSHomeDirectoryForUser(NSUserName())` 均被沙盒重定向至容器 `Data/Desktop`；只监控该别名时，真实桌面菜单没有派发回调。此前把 Foundation 用户 Home API 当成真实 Home 来源的判断同样标为 `superseded`。
- 现行实现：用 [**Darwin**](https://developer.apple.com/documentation/darwin) 的 `getpwuid_r(getuid())` 取得真实 Home，真实 `Home/Desktop` 优先，保留系统解析的桌面别名；监控根目录 `/` 并兼容已知桌面路径，菜单生成与点击仍严格只接受桌面 container。监控根范围不等于开放普通文件夹菜单，全部 items 与普通 folder background 继续隐藏。已知桌面按完整路径做纯词法规范化及白名单匹配，命中不依赖 `stat`、目录存在、包标记或资源元数据可读；可解析符号链接只作为兼容，不把沙盒元数据失败当成隐藏入口的条件。
- 验收：真实桌面菜单截图 `JobsDesktopMenuOpen.png` 中本套扩展只显示“新建 iOS 模拟器”；2026-10-20 22:21:32（Asia/Shanghai）的真实 appex 日志记录 `Menu kind=1 target=/Users/jobs/Desktop candidate=/Users/jobs/Desktop`。根回归现为 3 项 / 49 条 Ruby 断言及 177 条 Swift 断言，原生回归现为 66 断言；覆盖根监控、模拟沙盒 Home 重定向、真实 passwd Home 优先、已知桌面元数据不可用，以及普通 folder / 全部 items 拒绝。最终重建部署后的仓库截图 `work/JobsIOSSimulatorDesktopMenu.png` 再次确认桌面只新增模拟器入口，`work/JobsIOSSimulatorFolderMenu.png` 确认普通文件夹菜单没有模拟器入口且保留旧通用项；实际桌面与普通文件夹菜单均已验收，全部选中项边界仍由隔离回归覆盖。未执行真实创建设备，不把菜单显示等同于 Terminal 自动化授权或创建流程已验收。

## 十四、<span id="flutter-packager">双端 Flutter 打包右键入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-22 指定 SourceTree 的 Android / iOS 打包脚本并明确要求，随后要求在 `OS@Extension` 增加鸿蒙打包且只在 Flutter 项目文件夹右键出现；状态：产品需求已确认，源码及本功能隔离回归完成；创建 / 更新：2026-10-22。适用目录为 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsFlutterPackager` 和同级 `WindowsOS@Extension/JobsFlutterPackager`。
- 两端菜单均命名为“Flutter打包”，一个独立包 / 安装单元，只在当前层 `pubspec.yaml` 确认 `dependencies.flutter.sdk: flutter` 的真实项目根目录显示；不通过扫描父子目录放宽范围。已接入各自总安装器，并保留本包独立安装 / 卸载入口，不新增子 Git。
- 终端内严格使用 fzf 选择 Android / iOS / HarmonyOS（鸿蒙）；Android 再选 APK、AAB 或两者，鸿蒙再选 HAP、APP 或两者，默认 release。原 Android / iOS 的 mode / flavor 与签名行为保留；鸿蒙只用工程默认 product / target，拒绝非空 flavor，避免适配 SDK 静默回退 default。先检查工具，再 pub get 和构建，失败立即停止；业务自包含，不依赖 SourceTree 路径。
- 鸿蒙需要已有 `ohos/build-profile.json5` / `ohos/oh-package.json5`、匹配的鸿蒙 Flutter SDK、HarmonyOS SDK 与健康 Node.js / npm / ohpm / hvigorw / Java；逐个检查 HAP / APP CLI 能力后才解析依赖。支持 `FLUTTER_OHOS_SDK` 显式选 SDK、`OHOS_BUILD_TARGET=hap|app|all`；macOS 另有 `--flutter-sdk` / `--ohos-target`。优先现有 FVM SDK，鸿蒙固定 SDK 缺失时不自动下载或切换。保留签名、平台和工具版本；Windows 结束后精确恢复进程环境。鸿蒙只作为已有 Flutter打包 的第三个平台，不增加菜单项或安装单元。
- macOS 使用独立宿主、Finder Sync、URL `jobsflutterpackager://package/run` 和私有终端载体；Windows 采用独立 C++ 动态菜单 handler，在插入菜单前过滤项目。Windows 选 iOS 时，在任何依赖解析 / 构建前提示必须使用 macOS + Xcode 并停止，不自动操作远程 Mac。
- 缺 fzf 明确给出安装命令并停止，不退回编号菜单、不自动安装升级工具。Android 按 mode / flavor 验证非空产物并允许 Gradle 合法缓存；iOS 不将旧 IPA 或单独 xcarchive 报成新 IPA。打包是前台终端任务，关闭窗口会影响构建。
- 验证边界：鸿蒙接入后 macOS 业务回归 55 项 / 507 断言、共享项目与菜单边界 58 断言、AppDelegate 单次派发 5 断言通过；Windows PowerShell 7 假工具链业务回归 164 断言通过（含 fzf 中文 UTF-8 临时设置与恢复）。覆盖普通目录 / 父目录 / 平台子目录 / 多选隐藏、SDK 能力拒绝、工具链失败、取消、产物和返回码；可复用已有非空鸿蒙增量产物并提示模式与签名核对。真实 Flutter 构建、Windows PowerShell 5.1 / 批处理、MSVC 编译 / Explorer 加载及安装后菜单仍须目标机器验收；未部署启用扩展、提交或推送。跨功能全量回归与并行新增扩展状态分别记录，不用本功能通过替代全仓通过。

## 十五、<span id="flutter-doctor-codegen">双端 Flutter 项目体检与自动化生产代码</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-22 要求先审查升级 SourceTree 的 Flutter 项目体检、自动化生产代码两个脚本，再在双端增加同功能右键菜单；状态：需求已确认、源码已实现；创建 / 更新：2026-10-22。适用目录为 `/Users/jobs/Documents/Github/JobsGenesis/JobsCommand@SourceTree` 及 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 下的两平台扩展仓库。
- 两端各有独立 `JobsFlutterDoctor`、`JobsFlutterCodegen` 安装单元并接入总安装面板，仅精确 Flutter 项目根目录显示；macOS 转交 Terminal，Windows 使用原生动态菜单并转交可见终端。不新增内部子 Git。
- macOS 将升级后的 SourceTree 两个完整脚本分别打包为 `InspectFlutterProject.zsh`、`GenerateFlutterCode.zsh`，源码与打包资源均校验字节一致；运行时不读取另一仓库。以后升级原脚本须同步这两个资源并重新构建安装。Windows 使用独立 PowerShell 实现对齐行为。
- 体检默认 `doctor -v`，区分命令结束与诊断通过；生成默认 `pub get` 后执行依赖声明与配置明确启用的生成器，无生成器时仅拉取依赖。默认不清缓存、不额外传强制删除冲突参数，生成器仍可改写自身管理的产物；危险清理 / 删除冲突选项须精确 `YES`。项目已声明 FVM 但 SDK 不可用时停止，不切全局 SDK、不隐式安装。
- SourceTree / macOS 的 `--check` 与 Windows 的 `Scripts/Check.ps1` 检查项目和命令计划，前者另解析 SDK 路径；均不调用 SDK 或执行项目业务。原脚本运行态和备灾态继续双位置同步；新扩展未自动安装启用，Windows 原生编译、Explorer 加载和真实项目业务仍需目标机器验收。

## 十六、<span id="single-file-run-authorization">单文件运行授权右键入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-22 指定 `JobsCommand@Others/【MacOS】⚙️运行授权.command`，要求写入右键菜单且只在目标为单文件时出现、文件夹不出现；状态：产品要求已确认，源码与隔离验证完成；创建 / 更新：2026-10-22。适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`。
- 独立普通源码目录 `JobsRunAuthorizer`，菜单“运行授权”，保留独立安装 / 卸载并接入总面板，功能标识 `run-authorize`；无新增子 Git。宿主 / 扩展 ID 为 `com.jobs.JobsRunAuthorizer` / `com.jobs.JobsRunAuthorizer.FinderSyncExtension`，URL scheme 为 `jobsrunauthorizer`。
- 仅选中一个普通本地文件显示，不限制后缀；目录、应用 / 工程包、符号链接、多选及任何空白菜单不显示。菜单点击、宿主派发、终端执行分别复检；终端等待确认期间按设备号与 inode 拒绝替换后的对象。
- 原脚本真实核心只有 `chmod +x`，新增业务保持当前 umask 和该语义，不增加隔离属性清理、不执行目标、不递归、不自动 sudo。Terminal 展示路径后回车继续，任意非空输入取消、EOF 停止；确认后才创建私有会话日志。打包业务自包含，原双击脚本及其 README 保留。
- 验证：业务 15 项 / 192 断言、真实菜单源码 76 条 Swift 断言、URL / 私有载体 38 断言及独立安装回归通过；Debug 两 target 构建、深度签名、打包脚本字节一致通过。Xcode 自动登记的隔离产物按精确临时路径注销，未启用扩展或刷新 Finder；真实菜单与 Terminal 自动化需安装后验收，未提交推送。

- 来源：用户于 2026-10-24 根据运行授权菜单明确要求增加“解除运行授权”，并指定 WindowsOS / MacOS 均须实现；状态：需求 confirmed、源码与隔离验证完成；适用范围：`OS@Extension` 双端。Mac 新增独立 `JobsRunAuthorizationRevoker`（`run-revoke`），仅一个普通文件显示，Terminal 回车后执行 `chmod a-x` 清除 u/g/o 全部执行位；保留原 `JobsRunAuthorizer` 的 `chmod +x` / umask 语义，二者分别安装卸载。拒绝目录、包、链接、多选与空白；只读、身份复检、权限回读、内容 / ACL / 隔离属性保护齐备，不把清执行位称为完整快照恢复或防解释器读取。
- Windows 新增独立 `JobsRunAuthorizer` / `JobsRunAuthorizationRevoker`（`run-authorize` / `run-authorization-revoke`），当前用户本地 NTFS 普通单文件的 `ExecuteFile` ACL 成对控制，精确 `YES` 后操作；不改 ExecutionPolicy / MOTW。原始 DACL 与本次前后状态精确记录，允许同一文件正常编辑后再切换，身份或外部 ACL 变化停止；失败按当前预期状态安全回滚。拒绝重解析点、硬链接、UNC 等不可靠目标；卸载菜单不还原已修改权限。保留读权限的解释器仍可读取脚本。
- 2026-10-24 验证：Mac 撤权业务 16 组 / 204 断言、真实菜单 76、URL / 载体 38、独立安装 15 组 / 97、总映射 7 组 / 34 通过；两个 target 临时 Debug 构建、深签与脚本资源逐字节核对通过，Xcode 临时宿主登记已精确注销。Windows 两个 C# 类型编译及权限流程 19 条隔离断言通过，真实 NTFS ACL / Windows 5.1 / Explorer 仍待实机。不执行用户文件、未实际安装新扩展、未提交推送。

## 十七、<span id="git-dynamic-proxy-menu">双端桌面 Git 动态代理配置入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-22 明确要求将 `JobsCommand@Gits/【MacOS】🌐双击配置Git动态代理.command` 纳入 `OS@Extension` 的系统桌面右键，并写 macOS / Windows 双端；状态：需求与项目约束已确认，源码已实现、验证边界另记；创建 / 更新：2026-10-22。
- 两仓各自新增普通源码目录 `JobsGitProxyConfigurator`，功能标识 `git-proxy-configure`，菜单“配置 Git 动态代理”，接入各自总安装面板并保留裸露的独立安装 / 卸载入口，不新增内部 Git。仅系统桌面空白显示，普通目录背景和选中项隐藏。早先第十三节“桌面只加入 iOS 模拟器”的独占表述已 superseded；后续明确新增的 Android 模拟器和本入口同样允许桌面显示。
- 菜单安装 / 注册只建立入口，不自动配置 Git；点击后在可见终端阅读范围并回车安装，C 只读检查，R 确认后精确恢复。卸载菜单不撤回另行安装的 Git 动态运行态；需要恢复时从配置流程执行，不能把卸载菜单说成已恢复网络环境。
- macOS 完整打包现行独立 `.command` 并逐字节对账，保持私有快照、用户 Shell 与 Sourcetree 受控项。后台宿主仅接受固定 URL，单次去重派发；初始化参数只启用扩展，不打开配置终端。
- Windows 使用系统 PowerShell 5.1 / .NET 编译真实 `git.exe`，动态运行态独立于菜单发布目录。只写用户 PATH 与专用文件，快照保留类型、缺失 / 空值及字节，遇后续修改停止；系统静态代理可达优先、失败再直连，原生 Git 业务最多一次。机器 PATH 可能早于用户 PATH，需用专用终端或在 Sourcetree 等应用选择 shim，不宣称所有终端 / GUI 已接管。
- 支持现有标准系统 HTTP / HTTPS / SOCKS 代理，不绑定 VPN 品牌或固定端口；PAC / 应用私有代理不执行或猜测，TUN 走系统路由。跨端隔离测试、macOS 原生构建与签名不替代真实 Windows Explorer / PowerShell 5.1、GUI 管道、Ctrl+C 和实际远端验收；本轮没有提交、推送或自动安装用户 Git 配置。

## 十八、<span id="android-simulator-creator">双端桌面右键新建 Android 模拟器</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-22 指定独立 Android 启动脚本并要求与 iOS 同等待遇、明确双端；状态：需求已确认，源码与隔离回归已实现；创建 / 更新：2026-10-22。范围为 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsAndroidSimulatorCreator`、同级 `WindowsOS@Extension/JobsAndroidSimulatorCreator`，以及 `JobsCommand@Flutter/运行/【MacOS】🚀双击启动Android模拟器.command/`。
- 两端均独立安装 / 卸载并接总面板，菜单“新建 Android 模拟器”仅系统桌面空白显示，点击直接新建，不要求 Flutter 项目。macOS 固定 `jobsandroidsimulatorcreator://simulator/create` → 私有 Terminal 载体 → 自包含 `--create`；双击脚本无参数可选已有 / 新建，两份完整脚本逐字节相同。第十三节旧“桌面空白仅 iOS”范围由本条补充为 iOS / Android 两项；普通目录与选中项继续不加入模拟器入口。
- 旧策略（2026-10-22，逐项安装确认部分为 `superseded`，按下条自动补齐决策执行）：SDK / Java / SDK 工具 / emulator 按实际依赖检查；缺失组件须确认后补齐、安装后复检、失败停止。CLT 从 Google 官方 XML 解析稳定归档，校验摘要，在 SDK 同卷私有 stage 暂存并新增独立版本，保留旧工具与全部 AVD；不自动接受许可证、不改代理或 Shell 配置。Mac 支持 Apple Silicon / Intel，fzf 健康优先、编号回退；Windows 使用原生 DesktopBackground handler 与 PowerShell 5.1，x64 模拟器与硬件加速需可用。稳定 minor / ext API 均可解析，不包含代号预览。
- <span id="android-auto-toolchain">自动健康体检与补齐（2026-10-23）</span>：用户实测缺 CLT 时回车默认跳过，明确纠正“缺乏工具链要健康体检，不足的补齐”。此为双端 Android 模拟器及独立脚本的已确认产品约束。首屏清楚声明自动补齐范围，回车后自动检查 SDK 根目录、Java、CLT、emulator（Windows 另含 ADB）；健康依赖复用，缺失或损坏自动安装 / 修复一次并立即复检，失败显示层级、退出码和日志。取消旧逐项 YES / 非空安装门禁，不以给安装链接或默认跳过代替完成补齐。缺 Java 时使用官方摘要校验的用户级 Temurin 21，不改全局 Java / Shell 配置；映像为空自动查询官方清单，用户选中后直接安装。SDK 许可证仍由本人阅读确认，不自动回答 yes。`--check` 只读；Mac `--prepare` 只体检、补齐完整工具链，不查询映像或创建设备。
- 2026-10-23 验证：Mac 50 组 / 356 断言与独立审查通过，Windows 106 条 Android 断言及架构 / Parser 验证通过。已在本机真实运行 `--prepare`，首屏一次回车后自动下载约 155 MB 的 Google 官方 ARM Command-line Tools 23.0，完成摘要 / 长度校验、同卷私有暂存与独立目录安装；sdkmanager / avdmanager / emulator 复检通过。既有 SDK、Java 21 与 emulator 直接复用，没有下载映像、接受 SDK 许可证或创建 AVD。 已重新构建安装本机扩展，深度签名与打包 / 独立脚本字节核对通过；从已安装 App 资源再次运行 `--prepare` 直接复用健康工具链，没有重复下载。
- 验证基线：Mac 脚本 36 组 / 246 断言，桌面菜单 241 条 Swift 断言、宿主 / 安装 / 安全传输回归通过；两 target Debug 构建、深度签名、已打包核心字节一致、本机扩展精确路径启用通过。真实 Desktop 目录空白菜单同时显示 iOS / Android 两项。Windows Android 业务 38、修复 36、桌面 C++ 规则 9 断言及架构 / 安装 / Parser 验证通过；Windows MSVC 编译、Explorer 实机加载仍待验。
- 2026-10-22 历史只读检查（现状见上条 2026-10-23 验证）：SDK / Java 21 / emulator / fzf 可用，当时缺 CLT 与完整 ARM 手机 / 平板映像；用户首次新建可按提示确认安装。此次未下载 SDK 归档或映像、未创建 / 启动真实 AVD；未提交或推送。

- 验证记录（本入口）：macOS 模块 169 条隔离断言、桌面菜单与中央安装映射回归、双 target Debug 构建、深度签名及打包脚本字节对账通过；Windows 新模块 85 条隔离断言通过，原生 Windows 桌面与 GUI 输入输出边界仍待实机。测试新增的 macOS 宿主登记已精确清理，未运行真实 Git 配置或重启 Finder。

## 十九、<span id="harmony-simulator-creator">双端桌面右键新建鸿蒙模拟器</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-23 明确要求“有官方模拟器支持才写”双端桌面右键脚本；状态：需求与官方创建接口已确认，源码已实现；创建 / 更新：2026-10-23。目录为 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsHarmonySimulatorCreator`、同级 `WindowsOS@Extension/JobsHarmonySimulatorCreator`，功能标识 `harmony-simulator-create`，菜单“新建鸿蒙模拟器”。仅系统桌面空白显示，不要求 Flutter 项目，普通目录背景和选中项菜单不显示；独立安装 / 卸载并接入两端总面板，不新增内部 Git。
- 本地模拟器按官方支持范围限定 Apple Silicon Mac / x64 Windows；运行时检查硬件与真实 CLI 能力，不把 Android `emulator` 当成鸿蒙工具。使用已有 DevEco Emulator / Command Line Tools，支持 `HARMONY_EMULATOR_BIN`、`DEVECO_STUDIO_HOME`、`TOOL_HOME` 显式定位，坏路径停止，不静默换工具。此入口不套用 Android 模拟器的自动补齐策略：工具或本地镜像缺失时给出 DevEco 准备方式并停止，不自动下载、接受许可或修改代理。
- 业务只选择已下载 Release 镜像，沿用 DevEco 已配置的镜像 / 实例默认路径；确认后再次查重，调用官方 `-create NAME -deviceType TYPE -osVersion VERSION`，再通过 `-list -details` 核对唯一名称、产品类型与系统版本。创建失败或回读不明确时保留现场，不覆盖、删除或自动重试；启动保留官方许可交互。`--check` / `-Check` 只查询，不创建、启动或下载。官方详情文档只列字段、未给实例 JSON 顶层样例，真实工具输出、许可与创建仍须目标机器验收。
- macOS 为独立 App + Finder Sync，宿主 / 扩展 ID 为 `com.jobs.harmonysimulatorcreator` / `com.jobs.harmonysimulatorcreator.findersync`，固定 URL `jobsharmonysimulatorcreator://simulator/create`，通过私有 Terminal 载体单次派发；Windows 为独立原生 DesktopBackground handler，兼容现有 PowerShell 入口。Mac 两 target 隔离 Debug 构建、深度签名与打包脚本字节对账已通过，Xcode 自动产生的临时系统登记已精确注销，PlugInKit 前后状态一致；未部署启用扩展、下载镜像或创建真实模拟器，Windows 实机验收另记。
- 2026-10-23 隔离基线：Mac 业务 / fzf 25 组 / 206 断言、传输 66、宿主 26、独立安装 10 组 / 66、总映射 8 组 / 40 通过，桌面与旧总入口回归通过；Windows 假 CLI 业务 50、纯 C++ 桌面门禁 13、根级集成 1,051 断言通过。两仓文档 TOC、语法和差异检查通过；这些结果不替代真实 DevEco JSON、许可、虚拟化、创建启动与 Windows 5.1 / Explorer 实机验收。

## 二十、<span id="flutter-tools-consolidation">统一 Flutter 功能归集与清理入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="private-dependency-merge-20261030">跨机私库功能增补融合</span>（2026-10-30；用户融合目标 confirmed，源码及隔离 / 原生证据 verified）：用户明确 `/Users/jobs/Downloads/1` 是另一台电脑的功能增补，要求与前轮 Windows 纠错融合，最终写入 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`，来件原目录保持不变。588 文件已逐项核对；新增 Git / path / 自定义 hosted 私库及传递依赖源码快照、逐文件 SHA-256 和独立私库导出 / 导入入口。现行 Mac Flutter 45 叶 / 总82叶 / 10单元，Windows Flutter 36叶 / 总58叶 / 23包；本节此前43/34及80/56等计数只代表历史阶段。保留 PowerShell 5.1 数组 / BOM、Path大小写、NBSP与字面路径、Timer闭包、EOF取消及构建编码纠错；10份Mac面板一致。Mac AppKit / Dart / Shell、Windows本机隔离及菜单探针通过；Windows 11 ARM 的48套最终40 Passed / 8 Partial / 0 Failed / 0 TimedOut，Git拉取按旧耗时基线延长时限后72断言通过；私库迁移43断言及9组离线Pub解析在Windows完整通过。Partial仍含普通用户链接权限及原生编译 / Explorer / SDK可选分支，不能视为真实菜单或业务工程构建已验收。本轮仅融合源码，未重建安装App、未注册菜单、未提交推送。备份及审计 `/Users/jobs/.codex/backups/os-extension-merge-20261030-wpilocth/merge-summary.json`。

- 菜单补充（2026-10-29，用户截图要求 confirmed）：资源分组原改名“下载Flutter相关资源”，该名称已由下条资源与构建依赖合并调整替代（superseded）；合法 Flutter 根在启用鸿蒙动作后始终显示“📦 打包鸿蒙（HAP + APP）”。旧按 ohos 结构隐藏鸿蒙叶的策略为 superseded；点击、宿主与实际构建仍检查普通 lib / ohos 目录及 build-profile.json5、oh-package.json5，缺失明确提示先适配且不构建。保留 release 双包和最终产物核验，不为显示入口创建平台或修改项目。
  - 实现与部署 verified：Mac 菜单 / 传输596断言、打包63组649断言及Sourcetree退役相关菜单 / 宿主 / 管理回归通过；Windows定向PowerShell、C++菜单探针与退役回归通过。Mac FlutterTools、ProjectTools在各自当前登记原路径构建，深度签名校验、精确重新启用通过；Finder真实菜单可访问性树已同时读到新资源标题、三平台打包和无Sourcetree的六项Git组。两份原功能配置逐字节保留。更新前App / 配置 / 登记备份：/var/folders/r6/sb0vlrj92qg__pr4zcc4nznm0000gn/T/JobsMenuUpdate-before-20261029.L8pb2c；真实鸿蒙应用编译签名与Windows Explorer仍未验收，未提交推送。

- 菜单层级与独立自述（2026-10-29，用户截图及更正 confirmed）：Flutter 组内直属菜单按“拉取Flutter项目工程相关依赖”“提取Flutter项目工程依赖”“导入Flutter项目工程依赖”“安装/切换Flutter运行环境”“Flutter 资源与构建依赖”组织；用户最终更正为“提取”，覆盖前一次要求沿用“拉取”的回复。SDK 版本查看归入“Flutter项目体检”。环境三个叶名精确为“安装/切换Flutter SDK”“安装/切换Flutter@OpenHarmony SDK”“安装/切换Java SDK”；资源与构建依赖组依次放置“下载Gradled分发与构建插件”“下载Flutter平台资源”“准备原生库与构建依赖（组合操作）”。用户同日随后截图明确要求将原生组合操作并入资源组并改组名，本轮实现选择名称“Flutter 资源与构建依赖”；旧资源组名及“组合操作根层保留”规则均为 superseded。组合操作仍包含所选目标依赖与实际构建，43 / 34 叶 ID 和勾选保持；旧平铺及合并“依赖提取/导入”组继续由当前分层替代。
  - 用户明确要求：单独运行平台资源 / 原生组合菜单时，Terminal / CMD 在首次执行确认前按“一行一个要点 + 适当缩进”说明命令、例子与边界。平台资源为 `flutter precache`：Flutter 自身引擎及工具、iOS `Flutter.xcframework`、Web SDK / 渲染资源等随版本变化；Android 可含 Flutter 自身 Maven 制品，不能绝对说不下载 Maven，也不等同工程全部依赖或完整 Android SDK / Xcode。原生组合说明 Pub 前置、当前平台包源、真实 `flutter build` 及不安装 / 启动 App，不能当成所有平台全量准备。
  - 资源组合并验证（2026-10-29，源码 / 隔离验证 verified）：macOS 菜单传输 596 断言及 43 动作隔离配置通过；Windows 功能选择 117 断言及既有 C++14 菜单探针通过。实际部署与桌面显示按本轮单独验收，不沿用旧部署记录。
  - 合并资源组之前的实现验证：Mac 菜单 575 断言、安装 39 例 / 301 断言、真实 AppKit 面板与 28 组 / 298 断言的依赖 / 自述回归通过；Windows 定向 465 断言与 C++14 菜单布局探针、PS Parser / 编码检查通过。Mac 已原路径构建、签名深验并更新启用，原选择逐字节保持；已装脚本自述另复测。未运行用户工程真实下载 / 构建，Windows 原生桌面与新 Finder 画面另验；未提交推送。

- 依赖全链与配对迁移（2026-10-29，用户需求 confirmed）：范围为 `OS@Extension/MacOS@Extension/JobsFlutterTools` 与 `WindowsOS@Extension/JobsFlutterTools`。Pub 之外须补 Gradle / Maven、Apple Pods / SPM、OpenHarmony OHPM / Hvigor、目标原生库 / 构建依赖、Flutter 平台 artifacts 与有声明的 Web JS 工程依赖；每类拉取为独立右键 item，同时接入一键配置，从代码准备到实际运行继续沿用最终 `app.started` 门禁。各层还须有提取 / 导入配对入口，不能只有 Pub 源码归档；Apple 仅在 macOS 宿主实现，其它两端按实际能力覆盖。保留现有功能与选择，使用同内核，工具 / 缓存不伪装成源码包；快照核对宿主、架构、精确工具版本、工程配置 / 锁指纹及文件 hash，冲突不覆盖，准备 / 导入成功不冒充任意跨机离线可构建。此要求替代此前“本轮仅 macOS Pub 依赖准备”和“平台缓存不纳入任何归档”的范围限制；原 Pub 源码快照内容与兼容性继续保留。
  - 实现与验证（2026-10-29，源码 / 隔离验证 / Mac部署 verified）：Mac 43 叶、Windows 34 叶，平台快照与 Pub 两项集中在“依赖提取/导入”；工具版本 `1.1.0` / `2026.10.29.2`。共享 `NativeDependencyArchive.dart` 双端字节一致；功能锁保留、受控已解析 Pub 包根的 Pods 头文件链接可物化。内核 20 组 / 185 断言、真实 Dart Shell 13 组 / 262 断言通过；Mac 分层准备 26 组 / 270 断言，原环境 26 组 / 140 断言，菜单 / 安装 / GUI 相关回归通过；Windows 七套 383 断言，另 FVM 69 断言通过，真实发布副本 + Dart 提取 / 导入链路和只读 CLI 已验证。Mac 已在当前登记的 `work/JobsFlutterToolsDerivedData` 构建更新，源资源字节对账、签名深验与 PlugInKit 启用通过；保留原 22 项选择并新增 21 项，未清空旧配置。没有在用户工程联网拉取、构建或运行真实 App；真实 Finder 新菜单画面与 Explorer / Windows 原生工具链仍需目标机验收，未提交推送。

- <span id="flutter-dependency-closure">一键配置依赖链闭环</span>（2026-11-04，用户要求修复 confirmed／源码与隔离回归 scoped-verified）：范围 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 双端 JobsFlutterTools。Apple 依赖准备先选择真实入口、flavor、模式和 defines，配置生成与构建共用参数；SPM 快照仍归 `.jobs/dependencies/spm`，按所选 Flutter / Xcode 实际缓存位置建立相对链接，已有缓存查冲突、融合并保留备份。纯 Web／桌面目标不强制无关 JDK；Mac 鸿蒙检查选定 Java，Windows 鸿蒙复用并复检 DevEco Java。
  - 后续 macOS 独立 Pub 拉取优先复用当前项目一键配置记录的 SDK；有效记录失效／跨系统／损坏时明确停止，不静默改用 FVM。无记录时保留原项目 FVM 准备流程，此条细化旧“Pub 仅 FVM”的边界。
  - 额外 Web JS 工程按 Node 版本文件、engines 与固定包管理器检查；精确 Node 归档校验 SHA256 并按用户版本／架构缓存，包管理器在用户独立目录准备、刷新及复检。鸿蒙发现 DevEco／CLT 并检查 SDK、Node、OHPM、Hvigor、HDC、Java，缺少专有组件保留官方安装／许可与同流程复检，不用平台 precache 成功冒充工具链完成。Windows VC、Windows SDK headers／libs／rc 和 CMake 联合复检后才标完成。
  - 平台资源快照 v2 白名单包括 artifacts、flutter_web_sdk、缓存引擎包及有载荷的配对 stamp，标记最后恢复；不带 Dart runtime／Flutter tools，旧 v1 只映射回 artifacts，不伪造缺失资源。双端 Dart 内核字节一致，隔离导入／导出、缓存消费、版本约束、取消、失败停止和脚本语法验证通过；未安装真实 SDK、运行用户工程构建、部署扩展或验收 Windows 原生桌面，未提交推送。保留同日并发 SDK 持续获取规则与既有改动。

- GUI展示补充（2026-10-29，用户截图纠正，confirmed）：窗口须显示工具版本号；SDK等里程碑直接显示实际检测版本，不能只显示“精确版本/成功”而无具体数字。当时指定 ASCII `>>>>>` 连接符。2026-12-12 起按下条所述的平台及阶段路线展示。上方里程碑与下方终端之间必须提供可上下拖动的真实分隔条，动态调整两区高度并同步终端行列/控制台尺寸，日志自身仍可滚动；MacOS与WindowsOS同步。

- <span id="flutter-setup-selected-platforms">Flutter 项目右键一键配置的目标与进度</span>（2026-12-12，2026-12-13 更新，用户明确要求，confirmed）。macOS／Windows 的项目菜单先显示纵向平台复选框，用户勾选本机可配置目标后再开始。主题提供跟随系统、白天、黑夜和随系统明暗的液态玻璃，语言可跟随系统或选十语。系统标题栏只显示功能名，项目名紧跟面板标题。平台折叠箭头加大，平台名写 MacOS。右侧圆形电源键负责开始和取消，右下角不另设取消键。MacOS 终端支持 ⌘C 复制选区。等待 fzf 选择或终端输入时显示「等待中」并暂停计时，程序恢复时继续，动画点不能挤动计时数字。缺少 HAP 构建能力用红字，回车查询提示用绿字。单平台时，放大的平台名、状态圆点和用时同排居中。多选平台时，MacOS 分站展示各平台用时，Windows 按事件切换当前平台。每个阶段在线下用一行显示状态与耗时，子步骤用一行显示名称、状态和可用版本。运行站点向外扩散同心圆，上层绿线的波峰向右移向当前站。系统启用减少动态效果时，路线静止。上方平台路线仅供查看。点击阶段或子步骤「待处理」左侧的红底白色问号，弹窗指向图标，显示原因、下一步和日志入口。下方保留可拖动分隔的交互终端。
- <span id="flutter-simulator-naming-20261213">Flutter 运行与双击初始化模拟器命名</span>（2026-12-13，用户明确要求，confirmed）。右键「从终端运行 Flutter 项目」、`JobsCommand@iOS/【MacOS】其他/【MacOS】📱双击初始化iOS模拟器.command` 和 `JobsCommand@Flutter` 的 MacOS、WindowsOS 运行目录均适用。新建 iOS（仅 MacOS）、Android、鸿蒙模拟器，选定机型和系统后直接询问可选名称，空回车用默认名，提交有效名称即创建并启动，取消最终创建确认菜单。已有实例不重命名。该约定不改变 RN、原生 iOS 工程和桌面独立菜单。运行器的 SDK 下载上下文说明用绿色，URL 用蓝色。
  - 选择 Android 时应在配置流程中准备 VS Code／Flutter 创建模拟器需要的命令行工具、Emulator 与兼容系统镜像。健康组件应复用，缺项再下载，设备实例留给实际创建动作。
  - HarmonyOS 可从尚未初始化的平台开始，用独立适配 Flutter 及项目所需工具准备该工程。用户的主线 Flutter／FVM 绑定应保留，各平台按本轮选择执行。2026-12-12 用户确认：鸿蒙 SDK 与工程不兼容时，在当前配置终端按回车进入 fzf 选择。候选限于不高于官方稳定版、符合项目 Flutter／Dart 要求的鸿蒙正式版；选择后优先用 FVM，回退至当前用户的全局鸿蒙 SDK，安装后同轮重新核验并继续。<span id="harmony-highest-stable-20261212">无兼容正式版时，fzf 首项推荐独立安装鸿蒙支持的最高 Flutter 正式版</span>，回车安装后复检。保留工程要求和主线绑定，仍有版本差距时说明 SDK 已就绪和工程待适配，继续其他平台。来源为本次 Flutter 工程文件夹右键截图与用户后续补充。[双端资产与验证](../../../../OS@Extension/项目相关报告/Flutter-Demo独立运行资产盘点.md#flutter-project-setup)

- <span id="flutter-setup-compact-progress">一键配置窗口紧凑布局与动态圆点</span>（2026-11-04，用户截图要求 confirmed）：适用 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 的 MacOS / WindowsOS 一键配置 GUI。标题独立展示，任务流程只有一行时不能在下方预留大块空白；进行中显示 0～5 个小圆点循环出现 / 消失。工程实现按阶段名称 / 状态分行、流程区按内容紧凑起步并随子节点适度增长，终端保留主要空间；继续保留真实可拖动分隔条、终端尺寸同步、实际版本和分类子节点。连接线与站点采用 2026-12-12 确认的布局。圆点不改变状态含义，预留宽度避免布局抖动，退出进行中或任务结束时清除并停止。源码、隔离验证、已安装资源和目标系统 GUI 验收分别记录，不由本需求确认推断已经部署或实机通过。
  - 本轮限定验证（2026-11-04，scoped-verified）：MacOS 真实 WKWebView + PTY + fzf 的 1 例 / 16 断言通过，覆盖方向键、字面输入、拖动尺寸、完整私有日志、取消兜底、0～5 点完整周期与状态清除、默认紧凑及宽窄窗；手动调高流程区后再缩矮窗口仍为终端保留至少 180 px。启动与随包 universal 构建 3 例 / 19 断言通过；当前实际窗口源码另经 `BuildSetupWindow.zsh` 在临时产物中完成 arm64 + x86_64、最低 MacOS 12 编译及签名校验。临时 AppKit 演示已核对默认 / 子节点布局；使用标准 `NSApplication.run` 的浅色大窗、黑夜窄窗真实屏幕截图正常，终端可见，窄窗终端另经 WK 快照与 JavaScript 核对。Windows Dashboard 58、Version 31、LogTail 36 条断言及 Parser / BOM / CRLF 检查通过，均为 MacOS 上 PowerShell 隔离验证，不代表 Windows 原生 GUI / CMD / Explorer 通过。未重建或部署真实已安装扩展，已打开旧窗口不随源码更新。

- 实现与验收边界（2026-10-29，源码及隔离验证 verified）：双端已接入环境选择、项目固定 Wrapper 真缓存、平台工具链、依赖、设备及实际 `app.started` 验收；工具版本统一 `1.0.0`、构建 `2026.10.29.1`。Mac 使用 AppKit 分隔条与真实 PTY，原生预览实际拖动和终端尺寸同步通过；Windows 使用 WinForms SplitContainer 与真实 CMD 嵌入，无法嵌入时明确回退独立交互控制台。Mac 已沿原 DerivedData 路径更新，源资源比对、含 sandbox 的签名及 PlugInKit 启用通过；此前自动化右键未看到自有菜单、Flutter 扩展诊断仅记录初始化，其“真实 Finder 菜单显示待核实”状态已由下条用户手动确认替代（superseded），不能仅按自动化读取结果判断菜单缺失。Windows 相关隔离回归 1373 条断言通过，原生 Windows GUI / PowerShell 5.1 / Explorer 尚未验收；本轮未在用户项目安装 SDK、拉取依赖或运行 App，未提交推送。

- Mac 菜单显示验收（2026-10-29，用户手动确认，confirmed）：用户回复“能看到两个新入口”，确认真实 Flutter 工程文件夹右键的“Flutter开发相关辅助工具”组内可见“一键配置 Flutter 项目”和“下载 Gradle 插件”。本确认只证明菜单入口显示，不扩大为点击后安装、完整配置、真实 App 运行或 Windows 实机验收；无需因先前自动化未读到菜单继续改变扩展登记或系统环境。

- 来源：用户于 2026-10-28 根据 Flutter 工程右键截图要求，并明确补充 MacOS / WindowsOS 双侧；状态：需求 confirmed；适用范围：两侧 `JobsFlutterTools`。统一组内增加“下载 Gradle 插件”和“一键配置 Flutter 项目”；后者通过 fzf 选择 FVM（首选）或系统 Flutter、jEnv（首选）或系统 Java，再准备项目固定 Gradle、拉取第三方依赖。下载须处理慢速 / 失败，Java 与 Gradle 不兼容时明确停止，不凭 Java 自动升级工程 Gradle / AGP。用户随后明确要求补齐可运行关键环节：从 `JobsGenesis` 找已完整的单元脚本组合，例如 `JobsCommand@iOS/Cocoapods/【MacOS】⚙️双击安装Cocoapods.command`；补平台工具链、设备和启动配置、真实运行验收。双端必须提供GUI：上方水平里程碑任务线，各节点下按iOS/Xcode、Android等类别展示子节点，细分监听等待/进行/成功/失败等状态；下方保留真实终端/CMD输出，完整原始日志单独保存，不虚构百分比。环境准备与实际运行验证分开，不将依赖下载或 Gradle help 成功写成 App 已运行。许可证、私库认证和签名由运行者处理；源码实现与部署验收据实际结果另记。

- 来源：用户于 2026-10-28 根据 Finder 截图明确要求；状态：需求已确认；创建 / 更新：2026-10-28；适用范围：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsFlutterTools` 的“拉取Flutter第三方依赖”。项目没有锚定可用 Flutter SDK 时，先在当前终端进入已有“安装/切换Flutter SDK版本”流程，完成绑定并复检项目 Flutter 与实际 Dart 可运行后，自动继续本次 `pub get`；健康绑定直接拉取。准备取消、失败或复检失败均不得拉取，不回退全局 SDK；不将此自动准备行为扩大到其它体检、清理、打包或 Windows 入口。
  - 实现 / 验证：`DispatchFlutterTools.zsh` 提前交 `InspectFlutterProject.zsh`；版本管理器在串接时区分取消与完成。20 组 / 126 条隔离断言及现有分发 8 组 / 26 条、原生切回 59 组 / 423 条通过。仅更新当前登记 `work/JobsFlutterToolsDerivedData` App 的三份脚本资源并重新签名，签名深验、资源字节比对与已装资源 20 组复测通过，菜单配置哈希保持一致；未在用户项目安装 SDK / 拉取依赖，真实 Finder 点击交互待用户验收。

- 来源：用户于 2026-10-24 通过安装面板截图明确要求；状态：需求已确认，源码与隔离验证完成；适用仓库为本笔记登记路径。菜单与安装面板中的中文平台名统一使用 `OpenHarmony`，运行入口为“从终端运行 Flutter 项目”，完整清理入口为“清理当前 Flutter 项目构建产物”。“清理 Android / OpenHarmony 构建产物”允许 Flutter 根目录、Android 原生根目录、OpenHarmony 原生根目录及其内部空白菜单；仅该清理项扩展为空白菜单，通用终端与代码地图范围不变。Terminal 宿主强制 `--android-openharmony`，Flutter 只清已识别的两平台产物及对应 `build/app`、`build/ohos`，保留 iOS、桌面、`.dart_tool`；完整 Flutter 清理仍由 Flutter 子菜单承担。此范围替代下文旧“Flutter 根目录隐藏通用清理”约定（`superseded`）。Windows 本轮只同步已有菜单命名，清理仍限 Flutter / Android，不虚增平台能力；未重新安装扩展、执行真实清理或提交推送。

- 来源：用户于 2026-10-24 根据总安装窗口截图，明确要求把二级子菜单功能显示为独立安装选项，并补充 WindowsOS 侧同步；状态：需求已确认。适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 双平台。macOS Flutter 为十九个可执行叶子动作（打包三平台、体检两类、修复四项、清理两项及开发辅助），总面板为五十项 / 十二个安装单元；Windows 按已实现的十四个 Flutter 动作展开，总面板二十九项 / 十六个包，平台能力不强行虚增。分组及全局全选 / 全不选、空选不能提交继续保留。
  - 实现约束：勾选须实际过滤菜单与点击 / 宿主派发，空父菜单隐藏，同一包只安装一次；本次选了 Flutter 时精确替换该包动作，防止旧全选配置并回，未选整个 Flutter 包时保留原安装。macOS 配置为当前真实用户应用支持目录的 `JobsFinderExtensions/flutter-tools-features.conf`，缺失兼容全开，空或损坏关闭；旧聚合打包请求仅全部三平台启用时允许。独立 macOS Flutter 安装全开，卸载清配置，注册成功后才发布总面板选择。窗口按控件选两列 / 三列，超高仅中间区滚动且底栏固定；此为新功能颗粒度的布局事实，替代此前固定不滚动描述（`superseded`，仅本安装器）。
  - 验证：macOS 原生窗口已实际打开并核对五十项完整显示，四种屏幕布局 / 分组按钮 / 空选门禁、单动作替换 / 旧别名 / 构建注册失败保持旧配置、菜单与宿主开关隔离回归通过；未真实部署、启用或执行 Flutter 业务，Windows 选择 / 安装计划 / 状态 / 既有包与架构六组共 863 条断言、PowerShell Parser / BOM 及纯 C++ 白名单 / 状态指针夹具通过；Windows WinForms / MSVC / Explorer 桌面实机仍待验。Windows 原生 DLL 每次展开和点击读取包根 `menu-state.txt` 当前 release 与动作，和 JSON 状态一同事务发布并回滚；初次从旧实现升级须重启 Explorer 或注销一次，安装器不自动终止窗口。

- 来源：用户于 2026-10-23 从 Flutter 项目 `.java-version` 和 Finder 截图明确要求项目级 Java 安装 / 切换，并追加双端“安装/切换 Flutter@OpenHarmony SDK”；状态：需求已确认；适用范围：`OS@Extension/MacOS@Extension/JobsFlutterTools` 与 `OS@Extension/WindowsOS@Extension/JobsFlutterTools`（OpenHarmony 双端，Java 本轮为 macOS）。两个 SDK 入口相邻，Java 归同一开发辅助组，不新增外层 Flutter 菜单。OpenHarmony 选版须来自 CPF-Flutter 实际标签并固定 commit，独立缓存、项目 FVM 绑定；原生和鸿蒙同一工作目录同一时刻只有一套绑定，须支持两个入口往返切换，不设置全局 Flutter。Java 使用 jEnv / `.java-version`，声明为 `17` 的现有项目须能识别；Flutter 的 Java 发现优先级不能仅靠 `JAVA_HOME` 覆盖，实际 Gradle daemon 需本次进程参数绑定，后台运行保留参数，既有 Gradle JVM criteria 冲突须报告。用户项目本次只读检查，不自动执行 SDK 下载、Java 安装或版本切换。
  - 2026-10-23 实现与验证：macOS 鸿蒙管理 18 组 / 121 断言、Java 17 组 / 115 断言、切回官方 59 组 / 423 断言及真实菜单 / 传输 168 断言通过；Windows 新增鸿蒙 46、统一包 160、架构 509、模块 120 断言通过，并加入既有 CI。macOS 在原 `work/JobsFlutterToolsDerivedData` 重建、深度签名和全部 18 份工具资源逐字节核对通过，已更新同一路径登记、启用并刷新 Finder。真实 SDK 安装 / 三端出包和 Windows 实机尚未验证，用户 Flutter 工程仅执行只读检查；未提交推送。

- 来源：用户于 2026-10-23 对 Finder 截图明确要求“把外层的干掉，所有 Flutter 的功能归集于 Flutter 功能的内部”；状态：需求已确认；创建 / 更新：2026-10-23。适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`，现行统一安装包为 `JobsFlutterTools`。
- Flutter 开发、SDK、依赖、打包、体检、修复和清理统一放入“Flutter开发相关辅助工具”；后续 Flutter 功能继续加入该包的固定动作表及子菜单，不再新增外层 Flutter 专属入口。七个旧 Flutter 工程保留兼容源码，安装入口转交统一包；Terminal 旧 pub-get 动作标识保留兼容，菜单不再单独加入。
- 来源：用户于 2026-10-23 指定 `JobsCommand@Flutter` 的 `import =＞package` 工具，确认它属于 Flutter 修复，要求 README 直接说明核心功能并去除历史修复 / 升级描述；状态：需求已确认。macOS 入口归入统一包的“Flutter项目修复”，仅精确 Flutter 根文件夹及其内部空白菜单显示。新增动作使用 `repair-package-imports`；已有 `repair-imports` 是中文 URI 编码修复，必须保留，不能混用或替代。相对 import 转换是静态操作，无需 FVM / Flutter SDK；包内自包含资源与独立主脚本同步，安装后不依赖外部源码目录。适用目录为 `JobsCommand@Flutter/Flutter@MacOS/小工具/【MacOS】⚙️import =＞package💣.command/` 与 `OS@Extension/MacOS@Extension/JobsFlutterTools`（均位于本仓族根 `/Users/jobs/Documents/Github/JobsGenesis/`）。
- 此修复按引用文件位置解析，只转换真实指向本项目 `lib/` 的普通 Dart `import`（含条件 URI）；保护已有协议、注释 / 字符串、`export` / `part`、生成 / 第三方 / 链接。真实终端先预览，输入 `YES` 才备份写入；`--check` / `--dry-run` 全程只读。日志与原文备份在系统临时目录 `jobs-flutter-imports.XXXXXX/`，源码写入前复检内容、身份和清单，取消 / EOF 不写源码。2026-10-23 已通过 18 组隔离业务回归（含目录名与开关同名时仍需终端确认）、150 条真实 Swift 菜单 / 传输断言与独立 39 条终端检查；Debug 构建、深度签名和三份脚本字节对账通过，在既有 `work/JobsFlutterToolsDerivedData` 更新启用并刷新 Finder。原始需求的 README 已重写为实际功能示例与操作边界；未运行用户工程修复、提交或推送，真实 Finder 画面未单独复核。
- 外层“清理 Flutter 构建产物”与原内层维护仅部分重叠：前者是无需 SDK 的静态白名单产物删除，后者有项目 FVM 的 `clean + pub get`、依赖和共享缓存维护。不能仅隐藏前者而丢掉其能力。现归入“Flutter清理维护工具”子菜单中的“清理当前项目构建产物”和“依赖与缓存维护”；新 `clean-build-artifacts` 在 FVM 门禁之前分发，旧 `maintenance` 动作保留。
- 产物清理沿用 Terminal 原完整脚本并在统一包内自包含打包，两份逐字节一致；先预览，精确输入 `CLEAN` 才删除。Flutter 根目录隐藏通用外层清理，即使同层含原生工程标记也不回退成原生入口；单独选中已识别的原生 iOS / Android / 鸿蒙平台工程仍按平台处理。共享缓存、源码、锁文件、Pods 和 FVM SDK 的原保护边界保留。
- 识别一致性覆盖块映射、单行 flow、引号和无 `lib/` 的合法 Flutter 声明；清单损坏、超限、重复或误导项拒绝。2026-10-23 已通过真实 Swift 菜单 / 传输、清理白名单、无 FVM 分发及安装映射隔离回归；两包在原 `work/*DerivedData` 路径重建成功、深度签名与打包脚本字节核对通过，精确路径登记为启用并刷新 Finder。真实右键可见性尚未单独复核，UI 验收时 Finder 窗口持续发生用户变更；未执行用户工程清理、提交或推送。

## 二十一、<span id="android-simulator-repair">双端桌面 Android 模拟器检测与修复</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-23 指定将 Android 模拟器一键检测与修复纳入系统桌面右键，并要求写入 `OS@Extension` 的 macOS / Windows 双端；状态：需求与项目范围已确认，源码实现与验证分别记录；创建 / 更新：2026-10-23。
- 两端各新增普通源码目录 `JobsAndroidSimulatorRepairer`，功能标识 `android-simulator-repair`，菜单“Android 模拟器检测与修复”，仅系统桌面空白显示；独立安装 / 卸载并接入总面板，不新增内部 Git，不依赖旧 JobsCommand@SourceTree 路径或兄弟功能目录。原 `JobsCommand@Flutter/Flutter@MacOS/小工具/【MacOS】🛠️Android 模拟器一键检测与修复.command` 保留。
- 仅处理在线本机模拟器，精确设备号并复查 QEMU / AVD 身份；只读检查保留异常退出码。恢复安装位置、检查实际 `/data`，按确认执行编译缓存重置及单一精确包名卸载；卸载会删除该应用数据。不批量卸载内置应用，不执行 Wipe Data，不把配置写入等同于扩容成功。
- 容量调整先停机并确认进程与锁释放，完整备份 AVD 后再改配置，不缩容；不可靠定位、链接或外置 userdata 路径拒绝自动写入。启动后复核实际容量和剩余空间，失败保留备份并返回异常；不自动改代理或全局环境。

## 二十二、<span id="hidden-files-toggle">桌面与文件夹空白处切换隐藏文件显示</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="selected-item-visibility">所选文件／文件夹隐藏属性</span>（来源：用户2026-11-18明确要求；需求 confirmed；适用本仓双端）：在既有全局隐藏文件显示菜单之外，增加直接设置所选文件／文件夹隐藏状态的独立能力。双端工程目录 `JobsFileVisibility`、功能标识 `file-visibility`；提供明确的隐藏／显示动作，支持多选，只改变所选对象自身隐藏位，不递归、不改名，不改全局显示偏好。用户于 2026-11-29 明确要求针对右键瞄准的文件或文件夹按隐藏属性只显示反向动作，已隐藏显示「显示所选项目」，可见显示「隐藏所选项目」。MacOS 点开头名称仍遵守系统规则，不为显示而自动改名；恢复前先通过既有显示隐藏文件入口让目标可选。源码、成品、安装与各端验证以 `OS@Extension/项目相关报告/右键真实目标资产盘点.md#file-visibility-menu` 为准，不能把一端隔离验证视为双端原生菜单验收。

- 来源：用户于 2026-10-23 指定 `JobsCommand@Flutter/Flutter@MacOS/小工具/【MacOS】⚙️双击显示隐藏文件.command`，要求把功能放入右键菜单，并明确作用范围为系统桌面、任意文件夹空白处；状态：产品需求已确认，源码与隔离验证完成；创建 / 更新：2026-10-23。适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`，原双击脚本保留显示隐藏文件行为。
- 独立普通源码目录 `JobsHiddenFilesToggler`，功能标识 `hidden-files-toggle`，菜单“显示 / 隐藏文件”，接总安装 / 卸载及原生选择器，并保留裸露的独立安装 / 卸载入口；不新增内部 Git。只在 Finder container 回调显示，桌面 nil target 允许，选中项、工具栏和侧边栏菜单不显示。
- 宿主 / 扩展 ID 为 `com.jobs.hiddenfilestoggler` / `com.jobs.hiddenfilestoggler.findersync`，固定 URL `jobshiddenfilestoggler://finder/toggle`，两种 URL 回调单次去重。点击直接通过 CFPreferences 同步读取、规范布尔、反转写回及校验 `com.apple.finder/AppleShowAllFiles`，再刷新当前用户的 Finder；不弹 Terminal、不模拟按键或请求辅助功能权限。菜单出现范围为空白处，显示状态对该用户整个 Finder 生效；不改文件名、权限或文件隐藏属性。
- 安装与 `--initialize-finder-extension` 仅初始化菜单，不触发切换；卸载保留最后一次显示偏好。源码和隔离菜单 / 派发 / 偏好 / 安装测试、双 target Debug 构建及深度签名通过；临时系统登记已按精确路径注销，本机偏好保持原值。真实安装后的桌面 / 目录菜单及点击刷新尚须实机验收；未提交推送。

- 2026-10-23 验证：Mac 新业务 25 组 / 182 断言、独立安装 66、总映射 34、Swift 传输 66、宿主 26、新桌面门禁 14 及邻接回归通过；Debug 双 target、深度签名和打包核心字节对账通过，Xcode 临时登记已精确清理。Windows 新业务 96、Architecture 499、Catalog 47、ActionModules 120、纯 C++ 桌面 9 断言及 16 包模板一致性通过；已接 CI 业务与原生编译检查，尚未推送触发。独立安全审查通过，文档 TOC / 链接检查通过；未真实安装、刷新 Finder、修改本机 AVD、提交或推送。真实 Finder 菜单、Windows 5.1 / MSVC / Explorer 与既有 userdata 迁移仍待目标机。

## 二十三、<span id="ipa-resigner">单个 IPA 文件免编译重签右键入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-23 明确要求重签功能纳入右键菜单，且只有后缀为 `ipa` 的文件才显示；状态：需求已确认、源码与隔离验证通过；创建 / 更新：2026-10-23。仓库为 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`，独立安装单元 `JobsIPAResigner`，功能标识 `ipa-resign`、菜单“IPA 免编译重签”，已接独立及总安装 / 卸载入口。
- 只接受单个普通 `.ipa` 文件，后缀大小写兼容；其它后缀、目录、目录包、符号链接、多选和空白位置隐藏。点击、URL 解码、宿主与 Terminal 执行前复核；路径作为唯一位置参数传递，不使用原业务脚本不支持的 `--file`。
- 规范源为 `/Users/jobs/Documents/Github/JobsGenesis/JobsCommand@iOS/其他/【MacOS】✍️IPA免编译重签.command/【MacOS】✍️IPA免编译重签.command`，扩展的 `Scripts/ResignIPA.command` 与其逐字节一致并随 App 打包，双击原入口保留。先显示业务自述并回车确认，保持原团队与 Bundle ID，验证成功后原路径覆盖 IPA，再询问设备安装；旧包不自动备份，安装失败保留重签结果。
- 右键私有载体只复制完整业务脚本，不复制源码旁的“描述文件”目录；默认使用用户 Xcode 缓存，补充文件目录用于独立脚本入口。主脚本、扩展及 Scripts 就近 README 已按功能颗粒度对账。
- 菜单 81 条、传输 51 条断言、独立安装 15 项 / 97 断言、总映射 8 项 / 27 断言及类型、Shell、plist 检查通过；临时 Debug 两 target 构建、深度签名与打包资源字节校验通过。构建自动产生的临时系统登记已精确注销，未启用扩展或刷新 Finder，真实菜单、Terminal 自动化权限与真机重签安装仍需目标机验收；未提交推送。

## 二十四、<span id="ios-tools-and-installer-groups">iOS 工程辅助菜单与安装面板分组</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="git-remote-open-selection">Git 远程地址按数量选择</span>：来源：用户于 2026-11-13 根据 Finder 截图明确要求 WindowsOS 同步；状态：需求 confirmed；创建 / 更新：2026-11-13。适用 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 双端“打开 Git 远程地址”：唯一 remote 直接打开，多个 remote 必须通过 fzf 明确选择，不因当前分支 upstream、origin 或排序而跳过；列表显示远程名称和脱敏网页地址，取消、空选、选择器失败不打开默认项。Mac 聚合 JobsProjectTools 与保留独立入口共用打开实现，Windows 仅多 remote 时转交可见 PowerShell；复制远程地址保留既有优先规则。源码与终端隔离验证不代表已安装菜单或 Windows 原生 Explorer 已验收，更新安装须另行执行。

- 来源：用户于 2026-10-24 要求核对两项 iOS 清理并在重叠时保留构建产物入口；状态：已核实并实现；适用仓库同本笔记。两项均涉及 DerivedData，现仅保留“清理 iOS/Xcode 构建产物”；旧 `ios-clean-cache` URL、配置及安装 / 卸载参数统一迁移到 `ios-clean-build-artifacts`。移除随包旧缓存脚本，不将其删除 Pods、锁文件和所有工程 DerivedData 的更大范围行为合入保留入口；当前工程白名单、预览和 `CLEAN` 确认不变。活动 iOS 动作由十二项变十一项，面板 iOS 分组含 IPA 为十二项，本清理合并使原五十项减少一项；工作区另有并行新增两项，结束时按当前选择器与安装映射核对为五十一项 / 十四安装单元。本条替代下文旧缓存入口与旧数量（`superseded`）。菜单、传输、配置迁移、资源同字节及四种屏幕尺寸布局已通过隔离验证；真实扩展重装和用户工程清理未执行。

- 来源：用户于 2026-10-24 通过两张菜单截图明确要求归并层级；状态：需求已确认；适用仓库同本笔记；创建 / 更新：2026-10-24。`Pod Install` 和 iOS/Xcode 构建产物清理进入 `JobsIOSTools` 的“iOS / CocoaPods 辅助工具”二级菜单，新增动作 `ios-pod-install`、`ios-clean-build-artifacts`，辅助工具共十二项。Pod 保留 `Podfile` + 同层 `*.xcodeproj` 门禁及原生单行命令，清理保留原完整脚本、`CLEAN` 确认和 Flutter 根目录排除；原 Terminal 外层仅保留通用终端、Android / 鸿蒙清理、代码地图。安装选择 `pod_install` 保持兼容，iOS 清理独立勾选，原通用清理选择只管理 Android / 鸿蒙。
- 同次确认：新增一级“Git操作”，下含拉取 Git 到最新、打开 / 复制 Git 远程地址、配置动态代理、空白 Commit 并 Push 五项；沿用 `JobsProjectTools`，IDE 三项仍为一级入口。只对有效 Git 普通文件夹及内部空白处显示，支持根目录、子目录、子模块和 linked worktree；普通非 Git 目录、文件、包、多选、损坏元数据和桌面空白隐藏。该范围替代 `git-dynamic-proxy-menu` 旧 macOS 桌面限定及旧分散 Git 外层入口（superseded，仅此场景；Windows 不变）。当时总面板为 32 项 / 12 个现行安装单元，现行 Flutter 叶子粒度见[统一 Flutter 功能归集](#flutter-tools-consolidation)；迁移保留旧勾选、停用旧代理菜单并原子收回 Terminal 外层空白提交项，不自动运行 Git 业务或修改代理配置。
- 2026-10-24 验证：iOS 9 组 / 106 断言、真实 Git 菜单 255 断言、Git 迁移 9 项、宿主双回调去重 4 断言、旧代理兼容 7 项 / 40 断言，以及根安装 / 菜单、Terminal 传输和四种屏幕布局回归通过。三个包已在原登记路径构建、签名验证、脚本资源字节核对后更新启用并刷新 Finder；配置原文及注册状态备份在 `work/menu-regroup-2026-10-24`。未执行真实 Pod 安装、清理、拉取 / 提交 / 推送或代理配置；真实 Finder 菜单观察遇到用户持续切换窗口，未单独完成画面验收；未提交推送。

- 来源：用户于 2026-10-23 明确列出 JobsCommand@iOS 的九个脚本，要求进入 macOS iOS 项目目录右键；随后要求总安装面板按用途分组，每组和底部全局各有“全选 / 全不选”，并根据预览指定 `Pod Install` 与 `Pod Update` 相邻、首字母大写；状态：产品要求已确认；创建 / 更新：2026-10-23。适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`。
- `JobsIOSTools` 为自包含 App + Finder Sync，随包保留十项业务脚本、固定动作表和独立安装 / 卸载入口，原双击脚本保留。十项为 iOS 缓存清理、禁用 CocoaPods 构建沙盒、安装 CocoaPods、CDN 切换 GitHub 源、提取 Pod 文件、Pod Update、Xcode 依赖查询、更新本地仓库、本地 Pod 编译检查、安装 / 升级 JobsCodeSnippets。当前层工程标记决定普通 iOS 工具显示；编译检查额外要求当前目录直接存在普通 `*.podspec` 文件，含隐藏文件，只有子层存在或同名目录不满足；不在系统桌面显示。菜单、点击、宿主和终端分发均复核目标。
- 来源：用户于 2026-10-23 指定将 JobsCodeSnippets 安装脚本加入 iOS 工程右键，要求已有安装升级、保护暂存内容、合并仍冲突时恢复最初状态并提示人工合并；状态：需求已确认。固定动作 `ios-code-snippets` 通过 `--finder <项目>` 调用与独立源逐字节相同的随包脚本，实际目标始终为 `$HOME/Library/Developer/Xcode/UserData/CodeSnippets`，不是所选工程。规范源位于 `/Users/jobs/Documents/Github/JobsGenesis/JobsCommand@iOS/配置相关/【MacOS】⚙️双击安装JobsCodeSnippets.command/`，修改时同步 Tools 资源与 SourceManifest 哈希。
- 片段升级在私有完整副本中先 stash 暂存 / 未暂存 / 未跟踪内容，再沿当前分支明确上游 fetch、无 commit 合并，分别三方恢复工作区与暂存部分；不自动生成分支提交或推送。分叉成功保留待提交合并；失败时真实目录、HEAD 和原始 index 不动，保留候选冲突现场并提示手动合并。发布前核对文件内容、权限、修改时间和链接目标；同级原始备份保留，固定锁阻止重复更新。非空非 Git、外部元数据、特殊 index 标记、未完成操作等不可靠状态保留并停止；本机真实片段只读检查，网络更新与 Finder 部署另验。
- CodeSnippets 验证：原生 zsh 隔离核心 23 组 / 113 断言通过，菜单分发 / 资源 3 组 / 22 断言及安装映射 10 组 / 40 断言通过；覆盖同文件部分暂存、已有 stash、分叉待提交、ignored 同名碰撞、失败原始字节保护与内容 / 权限 / 链接并发变化。独立源和 Tools 副本 cmp 与 SHA-256 一致，语法与文档目录检查通过；未实际安装扩展、更新真实片段、提交或推送。
- 总安装面板固定分为 IDE、Git、文件与通用工具、Flutter、iOS / CocoaPods、模拟器六组。每项恰好属于一组；组内按钮只影响本组，底部按钮作用于全部，组与总计数实时更新。全不选时安装按钮置灰，回车同样不能提交。按真实控件尺寸使用两列 / 三列及矮屏紧凑间距；超高滚动与当前数量以[Flutter 安装叶子粒度](#flutter-tools-consolidation)为准，旧固定不滚动描述已替代；此布局也替代第二节旧固定“矮屏两列”的表述，保留原有空选门禁和工程去重。
- 功能逐项选择、同工程只构建注册一次；重新安装与已有 iOS 功能取并集，部分卸载保留其它项。显示标题 `Pod Install` / `Pod Update` 不改变实际小写命令、既有动作 ID 或 Pod Install 的原生终端执行方式。安装菜单不自动运行清理、Pod 安装更新或编译检查。
- 验证：真实 AppKit 组内 / 全局控件、空选回车、四种屏幕尺寸与 UI 预览通过；iOS 隔离业务、私有路径载体、隐藏 Podspec 及 URL 双回调去重通过；双 target Debug 构建通过。真实扩展启用、Finder 菜单、Terminal 自动化权限及用户工程业务仍须安装后验收；本任务未执行清理或 Pod 业务、提交、推送。

## 二十五、<span id="harmony-simulator-repair">双端桌面 Harmony 模拟器检测与修复</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-24 根据 Android 模拟器检测修复菜单要求补齐英文名称的 Harmony 对应功能，并指定 WindowsOS / MacOS 两侧右键菜单；状态：需求 confirmed、源码与隔离验证完成；创建 / 更新：2026-10-24。双端各有独立普通目录 `JobsHarmonySimulatorRepairer`，标识 `harmony-simulator-repair`，菜单“Harmony 模拟器检测与修复”；仅系统桌面空白显示，不需要 Flutter 项目。独立安装 / 卸载和总面板均接入，不新增内部 Git。
- 使用已有官方 DevEco Emulator，诊断 CLI、Release 镜像和实例，精确选择已有本机模拟器；不套 Android adb / pm，不自动下载或接受许可。冷启动使用官方 `-bootMode coldboot`（能力探测，6.1.0 Release 起支持），运行实例先停止并轮询 `isRunning=false`，再启动回读 true；保留应用与数据，不使用 reset / wipe。未知字段、停止失败、状态超时或实例身份改变均停止。官方运行状态不代表 OS 开机或 HDC 已就绪，真实启动仍单独验收。
- Mac 还可在全部模拟器停机、实例及 SDK 路径可信时，完整备份单一实例后修复失效 `config.ini` SDK 路径；SDK / HDC 健康检测、备份逐文件对账、发布前 inode / 原内容 hash / 停机复检，拒绝链接及控制字符路径，避免覆盖并发改动。两端固定名称 / 路径 / 类型 / 版本及本地文件身份；Mac 要求并固定 UUID，Windows 在字段存在时固定 UUID，防确认期间同名实例重建。Windows 本轮范围为诊断及冷启动，不声称具有 Mac 的 SDK 配置写入能力。
- Mac App / 扩展标识 `com.jobs.harmonysimulatorrepairer` / `.findersync`，固定 URL `jobsharmonysimulatorrepairer://simulator/repair`。业务 18 组 / 120 断言、独立安装 10 组 / 66、传输 66、宿主去重 26、新真实菜单 14 条 Swift 断言、总映射通过；双 target 临时 Debug 构建、深度签名和随包核心字节一致通过，临时登记已精确清理。Windows 假 CLI / 安装 / 源码门禁、C# 编译及组合回归 1,099 条断言通过；已接 CI 的三包 MSVC 编译和临时 NTFS ACL 回归，真实 Windows / DevEco / Explorer 待实机。
- 当前安装数量：2026-10-24 依据双端真实选择器及根映射，Mac 51 项 / 14 安装单元 / 28 源码工程，Windows 32 项 / 19 包 / 27 源码目录。保留原分组及空选门禁。Mac 根回归中有 1 项既有 Flutter 资源对账因 SourceTree 旧目录路径失效未通过，与本次新增代码无关；未扩大修改范围。未真实安装、重启用户模拟器、提交或推送。

## 二十六、<span id="git-commit-rollback">双端 Git 文件夹提交回退右键菜单</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-26 指定 SourceTree 的“♻️双击Git（识别子Git） 提交回退”功能，要求进入 macOS / Windows 系统右键，且只对 Git 管理的文件夹显示；状态：需求 confirmed；创建 / 更新：2026-10-26。两端源码分别位于 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension/JobsGitRollback` 与 `WindowsOS@Extension/JobsGitRollback`，标识 `git-rollback`，入口“Git操作 → Git 提交回退”。
- 支持根目录、工作树内部普通目录、嵌套 Git、子模块 gitfile 与 linked worktree；无效内层 `.git` 不借用外层仓库通过，文件、多选、链接、裸仓和 Git 元数据目录隐藏。仅处理所选目录所属最近工作树，不递归 reset 子仓、不联网 fetch、不提交推送。
- 保留六模式：upstream soft / hard、历史提交 soft / hard、tag hard、reflog hard。fzf 子层 `←` 回模式层，Esc / 空选 / EOF 不执行；hard 要精确 `YES`，固定提交并复核仓库、分支、HEAD、索引和改动。soft 保留索引和工作区且要求祖先；hard 可能删除阻碍目标检出的未跟踪路径，不承诺全部保留。
- macOS 完整打包 SourceTree 核心，运行时不依赖另一仓库；后台宿主和 Terminal 执行前复核最近工作树根与实际 gitdir，拒绝 core.worktree 改绑，Git 环境隔离只限子进程；独立入口转交 `JobsProjectTools` 单项，统一 Git 菜单共六项，原 IDE / Git 选择保留。独立 / 聚合构建、签名、传输、目录识别、回退门禁及总面板隔离回归通过；本机已在既有原路径更新构建并启用，旧 App / 配置 / 登记备份位于系统临时目录 `JobsGitRollback-before-4Wxmm9aG`。初次交付仅完成登记，GUI 工具当时返回 `cgWindowNotFound`，菜单未验收；该“画面待验”状态已由下述用户反馈和真实菜单验证取代（superseded）。未对用户仓库执行回退。
- Windows 使用独立原生动态 ContextMenu handler，菜单回调只读 Git 元数据，点击后独立 PowerShell 窗口确认；安装需匹配架构 MSVC / Windows SDK。原生编译、Explorer 显示和 Windows PowerShell 5.1 目标机仍需实机验收，本机没有运行中的 Windows VM。不把 macOS 的 PowerShell 7 隔离验证等同 Windows 实机通过。

- 最终验证：macOS 最新统一产物再次构建、深度签名、资源 cmp 与精确路径启用均通过，原八项选择完整保留；Mac 当前 52 项 / 14 安装单元 / 29 源码工程，Windows 33 项 / 20 包 / 28 源码目录。Windows 隔离 Git / UTF8 编码回归、可移植 C++ 元数据、总安装 / 业务模块 / 架构回归通过；PS5.1 默认 ASCII 的中文选择故障与 32 位注册表视图边界已修，写入中的 reset 不受固定只读超时强杀。原生编译与 PS5.1 检查已接 CI 源码，但未提交推送或触发远端运行。两仓目录过滤器清单和字节往返已核验。

- 用户反馈与真实菜单修复（2026-10-26，confirmed / verified）：用户截图显示大 Git 根文件夹没有整个 Git操作组，并明确要求大 Git / 子 Git 均显示。生产配置仍以 Foundation Home API定位，在 Finder 沙盒中指到容器空目录，导致 enabledFeatures 返回空并隐藏 IDE / Git 全组。现改用 getpwuid_r(getuid())读取真实账户 Home 下原 EnabledFeatures.txt；缺失或无效配置仍保持关闭，不创建容器副本、不默认全开。新增14条生产配置回归，原272菜单与5派发断言、两target类型检查及本机原路径构建签名均通过。
- 真实验收：主代理通过原生 Finder 菜单实际右键 `/Users/jobs/Documents/Github/JobsGenesis`（大 Git）和 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`（子 Git），两处均读到“Git操作 → Git 提交回退”，子 Git 子菜单还实际选中该叶子但没有点击执行。九项原配置逐字保留；更新前App / 配置 / 登记备份在系统临时目录 `JobsGitMenuVisibility-before-kxWnOOAa`。已部署修复；未执行真实回退、提交或推送。


## 二十七、<span id="menu-icons-and-execution-state">双端菜单图标与运行权限状态</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-26 通过 README 右键截图明确要求，状态：confirmed；适用范围：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 双端，创建 / 更新：2026-10-26。所有自有右键菜单在名称前加与脚本作用相近的 emoji，不同功能不重复；同功能跨平台与兼容入口保持一致，父菜单与不同叶子各用独立标识。只改显示标题，不改动作 ID、传输或安装选择；示例为 `📋 复制绝对路径`、`📦 Flutter打包`、`⏪ Git 提交回退`、`🔓 运行授权`、`🔒 解除运行授权`。
- 两个权限入口只对单个可执行 / 脚本格式文件显示；README、文本、图片等普通文档即使误有执行权限也不显示。适用文件上两项都保留：已有运行权限则授权置灰、解除可点，没有权限则反向；点击复核目标和权限。此条替代第十六节及旧索引的“单个普通文件不限后缀”菜单范围（superseded）；目录、包、链接、多选、空白菜单仍排除。两个扩展继续独立安装卸载，不合并安装单元。
- macOS 白名单脚本、无扩展 shebang 与 Mach-O MH_EXECUTE（含 Universal）作为格式资格；执行状态按任一 POSIX 0111 位，与解除 a-x 一致。关闭 NSMenu 自动启用以保留置灰。请求与宿主复核格式，独立 Shell 脚本保留原普通单文件权限操作语义。Windows 按本平台执行 / 脚本后缀和当前用户 ExecuteFile 探测，权限未知时两项置灰，后台同步拒绝普通文档，不重复写已达目标的 ACL。
- 2026-10-26 验证：Mac 两个真实菜单测试共 194 条 Swift 断言、两套格式 / 传输测试各 63 条、授权业务 192 / 解除 204 断言通过；其它菜单与图标覆盖 / 唯一性回归通过。14 个当前启用 App 已沿原 DerivedData 路径构建、深度签名、原路径登记并刷新 Finder；三份功能配置逐字节保留。原生 Finder 实际右键验证了 0644 脚本、0755 脚本的互斥置灰，以及 0755 README 隐藏两项，未点击权限业务。更新前 App / 配置 / 登记备份位于系统临时目录 `JobsFinderMenu-before-20261026-43484-19tdirr`。
- Windows 本机隔离验证 957 项通过，含权限 60、C++ 菜单策略 30、Catalog 55、Architecture 614、Flutter 派发 160、文档目录 38；28 个包与原生叶子 / 组标题覆盖及唯一性通过。真实 MSVC / Explorer / Windows ACL 尚需目标机验证，本轮未注册 Windows 菜单或修改真实 ACL。两端未提交推送。


## 二十八、<span id="desktop-order-ide-scope-maintenance">桌面固定顺序、动态隐藏动作与 IDE 打开约束</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-26 连续通过桌面与空 work 文件夹截图明确要求，并指定 MacOS / WindowsOS 同步；状态：产品约束 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-10-26。
- 两端隐藏文件菜单必须同时变化 emoji 与下一步动作：当前隐藏时“👁️ 显示文件”，当前显示时“🙈 隐藏文件”。不再把两种动作写在同一菜单标题内；读取异常则状态不可用并置灰，不能猜测。菜单只读状态，用户点击后才改变当前用户全局文件管理器显示偏好；不改文件属性。此条替代第二十二节及旧菜单图标快照的固定“显示 / 隐藏文件”标题（superseded）；安装面板可保留功能总称。
- macOS 桌面自有菜单需由同一 FinderSync 按固定表生成，三个创建入口连续：“新建 iOS → 新建 Android → 新建 Harmony”，之后 Android 检测修复、Harmony 检测修复、隐藏文件动作；未启用叶子直接省略，普通文件夹背景仍仅提供隐藏开关。采用自包含 `JobsDesktopTools` 聚合并保持六个叶 ID、原独立安装入口兼容；本要求替代这六项旧“各自独立菜单扩展决定顺序”的部署方式，原业务不重写。不要把其它应用菜单的相对位置当成本仓可控能力。
- <span id="ordered-background-menu-20261118">完整背景菜单固定顺序</span>（用户2026-11-18截图重申，confirmed）：顺序扩为新建文件、iOS／Android／Harmony新建、Android／Harmony修复、显示／隐藏文件、update、磁盘剩余；此前只固定六项不足以约束新建文件／update／磁盘的跨扩展位置。四独立Mac宿主仍各管业务，联合App通过相对资源DesktopMenu.json指定唯一背景菜单输出者；安装／卸载／回滚重建白名单清单，逐叶开关保留。完整顺序须更新四模块并用applications路线，独立build路线或旧模块混用不保证整组；手动禁用输出扩展会关闭整组背景展示。Windows六个适用独立handler以整数命名空间＋rank协作排序，不新增Mac专属项。源码、隔离验证和四Mac通用构建已通过；用户同日确认更新后四模块已原位发布，目录节点与既有权限／扩展属性保全，14项精确登记前后逐字节一致、4目标连续60秒稳定；其它10业务模块未改；真实签名沙盒核对唯一owner、桌面九项／普通目录三项、0业务派发通过，八Mach-O独立摘要及四模块strict/deep验签通过。备份fixed-desktop-menu-20261118-0751d205；Finder目视受cgWindowNotFound限制、Windows原生另验，详见项目根项目相关报告/右键菜单顺序资产盘点.md。
- IDE 入口首先排除空目录；仅 `.DS_Store`、`Thumbs.db`、`desktop.ini` 也算无意义空目录，其余隐藏项包括 `.git` 算内容。Android Studio 仅 Android 原生 / Flutter 官方 / Flutter 鸿蒙根目录；VSCode 对非 iOS 的非空普通目录；Xcode 仅有明确 iOS 平台证据的当前工程目录或有效工程包。Flutter 根含 `ios/` 子目录仍 Flutter 优先，单独进入 `ios/` 才按本层原生工程；纯 macOS 工程或单独 `Package.swift` 不自动判 iOS。拒绝普通文件归一父目录、链接、多选等绕过；菜单与执行前同义复核。此条替代第四节旧“所有 Xcode 工程等价于 iOS”“任意目录均可 Android Studio”的范围（superseded）。Windows 没有 Xcode 菜单；不顺带改变 Visual Studio 既有范围。
- 用户明确要求将上述打开约束写进相关 README；总览、聚合包与独立 IDE 包说明须和实现一致。用户进一步说明为了下次修改，Mac 总 `【MacOS】🧩安装Finder扩展.command` 及 Windows 总入口/真实编排器必须保留可检索维护注释，说明“面板选项 → 功能 ID → 包/聚合工程 → 菜单实现 → 宿主业务/资源 → 安装产物 → 持久配置”的映射。找不到某个菜单标题时，应顺该映射检查当前源码、旧别名、系统登记产物和 Git 历史，不能仅凭一次文字搜索就断言它来自仓外。


- 2026-10-26 本机部署与验收（verified）：新 `JobsDesktopTools` 双 target 在自有 `work/DerivedData` 构建、深度签名及登记通过；首次只迁移原六个明确启用叶子，六旧菜单扩展已停用且 App 保留，当前共九个启用安装单元。原三份功能配置与 AppleShowAllFiles 偏好逐字保留，十四份复制源码 / 资源与来源一致。Finder 对真实桌面路径背景实测三新建连续、两修复和“🙈 隐藏文件”的固定顺序，未点击模拟器或隐藏业务。IDE 聚合沿原注册路径更新，Finder 对空目录、Android、iOS 和纯 macOS 工程实测符合对应三个 IDE 打开条件，未实际打开 IDE。原 App / 配置 / 登记及偏好只读快照保留在系统临时目录 `JobsContextMenus-before-20261026-18932-hyrhr1`，桌面事务备份另见安装日志。
- 最终 IDE 交叉复核补齐未知元数据边界：已有工程元数据不可读、编码 / XML 损坏、超过 1 MiB 或明确工作区引用无法解析 / 循环时，不能当作非 iOS 误放行 VSCode / Android Studio；有效 Flutter 根仍优先，正常 macOS、SDK 宏与纯 Package 保持可用。Mac 三份检测器同字节，229 条菜单与 108 条识别回归通过，四份相关 README 已说明边界，最终原生构建与原路径登记同步验证。
- 验证基线：聚合菜单 170 条 Swift、宿主 12 条、事务 / 资源 11 组 44 条、六旧兼容入口 54 组 210 条、五根桌面映射 20 组 35 条、iOS 根 13 组 48 条、Flutter 根 37 组 477 条均通过；原隐藏菜单独立 44 条及业务 / Delegate 回归通过。Windows 隐藏功能为本轮新补的独立包，菜单绑定显式 Show / Hide，后台已达目标时不重复写；二十九源码目录、二十一包、三十四选择项。Windows IDE 78 / C++60、隐藏 28 / C++16、架构 645、业务 156、面板 30、Catalog 57 及文档往返通过。Windows 原生 MSVC / Explorer / 真实设置仍须目标机验证；未改真实 Windows 偏好，两端未提交推送。

## 二十九、<span id="git-sourcetree-opener">Git 分组 Sourcetree 入口退役与历史</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 最新决定（2026-10-29，用户截图明确 confirmed）：双端去掉“用 Sourcetree 打开”，不再根据应用安装状态显示；总管理面板不再提供新安装选择，旧标识 / 独立包只保留必要的兼容与卸载路径。下列2026-10-26新增和可见性要求为历史，已由本条替代（superseded），其它 Git 功能和用户的 Sourcetree 应用保留。

- 来源：用户于 2026-10-26 明确要求 Git 分组加入“用 Sourcetree 打开”，没有安装时不展示；状态：需求 confirmed；适用范围：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-10-26。两端统一“🌳 用 Sourcetree 打开”，位于 Git 分组首项，只接受有效工作树普通目录；从子目录打开最近的仓库根，嵌套 Git、子模块与 linked worktree 保留各自工作树。菜单生成和点击前重新检查应用及 Git；未安装或安装文件已移除则隐藏，不自动安装应用或执行 Git 写操作。
- macOS 归 `JobsProjectTools`，功能 ID `git-sourcetree`；通过 `Shared/SourcetreeApplication.swift` 验证真实 App 标识与可执行文件，宿主以文件 URL 打开仓库。Windows 独立 `JobsSourcetreeOpener`，ID `open-sourcetree`，原生 handler 查 App Paths / 常用安装位置，与回退 handler 复用 Git 父菜单，后台复核后调用 `SourceTree.exe log -f`。两端总安装、卸载、维护映射及 README 已接入，不改变其它功能选择。
- 首轮验证：Mac 菜单、应用检测、特殊路径、异步回调、安装配置及集成回归通过，宿主与扩展构建、深度签名校验通过；本机在原路径更新登记并启用，原九项选择保持，仅新增 `git-sourcetree`。更新前 App / 配置 / 登记备份位于系统临时目录 `JobsSourcetree-before-bq42GF`；当时 Finder 画面工具返回 `cgWindowNotFound`，未验真实点击。Windows 隔离回归及便携 C++ 检查通过，真实 MSVC / Explorer / 应用启动待目标机验证；Mac 的首次“真实点击待验”状态由下条实测替代（superseded）。
- 用户反馈与实际修复（2026-10-26，confirmed / verified）：用户反馈菜单点击无效。`JobsProjectTools` 只有 `@main NSApplicationDelegate`、没有 nib / storyboard，也没有显式委托连接；AppKit 的该入口仅调用 `NSApplicationMain`，不会创建或挂接委托，导致 URL 请求无人处理。现移除 `@main`，增加宿主 target 的 `main.swift`，进入事件循环前创建并强持有 `AppDelegate`、设置 `NSApplication.shared.delegate`。此前直接构造委托的派发测试绕过启动缺陷，新增生产入口回归验证 weak delegate / URL handler 的强引用保持、真实生命周期注册和空闲退出（15 条断言与 target membership 检查），原 6 条派发与 26 条打开行为继续通过。
- 实际验收：本机原路径重新构建、深度签名和启用通过，全部十项配置与更新前逐字节一致；备份在系统临时目录 `JobsSourcetreeHost-before-A34yZc`。主代理真实操作 Finder，在 `OS@Extension` 内右键 `MacOS@Extension → Git操作 → 用 Sourcetree 打开`，Sourcetree 实际出现 `MacOS@Extension (Git)` 窗口，窗口 URL 精确对应本仓绝对路径，后台宿主随后自动退出。没有执行 Git 写操作、提交或推送。

## 三十、<span id="unified-feature-manager">双端安装与卸载合为管理入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="manager-selection-controls-20261128">macOS 总面板选择控件与右侧状态</span>（来源：用户于 2026-11-28 提交截图并明确说明，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension` 的总面板）。分组标题整行位于卡片底色之外、功能项上方，复选框、组名、「已选」计数和拖动手柄同排。复选框控制本组，滚动置顶时沿用同一控件。底部用一个「全选」复选框控制全部功能，关闭入口沿用系统窗框与应用菜单。部分选中时显示短横线，再按下会全选，执行期间原有锁定规则继续生效。逐项状态区移至卡片右侧，文字右对齐，图标和活动指示器共用固定位置。旧版总面板的分组／全局两按钮及状态文字左对齐约定 superseded。行为和验证见项目 `项目相关报告/大前端右键工具资产盘点.md#macos-manager-selection-controls`。

  - <span id="manager-feature-search-group-header-20261129">总管理面板搜索与分组标题</span>（来源：用户于 2026-11-29 提交 Finder 安装面板截图并明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension` 总管理面板）。右上角输入文字并按功能标题包含匹配，命中项列在搜索框下方，在原功能标题中用黄色底标出命中文字。用户同日补充要求加宽搜索框，并根据 Finder 面板截图要求拉开搜索框与结果列表的垂直距离。下拉列表锚定在搜索框下方并留出可见间距，两者保持等宽和左右边缘对齐。每组标题用较大字号、蓝色底和对应图标，组头蓝底左右外缘与下方功能卡片对齐。点击蓝底标题区域等同于点击本组复选框，选中和取消本组时都播放组图标动画。「Flutter 工具」组名省去「· 子菜单功能」。拖动手柄最右一列点沿下方圆形状态标记的右缘对齐。各端实现与验证见 `项目相关报告/管理面板日志资产盘点.md#panel-feature-search`。

    用户同日明确六组动效。文件与通用工具选中时打开文件夹、取消时合上，模拟器工具选中时显示器变白、取消时变黑。Flutter 蝴蝶与鸿蒙小鸟在两种切换时均扇动翅膀，RN 图标旋转，Web 地球绕自身轴线自转。实现与验证见 `项目相关报告/管理面板日志资产盘点.md#panel-group-icon-motions`。

- <span id="manager-feature-icons-20261128">macOS 总面板每个功能名称前都有图标</span>（来源：用户于 2026-11-28 对照 Flutter 升级项截图明确要求，confirmed；适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。安装／更新和卸载总面板的每个可勾选动作都沿用现有的彩色图标风格，按动作选图标并在名称前显示。现有图标在切换语言后也保留，每行显示一个图标。源码和验证见项目 `项目相关报告/大前端右键工具资产盘点.md`。

- <span id="manager-balanced-columns-20261128">macOS 总面板默认两列高度均衡</span>（来源：用户于 2026-11-28 根据滚动截图明确要求，confirmed；适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）。默认按整组卡片高度分配菜单，滚到底时两边仍有内容。用户于 2026-11-29 再次根据安装面板截图明确要求把 uni-app 整组放到左列。此条更新下文旧版 macOS 的默认列分配，保留手动拖动排序和窄屏单列约定。默认布局、版本迁移和原生验证见项目 `项目相关报告/大前端右键工具资产盘点.md`。

- <span id="manager-draggable-cards">管理面板卡片拖动与紧凑操作区</span>（2026-11-11，用户截图及明确要求 confirmed；适用 `OS@Extension` 双端总面板及随包面板）：每个功能分组作为整体支持手动拖动排序和跨列移动，默认右列仅放 Flutter，其余分组在左列；替代按分组数平均切列的默认布局。布局保存为当前用户偏好，拖动保留功能勾选、正在执行的任务、状态和日志，不改变功能 ID 或执行顺序；窄屏临时单列显示不覆盖保存的列分配。红色“清除构建产物”按钮在安装／更新和卸载模式均位于底部主操作按钮右侧，原有清理可用条件与作用范围保留。安装位置及安装成功后清理两个复选框紧邻排列；主题与语言下拉入口缩短，当前文字居中，完整十语言及跟随系统继续保留。

  - 实施与限定验收（同日，scoped-verified）：Mac 使用分组稳定 ID 保存双列布局，标题抓手启动原生拖动并显示插入线／边缘滚动；等宽卡片保证跨列后状态对齐，空列重开仍可拖回。原生拖放目标回调夹具、活动 worker 状态、持久偏好、十语与800×600碰撞检查、选择与清理／停止回归通过；简中／德文黑夜及藏文白天实际绘图预览已核对，45份源码一致，镜像／共享词库7448断言通过。Windows 标准源及35镜像一致，10703项偏好／布局、131项选择与116项执行断言及PS语法通过；布局按可见分组范围隔离保存，真实JSON保存重读已验。额外架构检查仍被此前Flutter包内13份Action与旧10份断言不符阻断，本轮未改包结构。两端完整鼠标拖动、Windows原生绘制未验。Mac联合App及缓存完整备份在 `~/.codex/backups/finder-draggable-layout-20261111-20261111-57110-1ds76xf/`，安装资源、管理缓存与源码工作缓存已更新，原生App严格深度验签通过；未执行真实扩展安装／卸载。

- <span id="manager-alignment-selection-ten-languages">面板对齐、保留勾选与十语言</span>（2026-11-10～11，用户明确 confirmed）：状态图标／spinner 使用统一图标列，状态文字同起点，同一视觉列内跨分组也对齐。安装／更新与卸载切换保留本会话功能勾选，语言切换同样保留；首次打开默认空选和原执行权限边界不变。MacOS 自动清理选择于 2026-11-14 明确保留同一会话切换卸载／安装前的勾选及手动取消状态；构建目录清空规则保留，完整默认与相关 AppKit 限定验收见[[#manager-default-deployment-checks|默认勾选策略]]。Mac 主标题为“自定义Finder右键菜单”，Windows 为“自定义Explorer右键菜单”。按当前 Skills 完整支持简体中文、繁体中文、藏文、英文、日文、法文、西班牙文、德文、俄罗斯文、韩文及跟随系统，替代旧三语限定；按钮、说明、动态计数、状态和辅助名称一起翻译，品牌／真实文件名／路径及原始后台日志保留。两端 Scripts/ManagerPanelTranslations.json 共用七种新增语言各352项 English-key catalog，运行时内嵌，不依赖源码仓或在线翻译；原英文／繁体路线保留，字段与占位严格核验。藏文字体及长文案按屏宽换行，小屏保留可滚动列表与操作／日志区，不通过清空选择重建界面。

  - 实施与限定验收（2026-11-11，scoped-verified）：Mac标准源及44份快照一致，7×352译文与canonical语义一致；十语切换、原生完整字形、状态列跨组、800×600屏框及小屏布局通过，偏好／词库／镜像3组7452断言和相关选择／部署隔离回归通过。Windows标准源及35副本一致，10694项语言／词库／迁移断言、131项面板回归及24包parity通过；WinForms原生字体与交互未验。Mac已完整备份至 `~/.codex/backups/finder-ten-languages-20261111-c0dnvY/` 后更新联合App内管理源码、canonical和两处缓存面板可执行，内外App严格深度验签与资源cmp通过；重开生效，没有执行安装／卸载业务。

- <span id="manager-full-row-baseline-20261116">功能整行选择与面板基准沉淀</span>（来源：用户2026-11-16截图及明确要求；状态 confirmed；适用OS@Extension双端总面板与随包面板）：功能行的复选框、标题、图标、普通状态区和行内空白均为同一勾选入口，一次完整点击只切换一次；保留原生Tab／Space／无障碍，失败日志链接及独立按钮优先，拖动／滚动／离行／忙碌不误选，不能把整组背景当一项。当前面板全部需求与差异收口 `项目相关报告/安装卸载管理面板需求资产盘点.md`，今后安装／卸载GUI按[[工作流决策#installer-panel-baseline|统一基准]]执行；主规范为现行 `jobs-gui/references/shell/安装卸载管理面板基准.md`，不复制另一套。

- <span id="manager-background-residency-20261116">双端管理面板关闭与后台驻留</span>（来源：用户2026-11-16截图要求及随后再次澄清；需求 confirmed；适用 `JobsGenesis/OS@Extension` 双端总面板与随包管理面板）：只有没有任务进行时，关闭才弹框选择退到后台或完全退出；安装、卸载及面板构建清理未结束时不询问，直接隐藏到macOS系统状态栏／Windows系统托盘，不能中断任务、关闭输出管道或停止进度日志。状态栏／托盘必须能恢复原窗口和当前选择、进度、日志；完成后继续驻留供查看，忙碌时完整退出受保护且执行退出动作时再核验状态。驻留仅当前会话，不新增自启动；原只返回选择结果的内部兼容调用保留其stdout返回合同，避免调用脚本永久等待。普通关闭不再表示停止后续管理任务，旧管理面板相关关闭描述在此范围superseded；明确“停止安装”仍沿现有单元事务边界。源码、资产、各端验证与运行态同步归 `OS@Extension/项目相关报告/管理面板后台驻留资产盘点.md`，运行中旧进程不热替换、不为部署终止用户任务。

  - <span id="manager-close-sheet-style-20261128">macOS 总面板空闲关闭确认</span>（来源：用户于 2026-11-28 通过截图明确要求，confirmed，适用 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/MacOS@Extension` 的总面板）。标题居中，说明使用较小灰色字，简体中文为「退到系统状态栏？还是完全退出安装／卸载面板？」。「退到后台」「完全退出」「取消」三颗按钮的可见宽度、高度和圆角一致。「完全退出」红底白字，默认退到后台，取消或 Esc 保留窗口。关闭入口按[[#manager-selection-controls-20261128|总面板新布局]]处理。业务驻留语义沿用本条目。

  - Dock 图标增补（来源：用户2026-11-17截图明确要求“运行中退到后台，需要在任务栏上有图标”；需求 confirmed／限定验证 scoped-verified；适用本项目 MacOS 总面板与随包面板）：完整管理模式启动及前后台只显示实际面板的一个 Dock（程序坞）图标；公开启动壳声明 `LSUIElement=true` 后台启动，沿用状态栏入口；点击重开恢复同一窗口、任务和日志，完成后仍驻留。纯选择器保持旧返回合同，不新增设置或自启动。Windows 既有任务栏区域托盘入口继续保留，未机械新增任务栏按钮。49 份源码及安装源已同步，真实 AppKit 策略与重开委托已验；物理 Dock 点击未验、旧进程不热替换，最终证据以后台驻留资产表为准。
  - <span id="dock-launchservices-handoff-20261118">双图标启动身份修复</span>（用户2026-11-18截图反馈，confirmed／scoped-verified）：仅LSUIElement=true不足以避免旧exec链的Dock残留。真实临时LaunchServices实验确认同PIDexec仍继承启动壳Bundle／XPC身份；完整GUI改open -n独立native进程，普通启动壳结束。联合私有快照仅在本会话导出JOBS_FINDER_GUI_WAIT=1，用open -n -W等面板结束才清理；open等待状态不冒充native／业务退出码，非GUI仍exec保留stdout及真实退出码。15helpers、36bootstrap、36监督脚本同步；GUI10测164断言、联合7测89断言、Backend定向3测615断言、87Shell语法通过。用户原88项安装任务正常成功，未中止任务或旧面板；之后原面板自行退出。联合App仅两启动资源及两外签名记录变化，原589项中585项不变、既有元数据和14业务模块／登记保全。备份finder-manager-dock-handoff-20261118-a51d04c9；真实入口CUA超时，物理Dock目视仍未验。此次以独立PID及原PID退出补足旧NSWorkspace regular数量检查的盲区；不重启Finder／Dock、不承诺全局单例。

- <span id="repeat-uninstall-state-20261117">重复卸载的独立状态</span>（来源：用户2026-11-17截图明确要求再次卸载显示“未安装，无需卸载”；需求 confirmed；适用本项目总面板、随包管理入口和嵌入资源）：所选功能在当前路线已经移除或关闭时使用独立无需卸载状态，成功数不再增加；共享宿主因兄弟保留时仍逐叶判断，混合请求分别统计。真实配置／路径读取异常和 worker 失败不能冒充未安装；退役标识不能阻止最后现行功能移除。保留另一位置、未选兄弟、取消及回滚边界。实际实现、源文件／资源同步和各端验收范围以安装卸载面板资产表为准。

- <span id="manager-log-theme-scroll-20261116">双端管理日志配色与手动浏览</span>（来源：用户2026-11-16截图及补充要求；需求 confirmed；适用 `OS@Extension` 双端总面板与独立随包面板）：日志区域必须有白天浅底深字、黑夜深底浅字两套完整背景／文字配色，正文、提示、成功、警告、错误和阶段标题分别匹配对比；跟随系统仍解析为这两套，切换时已有日志同步重着色，保留文本、选区和浏览位置。触摸板、滚轮、拖动滚动条及导航键须可手动浏览；手动滚动暂停自动追尾，重新勾选“自动滚动”恢复末尾追踪，不能让新输出立即拉回底部。纯文本复制和完整磁盘日志继续保留，颜色只是显示属性；原生事件链、源码副本、已安装资源和Windows原生验收分开核对。实现与当前验证边界归 `OS@Extension/项目相关报告/管理面板日志资产盘点.md`，旧进程不因源码更新热替换。

- <span id="manager-theme-and-language">双端安装面板主题与语言</span>（来源：用户于 2026-11-04 明确要求；状态 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 的 MacOS / WindowsOS 安装面板；创建 / 更新：2026-11-04）：主题必须包含“黑夜 / 白天 / 跟随系统”，语言必须包含“简体中文 / 繁体中文 / 英文 / 跟随系统”（此旧范围已由[[#manager-alignment-selection-ten-languages|十语言规则]]替代）。用户同日通过截图进一步确认：主题与语言控件统一放在面板右上角空白处，注意整体美观与对齐。沿用总面板、单功能随包面板与各自独立安装单元，不把本次界面选项扩张成系统全局主题或语言变更；双端实现、模板副本与说明一并核对，源码 / 隔离验证和目标系统桌面验收分别记录。 工程验证口径（2026-11-04，限定范围 verified）：源码及隔离 AppKit 控件验证已完成；Windows 原生 WinForms 与完整桌面视觉验收仍待目标机确认。

  - 紧凑图文入口（2026-11-08；用户截图要求 confirmed／实现限定验证 scoped-verified）：主题、语言标题紧贴各自下拉入口，采用“🎨 主题”“🌐 语言”；按当前界面语言实测标题宽度，不为英文提前留空。双端标签与下拉间隔为6逻辑点、两组间隔16，继续右对齐及窄窗换行。Mac主源与44份同源副本、本机已安装联合App面板源码已同步；原生控件切换／缩放隔离验证、哈希与严格验签通过，重开管理器自动编译。Windows对应实现与36份同源副本同步；既有定向布局／DPI等524条断言及24包一致性检查通过。完整偏好测试被FileHasher既有英文缺译阻断，修改前基线同样复现；Windows原生桌面验收另行核对。

- 日志高度与全选（2026-10-29；用户截图需求 confirmed，实现及本机隔离回归 verified）：总面板和随包面板的底部日志区域须可上下拖动调整高度，右键提供“全选”，macOS 支持 `⌘A`、Windows 支持 `Ctrl+A`；保留操作按钮及功能列表、日志各自滚动。Mac 使用原生 NSSplitView，窗口可缩放；缩窗时也夹紧上下区最小高度，不能只限制拖动而把操作栏压到零。Windows 使用原生水平 SplitContainer；选中文字时追加输出保留选区。Mac 主面板与10份随包副本、Windows35份同源面板及就近说明已同步；Mac 多屏明暗原生控件、后台日志、Windows布局计算/后台/语法及文档往返通过，Windows原生交互仍待实机。不得把隔离控件验证写成 Windows 桌面验收。

- 来源：用户于 2026-10-27 明确要求，总体和每个独立功能的安装 / 卸载两个公开脚本合为一个，通过面板选择只卸载一个或几个功能；状态：需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-10-27。
- Mac 总入口为 `【MacOS】🧩管理Finder扩展.command`，三十个功能目录各保留 `【MacOS】管理…Finder扩展.command`；Windows 总入口为 `【Windows】🧩管理资源管理器扩展.cmd`，单包保留 `Manage.cmd`。入口继续与所属 README 平级、各功能保持独立物理目录；原本自包含的功能包保留整体复制能力，既有聚合别名继续转交对应聚合包。此条替代第二节及相关旧笔记中的“保留成对公开脚本 / 旧文件名”约束（superseded），不改变业务功能和运行授权两项的独立安装单元边界。
- 总面板共用功能清单和叶 ID，可切换安装 / 更新与卸载；首次打开默认空选、切换操作保留勾选（旧清空规则已被[[#manager-alignment-selection-ten-languages|最新面板规则]]替代），支持单选、多选、组内和全部选择。取消、关闭、空选或选择前输入结束不执行业务。用户同日根据实际日志进一步明确：安装 / 更新和卸载均以 GUI 操作按钮为最终确认，点击后立即执行，不再要求终端回车或输入 `YES`；单功能 fzf 选定操作后同样直接执行，初始自述回车仍保留。此前“安装非空执行、回车跳过”和“卸载二次输入 YES”均已替代（superseded），包括第二节旧管理入口确认策略；该约定只适用于扩展安装 / 卸载管理，不改变 Git hard 回退、IPA 重签等业务工具自身确认。Flutter、Terminal、iOS、项目 / 桌面聚合包的未选菜单保留，最后一个叶子移除后才卸载对应包；安装所选项取并集，避免默认空选后误关闭兄弟。Windows 显式 Configure 模式仍可完整替换开关。
- 验证边界：原生 AppKit 面板四屏布局、操作 / 范围 / 空选 / 取消，以及双端隔离脚本回归已通过；Windows 真实桌面 / WinForms 与安装卸载仍待目标机验收。测试必须阻断动态子脚本及系统写操作，不能只按旧入口完整路径作字符串替换。此次旧测试漏拦截曾实际卸载本机 JobsIOSTools；已在原路径重建、签名验证并恢复 PlugInKit 启用，原用户勾选文件无法恢复，当前按包默认菜单运行，不能称为旧配置逐字还原。其它真实功能未主动重装；未提交或推送。
- 来源：用户于 2026-10-28 明确要求所有安装 / 卸载都在 GUI 完成，不再出现终端 / CMD；每个选项显示安装 / 卸载进度，无法可靠取百分比时至少显示执行中，底部滚动显示可复制的实时标准输出及错误输出。状态：需求 confirmed；适用范围：本仓双端总入口和单功能管理入口；创建 / 更新：2026-10-28。本要求取代上一条中“单功能 fzf / 初始终端自述回车”交互（superseded），继续保留默认空选、按钮最终确认、逐叶管理和独立包边界。`.command` / `.cmd` 的系统文件关联可能先短暂开控制台，因此提供同名 `.app` / `.vbs` 作完全无终端入口，兼容脚本只转交 GUI；不全局关闭用户 Terminal 或修改文件关联。实际任务由后台 worker 执行，逐项显示等待 / 执行中 / 成功 / 失败，总进度按完成项计数；运行中不能关闭中断事务。用户同日补充禁止面板始终置顶：使用普通窗口层级和非模态应用事件循环，切换到其它窗口时任务继续后台运行。界面限制日志显示量并保留完整会话日志；安装测试使用隔离 worker，Windows GUI 和真实安装另按目标机验收。

- 进度百分比与安装计时（2026-10-29；用户明确 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension` 双端总面板及随包面板；创建 / 更新：2026-10-29）：用户根据安装 / 卸载完成项计数要求附加百分比，并要求安装从点击执行开始，计时至安装完全结束。用户随后明确安装与卸载为不同功能，计时器必须各自独立；安装成功文字前加绿色 ✅。总百分比沿用已处理项 / 本次所选项，成功与失败均计已处理，等待中和执行中不计；Windows 终态“未执行”同样不计。异常结束沿现有状态语义：Mac 把剩余项结为失败，Windows 把剩余项标为未执行，故后者可能不足 100%。100% 只代表处理结束，不能替代成功 / 失败结果，也不伪造构建内部进度。安装 / 更新和卸载分别持有时钟状态：开始只清零当前操作，后台完全退出或启动失败只冻结当前操作；每秒刷新 `HH:mm:ss`，小时可超过 24。执行中明确显示“安装用时 / 卸载用时”，结束显示“安装总用时 / 卸载总用时”；两份耗时在同一面板会话内独立保留，Mac 切换操作显示对应已有时长，关闭应用不永久保存。Windows 保持既有单次执行交互，不承诺同窗重复执行。安装成功显示绿色“✅ 安装成功”，卸载沿用原状态。Mac 主面板与 10 份随包源码同步，真实 AppKit + 隔离 worker 验证 0 / 50 / 100 百分比、静默期间累计计时、叶子结算后仍计至 worker 退出、部分失败和真实启动失败冻结；安装 / 卸载独立保存与切换显示、卸载开始 / 成功 / 异常均不改安装耗时，以及绿色“✅ 安装成功”和原卸载成功文案均通过。面板 2 例、选择及六屏双主题各范围最长时长布局 1 例、副本一致性 1 例通过。Windows 标准源及 34 份面板副本（合计 35 份）同字节且 PowerShell 语法通过；Mac 上 PowerShell 7 的 98 条面板断言、112 条隔离 worker 断言及 8 条安全日志查看断言通过，含独立时钟选择、单侧重置 / 停止不覆盖另一侧、失败计数、无输出刷新、零分母和长时长；基础设施只读同步检查通过。Windows 原生 WinForms 的文字 / 绿色图标断言位于平台分支，本机未执行；真实安装与 Windows 原生桌面另验。

  - 首次执行前隐藏用时（2026-11-08；用户截图要求 confirmed／限定验证 scoped-verified）：刚打开面板或切到尚未执行过的安装／卸载时只显示对应“就绪”，不显示零用时；实际开始后显示实时用时、结束显示总用时，切回已执行操作仍保留本会话记录。Mac使用每项计时状态的hasStarted标记，不用elapsed是否大于零猜测；主源与44份随包副本、本机已安装联合App面板源码已同步，原生AppKit＋隔离worker定向验证、哈希及严格验签通过，重开生效。Windows现有Running分支已隔离闲置计时，本轮无代码改动；36份副本一致，现有119＋116条定向断言通过，Windows原生桌面另验。

- 来源：用户于 2026-10-28 在随后截图反馈中纠正入口方案，状态 confirmed；适用范围：本仓双端安装 / 卸载，创建 / 更新：2026-10-28。必须保留原 `.command` / `.cmd` 总入口及单功能入口和完整功能清单；终端 / CMD 仅负责唤起独立 GUI，随后结束启动脚本并关闭本次独立启动的终端页，后续安装、卸载、逐项进度和实时可复制日志全部在 GUI。已有交互 Shell 内手动调用时保留用户工作会话，绝不全局退出 Terminal / CMD。用户不接受删除原入口、要求改用另一入口的处理；该条取代前述“保留兼容入口但不处理启动终端页”的交付策略及中途未验收的“仅公开 App / VBS”方案（superseded）。内部实现可以收在 `Scripts/`，原入口恢复为轻量启动器；总面板默认完整清单，单功能范围不变，不置顶。
- 同日用户根据 Finder 截图明确要求“解除运行授权”使用开锁图标：双端显示统一为“🔓 解除运行授权”，配对“🔒 运行授权”维持不同功能图标不重复；仅改变显示，不改权限业务、菜单条件和功能 ID。本条替代第二十六节及后续旧示例中的反向锁图标约定（superseded）。

- 来源：用户于 2026-10-28 在面板文字裁切修复后明确要求 WindowsOS 侧同步更改；状态 confirmed；适用范围：本仓双端总面板及各单功能随包面板。今后同类管理面板显示、交互与布局修改须同时核对并同步 macOS / Windows 的对应实现，连同各自模板副本和验证一起完成；不能仅修截图所属平台。按平台原生字体及 DPI 测量计数、功能标题、状态、进度说明和日志工具栏，保证完整显示及控件不重叠；Windows 原生控件实测与跨平台计算 / 语法验证分开报告。

- 跨机管理入口路径（2026-10-29；用户反馈及另一台 Codex 排查结果 confirmed）：用户通过隔空投送完整目录后，另一台 Mac 的管理 App 提示缺少内部管理器，但同级 `Scripts` 存在、本机正常。核对 32 套 App / `.command` 后，原启动器没有开发机绝对路径硬编码，向上定位 App 再取同级 `Scripts` 的层级也正确；[Apple DTS 路径隔离说明](https://developer.apple.com/forums/thread/724969)确认 App 被随机路径运行时，向外查找相邻资源会失效，用户随后提供另一台 Codex 的检查结果，确认接收端 App 实际在 AppTranslocation 临时路径运行，导致找不到原目录的 `Scripts`。现 `.command` 传入运行时 `--package-root`，App 默认按自身位置定位，失败时通过原生窗口选择同时含同名 App 与准确 worker 的目录，取消不执行业务；`--diagnose-paths` 只读输出实际查找位置，不弹窗、编译或安装。根 worker 为 `Scripts/ManageFinderExtensions.zsh`，单项为 `Scripts/ManageExtension.zsh`；校验常规文件且可读，不把系统安全设置变更作为路径修复。18 组路径与后端隔离测试通过，覆盖 32 套入口搬迁、无关工作目录、中文 / 特殊字符、目录选择取消及失败；Shell / AppleScript 语法和本机只读诊断通过。本机隔离回归未真实触发系统隔离、未打开 GUI 或注册扩展；改版后另一台电脑隔空投送仍待用户复测。用户明确将同类检查 / 修复扩展到整个 `JobsGenesis`，跨项目分发偏好归 [[10-用户画像/长期偏好#portable-project-paths|路径可迁移与 AirDrop 分发]]。

- 失败隔离与日志点击（2026-10-29；用户截图及交互要求 confirmed）：用户后续截图已经定位到接收电脑的原始下载目录，但缺 `JobsFileCreator/JobsFileCreator.xcodeproj/project.pbxproj`；旧全局源码预检使全选 60 项一起失败。源码检查改为逐个所选安装单元，缺失只让所属叶失败并继续其它完整单元，公共系统 / Xcode 环境失败仍停止，卸载不要求工程源码，不自动下载或伪造工程。Mac 隔离夹具确认全选且仅缺该工程时为 59 成功、1 失败，未真实安装。每行红色带下划线“失败，见日志”可点击，新建终端读取本次完整会话日志，Mac 用安全引用的 `cat`，Windows 对应 PowerShell 的 `Get-Content -LiteralPath`；当前无逐项独立日志。非失败、隐藏或过期行不响应，日志不可读或终端启动失败需提示；已有任务与终端保留。“日志文件”按钮继续定位原文件。Mac 主面板及 10 份随包副本同步；Windows 对应面板和 worker 同步隔离坏包，Windows 原生控件与更新后的真实跨机安装仍待验收。

## 三十一、<span id="file-content-viewer">双端单文件终端查看与大文件确认</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-27 明确要求单文件右键用终端查看内容，macOS 表现等效 `cat 文件路径`，Windows 同理；并补充文件过大时必须设置阈值，由终端 / CMD 询问是否继续。状态：需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-10-27。
- 此入口读取所选文件自身，不沿用“用终端打开所在目录”的动作。阈值确认必须发生在全文读取和终端输出之前，用户取消不得继续刷屏。默认阈值及平台读取实现属于本轮工程选择，以各包 README 为准，不能记录成用户指定的数值。

- 本轮工程实现（2026-10-27，源码与隔离回归 verified）：共同标题“📄 用终端查看文件内容”，默认严格超过 1048576 字节要求精确 `YES`，回车 / EOF 取消；环境变量 `JOBS_FILE_VIEWER_MAX_BYTES` 配置正整数字节阈值。macOS 归 JobsTerminalOpener 的 `file-content` 动作、总面板 `file_content`；Windows 独立 JobsFileContentViewer 包、ID `file-content-viewer`，新 PowerShell 控制台分块输出。两端普通单文件复核、控制字符转义及非文本另行确认。管理面板逐项安装 / 卸载保留其它功能；Mac 类型检查与两端隔离回归通过，本轮未部署真实菜单，Windows PS5.1 / MSVC / Explorer 实机待验。

## 三十二、<span id="file-volumes-context-menu">双端文件拆分与完整分卷合并</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-10-28 指定 `WindowsOS/WindowsOS_11/merge.command` 与 `split.command`，要求加入 macOS / WindowsOS 系统右键菜单；状态：需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-10-28。
- 合并入口只在选中所需的全部分卷时显示，拆分入口只在右键一个普通文件时显示。实现需只处理精确选择，不能扫描目录后自动夹带其它文件；缺卷、重复卷号、混组或目录不作为可合并选择。
- 用户同日比较 JobsCommand@Others 的同功能脚本后提出各取所长、融合更新。两套原文件并非等价副本：以 WindowsOS_11 的大小 / SHA-256 校验、卷号完整性和拒绝覆盖为安全基座，吸收旧版直接输入单文件或目录的便利；对应拆分与合并副本各自保持一致，不依赖跨仓绝对路径。原始分卷格式 `完整原文件名@序号of总数` 保持互通。
- 源码与隔离验证（2026-10-28，verified）：macOS 复用 JobsTerminalOpener，`file-merge` / `file-split` 为两个独立叶开关（总面板 `file_merge` / `file_split`），业务位于 `Scripts/FileVolumes.zsh`；Windows 独立 JobsFileVolumes，`file-volumes` 一个安装开关承接两个互斥入口，原生 handler 精确传递多选 JSON 清单，只接受完整同组非空分卷。右键版始终保留原件，输出 `.chunks`；standalone macOS 保留去扩展名目录 / 无扩展名 `.parts` 及精确 `YES` 删除，Windows 默认 raw 原始卷并保留 `-LegacyManifest` 的 JobsSplit-1 / gzip。两个 macOS split 与两个 merge 分别经 `cmp` 一致；随机二进制 11 卷的两端互读 SHA-256 与字节对比通过（macOS + PowerShell 7 隔离内核）。菜单、传输、无覆盖、取消和管理叶隔离回归通过；本轮尚未部署真实菜单，Windows PowerShell 5.1 / MSVC / Explorer 实机另验。

## 三十三、<span id="macos-file-create">macOS 背景菜单新建文件</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 创建窗口图标（2026-10-29；用户截图及要求 confirmed）：用户已提供正常出现的文件名输入窗口，位置显示桌面，但要求将默认应用网格占位图换为文件图。首次输入及改名重试统一使用 macOS `NSWorkspace.icon(for: UTType.data)` 的原生通用文件图标，通过现有 `NSAlert.byIcon` 工厂入口设置；不新增外部图片依赖。真实系统图标有效性、与默认占位图区别及创建/菜单传输回归通过。用户截图确认窗口显示，不等同于已验收点击创建后的文件结果；当前打开窗口不强行关闭，新开窗口加载更新。

- 创建目录与唤起（2026-10-29；用户截图需求 confirmed，代码及隔离回归 verified）：用户明确创建目标是激发右键菜单的位置，等效在该目录新建空文件。FinderSync 在弹出菜单时保存目录，请求只在扩展内以递增、不复用的菜单 `tag` 关联，最多保留64项并在点击时消费；不依赖 Finder 跨进程复制不会保留的 `representedObject`，不在点击时借用当前焦点目录。扩展从自身 appex 运行路径定位并核验所属 `com.jobs.filecreator` App，明确向它投递 URL，禁用其它运行副本替换及系统应用选择弹窗；异常由自有提示说明。截图“未设定用来打开 jobsfilecreator URL 的应用”由此避免默认处理器依赖；宿主仍输入文件名、取消不写入、排他创建不覆盖同名对象。菜单复制、并存菜单、失效/重复tag、特殊路径和创建回归通过；本机仅 file-create 重建、深度签名与精确路径启用通过，真实创建窗口验收另记。该条补充此前仅PlugInKit重新登记的修复，不把登记成功等同创建完成。

- 来源：用户于 2026-10-29 提供 macOS 桌面右键截图，明确要求增加“新建文件”，WindowsOS 使用系统自带能力、不增加对应扩展。状态：需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-10-29。
- macOS 沿独立功能安装单元边界接入 `JobsFileCreator`，总面板标识 `file-create`。文件名输入、默认值及创建与定位行为属于工程实现，不能当作用户额外指定的长期偏好；构建、隔离回归和真实 Finder 部署分别验收。
- 工程实现与验证（2026-10-29，verified）：独立宿主及 FinderSync 的 Debug 构建、深度签名通过；桌面及普通目录背景提供“📃 新建文件…”，原生输入默认 `未命名.txt`，取消不写入、失败可改名重试，排他创建零字节文件后 Finder 定位。特殊路径编解码、同名文件 / 目录 / 链接与并发保护、生产宿主委托入口及管理面板隔离回归通过；本轮未登记到真实 Finder，实际菜单、对话框与受保护目录授权仍待安装验收。WindowsOS 未增设本项。

- 安装失败修复（2026-10-29，用户截图 / 本机部署 verified）：总面板79项成功、仅新建文件失败；原日志实际是构建及签名成功，但 PlugInKit 连续两轮未登记，不能表述成编译错误。单独重新登记后，原样重跑总管理器仅 `file-create` 已安装成功，当前精确 App 内嵌扩展为 `+` 启用且进程已运行。总管理器恢复分支与独立管理器补最多一次重新登记，再严格核对启用及精确路径；独立路径匹配不接受相同前缀旧副本，失败返回原码并不假绿。总集成10组75断言、独立11组110断言、预检7组82断言、原创建行为4组22断言及68份文档往返通过。预检夹具改用当前GUI叶清单，避免旧59成功数和兼容退役ID混入全选。原失败日志及App备份在系统临时目录 `JobsFileCreator-repair-20261029.lys4oy`；真实Finder创建对话框未操作，UI工具返回 `cgWindowNotFound`，不把启用状态等同创建流程实测。此前“未登记真实Finder”的阶段状态由本条已部署状态替代，创建界面与受保护目录授权验收仍保留。未提交推送。

## 三十四、<span id="macos-install-location-choice">macOS 安装位置双路线</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="manager-default-deployment-checks">管理面板默认勾选联合 App 与安装后清理</span>（来源：2026-11-13 初始截图要求，2026-11-14 本轮截图反馈补充；需求 confirmed／相关 AppKit 回归 scoped-verified；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension` 的总面板、单功能面板及随包管理入口；创建：2026-11-13；更新：2026-11-14）：首次打开安装 / 更新面板时，默认勾选“使用「应用程序」中的联合 App 安装 / 卸载”和“安装成功后清除此轮构建产物”，两项均可手动取消。该默认不等于自动执行：功能仍默认空选，关闭、取消或空选不执行业务；自动清理仍只在当前模块部署、登记和提交成功后处理本轮明确产物，失败保留来源。应用程序路线中切换至卸载只隐藏自动清理选项，保留本会话的勾选或手动取消状态，返回安装时恢复；卸载不传自动清理参数。切换至构建目录仍隐藏并清空，切回应用程序路线不恢复旧勾选。此前“卸载清空且返回安装不恢复”策略于 2026-11-14 仅本范围 `superseded`，构建目录规则继续保留。非交互 worker 的构建目录与不清理默认值保持原样，显式参数或环境选择优先。本条替代下文旧 GUI“安装位置默认不勾选 / 构建目录”和“自动清理默认关闭”策略，不改变 Windows 默认。

  - 限定验收（2026-11-14，scoped-verified）：相关真实 AppKit 控件与临时假 worker 回归已通过，覆盖两项默认勾选、卸载后返回安装恢复勾选及手动取消、构建目录清空，以及卸载不传自动清理参数；验证不执行真实扩展安装、卸载或构建产物清理，不能据此声明这些真实业务已通过。

- 来源：用户于 2026-11-02 先提出 App 安装到应用程序目录，随后明确两种路线各有应用场景、都需保留；状态：需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`；创建 / 更新：2026-11-02。此要求仅针对 macOS，不改变 Windows 部署。
- 总面板与单功能面板提供“使用「应用程序」中的联合 App 安装 / 卸载”复选框，默认勾选且可手动取消；旧“默认不勾选”于 2026-11-13 `superseded`，现行默认见[[#manager-default-deployment-checks|默认勾选策略]]。未勾选沿用本地构建目录；勾选则将完整功能模块统一安装到 `/Applications/Jobs自定义右键菜单.app` 内，并从该位置登记和运行。安装与卸载都按本次同一选择执行；不可把这次要求解释为所有安装强制迁移到应用程序目录。
- 切换位置安装只切换启用登记、保留另一位置文件；卸载只处理所选位置，共享宿主剩余叶功能仍保留该模块，最后一叶移除后注销并删除模块；联合 App 的最后一个模块卸载后才删除整个联合 App。不存在的副本不得影响另一位置的功能配置；复制、签名或登记失败不得假报成功，保留可恢复的旧 App / 配置。业务 SDK 与源码不随卸载删除。
- 清理边界：本机 2026-11-02 只读检查发现当前十个启用扩展仍直接运行于仓库 `work` 内的 App。父目录清理脚本默认会匹配 `*DerivedData` 整目录；构建目录模式仍需 `--cache-only`。只有实际勾选并成功安装到应用程序目录后，清理仓库构建输出才不影响该已安装副本。本轮开发不等于已迁移这些真实扩展。
- 联合 App 与清理补充（2026-11-02，用户明确 confirmed）：用户随后要求应用程序目录中只出现一个联合 App，并明确命名为 `Jobs自定义右键菜单`，面板必须显示名字及完整路径。外层固定 `Jobs自定义右键菜单.app`，内部保留各功能完整宿主、扩展身份与独立开关；所选旧顶层自有宿主在新安装成功提交后收拢，未知 App 与未选单元不强删。此条替代此前每个宿主分别出现在应用程序根目录的输出形态。
- 可选清理（2026-11-02，用户明确 confirmed）：仅应用程序路线的安装 / 更新模式显示“安装成功后清除此轮构建产物”，首次打开默认勾选且可手动取消；旧“默认关闭”于 2026-11-13 `superseded`，现行默认见[[#manager-default-deployment-checks|默认勾选策略]]。卸载模式仅隐藏并保留当前选择，返回安装时恢复；构建目录模式仍隐藏并清空，切回应用程序路线不恢复，见[[#manager-default-deployment-checks|默认勾选策略]]。必须同模块部署、登记和提交成功后，才清理本轮明确 DerivedData；失败安装不删来源，清理失败报告但保留成功安装。不能清理全部 work、其它单元、源码或运行中的来源。App 内管理资源按自身位置定位，面板编译缓存写用户缓存目录。
- 实现与验证：公共部署库、总 / 单功能后端和面板按 `--install-location build|applications` 接入；包内资源完整复制、另一位置保护和失败恢复用临时夹具验证，亮暗主题面板与参数传输用隔离 worker 检查。真实 `/Applications` 安装、真实 Finder 菜单与清理后的业务实测须单独记录，不以隔离测试替代。

## 三十五、<span id="dual-route-cleanup-cooperative-stop">双端独立清理、停止安装与 App 管理授权</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="post-uninstall-build-cleanup">卸载后独立清理构建残留</span>（来源：用户于 2026-11-14 根据日志排障结论明确要求修复；需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建／更新：2026-11-14）：独立清理必须支持模块已卸载但构建产物仍存在的情况，不能一律要求安装副本仍存在。须验证来源身份／归属、准确工作区范围及无登记、无运行引用；查询失败、链接、版本元数据、身份不匹配或状态变化保留产物，暂存后复查，失败恢复且不覆盖并发新建目录。已安装分支及安装提交后自动清理的原前提保留，不为清理重装模块、自动注销登记或结束进程。MacOS 新分支核对 PlugInKit、LaunchServices、进程路径及 `lsof` 打开文件／工作目录，并校验目录设备号与 inode；34 份源码库及文档同源，部署／总管理器／随包资源合计 91 项 359 断言通过。已备份更新本机联合 App 内 12 份管理库及文档，外层重签与严格深验通过，224 份业务文件哈希未变；旧面板须重新打开，未执行真实构建清理。备份：`~/.codex/backups/finder-orphan-cleanup-20261114-20261114-69615-3850zi/`。Windows 等价限制同步修复，原生验证与源码交付分别记录；未提交或推送。

  - Windows 限定验证（2026-11-14，scoped-verified）：35 份 `PackageInstaller.psm1` 仅同步清理区段，保留各包注册计划差异和原 BOM／行尾；专用工作区校验归属、双路线状态、登记／进程引用、原生 FileId、链接与版本元数据，暂存后复检，自动清理仍须正常安装。`DeploymentRoutes.Tests.ps1` 96 条断言、35 份语法及区段一致性通过。Registry／CIM／FileId 实际系统调用、加载 DLL 与相对 CWD 场景尚未 Windows 原生验收；另 `NativeRuntimeDeployment.Tests.ps1:350` 的既有 Build 脚本尾段截取把终端保护 `finally` 拼入 ScriptBlock，完整回归在该处失败，本轮未扩范围修改。

- <span id="uninstall-registration-and-status-bugs">应用程序路线卸载注销与状态误报</span>（2026-11-06；用户截图与修复授权 confirmed／源码及限定验证 scoped-verified）：总面板全选85项，显示成功16／失败69。实际9个卸载单元均在 `lsregister -u` 返回 `failed to scan ... : -10814` 后停止；Apple将此码定义为登记库无匹配App。`AppDeployment.zsh` 的 `jobs_deployment_unregister_host_path` 直接传出非零，`jobs_deployment_uninstall` 因而跳过删除；扩展 `pluginkit -r` 无登记已有复核，宿主这层尚未做等价处理。69个红项按叶展开为Flutter47／iOS11／Terminal6／独立5。另 `Scripts/ManageFinderExtensions.zsh` 的 `uninstall_feature` 在 `fi` 后才读 `pipestatus[1]`，管道失败被覆盖为0；隔离zsh probe已验证，导致ProjectTools9叶及DesktopTools6叶误报成功，余1项Hash本就未安装。联合App里的旧模块仍在，当前Flutter精确启用路径为仓库 `work/JobsFlutterToolsDerivedData/...`；本轮所选应用程序路线只针对其旧副本，不代表同时卸载另一位置。首次排障时用户只问原因，未改业务代码、未重试真实卸载或安装；修复须分别核验精确宿主登记缺失的处理与真实失败码传播，不能一概忽略系统错误。

  - 后续修复与本机更新（同日，用户明确要求解决并优化流程）：宿主注销只有精确-10814且完整登记查询确无所选路径才幂等继续，其它失败保留；删除后复核路径消失。根聚合分支立即回传管道退出码；所选位置未安装单独发not-installed并统计“无需卸载”，真实返回3不混同；日志按App单元及关联菜单汇总。精确路径权限拒绝发77，当前单元失败、后续未执行，保留此前结果，面板提示检查App管理授权及目录权限。33份部署库／RootWorker、44份Mac面板和Windows对应基础设施已核对同步。Mac部署48项79断言、根25项163断言、安装位置集成14项122断言、AppKit状态／布局／偏好定向回归及管理资源6项77断言通过；Windows专项364条断言及108份PS语法通过，Windows原生仍未验。已备份 `/Applications/Jobs自定义右键菜单.app` 至 `~/.codex/backups/finder-uninstall-fix-20261106-zw0dn0/`，补齐此前仅部分模块的ManagerRoot至11包管理后端，更新两处原生面板缓存并严格验签；业务App文件逐一SHA-256与备份一致。未重跑真实卸载、未创建提交或推送。

- 来源：用户于 2026-11-02 连续截图反馈和明确补充；状态 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-11-02。通用管理能力必须平衡 / 平移至 macOS 与 Windows，不把 macOS 的应用程序目录照搬到 Windows。此条将上一阶段仅修改 macOS 的范围扩展为双端共同能力，联合 `.app` 形态仍为 macOS 专有。
- 两条路线：macOS GUI 默认选择系统应用程序中的联合 App，并在安装模式默认勾选成功后清理，两项均可手动取消；非交互 worker 仍默认构建目录且不清理，旧 GUI“默认沿用构建目录”于 2026-11-13 `superseded`，见[[#manager-default-deployment-checks|默认勾选策略]]。Windows 默认沿用当前用户默认程序位置，可选择包内本地构建目录。运行时要绑定实际部署位置，Windows 的 exe / cmd / ps1 / DLL 不得依赖管理面板进程的临时环境变量。
- 自动与独立清理：MacOS 自动清理的现行默认见[[#manager-default-deployment-checks|默认勾选策略]]，旧“默认关闭”于 2026-11-13 `superseded`；Windows 的自动清理默认保持原样。两端提供自动清理复选框，以及红底白字、含 🧹 的“清除构建产物”按钮；用户于 2026-11-04 通过截图进一步确认安装位置选择、自动清理复选框与红色按钮排在同一水平行，垂直居中、间隔统一；独立按钮不要求重新安装，按当前所选功能 / 包清理。临时运行目录路线隐藏两者。安装提交后自动清本轮产物；清理失败明确提示但不把已提交安装改成失败，独立清理失败正常报错。所有已安装运行文件、配置、注册与其它功能保留；Windows 原生构建临时目录与发布运行目录分离，必须同时保留 Flutter 的 DLL 和后台 EXE。
- 合作式停止：安装 / 更新执行中按钮变为“停止安装”；点击只写请求，当前共享 App / 包事务完整结束后不再开始下一安装单元。不强杀编译、签名、登记或回滚；未执行项单独标记，不计失败与完成百分比。不能把一次共享 App 构建伪装成可在各叶菜单之间随意中断。
- macOS 故障已核实：实际日志中旧路径 `pluginkit -r` 无记录被错误当硬失败；另有 TCC `SystemPolicyAppBundles` 拒绝负责 GUI 修改联合 App 的 `_CodeSignature`，并非普通 `/Applications` 目录模式不可写。修复精确注销的幂等复核及登记前签名时序。新版 GUI 包装为可明确授权的 `Jobs右键菜单管理面板.app`（`com.jobs.finderextensions.managementpanel`）；授权阻断发退出码 77 和机器状态，停止后续构建、显示系统设置入口。用户须亲自在“隐私与安全性 → App 管理”授权；不使用 root 跑整个安装器，不修改 TCC 数据库或系统目录权限。
- 验证边界：本轮仅源码、临时隔离事务和原生 AppKit 控件 / 身份签名验证；未替用户授权或真实重装，未中断旧面板。Windows 脚本及隔离事务通过不能代替真实 WinForms / MSVC / Explorer 验收。各端源码、模板副本、内置管理资源快照及文档同时同步。

## 三十六、<span id="flutter-one-click-migration">Flutter 私库优先的一键跨机迁移</span>

- <span id="flutter-import-elapsed">一键导入的等待耗时反馈</span>（2026-11-07；用户明确需求 confirmed／限定验证 scoped-verified；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`）：用户根据一键导入来源目录后长时间静默的日志，要求显示已执行／等待多久，并明确 Windows 同步。双端外层在计划扫描、冲突策略重算及确认后的校验／导入开始立即显示阶段和 `HH:mm:ss` 已耗时，正常交互每秒刷新，纯文本十秒心跳；阶段完成、失败或取消显示总用时，选择／确认输入期间不刷新，不伪造百分比或剩余时间。原冲突、备份、计划指纹和精确 YES 语义保留，未修改 Dart 数据内核。Mac 源码35项324断言、已安装资源定向9项96断言、独立真实PTY Ctrl+C及INT／TERM／HUP子树回收检查通过；Windows PowerShell 7隔离84项、复制发布包真实Dart端到端28项通过。Mac联合App仅精确加入计时实现及对应README，保留其它运行资源差异，计时段与源码逐字节核对，内外层重签及严格深度验签通过；完整App备份在 `~/.codex/backups/flutter-import-elapsed-20261107-20261107-87082-f4qfrt/`。已打开终端仍需重新右键启动；Windows原生PowerShell 5.1／Explorer和真实账户缓存导入未实测，未提交推送。

- <span id="flutter-import-conflict-policy">依赖导入冲突选择与覆盖前备份</span>（2026-11-07；用户明确需求 confirmed／源码与限定验证 scoped-verified）：用户针对三个 Pub Git 缓存的 `.git/index` 同名不同内容冲突，要求用 fzf 选择本轮数据源，默认推荐“使用导入源的数据”，或“保留当前环境的数据”。前者覆盖列出的普通文件冲突，二次确认回车默认备份，任意非空输入（含空格）不保留持久备份；备份父目录允许输入／拖入，空回车默认系统桌面，生成独立本轮子目录、原字节及恢复清单，全部校验成功后才覆盖。后者仅跳过冲突，继续补齐其它缺失项。选择后重新预检并保留最终精确 YES；用户于2026-11-07进一步明确，最终确认处空回车视为误触并循环重问，不重复扫描依赖，非空非精确YES取消，EOF／Ctrl+C退出；备份确认和备份路径的空回车默认值继续保留。确认指纹绑定来源／目标旧内容、策略和备份设置；取消、备份失败及确认后变化均阻止相应写入，失败只撤回本轮仍可核验的内容，保留并发修改。链接／目录类型冲突与既有有效管理 vendor 保留规则继续生效。本条替代下面旧“普通缓存冲突整批拒绝”行为，不扩展为自动升级 vendor 或覆盖 Pub 配置。双端共享内核各79断言、Mac Shell源码与已安装资源各27项213断言（含真实fzf按键）、Windows交互52及发布副本端到端28断言通过。Mac联合App内迁移脚本／内核／README三项已先备份更新、逐字核对和严格深度验签通过；App备份位于 /Users/jobs/.codex/backups/flutter-import-conflicts-20261107-20261107-75126-12ogin0。Windows原生控制台／Explorer及真实账户缓存覆盖由用户后续选择后验收，未提交推送。

- 来源：用户于 2026-11-04 明确需求；状态 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-11-04。目标是最低操作代价迁移 Flutter 工程，重点保全私有 Pub、Pods、SPM、Maven、OHPM 与 Web 包；不把工程加 `.gradle` / `.pub-cache` 当作完整工具链底稿。
- 双端统一 Flutter 菜单的提取 / 导入分组首项提供一键提取和一键导入；沿用独立叶功能开关与聚合包，不新增外层菜单。提取终端必须突出私库：回车仅私库候选，任意非空输入（含空格）才全提取。成功后回车默认 ZIP、非空不打包；ZIP 校验成功后回车保留原提取目录、非空才删除本次原目录。
- 导入允许选原始 Pub / Gradle 缓存或同时包含它们的父目录，目录可改名，按内部布局识别；先预检再融合本账户有效缓存，机器配置继续保留；普通文件内容冲突按[[#flutter-import-conflict-policy|冲突选择与覆盖前备份]]处理。Git/path/自建源是私库候选，权限未知不能伪称已判定；来源缺失和未支持布局必须列出，认证、SDK/JDK 与平台工具链另行准备。
- 2026-11-04 阶段：底稿源 `/Users/jobs/Documents/GitLab/flutter@aito_ie`、外拷依赖 `/Users/jobs/Documents/GitLab/flutter@aito_ie的依赖` 仅用于只读检查；开发验证使用隔离夹具，当时未执行真实工程 / 账户缓存导入、扩展安装、提交或推送。已安装菜单与跨机离线构建必须单独验收。
- 当前实现已具备统一迁移清单、私库候选筛选、原始缓存内容识别、原生配置指纹、确认计划 SHA-256；旧的普通内容冲突整批拒绝行为已于2026-11-07被[[#flutter-import-conflict-policy|冲突策略选择]]替代。隔离真实 Git 原仓移走后 `pub get --offline` 通过；SPM 只保全源码 / 制品，不保证重建全部解析状态。两份真实底稿缓存只读预检均通过；已安装 Finder / Explorer 和完整跨机离线构建尚未验收（2026-11-04，源码及限定范围 verified）。
- 2026-11-05 重复导入（用户选择 confirmed，源码及限定验证 scoped-verified）：用户明确选择“保留工程现有版本，只补齐缺失依赖和缓存”。一键入口通过 `import.json`、`source-manifest.json`、当前包声明及普通目录链识别有效工具管理覆盖，保留当前版本、源码与原路径，只新增未覆盖快照包及缺失缓存；全包保留时不新建 vendor 或重写配置。自定义覆盖、失效路径、未完成导入继续拒绝；当时的真实缓存内容冲突拒绝规则已由[[#flutter-import-conflict-policy|2026-11-07冲突策略]]替代。普通导入仅允许内容逐文件相同的既有工具副本备份后重定位。保留不代表修复旧包内部损坏文件，也不能仅按同版本认定内容一致。
  - 实际底稿 313 包中 `_fe_analyzer_shared` 488 文件完全相同，旧代码却无条件拒绝完整快照已有覆盖；另有 8 包版本变化及 2 包同版本原生资产差异，不能静默升级。49 项导入、45 项私库断言及 46 项一键迁移在双端同源实现通过，并验证独立离线 Pub 解析。Windows 原生 Explorer 与业务完整构建未验收。
  - 本机已按原 applications 路线仅更新 FlutterTools，安装资源与源码逐字节一致，联合 App 深度严格签名通过，精确扩展路径已启用；未重启 Finder。真实底稿预检后按确认计划执行成功：新增 73,563 个缺失缓存文件，复用 77,015 个文件，保留 313 个现有本地包，新增 Pub 包为 0；`pubspec.yaml`、`pubspec_overrides.yaml`、`pubspec.lock` SHA-256 均未变，vendor 仍仅原导入目录。此前仅只读预检的状态被本次真实导入结果补充；未执行完整 Flutter 构建，不以安装登记替代用户完整右键交互验收。未提交、推送。

## 三十七、<span id="file-fingerprint-and-execute-bits">单文件指纹与精确执行位菜单</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="single-execute-action-ordered-finder-20261120">单项执行权限与选中项固定菜单</span>（来源：用户 2026-11-19 发来 Finder 截图并明确要求，2026-11-20 继续；状态 confirmed；范围：`/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension`）：右键单个普通文件按打开时的状态呈现唯一的「添加执行权限」或「移除执行权限」，点击时复核。macOS 使用任意 POSIX 执行位，Windows 使用当前用户 NTFS ExecuteFile，读不到状态时隐藏。此要求替代之前“两项都显示、置灰或可重复操作”的菜单约定，以及旧菜单上的「授予」用词；独立管理项和确认后的权限操作语义保留。Finder 的 Jobs 自有菜单顺序须稳定，覆盖选中项、侧边栏和背景，适用项按既定相对顺序输出。源码、签名成品、更新路线及实测边界查 项目的 `项目相关报告/右键菜单顺序资产盘点.md`。

- 来源：用户于 2026-11-06 连续明确要求任意单文件右键查看文件指纹 Hash，在新终端显示并复制系统剪贴板；另增加“加运行 / 减运行”，明确对应 `chmod +x` / `chmod -x`。状态：需求 confirmed；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension`；创建 / 更新：2026-11-06。
- 两端新增独立 `JobsFileHasher` / `file-hash`，默认 SHA-256 属于工程选择。只接受单普通文件，目录、符号链接、特殊设备、多选和空白隐藏；分块计算，成功后复制纯摘要，读取或计算失败不改剪贴板。MacOS 由独立宿主与 FinderSync 转交私有终端载体，Windows 由独立原生 handler 转交新 PowerShell 控制台；菜单、独立包和总管理器同一映射。
- 复用原 `JobsRunAuthorizer` / `JobsRunAuthorizationRevoker`，不重复增加授权包。MacOS 当前正式菜单为“➕ 授予执行权限（chmod +x）”“➖ 移除执行权限（chmod -x）”，取消可执行格式限制，任意单普通文件可幂等点击；仍需终端确认，不递归、不运行文件、不修改隔离属性。减运行精确使用 `-x`，不是 `a-x`，执行位增减受当前 `umask` 影响（如 `077` 下 `755 → 655`），此条替代旧“撤销始终清全部执行位”的约束。Windows 对应当前用户 NTFS ExecuteFile ACL，不能宣称拥有 POSIX 位语义；原 ACL 门禁与恢复边界保留。
- 产品文案纠正与实际菜单更新（用户于2026-11-06明确要求，2026-11-07完成核验；confirmed／scoped-verified）：原“加运行／减运行”为用户口头表达，正式产品统一为“授予执行权限／移除执行权限”；双端菜单、面板、命令自述、帮助与说明一致，英文Grant execute permission／Remove execute permission。ID、目录、入口文件、日志文件名和权限逻辑保留。Mac两工程菜单99／91内部断言、CLI15项192断言／16项206断言及根25项163断言通过，Windows权限22断言及PS／标签／翻译／副本核对通过。两Mac App已按原applications路线构建更新，精确扩展路径启用、显示名与实际debug dylib中的正式标题已核验，联合App严格深度验签及两处管理面板缓存更新通过；完整旧App和缓存备份在 `~/.codex/backups/execute-permission-labels-20261106-LaVM5S/`。全局措辞偏好见[[10-用户画像/长期偏好#formal-product-language|产品文案使用正式术语]]；未对任何目标文件执行授予／移除权限操作，Windows未真实安装，未提交推送。
- 验证状态：源码、临时文件 SHA-256 与权限变更、菜单资格、特殊路径传输、失败剪贴板保护、管理安装 / 卸载隔离计划及模板同步均已 scoped-verified；没有对真实文件执行权限变更、启动真实业务 Terminal、覆盖真实剪贴板或部署菜单。MacOS 新工程隔离 Debug 构建、arm64 / x86_64 双架构、宿主与内嵌扩展严格签名及 Info.plist 身份核验通过；构建自动产生的临时 LaunchServices / PlugInKit 登记已按精确临时路径撤销，复核回到初始无该功能登记状态，未启用或启动宿主。Windows 原生 Explorer / MSVC / PowerShell 5.1 仍待实机验收。未提交或推送。

## 三十八、<span id="finder-sidebar-folder-menu">Finder 侧边栏真实文件夹菜单</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于2026-11-07提供侧边栏“Github”收藏右键截图，要求现有文件夹自定义菜单覆盖该位置；状态：需求 confirmed／实现 scoped-verified；适用仓库 `/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension`；创建／更新：2026-11-07。本次明确为 macOS 范围，Windows 未改。
- 使用 Apple 公开 `contextualMenuForSidebar`，19份自有 FinderSync 接入：3聚合工具组、Terminal、PathCopier、2旧远端地址扩展及12旧独立工程扩展。侧边栏只使用 `targetedURL`，验证本地 file URL、host和真实目录；缺目标不回退主区域 `selectedItemURLs`。菜单及点击都复核，侧边栏“桌面”按所选文件夹处理，不套用桌面背景排除；各原工程类型、功能开关继续生效。新建文件／文件显示开关／模拟器维持背景边界，普通文件专用功能不扩为文件夹菜单；虚拟位置不承诺路径动作。
- 验证：5个当前启用模块的隔离原生双架构构建通过；侧边栏基础192、独立扩展264、Project356菜单＋108策略、Flutter1011菜单／传输＋47叶配置、iOS96菜单行为，以及根桌面回归8项78外层断言（含241条桌面菜单检查与Terminal侧边栏回归）通过。覆盖主区冲突多选、菜单复制／交错、Desktop收藏、失效／虚拟／远程host、点击时类型复核。iOS全套另有两项既有失败：`.zsh`目录被当作脚本扫描，以及Terminal／iOS验证器逐字节一致的旧断言；未扩范围修改。
- 本机已备份联合App至 `~/.codex/backups/finder-sidebar-20261107-20261107-64417-gv0ipt/`，仅更新当前启用的Terminal、PathCopier、FlutterTools、ProjectTools、IOSTools的可执行／签名文件，共17份；其余包内文件与备份一致。暂存与安装文件SHA-256一致、联合App深度严格签名及5个精确PlugInKit启用路径核验通过；仅终止这5个已核实路径下的旧扩展进程供下次菜单重新加载，未重启Finder。真实侧边栏UI未验，CUA返回`cgWindowNotFound`；不能把隔离菜单或登记成功当作实机点击验收。未提交、推送。

## 三十九、<span id="script-package-launcher">双端同名脚本包的相对快捷入口</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-23 确认，右键创建入口的命名窗口属于单功能面板，只提供命名、校验与创建／取消，并读取现有语言及主题偏好。切换入口统一适用[[30-工作流决策/工作流决策#gui-aggregate-theme-language-20261123|聚合面板规则]]。双端当前实现与验证见 `OS@Extension/项目相关报告/脚本快捷入口资产盘点.md`。
- 来源：用户于 2026-11-13 以 WindowsOS_11 的 `MacOS/【MacOS】源文件压缩分卷.command` → `split.command/split.command` 为蓝本，明确要求在 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension` 中为脚本同名文件夹提供右键生成入口，随后明确两端都写，并确认 Windows 处理 `.cmd`、`.bat`、`.ps1` 原生脚本包。状态：需求 confirmed；适用仓库：`/Users/jobs/Documents/Github/JobsGenesis/OS@Extension/MacOS@Extension` 与 `WindowsOS@Extension`；创建：2026-11-13；更新：2026-11-14。
- 入口是通过相对路径转交包内同名脚本的普通文本文件，位于右键文件夹的同级；不是系统制作替身、符号链接或业务副本。包内 README 和原脚本保留；创建时不运行源脚本、不修改源内容与权限。MacOS 只处理 `.command` 包，Windows 只处理已确认的三种原生格式，不额外依赖 WSL / zsh。
- 两端独立包名 `JobsCommandShortcutCreator`、功能 ID `command-shortcut-create`，分别接入本端管理面板并独立安装 / 卸载。菜单“🔗 创建脚本快捷入口…”仅对包含同名普通脚本的单个真实目录显示；默认 `原名（快捷入口）.后缀` 并允许改名，避免与同级原文件夹同名。取消不写入；已有文件、目录和链接均保留。生成入口传递参数与真实退出码，整组搬移后相对路径仍有效；十语、白天 / 黑夜 / 跟随系统沿用本端偏好。
- 验证边界：MacOS 宿主与 Finder 扩展 Intel / Apple Silicon 双架构构建、404 项隔离行为断言及管理映射测试已通过；Windows 的 185 项核心、33 项原生菜单资格及 36 项 PowerShell 命名 / 开关 / 空值 / 余参数与退出码断言已隔离通过；普通脚本显式自定义参数若与高级代理保留参数类型冲突，运行时明确拒绝并提示，不静默改参。Windows 原生菜单 DLL、Explorer / WinForms、批处理原生参数与代码页仍待 Windows 验收。源码交付不代表本机已安装新菜单；本任务未执行真实扩展安装、提交或推送。

## 四十、<span id="windows11-native-20261115">Windows 11 ARM64 初轮固定快照回归</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-15 要求用已打开的虚拟机验证 `/Users/jobs/Documents/GitHub/JobsGenesis/JobsCommand@SourceTree/Flutter` 与 `/Users/jobs/Documents/GitHub/JobsGenesis/OS@Extension/WindowsOS@Extension`；范围 confirmed、结果 scoped-verified；创建／更新：2026-11-15。仅代表初轮固定快照，后续并行修复须独立复测。
- Windows 11 ARM64、Windows PowerShell `5.1.26100.9974 Desktop / STA` 原生逐套回归共 76 套：41 Passed、9 Partial、17 Failed、9 BlockedDependency、0 TimedOut；扩展 69 套为 39／8／16／6，SourceTree 7 套为 2／1／1／3（通过／部分／失败／缺依赖）。1,275 文件哈希与 556 份 Parser／BOM 通过，测试副本前后无源码变化。
- 缺 Git 阻塞 7 套、缺原生 Dart 阻塞 2 套；未发现 Node 或 MSVC，未验菜单 DLL 编译、真实 Explorer／Sourcetree 菜单安装和 SDK 业务。Partial 包含普通用户符号链接权限及未启用的原生分支，不能算完整通过。已确认网络路由 `.Split(@('/'),2)` 的 5.1／.NET Framework 重载错误，以及共享路由实际 `--universal` 分支差异；其它失败还包含测试兼容／契约问题和未决项，不一概归为业务缺陷。
- 固定快照、逐套原始日志与分类证据位于 `/Users/jobs/.codex/visualizations/2026/11/15/01a1dd60-94ed-76c1-afa3-9b9b87aff220/windows11-validation/`，入口为 `validation-summary.json`、`received/results.json`、`extension-findings.json`、`sourcetree-findings.json`。初轮仅制作验证产物，未改业务源码；后续修复另列，未提交或推送。
- <span id="windows-sdk-route-fix-20261115">初轮后共享 SDK 路由修复</span>（2026-11-15，用户授权 confirmed／限定验证 scoped-verified）：将对象路径拆分改为显式 `char[] / count / StringSplitOptions.None` 重载，合并 Runner 已有的 `precache --universal` 就绪与实际制品判断。原两目录及 SourceTree 运行副本共 37 份，用户另行明确同意同步 `JobsCommand@Flutter/Flutter@WindowsOS` 的 11 份，共 48 份脚本与对应 README；只同步共同业务，保留终端保护差异和既有改动。公共路由 45 项已在 Windows 5.1 原生通过；三仓分发初次补跑因夹具仅有 x64 发布数据失败，补齐双架构且逐架构区分归档／SHA 后，Mac 默认及模拟 ARM64 分支各 134 项通过；后续 `followup-3` 的 Windows 原生 Integration 已通过。补丁、应用回执、原字节备份及静态核验在上述证据目录。
- <span id="windows-followup-18-20261115">18 套原生定向补跑</span>（2026-11-15，scoped-verified）：8 Passed、1 Partial、9 Failed，无超时或缺依赖；1,275 文件哈希、556 份 Parser／BOM 均通过，目标测试副本未变。通过项含 SDK 路由、SDK 版本上下文、下载进度、鸿蒙准备／工具引导／镜像、原生部署夹具、卸载结果；部署路由仅因两项链接权限 Partial。九项失败的新证据及原日志保留于 `windows11-validation/followup/`，未以本机修复覆盖这些原生结果；后续 10 套新快照与只读面板尺寸诊断另行记录。
- <span id="windows-sdk-cancel-context-20261115">SDK 重试的前置取消上下文诊断</span>（2026-11-15，观测与限定修复 scoped-verified）：固定原版五组实验中，原上下文、有断点、原样重定义、`$input` 改名均在长度错误失败，只有独立 HTTP 场景能原生续传；追踪显示当前 `RuntimeException` 进入旧的类型取消 catch，尚未进入通用 catch。此证据不等于已查明引擎内部缺陷或最小触发条件。修复仅删除两条冗余 typed rethrow，保留通用 catch 内本次异常链的取消／权限判断；48 份 `SdkDownloadOutput.ps1` 已同步，42 份与本机 51 项完整回归及 7 项取消／权限检查所验证候选逐字节一致，6 份保留原运行副本保护差异。`followup-3` 原生 `SdkAcquisitionRetry` 已在原上下文、无断点完整通过；原失败日志继续保留。
- <span id="windows-acceptance-boundary-20261115">虚拟机回归与真实安装验收边界</span>（2026-11-15，用户质询 confirmed／证据边界 verified）：通过内网 curl 下载启动器后，实际是在 Windows PowerShell 5.1 中运行冻结源码的隔离回归，包含真实 WinForms 控件及测试替身；不等于安装后点击 Explorer／SourceTree 的业务验收。用户明确指出未直接安装运行，后续必须单列真实部署、客户端点击与卸载证据。真实 PathCopier 已完成一次原生当前用户安装：部署文件哈希、4个真实菜单键、已部署CLI特殊路径复制和真实卸载均通过；人工点击后剪贴板校验未匹配，状态为 `CliPassedExplorerNeedsManual`（退出码3），不能记为Explorer通过。用户确认点了该Jobs菜单且YES手敲，原因待包自身运行日志核查，不归因复制YES。4键及卸载快捷方式已撤销，禁用settings／release／备份按项目设计保留；不得删除tombstone绕过重跑保护。固定证据见 `windows11-validation/actual-install-bundle/received/20261115T132540206Z-b6851eb7-2b57-425d-b688-eab706449a81/latest/real-004-result.json`，5个上传文件SHA已核对。SourceTree常见安装候选、进程和默认XML均未发现，不能代替全盘不存在的结论，客户端验收未执行。尾回归 `followup-7` 的缺失运行器帮助文件来自旧 1,275 文件白名单漏包，不能归为产品缺陷；新的动态打包器发现 1,283 文件（新增 8），核对完整目录、哈希和导入，避免把初轮清单当后续复制白名单。面板尺寸和 VirtualStart 尾项仍未完成原生复验。

- <span id="windows-tail-diagnostics-20261115">真实安装后诊断与测试工具修正</span>（2026-11-15，scoped-verified）：指定 copy-path 日志只有安装／卸载行，无业务错误；这不能证明 Explorer 调用成功。诊断上传21文件SHA均匹配，1,283源码前后哈希通过，但 VirtualStart 和两面板诊断均失败。bootstrap 的0退出是固定 supervisor driver 未传播子脚本退出码所致，不能记为通过；新artifact已显式传递并正向核对唯一完整报告，Mac三进程与13报告契约正反例通过。面板旧探针对Hashtable直接按key名排序使用了PowerShell6才支持的行为，PS5改写偏移损坏，尚未进入布局断言；新候选以显式整数索引排序，Mac兼容回放和真实代码改写验证通过，Windows待验。VirtualStart原断言错误要求连续请求时间戳必不同；仅改测试为独立Headers引用及每次Origin／UTC日期／正Int64序号有效，生产模块未改，Mac Boundary85、完整461及7组变异验证通过，Windows新候选未验。固定日志在 `windows11-validation/diagnostics-bundle/received/20261115T135852399Z-24f4243a-16db-4c9c-8d51-b3340f2429ed/latest/`；新完整源码草稿为1,301文件，尚未发布或执行。用户要求后续自行操作，见[[长期偏好#vm-testing-agent-operated]]；用户随后明确确认未锁屏；控制工具持续出现 noWindowsAvailable，重新初始化超时，vmrun 要求加密密码，未能启动新原生测试，不以候选准备替代原生验收。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➔点我回到首页</a>
