# AGENTS.md · zcode-task-scheduler

> Agent 进仓先读本文：项目定位、目录结构、形态不变量、门禁与红线。人向的安装与使用说明在 README.md。

## 文档导航

- 当前状态与手册：[docs/wiki/index.md](docs/wiki/index.md)
- 需求与迭代跟踪：[docs/issues/AGENTS.md](docs/issues/AGENTS.md)
- 版本变更记录：[CHANGELOG.md](CHANGELOG.md)

## 项目定位

ZCode 任务调度插件。给**已有会话**或**新建会话**预定任务，到点由**桌面端调度器**把消息投进目标会话执行（日夜皆可）。

- 插件形态：一个 ZCode 插件（`ui.surfaces` 侧栏面板 + MCP server + skill + 斜杠命令）。
- 执行引擎：**桌面端自带**的调度器（`packages/desktop/src/scheduler`）。本插件只写数据，不跑进程。
- 远程：`git@github.com:dreamariner/zcode-task-scheduler.git`，branch `main`。
- 挂载点：根仓 `dreamariner/zcode-task-scheduler/`（submodule）。

## 形态速记

```
面板（MCP App，插件沙箱 webview，会话侧栏 tab）
   │  App.callServerTool → 宿主 → stdio JSON-RPC
   ▼
MCP server（stdio；插件的薄控制面）
   │  读写 ~/.zcode/v2/tasks-index.sqlite 的 automations / automation_runs
   ▼
桌面端调度器（宿主自带，20 秒轮询）认领 → host 在桌面端会话运行时里投递 prompt
```

六条不可省的不变量：

1. **插件不自己执行**。执行发生在桌面端的会话运行时里，所以模型选择、上下文、鉴权都走桌面端当前状态，订阅账号模型（Start Plan 等）才能用。插件一旦自己拉 CLI 进程，就得自己解决凭据与鉴权，那条路走不通（见「踩过的坑」最后一条）。
2. **只写带 `zts_` 前缀的行**。桌面端的 automations 表是用户自己的定时任务也在用的，插件不能碰别人的行。
3. **写入形状必须与官方一致**。`model_selection` 用字面量 `"null"` 表示「跟随工作区首选」（SQL NULL 是缺配置，桌面端直接报「模型选择不可用」）；显式模型必须带 `options.reasoningLevel`。
4. **「跟随目标会话模型」不是写 `"null"`**。桌面端对已有会话派发时一定会把 `model_selection` 解析出的值写进会话（`resumeTask` + `setAutomationSessionConfig` → CLI 的 `switchModelConfig`），`"null"` 会被解析成 Host 首选模型，从而把会话模型切走。插件的做法见「跟随目标会话模型」一节。
5. **间隔型排期不能只靠 cron**。cron 只能表达每天固定钟点，表达不了「从锚点连续滚动、跨天不归零」，也表达不了 5-5-5-5-4。等间隔写官方 `schedule_rule`（`unit: hourly` + `interval` + `anchorAt`），不等间隔靠闸门每轮维护单体 cron。详见「间隔型排期」一节。
6. **节流由插件侧管**。桌面端调度器没有并发闸（一次认领所有到期任务全派发），所以插件用 `src/gate/` 的闸门控制「任务何时处于到期状态」：桌面端只认领 `next_run_at` 已到的任务，闸门批准谁，谁才允许到期。

## 目录结构

```
zcode-task-scheduler/
├── .zcode-plugin/plugin.json     # 插件清单：skills / commands / mcpServers / ui.surfaces
├── src/
│   ├── automation/                # 桌面端 automations 表读写（唯一执行面）
│   │   ├── store.ts               # 建任务、编辑（内容/目标/模型/排期）、停用、立即执行、读运行记录
│   │   └── migrate.ts             # 旧版 state.db 一次性迁移
│   ├── gate/                      # 投递节流闸（并发上限 + 同会话顺序）
│   │   ├── gate.ts                # 判定逻辑（纯函数，可单测）
│   │   ├── runner.ts              # 常驻闸门进程（两次 fork 脱离会话树）
│   │   ├── spawn.ts               # 从 MCP server 拉起闸门
│   │   └── anchors.ts             # 一次性任务的执行时刻锚点
│   ├── server/                    # MCP server 入口与工具
│   ├── shared/                    # 路径等少量共用
│   └── ui/                        # 侧栏面板（React + 官方 App 桥）
├── skills/zcode-task-scheduler/  # 教模型用这套工具
├── commands/                      # /schedule-plan、/schedule-here、/schedule-status
├── scripts/                       # build / stage
├── tests/                         # vitest
└── stage/                         # 可安装产物（构建生成，不入库）
```

## 常用命令

```sh
pnpm install          # 装依赖
pnpm build            # 构建 + 产出 stage/ 可安装目录
pnpm typecheck        # 类型检查
pnpm test             # 单测
node scripts/stage.mjs                                          # 只重做 stage/ 产物
```

装到 ZCode（CLI 与桌面端用同一份配置）：

```sh
CLI="/Applications/ZCode.app/Contents/Resources/glm/zcode.cjs"
node "$CLI" plugins marketplace add "$PWD/stage" --scope user
node "$CLI" plugins marketplace update zcode-task-scheduler-local   # 改了源码后刷新快照
node "$CLI" plugins install zcode-task-scheduler@zcode-task-scheduler-local --scope user
```

## 红线

- 构建产物不入库（`dist/`、`stage/` 已在 `.gitignore`）。
- 仓库里不出现密钥、token、本机绝对路径、用户会话内容。
- 行文不用破折号「——」。
- 公开仓对外不提及内部项目名。
- 改动 `src/automation/` 时先对照官方源码：`zai-org/ZCode`（本机检出路径见 README）。

## 跟随目标会话模型（2026-12-10 改）

面板选项 `followSessionModel` 的验收标准是「任务执行前后目标会话的模型不变」。官方 schema 表达不了这件事，所以插件自己实现：

- **标记**：`${ZCODE_PLUGIN_DATA}/follow-jobs.json`，`automationId → 标记时间`。桌面端不认识这个字段，绝不能写进 automations 表。
- **校准**：投递前把 `model_selection` 写成目标会话此刻的模型与思考档位。会话值读 `~/.zcode/cli/db/db.sqlite` 的 `session_entry` 表，`type = 'runtime/model_selection'` 按 `time_updated` 取最新一条（CLI 每次切模型追加一行，最后一行即生效值）。
- **为什么这样等于不改会话**：桌面端派发一定要写会话，但 CLI 的 `switchModelConfig` 对「provider、模型、思考档位三者都相同」的请求返回 `config.unchanged` noop，不改会话、不产生模型切换横幅。
- **校准时机**：闸门每轮（`calibrateAllFollowModels`）+ 放行前（`runGatePass` 的 `calibrate` 钩子）+ 立即执行入队前（`run_now`）。都必须抢在 `next_run_at` 放开之前，否则桌面端 20 秒轮询可能先认领旧值。
- **边界**：只对已有会话有效（新建会话型任务没有「当前模型」可跟）；读不到会话模型时退回字面量 `"null"`（工作区首选）并记日志；显式指定模型会解除标记。
- **旧数据补登记**：旧面板把「跟随」写成了字面量 `"null"`，`store.backfillFollowMarkers()` 在 server 启动时把「有目标会话且 model_selection 正好是 "null"」的行补进标记表。不补的话它们会被当成工作区首选继续切会话。
- **不要**把跟随实现成「保存时固化会话模型」：会话后来换了模型就跟不上，用户的实际诉求是「别动会话」。

## 间隔型排期（2026-12-10 加，2026-12-14 修锚点）

两种模式，都是「从**登记当天的零点**起连续滚动、跨天不归零」，不是每天重新对齐钟点：

**锚点约定**：默认锚点固定为登记当天的本地零点，不是登记那一刻。2026-12-14 实测事故：07:48 保存的 5-5-5-5-4 任务，锚点记成 07:48，落点变成 12:01、17:01、22:01，与面板说明的「00:00、05:00、10:00」不符，用户按说明算下次是 10 点、系统排了 12 点。默认锚点由 `startOfLocalDay` 给出；调用方显式传 `anchorAt` 时按显式值，并在模式表里标 `anchorExplicit: true`；旧记录（无此标记）读表时按当天零点就地归一。

- **每隔 N 小时**（`everyHours`）：00、05、10、15、20、次日 01。写官方 `schedule_rule`：

  ```json
  { "unit": "hourly", "interval": 5, "hour": 0, "minute": 0, "anchorAt": 1796... }
  ```

  桌面端 `computeAutomationNextRunAt` 优先读 `schedule_rule`，其 `hourly` 分支正是「锚点小时 + 等间隔推进」，与我们的语义一致，所以闸门缺席时桌面端也算得对。

- **自定义间隔**（`intervals: [5,5,5,5,4]`）：依次推进。按能否写成「每天多点 cron」分两档：

  - `buildDailyCronForSteps` 能出 cron 时（一圈小时数整除 24 且每段整小时），**直接写多点 cron**，例如 5-5-5-5-4 从 00:00 起是 `0 0,5,10,15,20 * * *`。这类任务**完全不依赖闸门**，桌面端自己按 cron 推进。闸门每轮仍会核对一次 cron（`store.setCronExpr`），因为改锚点或段长后库里可能留着上一次的钟点表。
  - 出不来的（和不是 24 的倍数会跨天漂移，如 5-5-5-5-5=25 小时一圈；或含小数小时），`schedule_rule` 留空，闸门每轮用 `store.pointCronAt` 写单体 cron `分 时 日 月 *`。**这类必须闸门在跑**；闸门缺席时桌面端会把它算到「明年同日」，任务停摆到闸门回来才自愈。
  - `intervalNeedsGate` 判定一档是否依赖闸门，`gate_status` 工具与面板横幅据此提示。

- **面板直接算落点**：`previewIntervalPoints`（`src/shared/interval-math.ts`，纯函数，面板与闸门共用）在表单里给出前几个落点，任务清单里也把落点并进排期描述。别再让用户靠文字说明自己推。

- **单体 cron 一年一次**：`分 时 日 月 *` 日月固定，croner 只返回严格晚于现在的时刻，所以过期后下一次是「明年同月同日」，不是「明天」。写单体 cron 的方案绝不能当成「每天一次」的近似。

实现要点：

- 模式表 `${ZCODE_PLUGIN_DATA}/interval-schedules.json`（`src/automation/interval.ts`）。`cron_expr` 对等间隔只是占位值（`分 * * * *`），因为官方 schema 要求非空。
- 下一跳算法 `computeIntervalNextRunAt` 是纯函数，单测覆盖了滚动、跨天、漂移、小数小时、分钟对齐。
- 闸门 `intendedAtOf` 优先用模式表；`pruneIntervalSchedules` 在每轮清理已删任务的模式。
- 改成每天/每周/一次性时必须清掉模式与 `schedule_rule`（`store.update` 里按 `patch.schedule` 同步）。

## 踩过的坑（宿主行为，改代码前先看这里）

- **插件 MCP server 只在会话创建时并进运行时配置**。先开会话、后装插件（或重装插件），那个会话里就没有本插件的 MCP server，面板直接报 `MCP App connection is unavailable`。宿主不会自动刷新已开会话的 MCP 配置，只能重建会话运行时：在会话输入框敲 `/reload`，或从侧栏关掉该会话再重新打开。
- **`/reload` 会换掉 App 实例凭据，旧面板不会自愈**（2026-12-13 实测事故）。宿主的 panel host 按 `instance.token` 授权，`/reload` 重建运行时后旧 webview 手里的 token 已失效，调用被拒，面板显示「MCP App instance is no longer authorized」。面板内部重新 `connect()` 只重发一次 `ui/initialize`，宿主那侧的挂载控制器已经 suspend（`onInstanceClosed` → `MCP App connection is no longer available`），拿不到新 token；`App.close()` 也只是移除 message 监听、把 `_transport` 置空。**结论：不要试图在面板内自动重连，唯一可靠做法是关掉面板标签页再重新打开（或重开会话）。** 提示文案里不要写任何面板内部修复动作。
- **连接失效与版本错配必须分开报**（2026-12-13 修）。原来面板先并发调四个工具，任一失败都报「版本不一致」，处方是 `/reload`；而真正的连接失效时敲 `/reload` 只会让旧面板拿到过期 token，越修越糟。现在先单独 `ping`，由 `diagnosePing`（`src/shared/panel-diag.ts`）判定：ping 失败 → 连接失效（凭据类错误另给「关掉标签页重开」的处方）；ping 成功才比对 `buildId` 报版本错配。
- **不要从 i18n key 猜界面文案**（2026-12-13 教训，连错三次）。查宿主界面的可点控件名，要看渲染用的 display 模板（例如官方 `/reload` 的模板是 `` `/${e.value}` ``，`keywords` 里有 `reload/restart/重启`），而不是 `i18n` 里的 key 或描述串。写文档里的操作路径前先确认它在界面上真实存在。
- **重装后面板与 server 可能错版本，且错得毫无声息**（2026-11-12 实测事故）：面板 HTML 是渲染时从磁盘现读的，重装后立刻显示新版；server 却是会话创建时加载进内存的旧版。用户在新编辑框里改模型，旧 `update_job` 的 zod schema 把新参数静默剥掉，排期写进了、模型原样，界面还不报错。对策：构建时给面板与 server 各注入一个 BUILD_ID，server 暴露 `ping` 工具，面板每次刷新比对，不一致就显横幅并禁掉写操作。
- **宿主回收会话级 MCP server 时按 PPID 树杀整棵子树**（SIGINT → SIGTERM → SIGKILL，见官方 `apps/zcode-cli/packages/adapters/src/mcp/process-tree.ts`）。
- **第三方插件声明的 `isolation` 会被忽略**（官方源才认），插件 MCP server 一律会话级。
- **面板只能开在会话侧栏**，`availability` 只接受 `session`；页面没有任何会话 API。
- **桌面端 automations 表的写入契约很挑**：`model_selection` 必须是字符串 `'null'`（跟随工作区首选）或完整 JSON（显式模型，且带 `options.reasoningLevel`），SQL NULL 会被判为「缺配置」直接拒绝派发；`cron_expr` 是五段式（分 时 日 月 周），一次性任务用 `recurring=0, max_runs=1`。
- **账号型模型不要在插件侧解决鉴权**。账号供应商（`account:` 前缀）的权益事实由桌面端运行时注入，请求期鉴权材料由桌面端解析后应答，worker 侧拿不到；桌面端 3.18 还把凭据升级成 `enc:v2:os:` 第二版加密，密钥只存系统钥匙串，插件无权访问。因此正确做法就是把执行交回桌面端：写一行 automations，让它在自己的运行时里投递。**不要试图在插件里复刻桌面端的凭据体系。**
- **「在投」不能用 `automations.running` 判断**。桌面端在投递瞬间（`markDispatched`）就把 `running` 置 0，它只覆盖派发动作本身，不代表任务还在跑。真正的在投信号是 `automation_runs.outcome` 仍为 `'running'` 的行（回合终态时桌面端才回写终态）。
- **放行时把 next_run_at 写成 now 会导致同一周期投两次**（2026-12-09 实测，2026-12-10 修）。桌面端用被认领行的 `next_run_at` 当本次 run 的 id（`${automationId}:${scheduledAt}`）。闸门若写 now 放行，会产生「闸门这次（now）」与「桌面端按 cron 重算（真实钟点）」两个不同 id 的 run，前一条永远卡在 `running` 占着并发槽。放行必须写回任务真实的意图执行时刻（`runGatePass` 里 `intendedAt`）。
- **幽灵 run 会永久占槽**：桌面端漏回写终态时 `outcome` 停在 `running`。`inFlightTasks` 对超过 `IN_FLIGHT_STALE_MS`（6 小时）没更新的行不再算在投。
- **闸门重启会漏掉「刚到期」的那一次**（2026-12-12 修）：`intendedAtOf` 只算严格晚于 now 的下一跳，所以闸门在 00:30:05 启动时会把 00:30:00 那次算成「次日 00:30」直接 restore，当天静默丢失。现在按 `OVERDUE_RELEASE_GRACE_MS`（5 分钟，与桌面端 skipped 宽限同值）把已过期的 `next_run_at` 当成待补的一次放行。判据还要求 `next_run_at > lastRunAt`，避免把闸门自己写的 hold 值误判成逾期。
- **pidfile 不能代表闸门在轮询**：进程可能卡死，pid 也可能被复用。闸门每轮写 `gate-heartbeat.json`，`gateHeartbeatFresh` 以 60 秒为阈值判断；面板只信心跳。
- **pidfile 锁必须校验进程身份，释放必须认主人**（2026-12-13 修）。原实现只判「pid 活着」，于是进程号复用时误判「已有闸门在跑」、旧实例退出后残留文件让新实例永远抢不到锁、`releaseGateLock` 无条件删除还会让非主人退出时删掉主人的锁。现在 `acquireGateLock` 要求 pid 活着**且** `ps -p <pid> -o command=` 里带 `gate.mjs`（查不到命令行时保守判为闸门，避免误删活锁），三类残留（pid 已死 / pid 活着但不是闸门 / 文件内容不是合法 pid）一律清掉重抢；`releaseGateLock` 只删内容等于自己 pid 的锁。
- **一次性任务的 cron 推不出年份**。插件登记一次性任务时必须把确切时刻记进锚点表（`${ZCODE_PLUGIN_DATA}/gate-anchors.json`），否则闸门按 cron 推算会推到明年，任务永远等不到期。
