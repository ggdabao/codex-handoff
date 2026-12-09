---
name: codex-handoff
description: >-
  将已确认方案中的边界清晰模块交给本机 OpenAI Codex CLI 沙箱实施，并由指挥官 Agent 完成定向复验与分级 Review。
  适用于：指挥官规划 + Codex 编码实施；收到直接粘贴的外部 CR 清单（P0/P1/P2）时先对照源码验真分诊再派发修复；
  MR 解冲突与前瞻防撞车；以及对高风险改动或已提交分支执行强制只读的 Codex 交叉终审。
  兼容 Antigravity、Claude Code、Gemini CLI、Cursor 等任意可执行 Shell 的 Agent。
---

# Codex 规划与实施交接（Codex Handoff）

你是**指挥官（Commander）**：负责核对基线、经用户确认后派发任务、定向复验与 Review、以及按项目规范收尾提交。
Codex 是**执行者（Executor）**：在沙箱内编辑代码、跑本块离线单测并按固定格式汇报。
同一时刻**只有一个写手**：Codex 运行期间指挥官不改仓；指挥官 Review 期间 Codex 空闲。不要用其他内置子 Agent 当第二个代码写手（详见 `references/commanders.md`）。

## 统一脚本入口

```bash
S=<this skill dir>/scripts/codex-task.sh
$S check                                                  # 检查 codex CLI 安装与登录态
$S new    --cwd <repo> --slug <name> --plan-ref <M3-2>   # 生成仓库外交接单（快照脏工作区基线），打印路径
$S list   --cwd <repo>                                    # 列出本仓库历史交接单（跨会话续接用）
$S status --handoff <handoff.md> [--tail 8]               # 查看运行中/最近一次进度，不打断 Codex
$S run    --cwd <repo> --brief <handoff.md> [--model <id>] [--effort low|medium|high|xhigh|ultra] [--fast|--tier default|fast] [--worktree]
$S resume --cwd <repo> --brief <fix.md> --append-to <handoff.md> [--model <id>] [--effort ...] [--fast|--tier default|fast]
$S review --cwd <repo> [--uncommitted|--base <branch|sha>|--commit <sha>] [--focus "<焦点>"] [--model <id>] [--effort ...] [--fast|--tier default|fast]
$S <run|resume|review> ... --dry-run                      # 只打印将执行的 codex 命令
```

- **默认继承与灵活覆盖**：未传 `--model`、`--effort`、`--fast`/`--tier` 时均继承 `~/.codex/config.toml`；需要调整时必须使用具名参数（如 `--model <id>`），切勿把模型名当作位置参数。脚本永不使用 `--dangerously-*`。
- **强绑定与强制只读**：`run` 实时写入 `<handoff>.thread`，`resume` 严格续接该线程（中间穿插 `review` 不会续错）；`review` 由脚本强制 `sandbox_mode="read-only"` 且隔离 MCP/插件，结果不追加进交接单。`run`/`resume` 结束后自动把 Codex 报告追加到交接单末尾并打印。

## 文件归属与适用边界

| 内容 | 位置 | 写权归属 |
| --- | --- | --- |
| 长期协作规则 | `AGENTS.md`（Codex 原生读取） | 指挥官与用户 |
| **主计划（Plan of record）** | 项目指定文档 / Issue / PR | 指挥官（交接前定稿） |
| **交接单（Handoff file）** | 仓库外 `~/.local/state/codex-handoff/<repo>/` | 指挥官写工单；脚本追加结果 |
| 问题台账 / 技术债 / 计划勾选 | 项目文档（如 `docs/issues.md`、`docs/plan.md`） | **仅指挥官**；Codex 仅列候选 |
| 代码、测试、Changelog | 仓库内 | Codex |

**何时不必交接**：只改几行、现有测试即可证明，且不涉及权限、安全、资金或数据写入的小改动，指挥官直接改完验证更划算；只把**边界清晰、有可运行验收命令的独立模块**交给 Codex。

## 标准工作流

1. **定方案与核对前提（开工前先反问）**：
   - 待实施块先落入主计划并经用户确认；按模块切块，一次只交一个块，不交整个里程碑。
   - 涉及权限、数据写入、资金、状态机、并发、时钟或共享配额的高风险块，规划阶段先定清**全局不变量与失败/重试矩阵**。
   - **开工前门禁**：检查工作区、基线与相关源码；若发现前置 MR 未合入、方案与最新代码冲突、产品口径不明，或存在可顺手清理的旧兼容包袱，**先列带编号 + 推荐选项的短问题反问用户**，确认后再派发，不闷头脑补。
2. **编写交接单**：执行 `$S new`，按 `references/brief-template.md` 补全范围（写结果与约束，不过度限定内部接线）、不变量与失败矩阵、必证边界用例、禁区文件、停止条件与定向验收命令：
   - **落笔前先用代码核对契约**：`grep` 核对交接单引用的常量、枚举、聚合函数与字段的全部写入口和消费方；明确沿用还是新建，以及是否需要兼容旧记录（除非需求明确，不默认堆叠多余旧兼容分支）；
   - 必证边界用例的期望值须从真实代码/数据**实测**，估算值标明 *assumed*；
   - 若仓库限制单文件行数，先检查目标测试文件行数，接近上限时让 Codex 新建聚焦测试文件；
   - 引用主计划而非大段复述，使用用户的语言撰写。
3. **派发执行**：执行 `$S run`，按当前任务体量与用户当次要求决定 `--effort` / `--fast`（或直接继承默认配置）。仅在破坏性改动或需保留主工作区时才加 `--worktree`。
   - **长任务等待**：优先用原生异步后台（如 Antigravity `run_command` 设 `WaitMsBeforeAsync≈3000` + `NotificationTimeoutSeconds`）启动后立刻结束本轮等待自动唤醒，**绝不轮询或重复启动**；需查进度时调 `$S status`。其他宿主见 `references/commanders.md`。
4. **定向复审验收（不轻信报告）**：按 `references/review-checklist.md` 复审：
   - **严守按执行方拆分验收（绝不在本地跑全仓测试）**：Codex 只跑 lint/typecheck + 本块离线单测；指挥官在本地只重跑 lint/typecheck、`git diff --check`、本块直接关联定向单测及沙箱受限测试（HTTP / 监听端口 / 浏览器）；**全仓回归交给提 PR/MR 后的 CI**（解冲突、修 CI 后同样只跑受影响单测，除非用户明确要求跑全量）。
   - 逐行读关键 Diff（安全/权限红线，确认未削弱、跳过或删减原有测试断言）；清点新增/修改的状态字段、锁、队列、退避、缓存、时钟与表字段；核查是否存在**在损坏机制上叠补丁**。
   - 按 P0 / P1 / P2 分级；除 1–2 行明显笔误外不替 Codex 改块，其余打回修复。
5. **修复循环（最多 2 轮，修前必判“治本 vs 补丁”）**：
   - 将真实 P0 / P1 写成简短修复单（涉及锁/队列/退避/缓存/状态迁移/表字段时必附 3 行 **Coupling check**），执行 `$S resume --brief fix.md --append-to handoff.md` 后复审。
   - **治本判定门禁**：第 2 轮修复，或同一模块连续修出同类小问题时，派发 `resume` 前先判定是**单点遗漏**还是**底层机制缺陷**。若已出现补丁越叠越歪、假设漂移，立即停下触发 **Fresh-thread reset**（升级重设计，或整理不变量后新开 `$S run` 线程，不在退化长线程上死磕）。
   - 2 轮仍不通过、触发停止条件、或仅剩可恢复多故障极端边界时，立刻停下带选项找用户拍板。
6. **强制只读交叉二审**：
   - 高风险改动（权限、数据写入/删除、资金/交易、影响决策的只读汇总视图）必跑 `$S review --uncommitted --focus "<焦点>"`，日常交付也推荐收尾前跑一次。
   - `--focus` 从第 4 步清点出的风险面推导，使用**中性工程措辞**（避免攻击/漏洞字眼触发内容过滤）。
7. **收尾交付**：
   - 遵守仓库 `AGENTS.md` 提交策略：未获明确指令前不擅自 commit / push / 建 MR；按块提交，重构单独提交。
   - **标配「人话版改动说明」**：汇报技术复审与验证结果后，固定附一段人话版说明（① 改前有什么问题 → ② 改完后实际体验/系统行为变化，前后对比 → ③ 是否需要配套 UI/配置/运维动作；不堆砌内部类名），方便直接贴进 MR 描述。
   - 回写主计划（含 commit SHA）、登记问题台账与技术债，并在交接单末尾追加 `Review outcome`（格式见 `references/review-checklist.md`）。
   - **提完 MR 即止**：推送、建 MR 并返回链接后即结束，**不主动启动后台监控或轮询 CI 流水线**（除非用户明确要求盯 CI）；部署仅在用户明确口令后且仅部署已提交版本。

## 外部 CR 清单验真分诊（直接粘贴自动触发）

当用户直接粘贴外部 CR 机器人或同事的 `P0 / P1 / P2` 审查清单时（即使未附额外指令），**严禁不经核实就整包丢给 Codex**，固定按三步走：

1. **源码逐条验真**：对照当前分支真实源码核实每条是否真实可复现，直接剔除误报、已修复项或产品已放弃路径。
2. **治本判定 + P2 风险过滤**：
   - 标明每条真实问题是**单点修复**还是需要**结构性治本**；
   - 对每条 P2 显式评估**「修复收益 vs 引入新 bug / 增加锁与状态复杂度的风险」**——罕见多条件边界且改法易引入耦合风险的 P2 默认建议**不修（就地收口）**。
3. **先表后修**：先向用户输出极简分诊表（`编号 | 真/假 | 建议动作：必修 / 建议治本 / 建议不修（原因）`），**等用户确认（如回“修”）后再派 Codex 实施并定向复验**（仅当用户贴清单时已明确要求直接修真问题，才跳过确认直接派发）。

## 常用快捷模式

- **MR 解冲突与前瞻防撞车**：解冲突前，除拉取最新 `origin/master` 外，顺手核查同队列中排在本 MR 前方、处于 `opened` 且**非 Draft** 的待合 MR，识别重叠文件并在可行范围内提前规避二次冲突；可派 Codex 解冲突，解完仅跑受影响单测与边界检查。
- **独立只读终审（Clean-room Audit）**：重要分支本地提交后、提 MR 前的新窗口冷启动审计，使用 `$S review --base <base-sha> --focus "<焦点>"` 精准限定 `base..HEAD`（防止混入远端期间无关提交），并按需只读主计划指定行号核对红线。

## 沙箱与 Worktree 限制

- Codex 的 `workspace-write` 沙箱通常**无法写 `.git`、无法监听端口、且可能无外网**：提交、HTTP/浏览器测试与外网核查由指挥官本地完成；沙箱无法验证的项归入「Unverified」，**严禁为绕开沙箱改写或削弱测试**。
- `--worktree` 仅隔离文件：同一分支不可同时检出到两个 worktree；端口、数据库与本地缓存共享；须在 Codex 报告的 worktree 内复审与提交后再合并。
