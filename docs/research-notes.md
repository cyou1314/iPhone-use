# 调研笔记：Poki 逆向与地基链先例（2026-11-09）

本文件是自研路线的事实底稿。来源：Poki 开源仓库（JosssphZhou/poki）源码与作者开发交接文档
HANDOFF.md 的审计（审计副本曾放在本地 ~/workspace/poki-audit/）、StikDebug / SideStore 官方仓库说明。

## Poki 的两条线（别混淆）

1. **Mac 版（MCP / Agent，v0.1.1）**：控制器在 Mac 上，走苹果原生开发者通道操作真机——
挂载开发者镜像（DDI）后用其中的 display service 注入触控、RemoteXPC 启停 App；
不需要在手机上装 WDA 替身。眼睛是截图 + 无障碍控件树（带 OCR 补位）。
2. **手机独立版（standalone 分支，Alpha，0.2.x）**：我们要做的形态。见下节。

## 独立版的三个机关（Poki 实现，代码与文档互证）

1. **进程内 testmanagerd**：App 在自身进程内经 testmanagerd（Xcode UI 测试的系统守护进程）
读控件树、点按、打字、启停 App；默认不装 Runner、不监听端口。
（可选 Runner 构建会开 8100 端口且暴露局域网——已知风险点，作者文档明示。）
2. **自环隧道**：App 够不到手机自身的开发者服务，于是用包隧道把发往 10.7.0.1 的流量反射回本机，
触达 RemotePairing（49152）/ lockdown（62078）。蜂窝下系统会拒绝、需 Wi-Fi。
自带隧道版需要 Network Extension 权限（免费团队签不出）；外置版借 Karing 等现成代理 App 提供回环。
3. **装机注入**：Mac 上的安装器（Poki Setup）用用户本人 Apple 账号完成配对、开开发者模式、
签名安装，并把配对文件与 DDI 交给 App。免费号 7 天续签。

脑与护栏：App 内置对话循环（pi），模型 Key 在手机上或 ChatGPT 登录；敏感动作走灵动岛批准卡
（最长等 115 秒），任务结束自动回原 App；远程派活靠自建 Cloudflare relay，无默认地址。
审计印象：Mac 侧代码无埋点 SDK，外发只有模型 API / Telegram / GitHub 更新检查（可关）；
可选的锁屏密码解锁把密码存 Mac 本地（不进模型与日志）——均为作者明示的设计。

## 地基链的独立先例（不依赖 Poki）

- **StikDebug**（StikDebug/StikDebug，iOS 17.4+）：免费号侧载的 App，在手机上开回环隧道、
连 RSD、挂 DDI、启用调试/JIT 会话——证明「回环 → 配对 → DDI → 调试通道」可纯手机跑通。
其底层是 **idevice**（Rust 协议栈：lockdown / RemoteXPC / DDI / DTX），Poki 的 launcher 亦用同系实现。
- **SideStore**：免费 Apple ID 侧载与到期自动续签的标准解（配对文件 + 回环 muxer）。
- **jitterbugpair**：一次性生成配对文件的开源小工具。
- **WebDriverAgent**（Appium）：成熟的 UI 自动化执行器，本项目用作「手」的保底路线 B。

## 与其他同类的一句话区别

- iPhone-use（zhongerxin）：Mac + Codex 经 USB 操作真机，自签 WDA 路线（7 天过期），默认带匿名统计。
- esp32-iphone-agent：7 美元 ESP32 硬件当手（USB HID）、AirPlay 当眼，手机端零安装，但要外挂硬件。
- AIPhoneAgent（wind-peng）：TrollStore 侧装、App 内直接操作，仅限可装 TrollStore 的旧系统版本。

## 脑源池候选（免费额度优先，2026-11-09 初核）

背景：PLAN 第四节定了脑源池+轮换（先烧免费/订阅、最后付费）。本节是候选名单初核，
判定口径同薅羊毛空间：官方口径优先，第三方数字标注来源，未实测的不冒充能用。
入池前每家还要过 PLAN 的一致性小考（同一截图给出合格式动作），本节只管「额度与资格」。

| 候选 | 免费额度（口径） | 看图 | 对用户的判定 | 备注 |
|------|------------------|------|--------------|------|
| 智谱 GLM 免费视觉系列（GLM-4.6V-Flash / GLM-4.1V-Thinking-Flash / GLM-4V-Flash） | 官方文档列为免费模型（docs.bigmodel.cn 免费模型页），0 元调用；限速数值不公开、控制台可查，非按天封顶型 | ✓ 本行即视觉系列；4.6V-Flash 128K 上下文 | **首选**：手机号注册即得 Key（open.bigmodel.cn），国内直连 | GLM-4V-Flash 输出上限小（第三方实测 max_tokens ≤1024），给动作决策够用；免费只覆盖 4.x 代 Flash，5.x 旗舰收费，model id 别写死、防下线。（2026-11-30 复核：三视觉模型仍免费；GLM-4.5-Flash 已于 2026-01-30 退役、GLM-Z1 退役；GLM-5.3-Flash 不免费（限时五折）；新用户另有 2000 万 Tokens 体验包，需实名；第三方快照称 4.6V-Flash 仅 1 并发） |
| 阿里百炼（通义千问）新用户免费额 | 第三方情报口径：多数模型各约 100 万 Token 免费额、有效期 90 天、快照与最新版额度独立计——**以注册后控制台到账为准** | ✓ Qwen-VL 系列 | **有条件**：国内账号可领，额度与覆盖模型须控制台实读 | 一次性额度（90 天），适合第 1 期调试期烧；过期后从池中降级。（2026-11-30 复核：口径不变；新增坑：sk-sp 专属密钥调用不消耗免费额度，必须用通用密钥；仅华北 2（北京）地域有免费额） |
| Gemini API 免费档（Google AI Studio） | 官方不公布统一限额表；第三方按 AI Studio 限额页汇总：Flash-Lite 约 500 次/天、Flash 约 20 次/天，按项目计、同项目多 Key 不叠加 | ✓ Gemini Flash 系列原生多模态 | **有条件/需实测**：支持地区不含中国大陆，jaycyou21 能否发 Key、手机网络能否直连均未验 | 免费档数据可能被用于改进产品——截图会发过去，敏感界面任务慎用此源（护栏层可按任务排除）。（2026-11-30 复核：数字仍为 Flash 20 次/天、Flash-Lite 500 次/天，但代号已换代——当前免费 Flash 为 gemini-3.8-flash、Flash-Lite 为 gemini-3.5-flash-lite；2026-04 的"1500 次/天"口径已过期勿引；3.8 Flash 付费价 2027-01-01 起翻倍） |
| ChatGPT 登录（Codex 后端） | 非免费，是 Plus 已付沉没成本；与 Mac 上 Codex 共用同一额度池 | 待验（截图喂入未测） | **实验项**：已在 PLAN 第四节，细节见彼处 | 吃额度快、通道可能被官方收紧，不作主力 |
| GitHub Models 免费档 | 曾有：高阶模型约 50 次/天、低阶约 150 次/天（第三方汇总） | ✓（GPT-4o 等） | **已退役，不再候选**：GitHub 官方文档确认 2026-07-30 全面退役，playground、模型目录、推理 API、BYOK 全部不可用；微软建议迁往 Azure AI Foundry（付费）。（2026-11-30 复核定论） | 若日后实测可用再补入；不为它先做适配 |
| OpenRouter :free 模型、Groq 等 | 未核 | 部分 ✓ | **未核候选**：不列入首批，池子跑通后按需逐个核 | — |

**明确不可用（防再惦记）**：Kaggle AI Models 的 $10/天额度锁死在 Kaggle Benchmarks 环境内，
不能接出当通用 API，无法作脑源；Kaggle GPU 亦无常驻端点供手机调用。

**省流设计（等于扩容，PLAN 已有/已定）**：控件树优先、树够用不发截图；简单步骤用免费 Flash 档、
难步骤才上强模型；任务内粘性一家避免重复热身。同等额度下任务数可差数倍。

**红线（与薅羊毛空间一致）**：池子的加法只在不同家之间做，一家一个正常账号；
同一家多开账号翻倍额度属各家明文禁止，不做。

## 对本项目的结论

- 地基（装机/回环/配对/DDI/调试会话）有现成先例与组件，可拼装。
- 唯一没有傻瓜现成件的是「进程内 UI 自动化会话」（testmanagerd 客户端），Poki 是存在性证明；
本项目先以 WDA 路线保底跑通整机，再攻此环。
- 免费账号的硬约束：7 天续签、组件数受 App ID 配额限制、自带包隧道签不出（走外置回环）。

---

## 第一轮周巡（2026-11-16，基线 2026-11-09 → 本轮）

本轮专题线：① testmanagerd 会话授权机制。下轮：② iOS 27 的 DDI/RSD/开发者模式变化。

### Poki（JosssphZhou/poki）

- main 活跃：0.4.2 Beta（2026-11-15；自动化水印仅任务中显示、#368 提示修复、Poki Setup 0.2.3 说明）；
0.4.0 Beta（2026-11-14，全新界面）；Poki Setup 0.2.4（2026-11-16，Apple 登录验证码修复 #403：
等苹果主动推送的码、一次登录只问一个码）。
- standalone 分支：最新提交 2026-11-11（合入 main 的 OpenCode Go 账号接入 + 读屏截止时间修复 #139、
设置页路由修复 #137）；11-11 之后无新提交。
- HANDOFF.md：最后改动 2026-11-07（基线前），本轮无变化；main 与 standalone 内容一致。
- 真机反馈 issue（本轮新开，均未关闭）：
  - #382（2026-11-15）：iOS 27.3 上 "Disk image outdated"，Runner stopped；Setup 显示 DDI "Ready"
  但任务全失败；iPhone 15 Pro Max / iOS 27.3 / Poki 0.4.1 (1382)；作者关联 #18（Cryptex DDI 不匹配）。
  - #377（2026-11-14）：iOS 27.3 上 Automation 开关弹回，"Enter Your Passcode Next" 提示 22 分钟内
  记了 90+ 次却从不出现，startSession 提前返回；iPhone18,2 / iOS 27.3 (24C5037i) / Xcode 27.2 /
  macOS 27.2.1；回环经 Surge。
  - #320（2026-11-13）：iPhone 17 Pro Max / iOS 27.0.1，五项设置全绿仍开不了"连接自动化"；
  评论中 Proteus-l（iOS 27.3）给出关键证据：手动跑 In-process automation → Prepare 立即报错
  `developer_framework_unavailable`，dlopen XCTestSupport 失败（/System/Developer/… 与
  /private/preboot/Cryptexes/OS/… 均 no such file）；作者回复确认两点：①开关卡在锁屏密码说明页
  （被全屏 Settings 遮住，模拟器复现）；②"Ready" 只校验了下载的镜像文件有效，没校验框架能否加载
  ——DDI 重启后未重挂是可能原因；修复在 #368（0.4.2 Beta：提示浮于 Settings 之上、框架不可用时
  开关旁直接给原因与下一步、"Ready" 改为框架实际可加载才亮）。
  - #208（2026-11-12）：iPhone 14 Pro / iOS 27.2，同样 `developer_framework_unavailable`，
  读屏/操作任务在 connecting → pairing → running 后立即失败；回环经 Shadowrocket（含 10.7.0.1/32 路由）。
  - #375（2026-11-14）：前台 App 不回答辅助功能查询时读屏卡住并阻塞 launch（与 InProcess.m 注释的
  12 分钟 hung 请求呼应）。
- iOS 27.3 已在野（build 24C5037i），Xcode 27.2、macOS 27.2.1 同期出现；Poki 0.4.1 在 27.3 上
DDI 显示过期——DDI 跟进速度是当前最现实的卡点。

### 专题①：testmanagerd 会话授权机制——代码证据收敛

- 证据来源：Poki main @ afc41da8（2026-11-16）源码，`native/ios-app/Poki/Native/RecoveredNative.m`
（SRNativeSession）与 `InProcess.m`。强度：代码（强）+ 作者 issue 回复（作者自述）+ 多人真机
issue（第三方实测）互证。
- 会话建立链（`prepareLocked`，顺序即把关顺序）：
  1. `loadDeveloperFrameworksLocked`：按序 dlopen 四个路径——XCTestSupport、
  lib_TestingInterop.dylib、XCTestCore、XCUIAutomation，均位于 `/System/Developer/…`（即已挂载的
  DDI）；任一失败 → `developer_framework_unavailable`。把关点 1 = **DDI 已挂载且框架能在进程内加载**。
  2. `XCTRunnerDaemonSession sharedSessionPromiseAndImplicitlyInitiateSession:YES`：读共享会话
  promise（3 秒未兑现则放弃等、改开自有会话）。
  3. 自有会话：`connectionForInitiatingSharedSession` +
  `sessionWithConnection:completion:`（注释明示：与 UI 测试 runner 同一套 API）。
  4. `supportsAutomationMode` 与 `enableAutomationModeWithError:`——注释原文："The one call that
  waits on the owner: iOS shows its passcode screen from inside it." 把关点 2 = **每次重启后首次开
  会话须过 iOS 锁屏密码确认**（由 enableAutomationMode 内部触发）。
  5. `registerInvalidationHandler:` 监听会话失效；失效后重开走自有会话路径（共享 promise 会继续
  持有已关闭的会话，再启用会挂一分钟）。
- InProcess.m 注释："the AX client's own elements and snapshot request, which testmanagerd answers
for any process with a session."——即 testmanagerd 对"持有会话的任何进程"回答 AX 请求。
- 结论（收敛 PLAN 附二分歧 A2）：代码中**不存在**"IDE 侧控制连接先声明哪个进程是被授权测试进程"
或"借用已授权进程身份"的步骤；会话由 App 自身进程经 XCTest 私有框架 API 直接建立。真实把关点
是三层可分别验证的检查：①DDI 挂载→框架可 dlopen；②重启后锁屏密码确认（enableAutomationMode 内）；
③testmanagerd 会话有效性（失效监听+重开）。野外故障（#208/#320/#377）全部落在 ① 或 ②，从未
出现 daemon 拒绝客户端身份的报错。Haiku 5.5"借用已授权进程身份"的假说不被代码支持，降级为不成立；
"传输层来源 vs 被声明的测试进程身份"的分歧收敛为：无此类声明步骤。
- 对第 0 期闸 3 的影响：探针应分三段分别记录——框架 dlopen 结果、enableAutomationMode 是否弹出
密码确认、会话读树结果；三段失败对应三种不同的修法（重挂 DDI / 走密码流程 / 查会话），不要混成
一个"会话不通"。

### StikDebug / idevice / SideStore / jitterbugpair

- StikDebug：最新 Release 仍为 3.2.2（2026-11-08，基线前）；2026-11-12 唯一提交是改官网下载链接
指向最新 Release，无功能变化。Release 说明值得记一笔：3.1.11 起 DDI 改走 cryptex 挂载、26.4+
重启后不再掉挂（与 PLAN 闸 2 相关，留待专题②核）。
- idevice（jkcoxson）：最新提交 2026-10-27（基线前），本轮无变化。
- SideStore：最新提交 2026-11-06（SDK 27.2，基线前），本轮无变化。
- jitterbugpair（osy/Jitterbug）：自 2022-09 后无提交，本轮无变化。

### 同类与邻近

- pymobiledevice3：活跃。2026-11-12 新增 `mounter auto-mount --replace`（文档同步把手动挂载
DeveloperDiskImage 改为 auto-mount --replace）；2026-11-15 lockdown 重连修复（_request 里删掉跨循环
死重连、RSD lockdown 断开上报为 disconnect）；2026-11-12 `remote pair` 手动配对设备去重。均属
DDI/配对链路的稳固化，与专题②相关，留待下轮。
- go-ios：2026-11-09～11 新增 HID 能力：经 Indigo digitizer 触摸任意屏幕（含边缘手势，#887）、
按设备实体键（#894）、折叠屏铰链角度（#893）；10-09 已有经 `com.apple.security.cryptexd.remote`
挂载 DDI（#865/#870）。与 testmanagerd 无关，但 HID/Indigo 路线是"手"的另一实现参考。
- WebDriverAgent：最新提交 2026-10-17（基线前），本轮无变化。
- 新入场者（GitHub 搜索，2026-11-09 后创建）：
  - **HyunSeob/iphone-cli（2026-11-10，MIT）**：值得深挖，已克隆静态审计（副本
  ~/workspace/iphone-cli-audit/，HEAD 677c4a62，2026-11-15）。Rust CLI + MCP，Mac/Windows 宿主
  驱动真机，iOS 27+，无 Xcode、无 WDA、手机上不装 App。机制（代码+文档互证）：读屏走 DTX 连
  `com.apple.accessibility.axAuditDaemon.remoteAXService`（`clientNeedsAccessibility:` 要整屏
  dump）；触摸/键盘/按键走 `com.apple.coredevice.displayservice` 屏幕共享媒体会话（只开音频流、
  包丢弃，Xcode 设备窗口同款做法）+ `com.apple.coredevice.hid.universalhidservice`
  （IndigoHidClient）；启停 App 走 `com.apple.coredevice.appservice`；截图走
  `screencaptureservice`；读屏无响应时可杀 axauditd 重启。**全程零 testmanagerd、零 XCUITest**。
  作者自述仅在一台 iPhone 15 Pro Max / iOS 27.0.1（韩文界面）与一台 iPhone19,4 / iOS 27.2
  上验证过。DDI 来源：有 Xcode 用 Xcode 的，否则从 doronz88/DeveloperDiskImage 公开仓库取
  （pinned commit + SHA-256）。
  - 其余新入场多为宿主侧对照组，未深挖：jiefeng-ai/phonectl-mcp（USB MCP）、BO5AMIS/tapwright
  （测自己 App）、ClaudeCode0425/iphone-wifi-agent（WDA + pymobiledevice3 + go-ios 的 Wi-Fi 版）、
  kerimctrl/iphone-use-skill（经 Mac Device Hub，iOS 27+）、gettogo/togo（手机上看 Mac 的 agent）等。
- 新假设（未验证，仅记录）：iphone-cli 证明 iOS 27 的 CoreDevice 服务（axAuditDaemon
remoteAXService + displayservice + universal HID）可在宿主侧完整替代 testmanagerd 做"眼+手"。
这些服务同样走 RSD，而我们的 App 在手机内经回环也能连 RSD——**理论上存在一条不经过
testmanagerd 会话的备用"手"**。是否成立取决于手机内 App 能否打开这些 RSD 服务（权限/沙盒），
须由第 0 期探针另加一个 CoreDevice 探测分支验证；现阶段不改主线、不改闸 3 的一票否决地位，
只列为观察项。

### X 通道（Weir，本轮 2 次搜索均成功返回）

- Weir 余额 4482/5000（2026-12-01 UTC 重置）；搜索 "iphone-cli OR iphone agent testmanagerd"
返回 1 条无关（App Store 过审清单）；搜索 "Poki iPhone agent" 返回 5 条：Poki 0.4.2 Beta
发布热度（openmys 称 0.4.2 攻克自动化水印常驻问题、与 CHANGELOG 一致），无新增技术事实。

### 对 PLAN 的修订（本轮）

- 附二分歧 A2：按上述代码证据收敛，见专题①结论；探针分段记录的要求写入第五节闸 3。
- 风险 #1：补充 iOS 27.3 已在野、Poki 0.4.1 的 DDI 在 27.3 上报过期（#382）；DDI 跟进速度仍是
闸 1/闸 2 的现实卡点。
- 新增观察项：CoreDevice 备用"手"（iphone-cli 路线），列入风险清单观察项，待第 0 期探针分支验证。

---

## 第二轮周巡（2026-11-23，基线 2026-11-16 → 本轮）

本轮专题线：② iOS 27 的 DDI 个性化/RSD/开发者模式变化。下轮：③ 脑源池免费额度变动复核。
再下轮：④ 回环隧道提供者与 VPN 槽冲突实证 → 回到 ①。

### Poki（JosssphZhou/poki）

- main HEAD dbe4ff6c（2026-11-22，AGENTS.md 改写）；0.5.0 已开版（7ab0046c）。
- Release：0.4.5 Beta 1（2026-11-19，Apple 登录 -22411 修复：一次登录最多问一个 2FA 码、401 -22411
不再当作限流）、0.4.6 Beta 1（2026-11-20，Duo 全面支持、Poki Anytime 语音、按名开 App、记忆/技能页）、
0.4.7 Beta 1（2026-11-21，热修复：iPhone 17 Pro 启动崩溃 #587/#554、Photos 误触发付款提示 #576、
灵动岛批准卡折叠后仍可点 #594）；Poki Setup 0.2.8 Beta（2026-11-20，安装时挂载 DDI，见 #509）。
- standalone 分支：自 2026-11-11（6e9c858）后**无新提交**，连续两周无动静。
- HANDOFF.md：最后改动仍为 2026-11-07，本轮无变化。
- 真机反馈 issue（本轮新开 34 条，挑与地基链相关的）：
  - #681（2026-11-22）：0.4.7 上 Live Activity 一点就抢回前台并立刻关会话；同日 10.7.0.1 环回
  约 9 小时不应答（13:38–22:37，developer service: off，49152 找不到），晚间自行恢复；Apple 登录
  -22411 再次出现（0.4.5 已修过一轮，仍复发）。
  - #673（2026-11-22）：iOS 27.3 / Poki 0.4.1 上自动化会话永不结束，"Automation Running" 浮层常驻，
  只能强退 App；作者文案称 iOS 27 应走 native services（无 XCTest 会话、无浮层），但该机上回落到
  XCTest 且空闲不关闭。会话生命周期在 27.3 上有问题。
  - #672/#554（2026-11-20/22）：0.4.4–0.4.7 在 iOS 27.2.1/27.3 的 iPhone17,1 / iPhone18,3 上
  启动即 scene-create watchdog 崩溃（0x8BADF00D）。
  - #528（2026-11-19）：iPhone 重启后只开 Clash Mi，Poki 卡在回环检查（10.7.0.1:62078/49152 超时，
  gVisor，clash.meta/1.19.33）；切 LocalDevVPN 后 Automation 就绪，再切回 Clash Mi 可正常跑任务。
  作者已把该流程写进官方指南（见下）。
  - #572（2026-11-20）：折叠的 iPhone Duo 盖板屏上 WeChat 能开，但截图与点按报
  `target_display_unavailable`；展开内屏则正常。#472（已关）：27.3 内屏激活时截到黑色的盖板尺寸图。
  - #617（2026-11-21，作者 ZhehanZhang）：Poki Setup for Windows 在 iOS 18 手机上拿不到 DDI
  （见专题②）。
  - #656/#654（2026-11-22）：虚拟外接显示器原型与 UnrestrictMirroring 调研（见专题②）。
  - #621：iPhone relay 间歇报 offline，开关 Remote Connection 可恢复。

### 专题②：iOS 27 的 DDI 个性化/RSD/开发者模式变化

证据强度：代码（强）+ 作者自述/官方文档（中）+ 多人真机 issue（第三方实测）互证。

1. **iOS 27.2+ 的 RSD 新规矩——多条隧道必须用同一个 host UUID**（idevice e5645743，2026-11-16，
代码注释原文："On iOS 27.2+ every connection to a tunnel must present the same UUID, or the device
tears down the services it advertised to all of them."）。含义：同一设备上若开多条 RSD 隧道
（lockdown、DDI 挂载、testmanagerd 各走一条），须共享同一个 host UUID，否则设备会撤掉已通告的服务。
对 PLAN 的影响：回环链设计须把 UUID 统一写死为一条，不可每连接随机生成——这是新增的设计约束，
不是推翻（见 PLAN 修订）。
2. **TSS 个性化请求收紧**（idevice 2dca9a58，2026-11-16）：为拿 timestamp 响应，TSS 请求须补
`Ap,OSEnvironment`、一批安全版本键（`Ap,CurrentOSSecurityVersion`、`Ap,MinimumOSSecurityVersion`、
`Ap,EnableGroundhog` 等）及 build identity 的 `RequestManifestProperties`。DDI 个性化签发链路仍在
跟进苹果侧的请求字段变化。
3. **DDI 挂载分两条路，按 iOS 版本分流**（Poki #617，2026-11-21，作者自述+代码）：
26.4+ 走个性化镜像经 CoreDevice 隧道挂载（cryptex 路径）；26.4 之前（含 iOS 18）走 lockdown over USB
的 image mounter，且挂载要两份配对记录同时有效（Setup 保存的与 USB 服务持有的，Windows 上可能不一致，
任一被拒即挂载失败）。修复分支 `dev/windows-ios18-ddi` 改为先走 CoreDevice 隧道挂载，USB 只作回退；
另修了 seeded 镜像残留 cryptex 文件导致 Poki 拒收的问题。PLAN 闸 1"获取与挂载分开验"得到佐证，
且须注意：我们的测试机是 iOS 27，走的是 cryptex 路径，Windows 双记录坑与我们无关（Mac 路线）。
4. **iOS 27+ 的"手"主路已是 CoreDevice displayservice**（Poki #654，2026-11-22，作者自述）：
Poki 在 iOS 27+ 经 `com.apple.coredevice.displayservice` 驱机（与 Xcode 27 Device Hub 同协议），
iOS 18–26 才回落到 XCTest 会话（带锁屏密码确认与自动化水印）。displayservice 媒体会话打开期间
相机不可用，Poki 只在输入时短开。UnrestrictMirroring（越狱 tweak，不可用）钩子显示：原生
iOS 18–26 拒绝 Device Hub 共享可能源于 dtremotedisplayd 里的生产熔丝（SigningFuse）检查——
解释了版本分流的成因，但越狱方案不在本项目范围。
5. **虚拟外接显示器路线已探、被 entitlement 挡住**（Poki #656，2026-11-22，作者实测）：
iPhone 17 Pro / iOS 27.3 上经 CoreDevice 申请虚拟外接显示器，显示器分配成功（黑屏、独立 uniqueId），
但 `devicectl device process launch --display` 被 SpringBoard 拒绝：缺
`com.apple.springboard.display-lookup` entitlement，DDI 里的 daemon（dtappserviced、testmanagerd
均已查）都不持有。结论："后台跑任务、机主照常用手机"这条路目前无合法 entitlement 可走，暂封存。
6. **会话生命周期在 27.3 上有毛病**（#673）：native services 路径本应无 XCTest 会话、无浮层，
但 0.4.1 在 27.3 上回落到 XCTest 且空闲不关闭；结合 #382（0.4.1 在 27.3 上 DDI 报过期）与
#672/#554（27.2.1/27.3 启动 watchdog 崩溃），27.3 目前是 Poki 的问题集中版本，DDI 跟进仍是卡点。
7. **重启恢复已有作者确认的标准流程**（Poki docs/iphone-guide.md，f294e495，2026-11-21）：
重启后只开 Clash Mi 会卡回环检查，标准做法是先用 LocalDevVPN 启动一次自动化（等日志出现
`[runner] running`），保持 Automation 开着，再断开 LocalDevVPN 切回 Clash Mi。PLAN 闸 2 的
重启恢复应按此流程验。
8. **iPhone Duo（折叠屏）成为新变量**：iOS 27.2.1 上的新机型，盖板/内屏两块屏；Poki 0.4.6
做了全面支持，但盖板屏仍有 `target_display_unavailable`（#572）。我们的测试机是 iPhone 17 Pro
（单屏），Duo 问题不直接影响，但"当前显示屏判定"是执行器必须处理的已知坑。
9. **StikDebug 的配对/连接恢复指引**（f83299ce，2026-11-17，代码+测试）：只加了诊断文案与测试，
无 DDI/RSD 功能变化；另新增按 PID 选 JIT 进程（6299f39）与 Andarium 支持（63713ea2）。
idevice 另有一处配对证书有效期 bug 修复（327414d7：证书寿命算式多了 `*12*31`，约 372 倍，改为 9 年）。

### StikDebug / idevice / SideStore / jitterbugpair

- StikDebug：最新 Release 仍为 3.2.2（2026-11-08）；本轮提交均为小修（见专题②第 9 条），无地基链功能变化。
- idevice（jkcoxson）：本轮恢复活跃，HEAD c8fff6d7（2026-11-22，FFI adapter stream 所有权）；
  关键提交见专题②第 1、2 条及证书修复。
- SideStore：最新提交仍为 4f3d18d9（2026-11-06），本轮无变化。
- jitterbugpair：自 2022-09 后无提交，本轮无变化。

### 同类与邻近

- pymobiledevice3：活跃。2026-11-22 accessibilityaudit 解码 `AXAuditNode_v1` 层级节点
（CoreDevice AX 读屏路径的补强）；同日 crash stackshot/spindump 进程与线程列表。
- go-ios：继续折叠屏 HID 工作：读铰链角度并保持（#898，2026-11-20）、转屏方向（#895）；
  均围绕 iPhone Duo，与 testmanagerd 无关。
- WebDriverAgent：**已搬家**。appium/WebDriverAgent README（30aac069，2026-11-20）声明开发已迁入
appium/appium-ios monorepo（packages/webdriveragent），旧仓只留预编译下载。观察名单指针已更新。
- iphone-cli（HyunSeob）：一周内 0.1.7→0.1.10（2026-11-23）：`iph record` 录屏存 MP4（#11）、
`iph syslog` 读机日志（#9）、Duo 当前显示屏触摸（#12）。仍为宿主侧工具，不改其对照组定位。
- 新入场者（GitHub 搜索，2026-11-16 后创建，63 条命中里筛出 6 个）：
  - safwanadnan/iphoneuse（2026-11-18）：Mac 宿主侧，brew 一键装、WDA 助手 App，MCP 接入；
    宿主指挥版对照组，未深挖。
  - zerosettle/physical-iphone-use（2026-11-17）：纯技能文档（AXe/MCP），无新机制。
  - deemo0666/pallas-iphone-runner（2026-11-19）：XCTest Runner + Mac USB 安装器，Pallas Agent 的
    手机端组件，DSH 插件联动；宿主侧路线。
  - 0bull/iphone-mcp（2026-11-17）：托管真机（云端手机），与"自己手机独立跑"无关。
  - Zeptap/iphone-use（2026-11-19）：Agent skills 文档合集。
  - 其余多为 PWA/实验仓库。本轮无新的**手机独立版**入场者；未发现值得克隆深挖的新项目。

### X 通道（Weir，本轮 2 次搜索均成功返回）

- Weir 余额 4000/5000（2026-12-01 UTC 重置）；两次搜索："Poki iPhone agent"（5 条）与
"iPhone Duo OR iphone-cli OR testmanagerd"（5 条）。内容为 Poki 榜单提及与 iPhone Duo 零售闲聊，
无新增技术事实。

### 对 PLAN 的修订（本轮）

- §三/§六风险 #9：新增约束——iOS 27.2+ 上多条 RSD 隧道必须共享同一 host UUID，否则设备撤掉
  已通告的服务（idevice e5645743）。回环链实现时 UUID 须统一，不可每连接随机。
- §五闸 2：补充作者确认的重启恢复标准流程——先用 LocalDevVPN 启动一次自动化（见日志
  `[runner] running`），再切回日常 VPN（Poki iphone-guide.md，f294e495）。
- 观察项 #11（CoreDevice 备用"手"）：升级——Poki 在 iOS 27+ 已把 displayservice 作主驱机路，
  XCTest 只是 26 及以下回退；虚拟外接显示器后台路线已探明被 entitlement 挡住，暂封存。
  闸 3 的一票否决地位不变。
- 未推翻的旧结论：DDI 跟进速度仍是闸 1/闸 2 的现实卡点（27.3 上多发问题）；standalone 分支
  连续两周无提交，独立版仍停在 0.2.x/11-11 状态。


### 用户点名线索（2026-11-23）

- HyunSeob/iphone-cli（https://github.com/HyunSeob/iphone-cli）：Rust 写的工具，号称让 AI agent 通过无障碍树（accessibility tree）读取并操作真机 iPhone 上的任意 App，不用 XCUITest、不用 WebDriverAgent、不用 Xcode 签名。2026-11-23 在 Upstar iOS 周榜排第 15（七天 +78 星、总星 119）。
- 用户原话「15 你记下，对我后续研究有用」——列为正式调研线索，后续轮次需核：①它与本笔记此前「CoreDevice 备用手（iphone-cli 路线）」观察项是不是同一个东西；②无障碍树路线在 iOS 27 上的实际能力边界（读屏之外能不能点/输入、要不要配对/隧道、是否依赖开发者模式）；③与 PLAN 主线（testmanagerd 最小执行器）的关系——是备选「手」还是可借鉴的读屏层。

### Pack 合并设想（2026-11-23，用户定性：仅调研）

- 用户由 fish-pocket（DSH iOS 版，对接 iCTRL 操控手机）提出「操控手机的 App 与 Pack 合并」，随即定性：现在只是 iPhone-use 前期调研，不立项。合并计划草案在 `~/workspace/pack/PACK-PHONE-MERGE-PLAN-DRAFT.md`，封存待 12-09 收官复盘。
- 对本调研的增量事实：fish-pocket 的操控层是第三方 iCTRL（侧载+开发者模式+首次设置用电脑），其安全口径（敏感动作先问、双音量键急停、只本机监听）可列为「手」的现成参照件，与 testmanagerd 主线、iphone-cli 无障碍树路线并列比较。

### iCTRL 与 iphone-cli 深读（2026-11-23，用户令「先了解清楚」，纯阅读未动设备）

**iCTRL（OpenMinis，https://github.com/OpenMinis/iCTRL）——fish-pocket「操控手机」的真身**

- 本质：常驻不退的 XCUITest runner（WDA 同路、借其机制但自述未抄代码），在手机上开 HTTP JSON-RPC 2.0 服务（默认 8200 端口、默认只听 127.0.0.1），agent 经它点按/滑动/输入/读 UI 树/截图/启停 App/开 URL；另有 H.264 屏幕流与浏览器控制页。自带 `GET /skill` 操作手册与 `GET /schema` 方法表，agent 拿到地址可自学调用。
- 许可证：**Apache-2.0**（1.32.0 前为 AGPL-3.0，已换）。对 Pack 公开仓友好：可引用、可修改、可分发，与 fish-pocket 本体「公开改造版需作者授权」形成对照——合并若走 iCTRL，许可证不卡。
- 安全模型：配对必须在手机上点允许（通知长按菜单），X25519 换钥 + 每请求 HMAC-SHA256 封包、防重放与时钟偏移；远程访问（局域网）默认关、附近发现（AWDL）只能从手机本体开；钥匙 30 天无成功调用自动失效；config 可吊销单个客户端。与 Pack 批准纪律同源、可对接。
- 前提链（与用户现有地基逐项对位）：①签名：runner 的 IPA 内嵌 `.xctest` 测试包，必须由内向外签，**旧版 SideStore 用 ldid 签会漏签、装上即闪退，须最新版 SideStore**（用户 2026-11-11 经 iLoader 装的稳定版，版本待日后实机核对）；②DDI 挂载：XCUITest 依赖 testmanagerd，DDI 不挂 runner 起来就退；挂载三路——Xcode、StikDebug、iCTRL 伴侣 App；用户已有 StikDebug 且在 iOS 27 真机上配对挂载跑通（第 3 课），此链已实证；③开发者模式必须开（StikDebug 使用前提，用户侧应已开，待核）。
- **现实卡点（名额）**：免费账号同时最多 3 个侧载 App，SideStore 本身占 1。iCTRL 官方口径：SideStore + runner + （StikDebug 或 iCTRL 伴侣 App 二选一）正好 3 个。用户现名额 3/3 为 SideStore、StikDebug、LiveContainer——**要装 runner 必须腾一个**：LiveContainer 那个名额与 runner 不能简单互换（runner 是测试宿主 App，装进容器大概率跑不起来，待核）；可行腾法是日后把 StikDebug 的系统直装与容器内副本去重，此事只记不动，待收官复盘时定。
- iOS 27 兼容：官方只写 iOS 16+，未见 iOS 27 明确声明（仓库 2026-07 建、255 commits、持续发版至 2026-10 的 1.98.x）。其依赖链（个性化 DDI + RSD + testmanagerd）与 StikDebug 在用户 iOS 27 真机跑通的是同一条，机制上成立；iCTRL 本体在 iOS 27 的实测仍属未验。
- 其他限制：用私有 XCTest/LSApplicationWorkspace API，不可能上 App Store（与本线侧载路线不冲突）；`unlock` 只能亮屏不能输密码；屏幕流在任何通道上不加密；旧 runner 曾有测试录像堆积占存储的坑，新版已关自带录屏。
- fish-pocket 的接法：本体不含操控代码，它作为手机本机客户端连同机 iCTRL（127.0.0.1），「探索→操控手机」显示运行中即通。合并分层由此清楚：脑（成员/引擎）→ 客户端 → iCTRL（手），Pack 接入只需替换「脑」那一层。

**iphone-cli（HyunSeob，第 15 名）三问结论**

- 与此前笔记「CoreDevice 备用手（iphone-cli 路线）」是同一个东西，本次坐实。
- 它**不是手机本机的手**：主体是装在电脑（Mac/Windows）上的 Rust 命令行工具，手机上不装任何 App、不用签名；从电脑经 CoreDevice 开发者服务连手机——读屏走无障碍树服务，触摸/输入走 iOS 27 新增的屏幕共享服务（com.apple.coredevice.displayservice），故**只支持 iOS 27+**；前提仍是 USB 点信任配对 + 开发者模式 + DDI 挂载（其自检工具可代装 DDI）。自述为照 Poki 公开行为的重新实现（未用 Poki 代码），设备通信同用 idevice（Rust/MIT）库——与 iCTRL 的 DDI 挂载层同源。
- 验证面窄：作者只在一台 iPhone 15 Pro Max（iOS 27.0.1）上验过，仓库 2026-11-10 才建。对 Pack 线（Mac 在场）它是一条现成的「电脑驱动 iPhone」参照路；对 iPhone-use（手机独立版）不解决本机执行，只作参照、不作主线。
- 注：该仓库页面本次未通过平台安全检查，本轮只取架构事实，未执行其任何安装/运行步骤。

**对合并草案 Phase 0 的回填**：iCTRL 许可证（Apache-2.0，可用）✔；fish-pocket 许可证影响（本体不抄、只接 iCTRL）✔；操控层第一版选型证据倾向 iCTRL（现成、同地基、安全模型可对接），余下未验项：iCTRL 在 iOS 27 实测、runner 与 LiveContainer 名额腾挪、SideStore 版本是否够新。

### iCTRL 已拿下存档（2026-11-23，用户拍板）

- 用户原话「觉得有用就直接拿下，到时候 pack 出手机版就直接用这个」——操控层选型就此定案：**Pack 手机版的「手」= iCTRL**，合并草案岔路 2 关闭（iphone-cli 与自研 testmanagerd 退为参照，不再作候选）。
- 已存档至 `~/workspace/iphone-standalone-agent/vendor/iCTRL/`：官方 Release v1.98.16 两个 IPA（大小与 API 资产记录逐字节一致、结构核对无误）+ 同标签源码（Apache-2.0 回读确认）。仅存档，未安装、未动设备。

---

## 第三轮周巡（2026-11-30，基线 2026-11-23 → 本轮）

本轮专题线：③ 脑源池免费额度变动复核。下轮：④ 回环隧道提供者与 VPN 槽冲突实证 → 回到 ①。

### Poki（JosssphZhou/poki）

- main HEAD 1772435b（2026-11-29）；0.5.1 稳定版（2026-11-27）、0.5.2 稳定版（2026-11-29，Setup 0.2.10）。
- 0.5.1 值得记的：分步引导装机（#649，含已装代理检测与免费 LocalDevVPN）、免费号 "Keep Poki Opening"
  Apple Account 登录后 App 自行续签（#744）、Senses + Screen History（含**重启后 DDI 自动重挂**）、
  本机 Local Models（Apple Intelligence + MLX Qwen 3 1.7B / 3.5 2B，6GB+ 内存机型）、
  GPT-6.2 Sol / Astra 全面接入（PiSwift v1.6.0）。
- 0.5.2：#825 配对/续签断连时可用 Loopback Shortcut 重连回环；#826 Setup 引导建 Cloudflare relay
  并给 iPhone 扫码连接；#729 ChatGPT 实时语音音色选择；#782 应用内 ask_user 追问。
- standalone 分支：仍停在 2026-11-11（6e9c858），**连续三周无提交**。
- HANDOFF.md：最后改动仍为 2026-11-07，本轮无变化。
- 真机反馈 issue（本轮新开 35 条，挑地基链相关的）：
  - #852（2026-11-29）：iOS 18.7.3 真机 `developer_framework_unavailable`（缺 lib_TestingInterop.dylib）。
    根因：Xcode 26.3 的 DDI 里已删此库；Mac 上 Xcode 26.3 / devicectl 先挂了它的 DDI 后，
    Setup 见 dtservicehub / testmanagerd 已存在就跳过挂载 Poki 自身的 ddi-personalized（27B52，含该库），
    而 `loadDeveloperFrameworksLocked` 在真机上仍无条件要求 dlopen 该库（模拟器分支已有
    `#if TARGET_OS_SIMULATOR` 豁免）。重装 App 卸不掉已挂的 DDI，须重启手机再触发任务才挂回 Poki 的镜像。
    ——对专题①的补充：把关点 1 的 dlopen 检查本身有版本偏斜 bug；"DDI 已挂载"≠"挂的是对的 DDI"，
    Setup 的挂载检测是"服务存在即跳过"，不是内容校验。
  - #833（2026-11-28）：ChatGPT 登录通道长任务（15–90+ 分钟）频繁断连，报错被 PiLoop.swift 吞成通用
    "ChatGPT, the request failed."，且无瞬断重试（-1005 等）。——ChatGPT 登录实验通道的已知弱点：
    长任务不断线需要重试/重连层，不只是"登录回调通不通"。
  - #820（已关，2026-11-27）：回环按需自动恢复，对应 0.5.2 的 #825。
  - #736（2026-11-24）：中国地区 LocalDevVPN 已连接仍显示未连接（0.5.0）——回环状态检测在国内网络下有误报，专题④素材。
  - #785（2026-11-26）：Duo 内屏 Dianping 全屏截图 `target_display_unavailable`（延续 #572）。
  - #853（2026-11-29）：Poki Setup 0.2.10 Windows x64 主线程栈溢出。
  - #846：为机主发起的任务做自动解锁（Automatic Unlock）需求。

### 专题③：脑源池免费额度变动复核（2026-11-30）

证据强度：官方文档/定价页（经第三方复核转述）+ 第三方实读（AI Studio 限额页、阿里云开发者社区文章）；
未登录任何一家控制台实读余额，额度数字以"控制台实读为准"的口径不变。

- **智谱**：三视觉免费模型均仍在免费名单（第三方 2026-11-24 / 11-28 复核，对照官方定价页）：
  GLM-4.6V-Flash（128K 上下文）、GLM-4.1V-Thinking-Flash（64K）、GLM-4V-Flash（16K，输出上限 1K）。
  变化：GLM-4.5-Flash 已于 2026-01-30 退役（请求自动路由到 GLM-4.7-Flash）；GLM-Z1 系列退役；
  新旗舰 GLM-5.3-Flash **不免费**（限时五折，输入 0.4 / 输出 1.4 元每百万 tokens）——"Flash 后缀≠免费"。
  新用户另有 2000 万 Tokens 体验包（需实名认证，有效期官方未写明）。并发上限仍不公开，
  第三方快照称 4.6V-Flash 仅 1 并发。判定不变：**仍为首选**；model id 不写死（4.5 退役先例）。
- **百炼**：核心口径不变——新用户每模型约 100 万 Token、90 天有效、仅华北 2（北京）地域、
  快照与最新版额度独立计。新增实操坑（阿里云开发者社区 2026-11-24 文章）：**用 sk-sp 专属密钥调用
  不消耗免费额度，必须用通用密钥**；另有 Token Plan 订阅制上线（付费，与免费额无关；
  双十一新客价已于 11-30 截止）。判定不变：**仍为有条件**；入池前控制台实读，且须确认用通用密钥。
- **Gemini**：免费档仍在，但模型代号已换代。2026-10-21 / 11-11 第三方实读（AI Studio 限额页，
  Google 不再公开统一表）：当前免费 Flash 为 gemini-3.8-flash，5 RPM、20 RPD；
  Flash-Lite 为 gemini-3.5-flash-lite，15 RPM、500 RPD；按项目计（同项目多 Key 不叠加），
  每日午夜太平洋时间重置。旧代号 gemini-3.7-flash / gemini-3.5-flash 已于 2026-10-08 弃用
  （分别映射到 3.8 / 3.6）；2.5 系列仅限老用户。2026-04 的"1500 次/天"口径已过期，勿再引用。
  另：3.8 Flash 付费价 2027-01-01 起翻倍（输入 $0.75→$1.50 / 百万 tokens）。判定不变：
  **仍为有条件/需实测**；model id 须更新为 3.8-flash / 3.5-flash-lite。
- **GitHub Models**：**已确认退役**。GitHub 官方文档：2026-07-30 全面退役，playground、模型目录、
  推理 API、BYOK 全部不可用；微软建议迁往 Azure AI Foundry（付费）。本轮把"存疑，暂不纳入"改为
  **已退役，不再候选**。

### StikDebug / idevice / SideStore / jitterbugpair

- StikDebug：自 2026-11-22（63713ea2）后无新提交；Release 仍为 3.2.2。
- idevice：HEAD 仍为 c8fff6d7（2026-11-22），本轮无新提交。
- SideStore：仍为 4f3d18d9（2026-11-06），无变化。
- jitterbugpair：自 2022-09 后无提交。

### 同类与邻近

- pymobiledevice3：本轮只有 crash / stackshot 方向（a7821be5，2026-11-29：pycrashreport 2.10.0 线程列表、
  stackshot 单请求取符号名 f8c0ecb2），无 DDI / testmanagerd 变化。
- go-ios：自 2026-11-20 后无新提交。
- WebDriverAgent（appium/appium-ios monorepo）：活跃；#244（2026-11-28）修 Control Center 保留与
  Duo 显示属性/点按；另有测试重组 #258。仍为对照组。
- iphone-cli：本轮仅 README 加 Glama MCP 徽章（2026-11-24）；HEAD 仍为 8b43faea（0.1.10）。
- 新入场者（GitHub 搜索，2026-11-23 后创建）：
  - **heyallencao/xue（2026-11-29，MIT，0 星）**：手机独立版 agent，值得跟。README 自述：进程内桥
    （无障碍树 + OCR 合并）做观察与输入、PiSwift AgentSession、模型自带端点、凭证存钥匙串、
    截图上传默认关、无遥测；Mac / Xcode / USB 只做构建签名与设备准备，XueTunnel 扩展
    （需 Network Extensions 签名能力）用于设备准备；自述真机上已跑通"模型开 App、读屏、导航 UI 元素"
    与"打开设置读结果"流程；但"完整首次装机流程尚未在外部开发者设备上复现"。与 Poki 的区别：
    部署目标 iOS 18.0、Xcode 27.2 验证；未提 testmanagerd / DDI 细节。本轮未做源码级静态审计
    （见下），只按 README 定性为"待审的第二个独立版实现"，下轮视情况补审计。
  - yunyyy0912-gif/dshgo（2026-11-29）：跑在 iPhone 上的 DSH Go 客户端（文件/抓网页工具、任意
    OpenAI 兼容端点），TrollStore 路线只支持 iOS ≤17；是手机端编码 agent，不是 UI 自动化 agent，不入主线。
  - oxmumu3/dot-iphone-mcp（2026-11-28）：宿主侧 MCP 桥 + App Store companion 应用 DSH Dot
    （读日历/提醒/健康等官方接口、锁屏/灵动岛批准卡），不是 UI 自动化，不入主线。
  - edigeh/iphone-agent、risingjerry/iphone-agent-pool（2026-11-26）：均为 Mac 宿主侧。
  - Wakandag/ScreenAgent（2026-11-25）：ESP32 板载端侧 agent；OOBB1027/esp32-iphone-agent
    （2026-11-29）为同路线未签名 IPA 构建。硬件路线对照组。
  - samigiman/phone-use-skills：技能文档合集。
  - 本轮无其他手机独立版入场者；**未克隆任何新仓库**：一次执行风险检查未通过，本轮新入场者只做
    README 级只读定性，源码级静态审计顺延至下轮（由用户决定是否继续）。

### X 通道（Weir，本轮 2 次搜索均成功返回）

- 余额 2892/5000（2026-12-01 UTC 重置）；两次搜索各 5 条。"Poki iPhone agent"：Poki 热度上升
  （约 2.2k 星，11-29 多条推广帖；入选一份 "App of the Year 2026" 榜单，与 OpenMinis 并列）；
  无新增技术事实。"xue iphone agent OR iphone-cli OR testmanagerd"：命中 OpenCode iPhone App
  11-28 上架 App Store（Anomaly 出品，手机上看/管 coding agent，非 phone-use）、phone-harness
  v0.3.3 实测帖（宿主侧工具，OCR 一行 bug、遥测默认开）；无 xue / testmanagerd 新增技术事实。

### 对 PLAN 的修订（本轮）

- 第五节闸 3：补充 #852 教训——探针除分三段记录外，还须记录"当前挂载的是哪份 DDI / 各框架文件是否存在"，
  区分"DDI 未挂"与"挂错了 DDI"（Xcode 26.3 的 DDI 缺 lib_TestingInterop.dylib；Setup 的挂载检测是
  服务存在即跳过，不校验内容）。dlopen 检查本身可能因版本偏斜误报，探针须把该库列为"版本相关"而非无条件必需。
- 第五节闸 2：补充 Poki 0.5.1 已实现"重启后 DDI 自动重挂"（Senses）——重启恢复可由 App 内自动完成，
  是闸 2 的有利证据，仍须在我们自己的组合上实测。
- 第四节脑源池候选表：按专题③复核更新（见上；GitHub Models 改为已退役）。

---

## 第四轮周巡（2026-12-07，基线 2026-11-30 → 本轮）

本轮专题线：④ 回环隧道提供者与 VPN 槽冲突实证。下轮（2026-12-09 收官）：成熟版结论汇总，停用本每周任务。

### Poki（JosssphZhou/poki）

- main HEAD e76bb234（2026-12-01），基线后仅一笔提交：修 Windows Setup 栈溢出、备 Setup 0.2.11（#861，
  对应 issue #871/#853）。0.5.3 已开 pre-alpha（build 2937，与主线同 commit）；稳定版仍为 0.5.2，
  Setup 稳定版仍为 0.2.10。
- **standalone 分支尖端已变为 e76bb234（2026-12-01），与 main 同步**——结束了自 2026-11-11（6e9c858）
  以来连续四周的停滞。但 e76bb234 本身是 Windows Setup 修复，分支合入后未见独立版专属新提交；
  独立版仍停留在 0.2.x 形态，分支对齐不等于独立版有新进展。
- HANDOFF.md：最后改动仍为 2026-11-07，本轮无变化。
- 真机反馈 issue（本轮新开，挑地基链/护栏相关的）：
  - #894（2026-12-02）：**本机续签安装失败的新模式**。续签刷新本身成功（新 profile 到 2026-12-09），
    但 installd 在设 App Extension placeholder 时拒绝安装：widget 扩展 bundle ID
    `com.wongzeonsing.poki.widgets.…` 与要求的父前缀不匹配（IXErrorDomain Code=8，
    "Mismatched bundle IDs"），2026-12-02 当天同一错误出现 3 次；旧 App 继续可用，只有续签安装被挡。
    ——对 PLAN 闸 4 的增量：7 天续签的风险不只"续签本身成败"，profile 刷出来也可能装不回去。
  - #895（2026-12-02）：iPhone 13 Pro Max / iOS 27.2.1 上**双音量键急停失效**（只弹出音量指示，
    "Automation Running" 常驻、任务继续跑；报告版本 Poki 0.5.3）。——流程 C 的急停路径在 27.2.1
    上有回归，待作者复核。
  - #898（2026-12-03）：经 Tailscale 连不上用户自建 OpenAI 兼容端点（tailnet IP/MagicDNS）；报告未给
    URL、报错文本与 VPN 配置细节，尚无可复现信息。——与专题④相关：Tailscale 同样占 VPN 槽，
    其在场时回环 VPN 的状态未在该 issue 里说清。
  - #863（2026-11-30）：启动与本地连接检查慢——可达但不发字节的 TCP 监听在本地 macOS 试验里中位
    1.662 秒才报连通；另有主线程读设备鉴权能力、重复读 provisioning profile、包隧道多一次字节拷贝。
    提案：后台 TCP 可达即报、复用未变的设置与 provisioning 信息、鉴权读移出主线程。——回环检查
    延迟是已知性能问题，非连通性故障。
  - #917/#915（2026-12-06）：本机 decider 超时与"继续执行…"指令被误判为恢复历史任务，属对话路由层，
    不入地基链。
  - #736 补记（作者 2026-11-25 回复）：中国地区 LocalDevVPN"已连接仍显示未连接"的根因作者判定为
    网络问题——手机连不上 GitHub，DDI 下载失败、开发者服务 stays off；修复在 #629（Setup 回落到
    jsDelivr 镜像并按 digest 校验、超时而非挂起）。即该症状未必是 VPN 状态检测误报，可能是 DDI
    下载失败的表象。

### 专题④：回环隧道提供者与 VPN 槽冲突实证

证据强度：官方文档/作者自述（强）+ 多项目源码互证（强）+ 真机 issue（第三方实测）。

1. **提供者已收敛：回环隧道 = LocalDevVPN（App Store 免费应用，作者 jkcoxson / Stossy11）**。
   Poki 官方指南（docs/iphone-guide.md，当前 main）明文："A VPN app on the iPhone that routes
   `10.7.0.1` back to the iPhone. The free LocalDevVPN from the App Store works, and so do Karing
   and Shadowrocket set up through Poki's instructions." StikDebug README 同款口径：前置条件列
   "A loopback VPN such as LocalDevVPN"，步骤为"Launch LocalDevVPN and enable the VPN"，
   排障写明 "Heartbeat errors → Ensure that the VPN is on and that you are connected to Wi-Fi."
   AltLoad 的 LocalDevVPN.swift（代码）写清机制：LocalDevVPN 是回环 VPN，"routes 10.7.0.1 into
   a tunnel whose provider swaps each packet's source and destination addresses and writes it
   straight back"——发往 10.7.0.1 的连接以"像来自另一台机器"的样子到达本机服务，
   "which is what remotepairingd needs. No computer is involved."
2. **家谱**：LocalDevVPN 仓库（jkcoxson/LocalDevVPN）最新为 2026-11-29 的 v1.4.0（ea9a6f49），
   之前 2026-11-10 降最低 iOS 到 15.0。SideStore README 补上链条：SideStore 用 jkcoxson/em_proxy
   提供的"specially designed VPN"装机/续签，em_proxy "leverag[es] … LocalDevVPN … to create the
   VPN tunnel … to take advantage of Jitterbug's loopback method without requiring a paid developer
   account"；另有 jkcoxson/minimuxer（iOS 沙盒内 lockdown muxer，复刻 usbmuxd 去"发现"设备以对接
   LocalDevVPN）。em_proxy（2024-12-31 后无提交）与 minimuxer（2025-04 后无提交）均休眠，
   但仍是 SideStore 正在用的组件。**结论：Poki、StikDebug、iCTRL、Crate、AltLoad、Husk
   共用同一个回环提供者 LocalDevVPN；SideStore 经 em_proxy 走同一条隧道。**
3. **VPN 槽冲突是 iOS 单 VPN 在线的直接后果，官方已有换 VPN 的标准流程**。iOS 同一时间只能激活一个
   VPN 配置——日常代理 VPN（Clash Mi / Surge / Shadowrocket / Tailscale / Karing）与回环 VPN
   （LocalDevVPN）互斥，二者不可同开。Poki 官方指南"Start automation after a restart with Clash Mi"
   一节即为此写的标准流程：重启后若只开 Clash Mi 会卡在回环检查，先断 Clash Mi、连 LocalDevVPN、
   在 Poki 里开 Automation、等日志出现 `[runner] running`、保持 Automation 开着、再断 LocalDevVPN
   切回 Clash Mi、验算 37×19=703。另附诊断入口：Settings > Advanced > Diagnostics 对比各 VPN 下
   的 "Reflected RemotePairing" 结果。野外实证：#528（重启后只开 Clash Mi 卡回环检查，
   切 LocalDevVPN 即通）、#681（10.7.0.1 环回约 9 小时不应答后自行恢复）、#736（见上，症状或为
   DDI 下载失败）。**对 PLAN 的影响：风险 #9 的"提供者"一半已结案（LocalDevVPN，Karing/
   Shadowrocket 为替代）；"冲突"一半的运维约定已有官方流程——用 Agent 时须先换 VPN 启动自动化，
   再切回日常 VPN，不是"Agent 时关日常 VPN"一句带过，而是"LocalDevVPN 起 automation →
   切回日常 VPN"的两步顺序，DDI 挂上后日常 VPN 可继续用。**
4. **自带隧道仍卡免费签名**：xue 的 XueTunnel 是自带 PacketTunnelProvider（见下节审计），
   entitlement 为 `com.apple.developer.networking.networkextension`（packet-tunnel-provider），
   与 Poki/StikDebug 依赖外部 LocalDevVPN 的选择形成对照——自带隧道要 Network Extensions 签名能力，
   免费团队签不出（与 research-notes 基线结论一致），所以"借外部 App 的隧道"是免费号路线的
   结构性选择，不是临时凑合。

### xue 源码级静态审计（heyallencao/xue，2026-11-29 创建，MIT）

- 审计副本：~/workspace/xue-audit/（HEAD 17ce3be，2026-11-29，仓库自创建后无新提交；本轮只做
  只读文本阅读，未运行其安装器、未安装、未动设备）。
- **定位**：第二个手机独立版 agent 实现（与 Poki 并列）。README 自述：真机上已跑通"模型开 App、
  读屏、导航 UI 元素"与"打开设置读结果"流程；"完整首次装机流程尚未在外部开发者设备上复现"。
  部署目标 iOS 18.0，Xcode 27.2 / iOS 27.2 模拟器验证过编译；PiSwift 作 agent 运行时
  （pin f8696524），Mac 侧 USB 工具走 idevice（native/bridge-rs/Cargo.toml pin
  rev 89702099，features 含 xctest / tunnel_tcp_stack / rsd / cryptexd / tss / pair）。
- **自带回环隧道（与 Poki 路线不同）**：iOSApp/XueTunnel/PacketTunnelProvider.swift 自写
  NEPacketTunnelProvider——只反射 10.7.0.1/32 的 IPv4 TCP 包（源/目的地址互换写回），
  不匹配的包直接丢弃、不转发；隧道停则反射全停，不开任何端口。LoopbackTunnelManager
  控制启停，注释明言"它永远不会自己顶掉另一个 VPN"（startVPNTunnel 前先读已存配置）。
  但 XueTunnel.entitlements 与主 App 均带 packet-tunnel-provider  entitlement——免费号签不出的
  老问题（见专题④第 4 条）。
- **会话机制与 Poki 独立趋同（专题①的第二份代码证据）**：
  iOSApp/XueApp/BridgeDeviceSession.m 与 BridgeSession.m 的建会话序列与 Poki 的 RecoveredNative.m
  逐项相同——`sharedSessionPromiseAndImplicitlyInitiateSession:` → 失败则显式
  `connectionForInitiatingSharedSession` + `sessionWithConnection:completion:` → 把
  `+sharedSession` swizzle 到自有会话 → `registerInvalidationHandler:` → 
  `enableAutomationModeWithError:`。BridgeSession.m 注释原文："Sequence:
  connectionForInitiatingSharedSession → sessionWithConnection: →
  registerInvalidationHandler: → enableAutomationModeWithError:." 且同样处理
  enableAutomationMode 同步不返回时改走 `_XCT_enableAutomationModeWithReply:` 异步分支。
  另有 "testmanagerd wedge" 概念（DeviceInFlightGuard.swift 注释）："a stale session wedges
  testmanagerd"——陈旧会话会楔住 testmanagerd、阻塞下一次 UI 测试运行的 automation，
  故用租约串行化保证 worker 永不重叠。**结论：两份独立实现收敛到同一建会话序列与同一三层
  把关点（框架可加载 / 锁屏密码确认 / 会话有效性），PLAN 附二 A2 的收敛结论得到第二份代码佐证；
  "IDE 侧声明授权进程"在任一实现里都不存在。**
- **与 Poki 的一处不同做法**：xue 在构建期把 XCTest 框架嵌进 App 包（Xcode 构建阶段
  "Embed XCTest frameworks (bridge probe)"，从 SDK 拷 XCTestCore / XCTestSupport /
  XCTAutomationSupport / Testing / XCUIAutomation / XCTest + lib_TestingInterop.dylib，
  重新签名；BridgeProbe.swift 先 dlopen 包内嵌的框架，再试本机 /System/Developer 路径）。
  探针文件自限："It does NOT establish a session and must never be presented as
  device-automation capability." 该做法是否绕过 #852 类"DDI 挂错/缺库"问题、以及把 SDK 框架
  打进包里的合规与体积代价，均未验证，只记为"待第 0 期探针分支对照的另一实现"。
- 判定更新：xue 从"待审的第二个独立版实现"升级为**已静态审计、无运行实证**——代码层面的
  会话机制与隧道设计均可查，作者自述的真机流程仍只有作者自述，无外部复现。

### 专题①交叉注记（idevice #141，供收官复用）

- idevice 2026-12-01 合入 #141（a93e5d6e）："fix(xctest): open the dtxproxy IDE channel on
  iOS 11-16"——iOS 11–16 上 runner 启动后收不到 test plan，因 testmanagerd 拒绝 IDE 通道；
  改用 `dtxproxy:XCTestManager_IDEInterface:XCTestManager_DaemonConnectionInterface`（与
  go-ios、pymobiledevice3 一致），在 iOS 15.4.1 与 16.5 的 Wi-Fi 真机上验证通过。
  含义：**"IDE 通道"作为协议元素在经典 XCTest 流程里真实存在**（IDE 侧经 DTX proxy 连
  testmanagerd）；但 Poki 与 xue 的进程内路径在 iOS 27 上都不走它——A2 收敛结论（进程内路径
  无 IDE 侧声明步骤）不受影响，只补一笔：经典 runner 流程与进程内流程的会话建立路径不同，
  不要把 #141 的修复读成进程内路径也需要 IDE 通道。

### StikDebug / idevice / SideStore / jitterbugpair

- StikDebug：本轮仅一笔 README 改动（ae9cf8cc，2026-12-06）；Release 仍为 3.2.2，无地基链功能变化。
- idevice（jkcoxson）：本轮两笔——49e95846（2026-12-02，换 curve25519-dalek 5，
  RUSTSEC-2026-0620 安全修复）与 a93e5d6e（2026-12-01，见专题①交叉注记）。
- SideStore：**恢复活跃**。24360495（2026-12-05，修 iloader 配对文件问题，#1799：启动时
  `PairingFileManager.shared.migratePairingFilesIfNeeded()` 迁移经 iloader 放入的配对文件
  ALTPairingFile.mobiledevicepairing，删旧 PairingFile_RemoteRP/Lockdown.plist 后可正常刷新使用）
  与 61338251（2026-12-06，submodule 指向修复，#1810）。配对文件链路的稳固化，与 PLAN
  流程 A 第 2 步相关。
- jitterbugpair（osy/Jitterbug）：自 2022-09 后无提交。

### 同类与邻近

- pymobiledevice3：活跃但本轮只有 crash / 文档方向（65d0d823，2026-12-06：pycrashreport 2.11.0；
  2026-12-03 core_device 触摸坐标帮助按当前方向命名），无 DDI / testmanagerd 变化。
- go-ios：自 2026-11-20 后无新提交。
- WebDriverAgent（appium/appium-ios）：活跃；#262（2026-12-02，GET /wda/screen 的 stale
  status bar lookup 重试）、#254（2026-11-30，W3C key actions 支持修饰键与特殊键）。仍为对照组。
- iphone-cli：自 2026-11-24 后无新提交。
- 新入场者（GitHub 搜索，2026-11-30 后创建，关键词 iphone agent / testmanagerd）：
  - **minpeter/agent-iphone（2026-12-04，149 星）**：Linux 原生 CLI + MCP，USB 或无 root Wi-Fi
    CoreDevice RSD 隧道 + ScreenCaptureService + CoreDevice HID 触摸/键盘，本地 ONNX 的
    Set-of-Mark UI 感知。**宿主侧（Linux），且明确"Currently in private dogfooding … Source
    release & PyPI package dropping soon"——只有 README/文档，尚无源码可审**，列为待源码发布的
    宿主侧对照组，不入主线。
  - **sbekti/iphonectl（2026-12-06，0 星）**：Mac 宿主侧 MCP，iOS 27+，USB/Wi-Fi，手机上不装东西，
    走 iOS 私有开发者服务；自述"an iOS update can break it"。宿主侧对照组。
  - draplater/cubietruck-iphone-agent（2026-12-04）：有线 AirPlay + USB HID 的硬件路线对照组。
  - 其余多为服务器侧个人助理/技能文档（VilovietaSEO/iphone-ai-agent、TheSolyboy/gary 等），
    与"手机独立跑"无关。本轮**无新的手机独立版入场者**；testmanagerd 关键词本周 0 个新仓。

### X 通道（Weir，本轮未读到）

- 本次未读到 X：Weir 搜索 "Poki iPhone agent" 返回 429（免费容量限流，free_capacity，
  Retry-After 305 秒）；余额 3657/5000（2027-01-01 UTC 重置）。按章程上限 2 次搜索计，本轮
  只做了 1 次尝试即遇限流，未做第二次（同窗口下限流与查询无关）。无新增 X 技术事实。

### 对 PLAN 的修订（本轮）

- §三组件 3（回环隧道）与 §六风险 #9：提供者已结案——LocalDevVPN（App Store 免费应用，
  jkcoxson），Karing / Shadowrocket 为替代；冲突的运维约定细化为官方两步流程
  （LocalDevVPN 起 automation → 切回日常 VPN），见 PLAN 正文。
- 附二分歧 A2：补第二份独立代码证据（xue BridgeDeviceSession.m / BridgeSession.m 与 Poki
  逐项相同的建会话序列），收敛结论不变、证据等级上升。
- 未推翻的旧结论：standalone 分支对齐 main 不等于独立版有新进展（合入的唯一提交是 Windows
  Setup 修复）；DDI 跟进仍是卡点（#736 的 DDI 下载失败、#894 的续签安装失败均为新证据）；
  免费号 7 天续签的运营风险再添一例（#894）。
