# Claude Code — DeepPet

DeepPet 单仓。Agent 工作方式以根 `AGENTS.md` 为准，工程原则以 `.specify/memory/constitution.md` 为准。

## Spec Kit 入口

用户可见行为、协议、数据、权限、隐私、埋点或发布配置变更，先读 `.specify/memory/constitution.md` 和根 `AGENTS.md`。使用 Codex 原生 `$speckit-specify`、`$speckit-plan`、`$speckit-tasks`、`$speckit-analyze`、`$speckit-implement`、`$speckit-converge` 完成 Spec Kit 闭环；需求目录位于 `specs/<NNN>-<slug>/`，模板优先用 `.specify/templates/overrides/` 的项目定制版。

## 关键规则（详见根 `AGENTS.md`）

- 安全红线：绝不提交/打印 token、JWT、`Authorization` 头、鉴权 URL、密钥、`.env`。
- 只声明**当前机器实际跑过**的构建/测试；跑不了的明说未跑。
- 代码、测试与文档同一提交；**代码评审用中文回复**。
- 不覆盖工作树中与本需求无关的改动；搜索优先 `rg`。
