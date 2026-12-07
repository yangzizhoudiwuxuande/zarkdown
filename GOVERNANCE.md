# 治理

本文档说明 Zarkdown 项目的治理模式、角色职责、决策方式和变更流程。

## 项目模式

Zarkdown 目前采用**维护者主导**的治理模式。项目由维护者负责日常方向、代码审查、版本发布和最终决策。社区成员可以通过 Discussions、Issues 和 Pull Request 参与讨论与贡献。

随着项目规模和贡献者数量增长，治理方式可能会逐步调整。任何治理变更都会记录在本文档中。

## 角色与职责

### 维护者

维护者当前为项目作者，主要职责包括：

- 确定项目方向、语法设计和版本路线
- 审查并合并 Pull Request
- 发布新版本和更新 CHANGELOG
- 处理安全报告，遵循 [SECURITY.md](SECURITY.md)
- 维护 Discussions 和 Issues 的秩序
- 对争议性问题作出最终决定

### 贡献者

贡献者指通过 Pull Request、Issue、Discussions 或文档改进等方式参与项目的人。贡献者可以：

- 报告 Bug、提出功能建议
- 参与语法和设计讨论
- 提交代码、文档、示例或测试
- 帮助其他用户解答问题

贡献流程请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

### 用户与社区成员

用户和社区成员可以：

- 使用 Zarkdown 并反馈问题
- 在 Discussions 中提问、分享作品和经验
- 参与公开讨论，提出改进建议

## 决策方式

### 日常决策

日常小改动，例如文档修正、示例补充、小型 Bug 修复，由维护者直接判断并处理。贡献者可以通过 Pull Request 提交，维护者审查后合并。

### 重大变更

以下事项视为重大变更：

- 新增、删除或修改核心语法
- 改变解析规则或输出行为
- 引入新的运行时依赖或外部工具依赖
- 改变版本发布策略或安装方式
- 治理模式调整

重大变更应先在 **GitHub Discussions** 中公开讨论，说明动机、影响和兼容性。维护者会综合考虑讨论意见、项目定位和维护成本后作出决定。讨论期不设固定时长，但会尽量留出合理反馈时间。

### 争议解决

如果对某项变更存在分歧，优先通过 Discussions 继续沟通，聚焦技术影响和用户利益。维护者负责作出最终决定，并说明理由。对于安全相关问题，按 [SECURITY.md](SECURITY.md) 私下处理，不在公开讨论中披露细节。

## 讨论与支持渠道

- 使用问题、语法疑问、功能想法：优先使用 [GitHub Discussions](https://github.com/yangzizhoudiwuxuande/zarkdown/discussions)
- 可复现的 Bug：使用 GitHub Issues
- 安全漏洞：按 [SECURITY.md](SECURITY.md) 私下报告
- 支持渠道说明：[SUPPORT.md](SUPPORT.md)

## 版本发布

版本号遵循[语义化版本](https://semver.org/lang/zh-CN/)。维护者根据变更内容决定版本号和发布时间，并在 [CHANGELOG.md](CHANGELOG.md) 中记录重要变更。

项目目前不承诺固定发布周期。安全修复会优先处理，具体流程见 [SECURITY.md](SECURITY.md)。

## 行为准则

参与 Discussions、Issues 和 Pull Request 时，请保持友善、尊重和建设性。我们欢迎不同背景和经验水平的用户提问与交流。维护者有权对违反基本礼貌、骚扰、歧视或恶意破坏讨论秩序的行为进行提醒、隐藏内容或限制参与。

## 治理变更

治理模式的变更由维护者提出，并在 Discussions 中公开说明。变更应尽量保持简洁、透明，并与项目实际规模相匹配。变更生效后更新本文档，并在必要时记录到 [CHANGELOG.md](CHANGELOG.md)。

## 联系方式

- 项目讨论：[GitHub Discussions](https://github.com/yangzizhoudiwuxuande/zarkdown/discussions)
- 安全问题：请按 [SECURITY.md](SECURITY.md) 私下报告
- 其他事项：可通过 GitHub Issues 或 Discussions 联系维护者

感谢你参与 Zarkdown 社区。