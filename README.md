<div align="center">

# external-vault

面向公众的分发与资产仓库：公开发布、可复用资料与分发元数据，不承载程序源码。

<!-- README badges: generated centrally at fongap-labs/action-worker/governance/readme-badges. Do not edit colors locally. -->
[![CI](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffongap-labs%2Faction-worker%2Faw-state%2Fbadges%2Fv1%2Fexternal-vault%2Fmain%2Fnotify-action-worker.yml.json)](https://github.com/fongap-labs/external-vault/actions/workflows/notify-action-worker.yml) [![License](https://img.shields.io/badge/License-No%20default-376D9C?style=flat-square&labelColor=19283E)](THIRD_PARTY_NOTICES.md)

[快速开始](#快速开始) · [系统架构](#系统架构) · [文档导航](#文档导航) · [安全策略](SECURITY.md)

</div>

## 项目定位

本仓库只负责公开分发：程序源码、测试与构建逻辑保留在各自源仓库；跨仓库的 PR、Release 与部署治理由 [Action Worker](https://github.com/fongap-labs/action-worker) 统一管理。仓库公开可访问，不等于所有文件均被统一授权。

| 职责 | 原则 |
|---|---|
| 分发元数据 | `tools/` 只保存公开目录与小型文本元数据；不提交版本化二进制、安装包或程序包 |
| 可复用资产 | `skills/` 只保存分发型规范与参考资料；组织级 Agent 行为由 Action Worker 管理 |
| 生成物资 | `output/` 保存报告、Feed、规则数据与简报等非程序公开资产，并按保留窗口清理 |
| 发布产物 | GitHub Releases 是版本化程序产物的规范位置；源仓库不持有本仓库的写入凭据 |
| 许可与归属 | 不设统一默认许可；每个资产按来源和随包声明确定许可，并保留上游署名义务 |

## 系统架构

```mermaid
flowchart LR
    Source["源仓库<br/>源码、测试、构建"] -->|"release manifest"| Core
    subgraph Core["Action Worker：唯一的构建与发布权威"]
        Build["中央构建与校验"]
        Publish["Release 治理"]
        Build --> Publish
    end
    Core -->|"版本化产物与校验文件"| Releases["external-vault<br/>GitHub Releases"]
    Core -->|"发现元数据"| Catalog["tools/ catalog"]
    Releases --> Consumer["公开下载<br/>sha256 校验"]
    Catalog --> Consumer
```

源仓库只声明构建什么，中央流程负责构建、校验与发布；Git 树中不进入任何二进制。详细说明见[架构文档](docs/ARCHITECTURE.md)。

## 快速开始

### 开始使用

1. 在 [Releases](https://github.com/fongap-labs/external-vault/releases) 中找到 `<release-key>-v<semver>` 标签对应的 Release。
2. 下载目标产物、一一对应的 `.sha256` 校验文件，以及该产物实际生效的许可证文件。
3. 校验通过后再使用：

```bash
sha256sum -c <产物文件名>.sha256
```

Release 说明记录来源证明（源提交 SHA、中央构建记录、CI Evidence 与 Main Write Guard 结论）。本仓库不含程序源码，不提供本地构建或测试命令；分发校验由 Action Worker 的中央 CI 执行，标签与资产命名规范见[分发治理](docs/DISTRIBUTION_GOVERNANCE.md)。

## 目录结构

| 路径 | 用途 |
|---|---|
| `tools/` | 工具索引（[`catalog.json`](tools/catalog.json)）与小型文本分发元数据 |
| `skills/` | 可复用的分发型规范与参考资料 |
| `output/` | 报告、Feed、规则数据与简报等公开生成物 |
| `docs/` | 仓库级工程与分发规范 |
| `.github/` | 执行清单、中央 CI 脚本与清单允许列表 |

## 文档导航

| 分类 | 入口 |
|---|---|
| 规则与治理 | [分发治理](docs/DISTRIBUTION_GOVERNANCE.md) |
| 接入与运维 | [工具目录](tools/catalog.json)、[仓库文档索引](docs/README.md) |
| 架构与开发 | [架构](docs/ARCHITECTURE.md) |
| 协作与变更 | [贡献指南](CONTRIBUTING.md)、[更新日志](CHANGELOG.md) |

完整列表见[文档索引](docs/README.md)。

## 贡献与安全

- 提交与 PR 标题仅使用 `feat`、`fix`、`chore`，变更记录写入 `CHANGELOG.md` 的 `[Unreleased]`；提交前完成适用的中央预检，详见[贡献指南](CONTRIBUTING.md)。
- 只接受经 Action Worker 验证的分发资产：不得直接上传未校验的构建产物，也不得将版本化程序产物提交到 Git 树。
- 本仓库不设统一默认许可：未声明的保留所有权利；已声明的以文件内标注为准；第三方和下载产物各自遵循原许可。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 请勿在公开 Issue 中披露漏洞，使用 [SECURITY.md](SECURITY.md) 的私密报告渠道。
