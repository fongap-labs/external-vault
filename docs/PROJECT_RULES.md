# External Vault 项目规则

本文件记录 External Vault 仓库专属规则；通用智能体规则见根目录 AGENTS.md（全组织逐字一致）。

- dev 已停用且当前不存在；不得重新初始化或向其提交，遵循中央分支合同，以 main 为 PR 目标。
- 	ools/ 存放公开目录和分发元数据；skills/ 存放公开规范与提示；output/ 存放非程序资产；GitHub Releases 存放版本化可执行文件。
- 程序源码、测试、构建打包实现及私有配置保存在源仓库；不得将版本化二进制、安装包或程序包提交到 Git。
- 源仓库负责构建和验证产物，再向 Action Worker 派发 un-release；目标仓库写入凭据保存在 Action Worker。
- 修改分发行为前遵循 docs/ARCHITECTURE.md 与 docs/DISTRIBUTION_GOVERNANCE.md。