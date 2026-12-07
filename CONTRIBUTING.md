🤝 为 Zarkdown 贡献代码

感谢你对 Zarkdown 的关注！正是因为有像你这样的贡献者，Zarkdown 才能变得更好。

在提交你的第一个 Issue 或 Pull Request 之前，请花几分钟阅读以下指南。这不仅能节省大家的时间，也能让沟通更加高效。

📜 行为准则

我们希望 Zarkdown 社区是一个友好、包容、专业的环境。请在所有的交流（Issue、PR、QQ 群）中保持尊重，禁止任何形式的骚扰或歧视言论。

---

🐛 提交 Issue

如果你发现了 Bug 或有新的功能建议，请先在 Issues 列表 中搜索，看看是否已经有人提过。

如果确认是新问题，请使用以下分类进行提交：

1. 报告 Bug (Bug Report)

请在 Issue 标题前加上 [Bug]，并在正文中包含以下信息：

· 复现步骤：你做了什么，触发了什么问题？
· 期望行为：你原本希望发生什么？
· 实际行为：实际发生了什么？
· 环境信息：你的操作系统（macOS / Windows / Linux）、Python 版本（如果是 CLI 问题）。
· 示例代码：提供一段能复现问题的 .zkdn 源码，或相关截图。

2. 功能建议 (Feature Request)

请在 Issue 标题前加上 [Feature]，并说明：

· 这个功能解决什么痛点？
· 你期望的语法/交互是怎样的？
· 是否有类似工具的实现可以参考？

---

💻 本地开发环境搭建

如果你想修改代码并提交 PR，请先 Fork 本仓库，然后将代码克隆到本地。

1. 准备工作

· 安装 Python 3.6+。
· 确保你的终端可以使用 git。

2. 启动开发环境

```bash
# 1. 克隆你 Fork 后的仓库
git clone https://github.com/yangzizhoudiwuxuande/zarkdown.git
cd zarkdown

# 2. 创建并激活虚拟环境
python3 -m venv venv
source venv/bin/activate  # Windows 用户请使用 venv\Scripts\activate

# 3. 以开发模式安装 Zarkdown
pip install -e .

# 4. 验证是否安装成功
zarkdown -v
```

---

🚀 提交 Pull Request (PR) 的流程

1. 创建新分支：请基于 main（或 weekly）分支创建新的功能/修复分支，命名建议：
   · feat/your-feature-name (新功能)
   · fix/your-bug-name (修复问题)
   · docs/update-readme (文档修改)
2. 编写代码：确保你的代码符合规范，且不要破坏现有的语法解析逻辑。
3. 编写文档：如果你新增了 Zarkdown 语法或 CLI 参数，必须同步更新 README.md 和 docs/ 下的相关文档。
4. 提交 Commit：请使用清晰的 commit message，推荐遵循 Angular 规范：
   · feat: 增加表格语法支持
   · fix: 修复 Windows 下路径报错
5. 发起 PR：将你的分支推送到 GitHub，并向本仓库发起 PR。请在 PR 描述中清晰说明你改了什么，关联了哪个 Issue（如 Closes #12）。

---

🎨 代码规范

· Python (核心解析器)：
  · 遵循 PEP 8 规范。
  · 核心解析逻辑位于 src/zarkdown/。请尽量保持解析器的健壮性，新增正则或 AST 逻辑时，务必考虑边界情况（如嵌套、转义）。
· Web (官网 & ZDocs)：
  · 项目的主页和 ZDocs 刻意保持了零依赖（原生 HTML/CSS/JS）。
  · 请勿引入 jQuery、React 或其他前端框架，保持代码极致轻量。

---

📝 文档贡献

如果你不擅长写代码，完善文档也是非常好的贡献方式！

· 你可以帮助修正 README 中的错别字。
· 你可以在 ZDocs 文档系统 中补充更多的使用教程和多语言翻译。

---

💬 交流与讨论

如果你对架构设计有疑问，或者不知道从何下手，可以通过以下方式与我们交流：

· 加入 QQ 交流群：1106476845
· 发送邮件至：yangzizhou2026@outlook.com
· 在 GitHub Issues 中发起 [Discussion] 类型的讨论。

再次感谢你的贡献！Happy Writing with Zarkdown! 
