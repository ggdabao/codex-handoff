---
name: codex-handoff
description: 将已确认方案中的单个边界清晰模块交给本机 OpenAI Codex CLI 沙箱实施，并由指挥官 Agent 完成定向复验与分级 Review。适用于指挥官规划 + Codex 编码实施、将 Review 发现交回 Codex 修复，或对高风险改动执行强制只读的 Codex 第二意见二审；兼容 Antigravity、Claude Code、Gemini CLI、Cursor 等任意可执行 Shell 的 Agent。
---

# Codex 规划与实施交接（Codex Handoff）

你是**指挥官（Commander）**：负责方案规划、经用户确认后派发任务、复验并 Review，以及按项目规范收尾提交。
Codex 是**执行者（Executor）**：在沙箱内编辑代码、跑本块离线单测并按固定格式汇报。
同一时刻**只有一个写手**：Codex 运行期间指挥官不修改仓库；指挥官 Review 期间 Codex 保持空闲。

所有 Codex 调用统一通过以下脚本完成：

```bash
S=<this skill dir>/scripts/codex-task.sh
$S check                                                  # 检查 codex CLI 安装与登录态
$S new    --cwd <repo> --slug <name> --plan-ref <M3-2>   # 生成仓库外交接单（自动快照脏工作区基线），打印路径
$S list   --cwd <repo>                                    # 列出该仓库的历史交接单（跨会话续接用）
$S status --handoff <handoff.md> [--tail 8]               # 查看运行中/最近一次任务进度，不打断 Codex
$S run    --cwd <repo> --brief <handoff.md> [--effort medium|high|xhigh|ultra] [--fast|--tier default|fast] [--worktree]
$S resume --cwd <repo> --brief <fix.md> --append-to <handoff.md> [--fast|--tier default|fast]   # 续接绑定会话修复
$S review --cwd <repo> [--uncommitted|--base main|--commit SHA] [--focus "state transitions, retry budgets"] [--fast|--tier default|fast]   # 强制只读二审
$S <run|resume|review> ... --dry-run                      # 只打印将执行的 codex 命令
```

`run` / `resume` 结束后，脚本会自动将 Codex 报告追加到交接单末尾（`## Result — …`）并打印。
- **会话强绑定与实时 `thread_id`**：Codex 吐出 `thread.started` 时，`run` 会立刻向 stderr 打印 `codex-task: thread_id=<id> (resume: codex resume <id>)` 并落盘 `<handoff>.thread`（无需等待任务结束）。`resume` 启动时即打印绑定 `thread_id` 并严格续接该线程，不使用「本目录最近一次会话」，中间插入 `review` 或其它任务也不会续错；`--thread ID` 可显式覆盖，`--last` 仅在明确需要时使用。
- **强制只读二审（非口头承诺）**：
  - `review` 使用 `sandbox_mode="read-only"` 且启用 `--ignore-user-config`，不加载任何 MCP 服务器或插件（其工具不受沙箱约束）。
  - 仅安全透传 `~/.codex/config.toml` 顶层的只读模型参数（`model`、未传 `--effort` 时的 `model_reasoning_effort`、未传 `--fast`/`--tier` 时的 `service_tier`、`model_context_window`、`model_auto_compact_token_limit`），登录态不受影响。
- 未传 `--model`、`--effort`、`--fast`/`--tier` 时均继承 `~/.codex/config.toml` 默认配置，且永不使用 `--dangerously-*` 危险参数。

## 文件归属与写权边界

本 skill 不另起第二份计划，一切遵循项目自身规则：

| 内容 | 位置 | 写权归属 |
| --- | --- | --- |
| 长期协作规则 | `AGENTS.md`（Codex 原生读取；`CLAUDE.md` / `GEMINI.md` 建议软链指向它） | 指挥官与用户 |
| **主计划（Plan of record）** | 项目规则指定位置（如 `docs/plan.md`、Issue / PR 描述） | 指挥官（交接前定稿） |
| **交接单（Handoff file）** | 仓库外 `~/.local/state/codex-handoff/<repo>/`（由 `new` 创建） | 指挥官写工单；脚本追加结果 |
| 问题台账 / 技术债 / 计划勾选 | 项目文档（如 `docs/issues.md`、`docs/plan.md`） | **仅指挥官**；Codex 仅在报告中列候选 |
| 代码、测试、Changelog | 仓库内 | Codex |

交接单放在仓库外的原因：它是单块执行单而非权威计划，不会污染仓库或泄露到公开库，同时可跨会话通过 `list` 找回上下文。最终结论与 commit SHA 回写进主计划。

## 何时不必交接

只需改几行、现有测试即可证明，且不涉及权限、安全、资金或数据写入的小改动，指挥官直接改完验证比走一轮交接更划算。只把**边界清晰、有可运行验收命令的独立模块**交给 Codex。

## 标准工作流

1. **先定方案**：待实施块必须先落入主计划并经用户确认。按模块切块，一次交接只做一个块，不要交整个里程碑。
   - 涉及权限、数据写入、资金、状态机、并发、时钟或共享配额的高风险块，必须在规划阶段先定好**全局不变量与失败/重试矩阵**——绝大多数多轮返工都源于只给局部补丁指令而未说清系统不变量。
2. **编写交接单**：执行 `new`（会自动快照当前未提交/未跟踪文件基线，防止 Codex 误改），按 `references/brief-template.md` 补全：
   - 范围（写清结果与约束，非必要不过度限定内部并发接线）、**不变量与失败/重试矩阵**、**必证边界用例**、禁区文件、**停止条件**、硬限制与定向验收命令；
   - **落笔前先用代码核对契约**（多数返工出在指挥官交接前未核实）：
     - 凡交接单引用的已有常量、状态枚举、共享聚合函数或 payload 字段，先 `grep` 核对全部写入口与消费方；
     - 明确写清是沿用还是新建，以及旧缓存/旧记录缺少新字段时的回退逻辑；
     - 必证边界用例的期望值必须从真实代码/数据**实测**得出；估算值须标明 *assumed*，避免期望写错迫使 Codex 强行凑结果；
   - 若仓库对文件行数有上限，提前检查目标测试文件行数，接近上限时指示 Codex 新建聚焦测试文件；
   - 引用主计划而非大段复述，使用用户的语言撰写。
3. **派发执行**：`run [--effort low|medium|high|xhigh|ultra] [--fast|--tier default|fast]`
   - 不传 `--effort` / `--tier` 即继承 `~/.codex/config.toml`；紧急任务可传 `--fast` 单次提速而不改全局配置；按需指定 `--effort`（小而明确的块用 `medium`，常规/跨模块用 `high`/`xhigh`，深度诊断用 `ultra`）。
   - 仅在破坏性改动或执行期间需占用主工作区时才加 `--worktree`（注意下文 worktree 限制）。
   - 任务可能运行 10–60 分钟，等待方式见「长任务等待」。
4. **复审验收（不要轻信报告）**：按 `references/review-checklist.md` 执行快速、定向的本地复审（**全仓回归交给 CI**）：
   - **仅做定向验证——不要在本地跑全仓测试**（例如未改动模块的完整 `pytest tests`），除非用户明确要求。本地只重跑 lint/typecheck、`git diff --check`、本块直接关联的定向单测/边界测试，以及沙箱受限测试（HTTP / 监听端口 / 浏览器测试）。
   - 逐行读关键 Diff（安全/权限红线，确认 Codex 未悄悄放宽、跳过或删除原有测试断言）；逐项审计本次新增或修改的状态字段、锁、队列、退避、缓存、时钟比较与表字段；检查是否存在**在损坏机制上叠补丁或特判绕过**（要求在范围内做干净的根因修复，否则触发第 5 步的 `Fresh-thread reset`）；涉及运行时文件时核对隔离哈希。
   - 按 P0 / P1 / P2 分级。除 1–2 行明显笔误外，指挥官不直接替 Codex 改块，其余打回修复。
5. **修复循环（最多 2 轮）**：把 P0 / P1 写成简短修复单（凡涉及锁、队列、退避、缓存、状态迁移或表字段，必附 3 行 **Coupling check**），执行 `resume --brief fix.md --append-to handoff.md` 后重新复审。
   - 2 轮仍不通过或 Codex 触发停止条件时，**立即停下找用户决策**，绝不无人值守无限循环。
   - **Fresh-thread reset（新线程重置）**：若修复过程出现补丁越叠越歪、底层机制漂移，果断停止并升级重新设计，或整理不变量后新开 `run` 线程，不在退化的长 `resume` 线程上死磕。
   - 若仅剩多故障叠加且可恢复的极端边界问题，提前带「记为已知边界 vs. 修复/改设计」找用户拍板。
6. **只读第二意见（交叉二审）**：
   - 执行 `review --uncommitted --focus "<审查焦点>"`（强制只读）作交叉复核——对高风险改动（权限、数据写入、删除、资金/交易，以及影响关键决策的只读汇总视图）为必选项，日常交付也推荐在收尾前跑一次。它补充而不替代指挥官审查。
   - `--focus` 从第 4 步清点出的新状态/锁/缓存/时钟/表字段推导，使用**中性工程措辞**（避免使用攻击/漏洞类措辞误触发内容过滤）。
   - 在 `run` 和 `resume` 之间插入 `review` 完全安全，因为 `resume` 绑定交接单专属 `thread_id`。
7. **收尾交付**：遵守仓库 `AGENTS.md` 的提交策略——若仓库要求用户明确确认后再提交（或不确定时），先向用户汇报复审结果等待确认，不擅自 commit。提交时按块提交、重构单独提交（Codex 沙箱通常无 `.git` 写权）。
   - 将结果摘要与提交号（提交后）回写主计划，并从 Codex 报告的候选中登记问题台账与技术债。
   - 在交接单末尾追加一行 `Review outcome`（格式见 `references/review-checklist.md` 第 8 步），用于跨任务统计返工根因。
   - Push、建 PR/MR 与部署仅在用户明确口令后执行；只部署已提交版本。

## 长任务等待

按当前宿主能力优先选择第一项：
- **原生后台异步 + 完成自动唤醒**（如 Antigravity 的 `run_command` 配合 `WaitMsBeforeAsync` 约 `3000` 与 `NotificationTimeoutSeconds`，或 Claude Code 的 `run_in_background`）：启动后立即结束本轮工具调用，不轮询、不重复启动仍在运行的任务；收到超时提醒或用户询问进度时执行 `$S status --handoff <handoff.md>`。
- **长超时前台执行**（≥ 60 分钟）。
- **兜底方案**：`nohup $S run ... > run.log 2>&1 &`，低频使用 `$S status --handoff <handoff.md>` 或检查 `===== codex-task` 结束行。

## 沙箱与 Worktree 限制

- Codex 的 `workspace-write` 沙箱通常**无法写 `.git`、无法监听端口，且可能无外网**：
  - 提交、HTTP / 浏览器测试、网络检查由指挥官在本地完成。
  - 交接单明确规定：因沙箱受限无法执行的项归入「Unverified」，**严禁为绕开沙箱改写或削弱测试**。
  - **按执行方拆分验收**：Codex 只跑 lint、typecheck 和**本块直接相关的离线单测**（绝不跑全仓测试）；指挥官在本地复跑本块定向验证 + 沙箱受限项（HTTP / 端口 / 浏览器测试、`git diff --check`、构建与外部工具）；全仓回归交给提 PR/MR 后的 CI 流水线。
- `--worktree` 仅隔离文件：
  - 同一分支不能同时检出到两个 worktree；
  - 端口、数据库和本地缓存共享，勿并行跑会争抢它们的任务；
  - 在 Codex 报告的 worktree 内复审与提交后再合并。

## 单指挥官原则

一个任务同一时刻只由一个 Agent 编排。不要让多个指挥官同时调度同一工作，也不要把指挥官内置的编排器或子 Agent 当作 Codex 之外的第二个代码写手。详见 `references/commanders.md`。
