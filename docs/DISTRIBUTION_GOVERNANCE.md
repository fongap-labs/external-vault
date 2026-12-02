# 分发治理

本文定义从源仓库到 `external-vault` GitHub Release 的发布流程，以及分发专属的不变量。

## 发布模型

```text
源仓库 + release manifest
        ↓
Action Worker 源码与 CI 准入
        ↓
中央构建、测试与打包
        ↓
发布产物与来源证明
        ↓
Action Worker Release Governance
        ↓
external-vault GitHub Release
        ↓
tools/ 元数据
        ↓
公开下载
```

程序源码不属于 `external-vault`。

## 公开发布

GitHub Releases 是以下内容的规范位置：

- 可执行文件；
- 安装包；
- ZIP/TAR 程序包；
- 平台专属包；
- 校验和文件；
- 发布说明。

不得将版本化的程序产物提交到 Git 树中。

## 发布标签与验证

Release 标签指向一个提交。只有该提交带有有效签名时，GitHub 才会在 Release 上显示已验证徽章，因此流水线生成的 Release 必须指向已签名的提交。工具同步（参见 Action Worker 中的工具同步流程）在默认分支 HEAD 没有有效签名时会推迟发布。此规则生效前创建的 Release 可能指向未签名的提交；未经 owner 批准，不得移动这些标签。

## 工具目录

`tools/` 是目录与元数据层。

工具条目可以描述：

- release key；
- 显示名称；
- 稳定版本；
- 预发布版本；
- 支持的平台与架构；
- Release 资产名；
- 校验和元数据；
- 许可证与上游归属信息。

元数据应保持精简、确定且为文本格式。

## 已发布清单

`output/**/manifest.json` 是已发布的简报输出。发布路径与中央 CI 以失败即关闭（`fail-closed`）的方式执行 `.github/manifest-allowlist.json`：

- 字段允许列表：任何不在 `allowed_keys` 中的字段都会使门禁失败；
- 对所有字符串值执行黑名单检查：traceback 模式、`0x` 十六进制地址与 Windows 路径；
- 对除 `url_fields`（`url`、`fetch_url`、`body_markdown`）以外的所有字段执行 URL 与用户路径黑名单；
- `url` 与 `fetch_url` 的值必须以 `http(s)://` 开头；
- 文件末尾必须有换行符。

`model`、`total_tokens`、`quality_score` 与 `elapsed_sec` 等流水线遥测字段已被显式加入允许列表，可以发布。扩展 `allowed_keys`、`url_fields` 或黑名单，需要经过分发治理评审。

## 输出保留

Git 树中每个项目在 `output/` 下最多保留的周期数由 `.github/output-retention.json` 声明（`default_periods` 为默认上限，`projects` 可按项目目录覆盖，当前均为 14）；中央 CI 的环境变量 `EXTERNAL_VAULT_OUTPUT_RETENTION_PERIODS` 仍可整体覆盖。发布流水线通过 Action Worker 的 `prepare-publication-target.ts` 在提交前按该配置清理更早的周期。长期历史应保存在 GitHub Releases 或归档中，而非 Git 树。超出保留窗口时，中央 CI 会失败。

## 发布命名

共享分发仓库使用按产品划分的标签：

```text
<release-key>-v<semver>
```

示例：

```text
agentdock-v0.1.0
open-code-review-v0.4.2
```

推荐的资产命名模式：

```text
<release-key>-<platform>-<arch>.<ext>
<release-key>-<platform>-<arch>.<ext>.sha256
```

## 跨仓库发布

源仓库负责产品源码、项目专属构建脚本、测试，以及受版本控制的 `.github/release.manifest.json`（该文件不含版本号）。源仓库不上传受治理的发布产物本身。

发布主流程由 Action Worker 负责：

1. 校验源仓库能力及默认分支的不可变源码；
2. 校验可信中央 CI 证据（CI Evidence）与主分支写入保护（Main Write Guard）；
3. 校验源仓库自有的 release manifest；
4. 使用中央解析的构建 Runner，执行源仓库自有构建脚本；
5. 打包产物、执行可选签名 / attestation / SBOM 步骤、物化 release manifest，并生成来源证明；
6. 校验目标仓库能力；
7. 检查目标仓库中是否存在冲突的 Tag 与 Release；
8. 使用中央持有的目标仓库凭据执行发布；
9. 重新下载 Release 资产进行验证，并支持回滚。

源仓库不得持有 `external-vault` 的写入凭据。

Release 标签在目标仓库中创建。来源证明需单独记录，不得与目标仓库 Tag 指向的提交相混淆。

## 原则

公开仓库只存放公众消费者用于发现、下载、验证和理解已发布资产所需的内容。

## 自主分发

产品可以在自己的 `release.manifest.json` 中将仓库声明为 `target_repository`，并在那里自行分发 Release。`<release_key>-v<version>` 标签约定同时适用于本仓库和自行分发的仓库。本仓库的 `tools/` 目录仅负责发现此处发布的产物；自行分发的产品无需在此新增 `tools/<key>/tool.json`，但应在自身 README 中说明分发位置。
