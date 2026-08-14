# DeepPet — Repository Guidelines

DeepPet 单仓。本文件约定 Agent 在本仓的工作方式，与 `.specify/memory/constitution.md` 配套使用；冲突时以 Constitution 为准。

## Agent Spec 工作流

本仓使用 GitHub Spec Kit（当前 CLI 版本记录在 `.specify/init-options.json`）驱动需求开发。开始任何用户可见、协议、数据、权限、隐私、埋点或发布行为变更前，按以下顺序读取：

1. `.specify/memory/constitution.md`：不可违反的工程原则。
2. 本文件：Agent 命令、修改边界和验证基线。
3. 目标模块现有代码、测试、README 和当前工作树改动。

Codex 原生 skills 位于 `.agents/skills/`，使用：

```text
$speckit-specify <需求描述>
$speckit-clarify              # 需求存在关键歧义时
$speckit-plan
$speckit-tasks
$speckit-analyze
$speckit-implement
$speckit-converge             # 实现后核对遗漏
```

创建变更目录使用官方脚本；脚本会生成 `specs/<NNN>-<slug>/spec.md` 并记录当前 feature 状态：

```bash
.specify/scripts/bash/create-new-feature.sh --json --short-name "pet-profile" "支持创建宠物档案"
```

如果当前 Agent 不支持 `$speckit-*`，读取 `.specify/commands/speckit.*.md` 后按相同顺序执行；不要另造一套模板。`$speckit-constitution` 只用于初始化或修订治理原则，不是每个功能都要运行。

### 开发前门禁

- 不要在没有 `spec.md` 和 `plan.md` 的情况下开始功能实现；紧急线上修复除外，修复后必须补齐 Spec 和回归任务。
- `plan.md` 必须完成 Constitution Check，并写明影响范围、API/事件契约、埋点、异常状态和测试策略。
- `tasks.md` 的任务必须包含准确文件路径和依赖；测试任务优先，同一行为在各受影响入口都有一致验收。
- 模板优先使用 `.specify/templates/overrides/` 下的项目定制版；不要绕过 overrides 另用上游通用模板。

### Agent 修改边界

- 只修改当前需求涉及的 `specs/<feature>/`、相关源码/测试/资源和必要的 README；发现无关脏改动时保留，不得覆盖或回滚。
- 不提交或修改 token、凭据、签名密钥、`.env` 和任何鉴权产物；不要打印密码、JWT、Authorization、鉴权 URL、响应体或敏感工具结果。
- 不从呈现层直接访问网络/数据库/系统权限；先找现有 repository/service/store 封装，再决定是否扩展边界。
- 不运行 `git reset --hard`、`git checkout --`、批量删除或覆盖性格式化；不提交生成的构建产物和依赖目录。
- 协议、状态机、错误语义、鉴权行为等跨模块不变量不随意改；确需改变时必须先更新 contract、测试和迁移计划。

## 仓库结构

| 路径 | 内容 | 说明 |
| --- | --- | --- |
| `.specify/` | Spec Kit 基础设施 | 模板、脚本、命令、`memory/constitution.md` |
| `.agents/skills/` | Codex speckit skills | `$speckit-*` 工作流入口 |
| `specs/` | 变更级 Spec 文档 | 每个功能一个 `<NNN>-<slug>/` 目录 |

源码结构随项目演进补充到本表；新增顶层目录时更新本节。

## 构建与验证

- 项目工具链尚未确定；确定后将基线命令（测试、lint、构建）记录在本节，并保持与实际配置一致。
- 先运行与改动相关的最小检查，再运行完整基线。只声明**在当前机器实际跑过**的构建/测试结果，不沿用旧结论；某类测试无法运行时明确说明未运行。

## 安全与隐私（红线）

- **绝不提交** token、凭据、签名密钥、`.env` 或任何机密配置。
- **绝不打印** 密码、JWT、`Authorization` 头、已鉴权 URL 或敏感工具结果；release 日志不含响应体。
- 权限按需申请，不申请超出功能需要的宽权限。
- 未授权错误走统一登出/重登路径，清理本地认证状态。

## 提交与文档

- 每个功能模块的代码、测试与对应文档在同一提交更新。
- 面向用户的范围/配置/校验状态变化时更新 `README.md`。
- 代码评审用中文回复。
- 提交前检查脏工作树，不覆盖用户未提交的改动；搜索优先 `rg`。

## 验证与交付

- 文案、配置、权限、隐私、埋点或异常状态变化必须同步更新 Spec、模块文档和 README（适用时）。
- 完成前运行 `$speckit-analyze`，有遗漏时用 `$speckit-converge` 生成后续任务，而不是隐藏未完成项。
