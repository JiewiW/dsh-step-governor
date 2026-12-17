# 更新日志

本文件记录 dsh-step-governor 的所有重要变更。

## [0.3.4] - 2026-12-17

### 文档

- 全文把旧名 `billion-context` 统一为 `dsh-proactive-compaction`：该插件已更名，旧名会把读者引向原作者仓库。仅注释/文档/测试断言改动，无行为变化。

## [0.3.3] - 2026-12-17

### 修复

- **「止损链路未运行」误报（短回合 / 模型请求失败场景）**：0.3.1 打通了心跳的
  `session/event` 通道，但启动检测仍然「宽限期一到 + 有任何 step 事件」就判定
  watcher 不存在。而 derive-watcher 的心跳承诺是**每 5 个事件或每 60s** 一次
  （`HEARTBEAT_EVENT_BURST=5` / `HEARTBEAT_IDLE_MS=60s`），所以一个只有
  `turn/start` + 一条 `assistant/message` 的短回合（典型：模型请求被反代拒绝、
  重试 5 次后 0 token）本来就不到 beat 条件，却会被判死。
  - 启动检测新增 `WATCHDOG_STARTUP_MIN_EVENTS = 5` 门槛：事件量不足 watcher 的
    心跳阈值时不下结论；同时把「会话已推进 N 个事件」写进告警载荷与文案，
    便于事后分辨是真没心跳还是压根没活动。
  - 静默检测（曾有心跳后中断）逻辑不变，真正的 watcher 崩溃仍会告警。

### 验证

- 本机 DSH 0.3.0-rc.3 + `DSH_GOVERNOR_WATCHDOG_GRACE_MS=0` 对照实验：
  - 基线 0.3.2 代码：同一失败回合后 `/plugins/step-governor/watchdog` 返回
    `{"kind":"watchdog-watcher-absent","message":"插件加载 30s 仍无任何心跳…"}`，日志 1 条告警；
  - 本版本：同一回合 `alert:null`，日志 0 条告警。

## [0.3.2] - 2026-12-12

### 修复

- **软停注入帧对齐 dsh-proactive-compaction `source.form` 规范**：`SOFT_STOP_SOURCE` 原先
  未声明 `form`，会被压缩引擎按 `protected` 处理，每 turn 的收尾指令都成为不可压
  屏障并切碎可压段。现显式声明 `form: "all"`：软停指令是一次性催办，模型若无视
  会在后续步继续受 G1/G2 约束，压掉旧指令零信息损失。
- `test/payloads.test.mjs` 的 G1-A 软停用例新增 `source.form === "all"` 断言。

## [0.3.1] - 2026-11-26

### 修复

- **看门狗心跳双通道兼容**：修复「止损链路未运行」误报。derive-watcher 的心跳经 `session.append` 落盘、由 `session/event` 广播，而看门狗此前只订阅顶层 `ctx.on("semantic-watcher/heartbeat")`，两条通道不通，导致 watcher 实际正常运行却一条心跳都收不到，启动检测误判为 watcher 未运行。
  - 抽出心跳复位统一入口 `noteWatchdogHeartbeat()`，顶层事件与 `session/event` 落盘心跳两条通道都汇聚到它。
  - 在 `ctx.on("session/event")` 中识别 `event.type === "semantic-watcher/heartbeat"`，命中即复位看门狗并清除 GUI 告警（心跳不作为治理判据输入，不喂 `noteEvent`）。
  - 新增回归测试「看门狗双通道：derive-watcher 经 session/event 落盘的心跳也能复位告警」。

## [0.3.0] - 2026-11-22

### 新增

- **止损链路健康告警（GUI 渠道）**：会话头部新增告警徽标，当 derive-watcher 心跳异常时显示，心跳恢复后自动消失。无告警时不渲染任何 DOM。
  - 新增只读路由 `GET /plugins/step-governor/watchdog`，返回当前告警、上次心跳时间与启动信息。
  - **启动检测**：插件加载后 120 秒内仍无任何心跳，且会话有活动时，判定 watcher 未运行并告警。补齐了原先「从未有过心跳就永不告警」的盲区——而这恰恰是最危险的失效形态（止损链路完全不在）。
  - 宽限期可用环境变量 `DSH_GOVERNOR_WATCHDOG_GRACE_MS` 覆盖。
- `traceThresholds()` 修复既有 bug：引用不存在的 `CONFIG.maxStepsPerTurn`，改为 `CONFIG.g1cMaxStepsPerTurn`。

### 移除

- **soft-cut 预算抑制升级**（原设计 §10.2 第 4 条）：删除对 `agent/soft-cut-suppressed` 事件的订阅、`SOFTCUT_HIGH_CONFIDENCE` 常量、`lastEscalatedTurn` 状态字段及对应测试。
  - 移除原因：内核 `p5-softcut-unlimited` 补丁已取消三类软切预算上限（`decideSoftCutBudget` 恒返回 `"take"`），「抑制」这一前提不复存在，订阅成为死代码。
- 待接线依赖从 3 项减至 1 项：
  - 移除 `5/softcut-suppressed-payload`（同上，前提已消失）。
  - 移除 `7/heartbeat-event-name`（事件名已由 `derive-watcher/lib/events.js` 证实一致，不再是未决项）。
  - 保留 `7/watchdog-outbound`（出站告警服务 API 仍未发布）。

### 变更

- **通知渠道收敛为仅 `GUI`**：`notifyChannels` 的可选项从 `GUI`/`board`/`webhook`/`IM` 收敛为只有 `GUI`，因为其余三个渠道从未实现。旧配置中的无效值会在保存时自动过滤。
- 设置项总数不变（15 项）。

### 验证

- 单元测试 22/22 通过，新增看门狗启动检测与 GUI 渠道用例。
- 隔离实例验证：路由返回 `startupGraceMs`/`startedAt`；`DSH_GOVERNOR_WATCHDOG_GRACE_MS=3000` 生效；客户端 bundle 包含徽标组件与槽位注册。

## [0.2.3] 及更早

早期版本变更见 git 提交历史。
