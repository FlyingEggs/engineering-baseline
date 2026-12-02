# engineering-baseline (Python)

公共工程约束模板。包含本地规则、云端 CI、双 AI 代码审查，以及保证实现质量的 5 步工作流。

## 接入与初始化
1. Use this template 生成新项目并克隆到本地。
2. 在终端执行 `uv sync` 安装全部依赖。
3. 在终端执行 `pre-commit install` 激活本地提交拦截。

## 🏆 人机协作黄金工作流 (5步开发法)

**第一步：生成任务卡（Spec-first）**
向 Cline 提出需求，Cline 读取 `.clinerules` 后，**必须先**输出一份 `templates/task-card.md` 规格说明。
人类操作：仔细审查“修改范围”和“非任务范围”。确认后，向 Cline 回复“批准”。

**第二步：测试先行与实现**
Cline 根据批准的任务卡，先写测试代码（确认红），再写业务实现代码（确认绿）。

**第三步：本地门禁强校验**
人类尝试 `git commit`。`pre-commit` 会自动触发 Ruff、Mypy、Pytest 以及 `import-linter`。
只要有一项不通过（包括架构分层被破坏），提交即被拒绝。让 Cline 修复直到绿灯。

**第四步：高危逻辑变异测试**
如果修改涉及核心业务（位于 `src/services/`），人类手动运行 `uv run mutmut run`。
如果变异体存活率高，说明测试没抓住核心逻辑，让 Cline 重写测试。

**第五步：云端双审与合入**
推送代码发起 PR。CodeRabbit（局部）和 Greptile（全局架构）介入 AI 审查。
人类将 AI 的 Review 意见喂给 Cline 进行修复，直到所有云端门禁和 AI 机器人全部通过，点击 Merge。
