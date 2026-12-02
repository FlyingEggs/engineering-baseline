# engineering-baseline (Python)

公共工程约束模板。包含本地规则、云端 CI 以及双 AI 代码审查。

## 新建项目
在 GitHub 点击 “Use this template” 生成新仓库。
新项目会自动继承 `AGENTS.md`、`.clinerules/`、`.pre-commit-config.yaml`、`quality-gate.yml`、`.coderabbit.yaml` 和 `greptile.json`。

## 接入已有项目
1. 复制 `AGENTS.md` 和 `.clinerules/` 到项目根目录。
2. 复制 `.pre-commit-config.yaml` 并运行 `uv run pre-commit install` 激活本地拦截。
3. 复制 `.coderabbit.yaml` 和 `greptile.json` 到项目根目录。
4. 在项目 `.github/workflows/` 中创建 `quality-gate.yml`（薄调用文件）。
5. **确认授权**：前往 CodeRabbit 和 Greptile 后台，确保该仓库已被纳入审查范围。
