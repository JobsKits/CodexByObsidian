---
type: project-memory
status: active
scope: JobsProds
repository: /Users/jobs/Documents/GitHub/JobsProds
source: 用户2026-11-17明确要求维护产品工程总览、修改任何内容必须同步README及工程改名
confirmation: confirmed
created: 2026-11-17
updated: 2027-01-01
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

> 当前总行数：63（有效行，不计空行、以 # 开头的行和代码围栏行，代码正文计入）

目录根为 `/Users/jobs/Documents/GitHub/JobsProds`，总览入口为该目录的 `README.md`，本地执行规约为 `AGENTS.md`。工程按一级产品目录计数，客户端、后端和独立子仓归入所属产品。

## 一、<span id="root-readme-sync">任何修改必须同步根总览</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户2026-11-17明确要求“但凡是修改了JobsProds目录下的内容，都要同步的更新根README.md”；状态 confirmed；适用整个目录及全部子工程；创建／更新2026-11-17。
- 新增、修改、删除、重命名或迁移任何内容，均须在同一任务中实际同步根 `README.md`。子工程文档不能替代总览，单改日期或追加过程流水不能代替实质同步。
- 核对工程数量、名称、路径、用途、版本／实施标段、当前能力与完成度及文档入口，保持相对链接有效；保留无关正文及用户已有改动。
- 用户明确要求总览体现JobsIM包含的版本；依据其当前唯一需求区分客户端版本与产品实施标段，并说明当前完成度，不沿用旧分档记忆替代项目现行需求。

- <span id="root-readme-platforms">产品支持平台</span>。用户于 2026-12-21 明确要求（confirmed，当日创建与更新），JobsProds 下每个一级工程的根 README 前言须准确列出所支持的平台。按实际客户端、组件宿主和部署入口核对，区分已有实现、仅编译、实测及规划。

## 二、<span id="projects">当前产品与命名</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- <span id="offline-slots">角子机（单机版）</span>。来源为 2026-12-28 用户明确说明，状态 confirmed，当日创建，2026-12-29 更新。仅适用于 `/Users/jobs/Documents/GitHub/JobsProds/角子机（单机版）`。西部矿工「开火车」以普通横屏为准，上方为火车和奖池，下方为转轴及仿实体按键。优先核对屏幕分区和英文标签，开奖时有汽笛和车轮过轨声。同一画面不混用中英文，独立语言键统一切换整台机的显示。 2026-12-28 用户明确要求每台都有独立入口文件与独立玩法，使用合集统一管理，配套玩家指南说明操作及如何理解中奖概率。 2026-12-29 用户明确补充，同一机型与版本有产品手册时以厂商资料为准，先查制造商及场馆记录，区分玩家回忆和可证实的规则。上屏等比显示，浏览器可退回大厅。机台不显示演示按钮或菜单键，三碗下无数字和倍率提示。打碗要有随机烟花、命中声、金币爆出回落和中奖后重新积累的过程。各台应有免费旋转，开场、逐转和结算均有明显的动画与音效反馈，奖励期间有配乐。 2026-12-29 用户确认用自动键替代快速键，余额处可加分，去掉底部「仅限虚拟积分」和生硬的计数说明。三碗呈品字形。上屏矿工大幅放下矿灯，转轴提灯矿工连线时要有动作和能听见的哈哈笑声。中奖图案反复放大缩小，原要求「开奖用《婚礼进行曲》」的适用范围已于 2026-12-29 更新（superseded，见 [[40-项目记忆/JobsProds-产品工程总览#rail-prizes|金矿快车与开奖音画]]），金币从屏幕底部向上喷。奖级采用 Grand、Major、Minor、Mini。带金额的图案触发锁格，初始金额保留，空格可继续落币，原格可增加金额。占新格时重置为本机初始次数，末转加快，20 次只是示例。占满全盘开 Grand，否则合计格内金额。
- <span id="rail-prizes">金矿快车与开奖音画</span>。来源为 2026-12-29 用户明确要求，状态 confirmed，当日创建与更新。适用于上条角子机工程。保留免费旋转。金矿的带分图案为火车头，金额在车头下方，同一位置可反复加分。该机全程不放《婚礼进行曲》，其余机台开奖时延长音乐和礼花。所有机台每次转动停稳后空位保持空白，去掉虚线小圆和配套动画。 2026-12-29 用户补充，所有机台从上方落图案的免费重转，每次最多掉落一个图案。 2026-12-29 用户进一步确认，角子机目录遵循从零到一的软件开发规范。锁格时五列都要转，金矿进入奖励时用不同的汽笛声。随押分提高增加启用线，多线中奖时逐条标出，每条闪两次。特殊图案动效可稍微超出格边。机柜不显示记录，主键不写重转，转动时保留旋转文字、稍微灰显并禁用。派奖时逐格跳出金额并慢慢加总，最后放音乐，按旋转可跳过并开始下一转。 2026-12-29 用户确认，底部六个档位按钮只显示数字，保留上方押分栏。 2026-12-30 按用户提供的实拍更新（confirmed）。数字档位旁另设独立倍数键。优先按各机型实拍分别对齐界面、动效和音效，普通盘和奖励盘分开核对。用户确认「开火车」指 01 金矿快车，参考 Konami All Aboard 的[实拍](https://youtu.be/sZyOIC7zHq0)。转速、逐列停顿和声音节奏参照视频的常速段。先前银车头的回忆以后发画面为准，奖励盘看金车头、带值币、格线和顶部累计牌。秦皇秘藏和月影狼谷要兼顾 PC 浏览器横屏与手机竖屏。2026-12-30 用户进一步确认（confirmed），秦皇横竖屏始终为奖池与人物在上、转轴在下。整盘免费局的十五格先出现黄瓦顶、带门钉的朱红宫门，打开后露出图案。所有机台取消常驻线数牌，加分成功只更新余额。雷鸣金锣、福寿玉盘的普通转轴图案与秦皇统一。秦皇区分普通盘、红门和火球收集，双狼有转盘和整列百搭，另有红绿金锣与福寿玉盘两种累加。前端需要原生移动端接入，GitHub Pages 脚本放在部署目录，用户要求推送后由 GitHub Actions 自动发布。2026-12-30 用户补充，《婚礼进行曲》保留主段反复的要求已更新（superseded，见 [[40-项目记忆/JobsProds-产品工程总览#slots-rhythm|转轮与开奖节奏]]），福寿玉盘对照《无尽宝藏》和《财富连连》两份资料，余额不够当前押分时应可用剩余全部积分再转一次。两份资料的赠局次数分开核实。
- <span id="slots-rhythm">转轮与开奖节奏</span>。2026-12-31 用户明确要求，confirmed，当日创建和更新。仅适用于角子机（单机版）。转轮要听得出蹄铁触地，避免低频鼓点感。蹄声随过格速度变化，每列停稳时同步落蹄。播放《婚礼进行曲》的机台只奏一遍完整高潮，节奏稍快，保留收尾。曲中中奖线按顺序循环，每条闪两次再切换，单线也要持续闪烁。秦皇整盘赠局的停轴与宫门揭图要有快慢层次，最后一列和最后一扇门延后揭晓。
- <span id="dining-requirements">餐饮管理系统</span>。2026-12-28 用户明确要求并确认交付顺序，状态 confirmed，当日创建和更新。路径为 `/Users/jobs/Documents/GitHub/JobsProds/餐饮管理系统`。服务中国餐饮行业，覆盖前台点餐结账、库存进销存与多语言。厨师编辑菜单时可按八大菜系搜菜、直接上菜单，内置默认配图，允许拍摄实物替换。顾客菜单不显示「示意图」。同日用户追加门店操作要求，左侧目录按最后澄清上下分组，营业操作在上，配置项在下，菜单管理与进销存归下组，不显示「营业」「配置」标题（此前左右双列的理解已被取代，superseded）。用退出登录替代重置，右上角显示当前角色，至少区分店主、店员。食材可新增，前厅服务岗和中式后厨技术岗可增岗、增人。可设置总桌数、包厢数及编号，用卡片或平面图直接看人数和未结状态。店主可在桌台设置里手动布置餐厅，像拼积木一样拖动摆桌，逐桌设置方桌、圆桌及凳子数量，尽量按 1∶1 比例还原实店。2026-12-28 用户补充确认订餐、外卖点餐可通过 JobsIMKits 接入 JobsIM，正式上线阶段未定。同日明确每张餐桌、每个包厢各有独立二维码，顾客扫码可直接点餐、加菜，并能通过 JobsIMKits 呼叫服务员（2026-12-29 更新，confirmed）。结账支持单品、整单分别选择 90%、80%、50% 或输入自定义值并确认。2026-12-29 用户明确追加，状态 confirmed。扫码付款预留接口和可见禁用按钮，未接入前禁止实际收款。管理端在所有页面保留左栏，包括后台顾客菜单。2026-12-29 用户确认先补可点击 UI，再写正式代码，之后平行维护。2026-12-29 用户确认改为中文文件名，取代旧英文入口（superseded）。原三入口及扫码堂食与外卖共用移动界面的方案已由本条新决定取代（superseded）。2026-12-29 用户确认并更新（confirmed），移动外卖与到店订餐是独立界面，网站点餐仅外卖。移动外卖和网站均无扫码点餐入口，只有扫描餐桌或包厢贴码才能按桌点菜、加菜和呼叫。当前中文入口为后台管理.html、移动点餐.html、到店订餐.html、网站点餐.html。同日确认手机网页版、iOS、Android、鸿蒙和多系统部署脚本全部交付。两个顾客端不暴露后台，产品官网另设。时间精确到秒、星期、日期和出口 IP 地区放在左栏退出按钮上方。店主徽标小号绿底白字、圆角，与姓名对齐。保留右上单语快切，「主题」「语言」图标右侧要有可见文字。设置最多两种语言，主上副下，副语言小 1 至 2 号。桌台汇总中「空闲」「已落座」「未结账」的状态点、主副语言及桌数分别对齐，译文换行时保持对齐。窄屏下，桌数、在座人数和应收金额在各自列内水平居中。定时待办铺满工作区，取消定时要生效。2026-12-29 用户要求餐饮对齐超市的交易计税和小票分税。两套系统的预约、提醒等选时面板内要有确定按钮，右下角显示时钟，今天只可选尚未过去的时间。布局允许异形房间及隔断、沙发、吧台、冰箱、后厨和厕所方向标。可增删部门，岗位摘要只列实际在岗岗位，括号显示人数，点击查看名单。八大菜系尽量收全，默认入库展示。食材、酒水和耗材分列且可增删改，登记来源和进价。按单记录完成与剩余份数，点桌可查已上、制作未上和已取消的菜。沿用 JobsStock 的评审顺序，先交需求和可点击 UI，再做官网。2026-12-29 用户明确授权完成上述调整后编写正式代码并回归，已取代此前等待开发确认的状态。遵循[[30-工作流决策/软件项目开发与交付规范#ui-frontend-parity|原型与前端同步]]。商超的部署环境、首期业务范围及语种清单未作为本项目已确认要求。2026-12-29 用户补充确认（confirmed）。填写配送地址时在输入框后提供主动定位按钮，保留门牌和手填入口。订单提交成功即正计时，顾客未接单前可自行取消，已接单须通过原单 JobsIM 会话联系店主协商。外卖点餐的我的订单需适配电脑宽屏，同时保留手机单栏。

- <span id="jobsstock-requirements">超市管理系统（原名 JobsStock）</span>。来源为用户 2026-12-28 确认，状态 confirmed，当日创建，2026-12-29 按用户要求更新。路径为 `/Users/jobs/Documents/GitHub/JobsProds/超市管理系统`。先用 UI/ 完成全端假数据原型、回归和独立官网。用户已明确授权以上完成后编写正式实现，写完再回归。按用户认可的界面独立编写，借鉴 ShopXO 的可取之处。优先简化首次启用，不让店主先读复杂安装教程。开店体检未通过时保留原店，修复并复检通过后继续开店。后台滚动正文时左栏始终贴合顶栏。购物通过 JobsIMKits 接入 JobsIM。店主、同店授权员工都可接单和聊天，经营 App 底栏单设「顾客消息」。店主「我的」放入从左向右滑出的半屏菜单。顾客端底栏单设「消息」查看聊天。配送地址可编辑、保存多条并指定一个默认地址。PC 客户端与 Web 后台在右下角悬浮显示顾客消息，点击在同一角落打开小窗，支持接单、回复和提醒，不遮住整个工作区。管理系统必须包含内部日志平台。项目根测试目录在 MacOS 保留原名并隐藏，首次创建即检查隐藏标志。部署入口按操作系统各设一个文件夹，工具与下载清单内嵌到各自脚本，遵循[单系统部署要求](#jobsprods-single-platform)。按 JobsIM 的分期、六系统部署与验收标准，使用 PostgreSQL，按实施日选最新稳定技术。一个版本从首期覆盖连锁、中心仓和调拨。授权手机默认扫码、手输可选，不强制扫码枪。保留 Web 管理后台，Windows、MacOS、Linux 各做独立原生 GUI。店主和员工共用经营 App，按权限切换工作台。顾客购物 App 独立。两端均要有免下载、无需应用商店账号的 Web App，并分别原生实现 iOS Swift、Android Kotlin、鸿蒙 ArkTS。超市管理系统在既有十种语言外增加菲律宾他加禄语（Tagalog）与马来语（Bahasa Melayu）。UI 原型尽量 1∶1 还原正式体验。原型和任一端前端双向平行维护，改动任一处，同一任务同步修改其余适用端并分别验证。产品官网入口为 官网/index.html，原型与业务代码同步维护并按端回归。地球选语言后全局更新正文、导航、弹窗及动态内容。平台切换只留在预览页顶部，手机内去掉重复平台、在线和模拟控制。店主铃铛可往返经营和消息。主题用图标下拉选择，避免整屏遮罩。员工查货和盘点入口叫「操作记录」，区分查询快照和已提交单据结果，避免用「回执」统称历史。主机为代码所在电脑，异地经穿透查进销存、应收、借款与日均费用。含生鲜、快消、折价、效期及缺货管理。产品官网独立，商家购物网站、顾客 App 可选择发布或启用，顾客仅选到店自提或同城配送，交货时当面收款，取消快递和线上预付。以 ShopXO 为功能和易用度对照，尚无领先实测结论。2026-12-29 用户补充确认（confirmed）。填写配送地址时在输入框后提供主动定位按钮，保留门牌和手填入口。订单提交成功即正计时，顾客未接单前可自行取消，已接单须通过原单 JobsIM 会话联系店主协商。产品和目录正式更名为「超市管理系统」，旧称 JobsStock 已停用（superseded）。官网三维场景去掉人物，突出大类设税和单品例外。商品档案要有生鲜、日化、日用等大类。缺图时采用默认图，图内右下角标注「示意图」。单品税率优先于大类，按需在小票上分列商品价格与税额。手机端优先复用 JobsBaseConfig 对应子仓的原生封装，保持 Swift、Kotlin、ArkTS 分端实现。顾客预览切换手机平台仅变色和勾选，图标与文字位置不动。

- <span id="jobs-email-verification">JobsEmailVerification 邮箱验证</span>。2026-12-24 用户明确提出九项需求，confirmed，创建与更新于当日。工程位于 `/Users/jobs/Documents/GitHub/JobsProds/JobsEmailVerification`，第 13 个一级产品。原普通目录状态已被独立建仓取代（superseded）。用户于 2026-12-24 确认已推送至 [JobsKits/JobsEmailVerification](https://github.com/JobsKits/JobsEmailVerification)，未登记为父仓子模块。遵循[[20-长期规划/长期规划#四、跨业务邮箱验证与账户边界|独立账户与共享验证]]，支持数字码与邮件链接。先写需求再实现，对外接口保持稳定，内部组件可替换，总控可手动切换发信通道及超额自动切换。指定 Workers、D1、Google Apps Script 与 Gmail，README 写架构，多系统部署先体检再发布。自托管适配和备选通道是工程选择，真实云部署与邮件收件分开验收。用户同日要求用 GitHub Actions 自动部署，confirmed。main 推送由 Deploy.yml 调用 CI.yml，生产开关 JEV_AUTO_DEPLOY 为 true 时验收后部署 Workers 与 D1。生产凭据放在 production 环境，发件账号授权与脚本版本独立维护。发布权限按每次具体指令核对。 用户同日选定首个联调业务 JobsEmailVerificationTest，先测 API。随后明确要求一次完成正式发信接入，早先“正式发信仍关闭”已被取代（superseded），保留免费、不购买服务的限制。独立测试 Worker 和 D1 使用 jobs-email-verification-test，模拟投递仅限 @example.com。沙箱与 production 配置分离，沙箱测试不能代替正式邮件验收。 同日用户确认双击部署需按运行平台体检、逐项补齐配置，错误时可重复输入。GitHub 主分支推送后独立部署测试和正式环境，官网与 README 展示实际部署结果。授权使用当前主 Google 账号的专用 Apps Script，仅申请发信权限。本次仅允许向该账号本人发一封验收邮件，不延伸到后续自动测试或其他收件人。 2026-12-24 已验 main 推送触发同一提交 CI，sandbox 与 production 独立部署并发布 [官网](https://jobskits.github.io/JobsEmailVerification/)。两个开关 JEV_SANDBOX_AUTO_DEPLOY 与 JEV_AUTO_DEPLOY 已开启。Google 专用脚本和发件人授权独立维护，普通 push 不会自动寄测试邮件。部署进展及验收范围以项目记录为准。 2026-12-25 用户确认官网信封使用 Three.js 交互，五项操作带图标，保留多端请求示例，README 快速开始放在前言后；总控密码找回与重置需独立于业务账户。找回页显示绑定邮箱的等长掩码，每个隐藏字符对应一个星号。新密码和确认新密码框末尾各自提供显隐和清除按钮。仅记录产品要求，发布和真实发信按当次指令授权。

- <span id="jobsim-offline-ui">JobsIM 分期离线 UI 与前端平行维护</span>。2026-12-28 用户明确要求，confirmed，当日创建与更新。`/Users/jobs/Documents/GitHub/JobsProds/JobsIM/` 内的 `JobsIM@1` 和 `JobsIM@2` 各自保留可双击的 `UI/index.html`，参照超市与餐饮管理系统，无需启动工程即可看效果。以后改原型或任一端前端，必须同一任务同步其余适用端、更新对应官网演示并分别验收。按各期 `AGENTS.md#offline-ui` 执行，公共变化由低期向上同步。

- <span id="jobsim-editions-20261223">JobsIM 分期、官网与本地提交</span>。2026-12-23 创建，2026-12-24 根据用户移动目录的指示更新，confirmed。产品分组目录为 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM/`，由 JobsProds 父仓直接管理其中两份 JobsIM 子模块。曾将分期目录平铺在 JobsProds 的布局已被取代（superseded）。基础版 `JobsIM/JobsIM@1` 对应 `main`，仍在测试收尾。标准版 `JobsIM/JobsIM@2` 对应 `standard`，从基础版切出并开始开发。进阶版 `JobsIM/JobsIM@3` 待启动时从标准版切出，预留名 `advanced`。各期共用远端 `../JobsIM.git`，各自锁定提交。两期并存时父仓有 12 个产品、13 个直接子模块。
- 低期修复逐级合入已启动的高期，高期独有业务不向下合并。产品官网始终唯一，各目录同步最前一期的进度，先按需求逐期展示继承、增量和验证状态。Codex 负责核对所属分支并本地提交 JobsIM 改动及对应父仓指针，推送由 Jobs 本人执行。细则见各期 `.agents/skills/jobsim-project/SKILL.md`。

- <span id="jobsim-contact-proof">JobsIM 注册、身份绑定与客服找回</span>。用户明确要求，confirmed，2026-12-25 创建，2026-12-26 更新。适用 JobsIM 基础版及后续版本。后台独立控制注册图形验证码、邮箱绑定和手机短信验证码绑定。横向开关直接更新，成功提示 3 秒。登录缺账号或密码时禁用，提示图标随占位文字显隐。注册确认框获焦时校验首栏，错误在对应栏上方显示红字并标红边框，清除或重新编辑时撤销。确认密码下只按开关显示服务端签发的图形码。iOS 注册卡片完整显示「密码二次确认」「验证码」，清除与显隐按钮靠拢。图形码可点图换题，到期自动换题，不显示过期提示。注册成功且任一绑定开启才手动选择是否继续。账户身份绑定页按开关展示，用带尾巴的问号浮窗解释用途。邮箱分前缀、固定 @、域名。手机号独立设置区号按钮，列表按国旗、国家或地区名称和区号点选。发码后展开输入与倒计时，前后端都限制 60 秒。短信「尚未接入」红字只在管理后台显示，用户端按后台开关保留短信绑定体验，不显示该提示。仅开模拟短信时找回免输用户名直接进客服。任意模拟码仅保存未验证号码，不能找回。个人中心 → 我的档案 → 联系方式可增改删，换值重验。已验证且通道可用的邮箱、手机号可证明本人身份。邮箱提示保留前缀首字符，后续逐字替换星号，完整匹配才发码。无可用绑定直接进入后台一对一客服，移动端留在应用内。登录后普通用户改密只填新密码和确认。官网介绍 JobsEmailVerification 托管及自托管方式。
- <span id="jobsim-apns-signing-20261225">JobsIM iOS 签名与推送</span>。2026-12-25 用户明确要求，confirmed，当日创建与更新。适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM/` 各期。保留 APNs 开发和生产配置，使用当前 Personal Team 调试时不申请推送权限、不注册 PushKit，避免影响真机测试。前台来电、聊天与本地通知独立于远程推送。

- <span id="jobsim-duo-20261225">JobsIM iOS 折展与聊天排版</span>。2026-12-25 用户明确要求并以截图说明，状态 confirmed，创建与更新于当日。适用于 `/Users/jobs/Documents/GitHub/JobsProds/JobsIM/` 基础版和后续版本。iOS 端需要适配 iPhone Duo。外屏导航避免顶部大段留白，侧栏与顶部安全区分开处理。消息气泡充分利用当前可用宽度，尽可能减少自动换行，保留用户主动换行。

- <span id="jobsim-park-cli-20261224">JobsIM 基础版聊天与命令行</span>。2026-12-24 用户明确要求，状态 confirmed，适用于 JobsIM 基础版及其后续版本。从联系人或中间的消息 Tab 进入聊天，按住左缘右拖至接近右缘时收缩为 App 悬浮按钮并有触感。悬浮按钮可拖动并吸附两侧，右上角用红底白字圆标显示多项数量。单项点按直达，多项弹出带对应头像、可逐行左滑移除的列表。剧烈摇动清空挂起并振动，两种移除均须保留原会话。实际阅读后会话、未读分组、Tab 数字同步，收藏切换不闪动。「全部已读」同时清除本机 Tab、未读筛选和会话行提示。发送时间独行。群会话删除后联系人群聊同步隐藏。群主和管理员在头像右上角用红字标识，管理员入口展示堆叠头像。无签名时隐藏签名区，注册时间旁显示走动的时钟。举报页用 🚨，仅编辑时在导航栏右上角显示「完成」。交互式 CLI 输入 `chat` 也能选尚无会话的好友，登录后以当前用户名为提示符，说明绿色、错误红色，可用上下键找回命令及帮助菜单选择。成功发送不打印回执，失败简报可查详情。正常前台在线，聊天自动显示对方来信并保留输入。

- <span id="website-demo-20261224">官网演示随产品更新</span>。2026-12-24 用户明确要求并确认，状态 confirmed，2026-12-24 创建，2026-12-26 更新。适用 `/Users/jobs/Documents/GitHub/JobsProds/` 下的 `JobsIM/`、`JobsRemote/`、`JobsOCR/`。三项目分别在项目级 AI 规约维护 [**Three.js**](https://threejs.org/) 可互动业务演示，让访客直接从官网体验。JobsIM 每次前端、移动端、桌面端或 CLI 变更同轮核对并同步基础版、标准版、进阶版各自的演示，按各期最新代码和实际交互尽可能 1:1 展示，未实现内容明确标记规划预览。2026-12-24 用户补充确认 JobsIM 官网只分移动端、PC 端和 Web 端。移动端合并 iOS、Android、鸿蒙，不再切系统。PC 端涵盖 MacOS、WindowsOS 和 CLI。移动端包含登录、注册、忘记密码和含附件的聊天，消息区能拖动滚动条到底部。2026-12-24 用户进一步明确，移动端和原生 PC 端预填不同虚拟账密，分别点登录才进入，无游客跳转。官网找回表单去掉演示恢复码，保留实际客户端鉴权。移动端背景延伸至状态栏，个人中心对照 iOS 实现。预填只限登录表单，消息由访客手动输入或选取后明确发送，不能点击代填或代发示例。登录卡片从中间缩放弹出，演示的本地提示用一行小字，移动端右上提供设置，点外观直接切换明暗，不弹菜单。官网与实际移动端、Web 登录和注册的产品 Logo 均有动效。官网免安装、免注册的本地互动与[[40-项目记忆/JobsDocs-IM研究文档#jobsim-retire-product-demo-20261201|客户端和部署端停用产品演示]]并存。2026-12-26 用户明确要求 JobsIM 官网体现本地调试模式与线上模式的区别。JobsRemote、JobsOCR 每次更新或修改均同步各自官网的三维演示。

- <span id="jobsprods-single-platform">单独拷贝目标系统部署目录</span>。用户 2026-12-29 明确确认，当日创建与更新，状态 confirmed。JobsProds 各产品及内嵌副本遵循[[30-工作流决策/软件项目开发与交付规范#deployment-portable-self-contained|所有工程按系统独立交付部署脚本]]。例如安装 Windows 时只带该系统部署目录及必需的业务代码或制品，具体保留清单按产品说明。此前集中放置工具和下载清单的要求已替代（superseded）。
- <span id="child-pages">JobsProds 子仓独立发布</span>。2027-01-01 用户明确确认，confirmed，当日创建与更新。每个独立子仓在本仓用 GitHub Actions 响应推送发布，不依赖父仓更新。GitHub About 填产品简介，Website 填实际可用的发布页。JobsDeviceInfo 与 JobsEmailVerification 仅保留 Cloudflare，其他产品子仓使用 GitHub Pages。角子机独立仓为 JobsSlot，[游戏大厅](https://jobskits.github.io/JobsSlot/slots/)为公开入口。新增独立仓时核对发布目标、工作流和总览。
- <span id="jobsprods-parent-20261222">JobsProds 父仓与 JobsKits 展示</span>。2026-12-22 用户明确调整产品集合组织方式，confirmed，当日创建与更新。`/Users/jobs/Documents/GitHub/JobsProds` 以父 Git 和子模块统一管理 12 个一级工程，保留独立仓库与版本。语言学习内的三项 Python 工具保持二级关系。既有子仓变更与父仓 gitlink 分开核对。父仓本地初始化不代表有远端、已发布或已授权推送。
- <span id="jobskits-home-20261222">JobsKits 项目首页</span>。2026-12-22 用户指定，confirmed，当日创建与更新。`/Users/jobs/Documents/GitHub/JobsKits` 对应 JobsKits/JobsKits.github.io，`官网/index.html` 和 `官网/Catalog.js` 负责 Three.js 首页与项目清单。按 JobsProds 整体展示各子项目，覆盖 JobsBaseConfig 各子仓、独立 OC 新工程与 JobsGenesis 各级工程。OC 新旧分别指向 JobsOCBaseConfigDemo 的 byPods 和 main。重点展示 SourceTree、JobsMacEnvVarConfigs、[[40-项目记忆/JobsConfigOS-环境安装管理#setup-site-20261222|新系统配置]]、JobsPythonTools.py、OS@Extension 和 JobsDocs。项目源码与官网分别链接。2026-12-22 线上实测，首页构建时通过 `--probe` 把子站可用状态写入发布包的 `Catalog.js`。子站首次上线后，按授权重新运行首页的 `deploy.yaml`，再从精选卡片验证。
- <span id="jobsgo-home-20261222">JobsGo 个人项目入口</span>。2026-12-22 用户指定，confirmed，当日创建与更新。项目 `/Users/jobs/Documents/GitHub/JobsGo` 对应 `JobsKits/JobsGo`，用作个人项目展示，参考 [[40-项目记忆/JobsProds-产品工程总览#jobskits-home-20261222|JobsKits 官网]]，同时维护仓库侧栏 About。区分仓库 README、仓库 About 和账户个人资料页。同日核实账户名为 JobsKits，个人资料页自动展示需同名公开仓库 `JobsKits/JobsKits`。

- <span id="full-stack-products">前后端产品工作树</span>。2026-12-30 用户要求统一 JobsProds 目录，状态 confirmed，当日创建和更新。16 个一级产品中，JobsDeviceInfo、JobsEmailVerification、JobsIM（@1 和 @2）、JobsRemote、啄木鸟维修平台、学术服务平台、超市管理系统、餐饮管理系统按[[30-工作流决策/软件项目开发与交付规范#full-stack-layout|完整前后端项目目录]]组织。JobsIM 两期聊天 CLI 与移动端、PC／Web 端同级。两期的 `统计项目.mjs` 脚本包依照[[30-工作流决策/软件项目开发与交付规范#project-tools-20261221|工程统计归属]]放在各期 `.测试/工程统计/`，报告仍归本期 `.项目相关报告/项目统计/`。全体产品及在用分期适用[[30-工作流决策/软件项目开发与交付规范#dot-integration|根层点号目录、全端指南及接口查询页]]。下文原 `代码/项目依赖/` 位置在这些宿主中已被取代（superseded）。

- <span id="independent-20261221">一级工程与依赖布局</span>。用户 2026-12-21 确认，状态 confirmed，取代原计数和内挂管理方式。JobsProds 下 12 个独立工程为语言学习（单机版）、JobsDeviceInfo、JobsInlineAsk、学术服务平台（陈泉羽）、啄木鸟维修平台（李林哲）、JobsIM、JobsIMKits、JobsMobileDB、JobsRelayKits、JobsRemote、JobsRemoteKits 及 JobsOCR。2026-12-21 用户修订，原 OCR 目录名与嵌套布局 superseded。JobsOCR 在 `项目代码/Core/` 维护 Rust 内核，平台与语言接入层和 Core 平级。JobsRemote 将 iOS、Android、HarmonyOS、WindowsOS、MacOS、AlibabaCloudLinux、Debian、RockyLinux、Ubuntu 与 Web 分设目录，复用协作页。没有 Git 的项目由用户手动建仓。用户同日确认，`/Users/jobs/Documents/GitHub/JobsProds` 全部层级的 `.项目相关报告/` 使用点号隐藏且由 Git 忽略，含示例、内嵌依赖和历史快照。保留本地原件，构建与分发不依赖本地报告。JobsIM 的 `项目代码/项目依赖/` 下放 JobsIMKits、JobsMobileDB、JobsRelayKits、JobsRemoteKits。JobsRemote 内同步 JobsRemoteKits，2026-12-29 起同时同步 JobsRelayKits。修改任一端时平行同步其他对应副本。基础版不启用远控，标准版再接入。接入示例覆盖 12 个工程的全部适用平台，JobsIMKits 另含 React Native 组件与独立示例，详见[[30-工作流决策/软件项目开发与交付规范#modules-20261221|示例与依赖同步]]。

- <span id="website-scores">七个项目官网的百分制评分</span>。用户于 2026-12-22 明确要求（confirmed，当日创建与更新），适用于 JobsIM、JobsIMKits、JobsMobileDB、JobsRelayKits、JobsRemote、JobsRemoteKits 和 JobsOCR。各站同时给出满分 100 的总分、各分项得分与满分、对应依据和失分原因，让读者能够逐项复算。

- <span id="jobsrelaykits-20261220">JobsRelayKits 独立网络中间件</span>。来源为用户 2026-12-20 原始需求、正式命名与首版范围选择，状态 confirmed，创建于 2026-12-20，更新于 2026-12-29。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsRelayKits`。先将需求与架构写入[首版 TODO](<../../../../../JobsProds/JobsRelayKits/TODO/TODO.md>)，最后写代码。服务端采用 [**C++**](https://isocpp.org/) 和 [**Rust**](https://www.rust-lang.org/)，借鉴 [**Tailscale**](https://github.com/tailscale/tailscale) 和 [**coturn**](https://github.com/coturn/coturn)。首版同时做标准中继和私有组网，包含设备身份、虚拟地址、路由、访问策略。兼容 [**WireGuard**](https://www.wireguard.com/) 和 [**Headscale**](https://headscale.net/)。各端脚本先准备环境、下载和更新依赖，再按本机调试或服务器线上模式部署。独立交付前做回归纠错并将与 Tailscale、coturn 的三方评测及评分结论放在 JobsRelayKits 官网。JobsRemoteKits 长期负责网络质量检测、直连与中继自动选路、切网与重连、码率／分辨率／帧率调整和统一网络接入。 2026-12-20 用户要求按计划进入开发，首轮实现与实测边界见[本机回归](<../../../../../JobsProds/JobsRelayKits/.项目相关报告/首轮实测/README.md>)。同日用户确认继续打磨生产能力，先做本机实测和异地验收工具。[生产准备](<../../../../../JobsProds/JobsRelayKits/.项目相关报告/生产准备/README.md>)已验证独立设备离线授权、双端测试票、恢复和监测，公网、跨系统原生部署与多机验证仍待完成。2026-12-29 用户要求先接入 JobsRemote 本机预览和受控 HTTPS，原先等待完整验收的顺序在此范围内已由新决定取代（superseded）。 用户于 2026-12-20 明确生产成熟度目标为 95 分以上，优先补齐能力和验收。按[首版目标](<../../../../../JobsProds/JobsRelayKits/TODO/TODO.md>)分别核对核心功能、网络可靠性、安全与权限、跨平台、性能与稳定性、独立部署与维护。官网功能评测单列，后续证据见[多节点回归](<../../../../../JobsProds/JobsRelayKits/.项目相关报告/多节点回归/README.md>)及[负载与权限回归](<../../../../../JobsProds/JobsRelayKits/.项目相关报告/负载与权限回归/README.md>)。
- <span id="jobsrelaykits-deployment-20261220">JobsIM 标准版 → JobsRemote → JobsRelayKits</span>。用户 2026-12-20 确认的[部署目录与成功记录](<../../../../../JobsProds/JobsRelayKits/需求/模块路径与成功记录/README.md>)，状态 confirmed，创建于 2026-12-20，更新于 2026-12-29。JobsRemote 与 JobsIM 一样使用 `项目代码/项目依赖/`，保留 JobsRemoteKits，增加可选的 `JobsRelayKits/`。用户于 2026-12-29 补充确认，JobsRemote 的项目级依赖清单和结构示例只列这两个组件，Pod 内的扩展归 iOS 构建说明。独立工程、JobsRemote 和 JobsIM 在用各期（当前 @1、@2）共四份实体源码，无论从哪一份修改，均须在同一任务里按[副本同步流程](<../../../../../JobsProds/JobsRelayKits/测试/副本同步/README.md>)核对基线，逐文件合并并验证所有副本。凭据、实例数据和缓存各自独立。JobsRemote 已接入本机预览和受控 HTTPS，JobsIM 标准版接入 JobsRemote 另行安排。基础版保持独立。JobsRemote 单独部署仅在需要中继时询问 JobsRelayKits。JobsIM 标准版接入后，本机调试、服务器线上均先问 JobsRemote，再问 JobsRelayKits 两个独立根目录。每项须回车确认复用有效记录，拖入或输入可替换该项，无可用记录时留在当前题循环。整次部署成功后才保存，路径校验或子模块成功不写。失败或取消保留上次成功记录，首次失败不建记录文件。

- <span id="jobsremote-product-kits-20261220">JobsRemote 与 JobsRemoteKits</span>。用户 2026-12-20 确认，状态 confirmed，创建和更新于当日。适用 `/Users/jobs/Documents/GitHub/JobsProds/JobsRemote`。[独立产品](<../../../../../JobsProds/JobsRemote/README.md>)面向用户，独立的 [JobsRemoteKits](<../../../../../JobsProds/JobsRemoteKits/README.md>)面向开发者。先推进此产品线，JobsIM 进入标准版再接。需求、阶段及十端清单在 [TODO](<../../../../../JobsProds/JobsRemote/TODO/TODO.md>)。参考 TailRemote 的窄接口、原生采集和浏览器观看。Rust 与 C++ 为首轮技术选型，后续按实测评估。Swift 复用 JobsByPods。先验核心回归和压测，保留组件内独立 Demo，再分别接入 JobsBaseConfig 十二个子仓及 JobsOCBaseConfigDemo@ByPods。两个官网使用 Three.js，按新手、快速判断与专业读者分层。当前七个一级产品工程，另计 JobsMobileDB 共八条产品线。 2026-12-29 用户确认 JobsRemote 对齐 JobsIM 的六系统独立部署入口，覆盖 MacOS、Windows、Ubuntu、Debian、RockyLinux 和 AlibabaCloudLinux。保留本机预览和受控 HTTPS 范围，十端客户端构建与 Web 服务部署分开。JobsRemote 沿用「从 0～1 软件开发」目录规范，`部署/` 一级子目录按系统划分。公网中继测试说明与 coturn 模板归 `测试/中继/公网/`。

用户于 2026-12-15 告知已将[[40-项目记忆/JobsInlineAsk-编辑器行尾问答|Jobs Inline Ask]]移入本目录。一级产品工程核对为六项。根 README 将位于 JobsIM 内的 JobsMobileDB 另计为一条产品线，合计七条产品线（confirmed／scoped-verified）。

2026-11-17按根目录实际一级产品工程核对为五项：`JobsDeviceInfo/`、`JobsIM/`、`啄木鸟维修平台/`、`学术服务平台/`、`语言学习（单机版）/`。规约、报告及同一产品的内部版本不另计；后续以实际目录和根README为准，不把此次数量当固定上限。

用户明确将“啄木鸟维修平台-V3.8”改名为“啄木鸟维修平台”，包含根目录及程序相关产品名称，原名称为 superseded；当前根目录为 `/Users/jobs/Documents/GitHub/JobsProds/啄木鸟维修平台`。版本化API、数据表及依赖版本保留各自语义，改名与验证状态见该项目根的 `项目相关报告/README.md`。详细项目约束见[[40-项目记忆/啄木鸟维修平台#jobsprods-location|啄木鸟维修平台当前位置与名称]]。

## 三、<span id="shared-dependencies-sync">基础工程共享依赖同任务同步</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 用户于 2026-11-25 明确要求，OC 版或 Swift 版 `JobsByPods`、Flutter 基础工程 `JobsByPubs` 发生变更时，同一任务同步 JobsProds 中所有实际使用这些依赖的地方。常用调试工程为 iOS OC 新旧、Swift UIKit、SwiftUI 与 Flutter。状态为 confirmed，创建及更新日期均为 2026-11-25。
- 具体的依赖定位、同步与验证遵循现行 `jobs-objective-c-pods/项目路径与同步映射.md#jobsprods-shared-dependencies`，由 OC、Swift、Podspec 和 Flutter 专项 Skill 进入。产品内容发生变更时继续执行本页的[根总览同步](#root-readme-sync)。

- <span id="jobsocr-ai-sync">JobsOCR 共享源码由 AI 双向同步</span>。2026-12-27 用户明确要求，状态 confirmed，创建与更新同日。产品根为 `/Users/jobs/Documents/GitHub/JobsProds/JobsOCR`，取代旧 OCR 种子目录定位。产品或 JobsBaseConfig 任意使用端改动共享部分时，AI 在同一任务内比对产品、Swift UIKit、SwiftUI、OC 两种集成、Flutter 的 iOS 和 macOS 及新发现的副本。同步 Rust、测试、C ABI、Cargo 依赖与锁、许可和共享构建规则，保留平台差异和独立改动。两侧都改过时按语义合并并验证。产品和使用端各自可独立构建，消费仓及其 CI 不能引入本机产品根路径。详见 [[40-项目记忆/Indra-OCR-C++跨平台移植#source-delivery-20261116|各端源码交付]]。

## 四、<span id="database-reset-lifecycle">数据库归零入口与部署流程共用方法</span> <a href="#前言" style="font-size:17px; color:green;"><b>🔼</b></a> <a href="#🔚" style="font-size:17px; color:green;"><b>🔽</b></a>

- 来源：用户于 2026-11-29 明确确认，适用于 JobsIM、啄木鸟维修平台、学术服务平台的已有部署系统。状态 confirmed，创建和更新均为 2026-11-29。
- 独立「数据库数据归零」入口继续提供。部署、反部署与独立入口调用同一方法，归零方式由 `fzf` 方向键选择，直接归零保留独立危险确认。部署在实际部署前询问，回车跳过，任意字符加回车进入归零。反部署回车进入归零，任意字符加回车跳过并保留原数据库数据。归零完成或跳过后继续既定主流程。

- <span id="repair-reset-target-binding">维修平台 PostgreSQL 归零目标绑定</span>。2026-12-12 三项目部署回归确认的工程实现，适用于 `/Users/jobs/Documents/GitHub/JobsProds/啄木鸟维修平台`。成功部署记录私有连接配置摘要，归零停机前核对回执，后端对同一份连接字节再次核验。旧回执保持正常部署与数据保留能力，归零须先通过正常部署登记。MacOS 默认反部署定位常规原点，`--lan` 定位调试原点。

## 五、<span id="admin-workbenches">三套管理后台工作台</span> <a href="#前言">🔼</a> <a href="#🔚">🔽</a>

- 用户于 2026-12-18 明确确认，创建及更新同日。适用于 `/Users/jobs/Documents/GitHub/JobsProds` 下的 JobsIM、学术服务平台、啄木鸟维修平台。三边先同步现行需求再改代码，本轮为既有业务维护。三套 Web 总控后台左侧首项为工作台，提供快捷入口、搜索与 JobsIM 服务状态。
- <span id="jobsim-support-logs">内部日志平台适用项目</span>。2026-12-28 创建，2026-12-29 用户明确补充，confirmed。JobsIM 管理后台的「内部日志平台」归到「设置」分组，进入后要能实际查询，不能只显示要求运维配置的提示。[[30-工作流决策/软件项目开发与交付规范#support-logs|技术客服内部日志平台]]应用于本目录的 `JobsIM/`、`学术服务平台/`（陈泉羽）和 `啄木鸟维修平台/`（李林哲），各自沿用产品的权限边界。用户询问了 Kibana 的必要性与费用，未指定必须接入。2026-12-30 用户确认，日常排障应能直接选择常用条件或输入排查码，无需手写语句或掌握语法。JobsIM 先完成三轮升级，范围含快捷查询、故障汇总、关联追踪、工单告警与辅助分析。2026-12-30 用户已认可该体系，要求写入从零到一开发 Skill，并推广到 JobsProds 下所有有业务管理后台的产品。除上列三套外还包括 JobsEmailVerification、超市管理系统和餐饮管理系统。各产品实测状态以工程记录为准。
- JobsIM 工作台按实际服务角色分卡说明与预警，区分超载、故障和正常，显示注册总数及在线／离线人数，用户于 2026-12-19 补充确认可点击注册人数进入带搜索的注册用户表。桌面侧栏底部菜单收放按钮位于账号头像上方。监控卡片和文字适当放大，鼠标悬停只放大当前卡片，移出即复原。官网只说明服务名称和职责，省略端口。
- 学术后台按订单状态画环图，点击色块跳转对应状态订单。维修后台展示待办和项目编号、名称、经办人、进度、状态及计划完成日期，提前一天和逾期预警。工单分布沿用实际状态，提供一年、半年、一季度、一月、半月和一周六档。

<a id="🔚" href="#前言" style="font-size:17px; color:green; font-weight:bold;">我是有底线的➤点我回到首页</a>
