# engineering-baseline (Python)

公共工程约束模板（Python 技术栈）。不包含业务代码，只包含 Agent 规则、Spec 模板和 CI 门禁。

## 新建项目
在 GitHub 上点击 “Use this template” → “Create a new repository”。
新仓库会继承全部约束文件，但提交历史独立。

## 接入已有项目（最小步骤）
1. 复制 `AGENTS.md` 和 `.clinerules/` 到项目根目录。
2. 在项目的 `.github/workflows/` 中创建 `quality-gate.yml`，内容如下（替换用户名）：

```yaml
name: Quality Gate
on: [push, pull_request]
jobs:
  gate:
    uses: 你的用户名/engineering-baseline/.github/workflows/quality-gate.yml@main
