# 版本与使用范围

当前正式版是 [v2.0.1](https://github.com/NextVariable/offer-selection-skill/releases/tag/v2.0.1)。

**STABLE RELEASED / FEATURE FROZEN / MAINTENANCE MODE**

## 选择安装来源

| 来源 | 用途 |
|---|---|
| [主线](https://github.com/NextVariable/offer-selection-skill/tree/main) | 日常安装。包含已合并的维护修改，具体内容见[更新记录](CHANGELOG.md)。 |
| [固定标签 v2.0.1](https://github.com/NextVariable/offer-selection-skill/tree/v2.0.1) | 复现包含付款节点与等价校验修复的维护版。 |
| [固定标签 v2.0.0](https://github.com/NextVariable/offer-selection-skill/tree/v2.0.0) | 复现正式发布时的程序和规则。 |
| 维护 PR | 在合并前，仅相应分支或提交包含这些修改。 |

在仓库检出目录运行 `git rev-parse HEAD` 记录来源提交，再从该目录安装。维护期间主线和正式标签可能显示相同版本号。比较使用效果时同时记录提交、宿主、模型与工具权限。

## v2.0.1 维护范围

沿用原有决策方法和安装标识。验证范围为离线决策、Harness、示例和安装流程。下方原生联网记录属于 v2.0.0，本次未重跑。

## v2.0.0 正式版验收

v2 保留 v1 的领域规则，新增可选的本地研究、证据检查、恢复与反事实执行工具。

正式支持 **Codex CLI**。既有原生运行用一个合成回国私企案例完成联网、中断恢复、逐 Offer 覆盖、条件性建议、Quick/Full 和预算反事实。发布收口时已独立复核这次运行的来源、资格和结果，并重放已有记录。Claude Code 的 v2 原生验收未运行；TRAE 的联网回退与其他宿主的安装证据分别记录。

发布审批及 CI 记录见 [PR #4](https://github.com/NextVariable/offer-selection-skill/pull/4) 和[维护者签核](RELEASE_CHECKLIST_V2.md)。

[兼容性](COMPATIBILITY.md) · [收口验收](V2_RELEASE_REVIEW.md) · [发布说明](RELEASE_NOTES_V2.md) · [隐私](PRIVACY.md) · [已知限制](KNOWN_LIMITATIONS.md)
