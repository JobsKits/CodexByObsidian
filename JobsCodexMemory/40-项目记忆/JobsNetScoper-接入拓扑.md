---
type: project-memory
status: active
scope: JobsNetScoper
repository: /Users/jobs/Documents/GitHub/JobsGenesis/JobsPythonTools.py/JobsNetScoper.py
source: 2026-11-21 用户确认接入拓扑、设备资料和连接窗口需求
created: 2026-11-21
updated: 2026-11-21
tags:
  - codex-memory
  - project
  - network-topology
---

# JobsNetScoper 接入拓扑与设备入口

## 🔥 <span id="前言">前言</span>

> 当前总行数：17（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

## <span id="device-access-topology-20261121">接入依据与设备交互</span>

- 当前项目同时提供逻辑网络和接入拓扑。接入拓扑按光猫、路由器等已确认的接入设备分组，显示直连终端数及接入设备的上联。仅有同网段、邻居缓存或默认路由时保留待归属；接入证据、配置与实测覆盖以项目功能资产盘点为准。
- 系统版本显示来源；设备没有可靠版本证据时保留未知。双击当前本机在系统文件管理器打开根目录。双击远端设备打开标题位于内容区的连接弹窗，系统接受连接请求后收起；最终认证与连接结果由系统客户端负责。

## <span id="saved-device-names-20261121">手动名称保留</span>

- 来源为用户 2026-11-21 复测反馈，状态 confirmed。用户保存的设备名称须在相同设备的重新扫描结果中显示。优先匹配 MAC 和原始网段，缺少 MAC 时支持同一网卡、网关、网段和地址的别名。「恢复自动判断」清除标注。实现与验证范围见项目功能资产盘点。
