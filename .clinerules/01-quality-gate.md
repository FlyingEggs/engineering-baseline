# Quality Gate — Cline Workspace Rules (Python)

本项目的工程底线以根目录 `AGENTS.md` 为唯一事实来源。以下规则是对 `AGENTS.md` 中**最容易被 AI 绕过**的条款的强化声明。

## 测试失败的修复方式
当 `pytest` 失败时，允许的修复方式是：**修正实现代码**，或**修正测试中确实写错的期望值**。
**禁止**通过以下方式让测试“变绿”：
- 添加 `@pytest.mark.skip` 或 `pytest.skip()`
- 删除或弱化 `assert` 断言
- 使用 `unittest.mock.patch` 直接替换被测的真实核心逻辑

如果测试失败的原因不明确，先停下来向用户说明，而不是自行“修复”。

## 类型检查的处理
当 `mypy` 报错时，应当修正类型注解。如果遇到第三方库没有 stub 文件等客观原因必须忽略，**必须**使用 `# type: ignore[错误代码]` 并在后面加上 `# reason: 说明原因`，禁止使用裸的 `# type: ignore`。
