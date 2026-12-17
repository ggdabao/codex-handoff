# codex-handoff

让 **指挥官 Agent**（Antigravity、Claude Code、Gemini CLI、Cursor 等任意可执行 Shell 的编码助手）负责**方案规划、代码契约核对、定向复验与分级 Review**，把边界清晰的编码实施任务交给本机 **OpenAI Codex CLI** 在沙箱中执行。

## 核心特性

- **职责分离与单写手原则**：指挥官定方案、写交接单、复验 Diff；Codex 在 `workspace-write` 沙箱内写代码与跑本块离线单测；同一时刻只有一个写手，杜绝互相覆盖。
- **会话强绑定与实时 `thread_id`**：`run` 启动瞬间实时打印 `thread_id`（及 `codex resume <id>` 命令）并落盘 `<handoff>.thread`；`resume` 严格续接绑定线程，不会因中间插入 `review` 或其它任务而续错上下文。
- **灵活的推理与闪电模式**：
  - 支持 `--effort low|medium|high|xhigh|ultra`，未传时直接继承 `~/.codex/config.toml` 默认值。
  - 支持 `--fast` / `--tier default|fast` 按次开关 Fast mode，紧急任务可单次提速而不改全局配置。
- **强制只读交叉二审**：`review` 使用 `sandbox_mode="read-only"` 与 `--ignore-user-config`（屏蔽不受沙箱约束的 MCP / 插件），同时安全透传顶层只读模型参数。
- **长任务进度查看**：提供 `status` 子命令，可随时查看运行中任务的 `events.jsonl` 摘要与状态，不抢占写锁、不打断 Codex。
- **脏工作区基线保护**：`new` 自动快照当前 `git status --short` 写入交接单禁区，防止 Codex 误改或混入用户已有未提交改动。
- **根因优先与防越补越偏**：包含交接前代码契约核对、不变量与失败矩阵前置、本地定向复验（全仓回归交给 CI）、`Coupling check` 与 `Fresh-thread reset` 机制；修复闭环按“待修项关闭 + 无回归”续跑，熔断交用户拍板，整块最多 4 轮。

## 前置条件

已安装并登录 [OpenAI Codex CLI](https://github.com/openai/codex)：

```bash
codex --version
codex login status   # 未登录时执行 codex login
```

## 安装

### 方式 1：使用 `skills` CLI（推荐）

```bash
npx skills add ggdabao/codex-handoff -g -a antigravity
# 其他 Agent：-a claude-code / -a gemini-cli / -a cursor
```

### 方式 2：手动安装到全局目录

```bash
git clone git@github.com:ggdabao/codex-handoff.git
mkdir -p ~/.gemini/config/skills
cp -r codex-handoff/skills/codex-handoff ~/.gemini/config/skills/codex-handoff
chmod +x ~/.gemini/config/skills/codex-handoff/scripts/codex-task.sh
~/.gemini/config/skills/codex-handoff/scripts/codex-task.sh check
```

## 常用命令

```bash
S=~/.gemini/config/skills/codex-handoff/scripts/codex-task.sh
$S check                                                  # 检查 Codex 安装与登录态
$S new    --cwd <repo> --slug <name> --plan-ref <M3-2>   # 生成仓库外交接单
$S list   --cwd <repo>                                    # 列出该仓库历史交接单
$S status --handoff <handoff.md> [--tail 8]               # 查看任务实时进度
$S run    --cwd <repo> --brief <handoff.md> [--effort xhigh|ultra] [--fast] [--worktree]
$S resume --cwd <repo> --brief <fix.md> --append-to <handoff.md> [--fast]
$S review --cwd <repo> [--uncommitted|--base main|--commit SHA] [--focus "state transitions"] [--fast]
```

交接单与日志默认存放在仓库外的 `~/.local/state/codex-handoff/<repo>/`（可通过 `CODEX_HANDOFF_HOME` 自定义），不会进入业务仓库。

## 致谢与许可

基于 [kuzicode/codex-handoff](https://github.com/kuzicode/codex-handoff)（MIT License）持续演进与本地化增强，详见 [LICENSE](LICENSE)。
