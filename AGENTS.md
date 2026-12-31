# 智能体指南
请先阅读中央规范：https://github.com/fongap-labs/action-worker/blob/main/docs/AGENT_POLICY.md
冲突以中央规范为准。保护分支走 PR；接口、注释及日志用英文，维护文档用简体中文；验证后如实报告，禁止泄露凭据。

## 分支
- `dev` 已停用且当前不存在；不得重新初始化或向其提交。遵循中央分支合同，以 `main` 为 PR 目标。

## External Vault
- `tools/` 存放公开目录和分发元数据；`skills/` 存放公开规范与提示；`output/` 存放非程序资产；GitHub Releases 存放版本化可执行文件。
- 程序源码、测试、构建打包实现及私有配置保存在源仓库；不得将版本化二进制、安装包或程序包提交到 Git。
- 源仓库负责构建和验证产物，再向 Action Worker 派发 `run-release`；目标仓库写入凭据保存在 Action Worker。
- 修改分发行为前遵循 `docs/ARCHITECTURE.md` 与 `docs/DISTRIBUTION_GOVERNANCE.md`。

## 协作规则

- 按任务要求做到位即可，不要自行增加额外流程或检查门禁。
- 解释“当初为什么这么设计”时，必须查 git commit / PR 历史记录；查不到就直说不知道，不要瞎猜。
- 提交 PR 描述保持简短（不超过 40 行），按 Why / What changed / Scope / Tradeoffs / Blast Radius / Verification 组织；日志和长表格放链接，不要直接粘贴。

## 架构与语言

- 目标双栈为 **Rust + TypeScript**（strict）：TypeScript / Node.js 用于 UI、业务编排、API/网关、MCP、插件与跨平台工程/CI 脚本；Rust 用于性能敏感路径、底层系统能力、安全核心与零运行时依赖的跨平台单文件组件。
- 新增严控、存量渐进、零破坏、性能不降、少专用、跨平台复用；禁止无明确收益引入第三门语言或将简单胶水强行改为 Rust；公共脚本优先 Node 内置与 Web 标准 API，OS 专用实现收口到薄适配层；存量 JS/TS 混杂与非 Rust/TS 脚本按清单渐进收敛。
