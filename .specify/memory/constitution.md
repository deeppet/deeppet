<!--
Sync Impact Report
- Version change: initialized template -> 1.0.0
- Modified principles: replaced generic placeholders with eight DeepPet
  principles covering spec traceability, behavioral consistency, architecture,
  API/data safety, observability, failure states, testing, and security.
  Structure synchronized from the maven-app constitution (v1.0.0), generalized
  from dual-platform iOS/Android constraints to a single-codebase project.
- Added sections: Required Change Artifacts and Governance.
- Dependent artifacts: project template overrides under
  `.specify/templates/overrides/`, root `AGENTS.md`, and root `CLAUDE.md`.
- Follow-up: amend this report and bump the version whenever governance changes.
-->
# DeepPet Constitution

本 Constitution 是 DeepPet 仓库的最高工程约束，约束 Agent、开发者和评审；实现方案可以变化，但不得绕过这些原则。Spec Kit 的 `spec.md`、`plan.md`、`tasks.md` 是变更级事实记录，模块内的其他文档（如 `design.md`、`todo.md`，如存在）必须与其互相链接而不是互相替代。

## Core Principles

### I. Spec-First and Traceable Delivery

- 新增用户能力、改变用户可见行为、改变 API 协议、持久化结构、权限、隐私、埋点或发布配置时，MUST 先在 `specs/<NNN>-<slug>/` 建立 Spec Kit 变更目录，再写实现代码。
- Spec MUST 说明影响范围、用户故事、验收场景、边界状态、非目标、依赖和成功标准。未明确的关键行为不得由 Agent 静默猜测；使用 `NEEDS CLARIFICATION` 并在计划前澄清。
- Agent MUST 按 `specify -> clarify（必要时） -> plan -> tasks -> analyze -> implement -> converge` 执行。只改文档、格式或机械重命名等低风险变更可以跳过完整流程，但必须说明跳过原因。
- 每个完成的功能变更 MUST 保留可追溯链：需求编号/用户故事 -> 计划 -> 任务 -> 代码 -> 测试 -> 当前机器的验证命令和结果。

**理由**：单靠聊天上下文无法稳定保留协议、行为和异常状态约束。先形成可审查的 Spec，才能让 Agent 增量开发而不依赖隐含记忆。

### II. Consistent Product Semantics

- 同一用户故事在产品涉及的所有界面、客户端或入口上 MUST 语义一致：状态机、错误语义、文案意图和验收结果相同；某入口不适用时必须明确记录原因。
- 行为差异只允许出现在平台/环境能力、生命周期、权限和符合平台规范的交互适配。差异记录至少包含：原因、用户影响、验收方式、是否需要后续收敛。
- 共享行为不得通过复制多份不一致的业务逻辑实现。共享的是协议和语义；各模块在自己的边界内复用组件、状态模型和测试夹具。

**理由**：行为漂移会直接造成数据、输出和错误处理的不一致；视觉和交互可以按平台原生化，语义不行。

### III. Layered Architecture and Reuse

- UI/呈现层 MUST 只负责呈现不可变状态并发出显式事件，不得直接访问网络、数据库、文件系统或系统权限 API。
- 业务依赖方向 MUST 保持单向：呈现层 -> 状态/用例层 -> repository/service -> 数据源。具体网络、存储和系统权限实现不得反向渗入纯逻辑层。
- 新增公共组件前 MUST 搜索并复用现有封装、工具函数、错误呈现和网络/存储封装。新增抽象层、模块、依赖或第三方包必须在 `plan.md` 的 Complexity Tracking/ADR 中说明收益和替代方案。
- 状态所有权必须唯一。不得从多个生命周期重复启动同一长任务；异步任务必须可取消、可重试且遵守结构化并发。

**理由**：稳定的 Agent 开发依赖清晰边界。把副作用集中在已知层，能降低修改面并让纯逻辑可以被确定性验证。

### IV. API Contract and Data Safety

- 与后端/外部服务交互时，请求、响应和事件的契约 MUST 显式定义并纳入 `specs/<feature>/contracts/`；HTTP 状态码和业务错误码必须分别处理，业务错误不得误判为认证失效。
- 服务器返回的所有 ID MUST 按字符串处理，禁止使用会丢失大整数精度的数值类型作为跨层主键。
- 流式/订阅式交互 MUST 定义事件顺序、结束条件、重连 replay 的幂等合并规则，不能追加重复内容或回退终态。
- UI 和状态层禁止拼接鉴权 URL、手动添加鉴权头或直接解析信封。协议适配集中在网络/数据层，契约变化先更新 `contracts/` 和测试夹具。
- 兼容策略必须显式：新增字段优先向后兼容；删除、改名、改变状态含义属于 breaking change，必须有迁移/回滚方案。

**理由**：协议边界是最容易因静默猜测产生隐性数据损坏的区域，必须把时序、ID 和幂等性当作不变量。

### V. Observable, Privacy-Safe Product Signals

- 日志、错误报告和产品埋点是三种不同机制。日志用于诊断，埋点用于产品行为，错误报告用于失败聚合，不得互相替代。
- 新增或改变用户流程时，如果需要埋点，Spec MUST 提供事件表：稳定的 `event_name`、`event_version`、触发时机、成功/失败/取消语义、允许属性、采样/同意/保留策略。事件名不得本地化。
- 埋点只能通过统一的 observability/analytics 接口接入，呈现层不得直接调用第三方 SDK。引入 SDK 必须在计划中获准并说明依赖、隐私影响和关闭方案。
- 事件属性只允许低敏、可枚举或已脱敏值。禁止上报密码、token、鉴权头、用户输入、模型输出、工具参数/结果、文件内容和可直接识别用户的资料。
- Debug 日志也不得打印敏感信息；Release 日志不得包含响应体。记录错误时保留稳定错误码和必要上下文，不把原始响应或 token 放进异常消息。

**理由**：可观察性必须帮助定位问题而不扩大隐私面。先定义事件契约，才能避免同一动作出现不可比较的 ad-hoc 埋点。

### VI. Explicit States and Resilient Failure Handling

- 每个异步用户流程 MUST 明确至少这些状态：初始/加载、内容、空数据、刷新、离线缓存（如支持）、校验失败、权限拒绝、网络/传输失败、业务失败、未授权、取消和不可恢复存储失败。不是所有流程都要展示全部状态，但 Spec 必须标明适用项。
- 错误必须分层：输入校验、权限、传输、业务码、流终止、持久化和取消。用户看到可理解的文案；可重试错误提供有限且幂等的重试；取消是正常终态，不得伪装成失败。
- 未授权错误 MUST 触发统一的登出/重登路径并清理本地认证状态；不能只在当前页面吞掉。其他业务错误必须保留其业务语义。
- 重试、分页、上传、replay、数据迁移和 optimistic update 必须定义重复执行结果。任何"重试后可能产生重复数据/重复埋点"的方案不得直接实现。
- 空态、错误态、加载态和权限提示必须与文案、暗色/亮色（如适用）和不同屏幕尺寸一起验收。

**理由**：Agent 最容易只实现 happy path。把状态清单写进 Constitution，可避免功能"能跑但不能恢复"。

### VII. Tests Are Delivery Gates

- 行为变更 MUST 伴随自动化测试；测试不是实现之后可选的清理工作。纯文档/注释/格式变更可以不加测试，但需在任务或提交说明中标注。
- 协议和纯业务逻辑优先写确定性单测：解码、状态机、ID/日期处理、去重、校验、迁移和错误映射。
- 外部接口使用 contract fixtures、mock server 或 fake 实现；默认不得在单元测试中访问真实后端。线上 smoke test 只在 Spec 明确要求、凭据不入库且输出脱敏时执行。
- 不能运行某类测试（缺设备、缺依赖）时，必须明确列为未运行，不得继承历史结论。
- 完成前至少执行与变更相关的最小检查，并按任务范围执行项目当前工具链的完整基线（测试、lint、构建）；只报告当前机器实际跑过的命令和结果。

**理由**：回归很难靠人工代码阅读发现。自动化测试和真实命令记录是 Agent 可验证交付的硬门槛。

### VIII. Secure, Localized, Accessible by Default

- 禁止提交 token、凭据、签名密钥、`.env` 或任何机密配置。密钥必须使用系统级安全存储或受管密钥服务；不得把敏感数据放进明文偏好存储。
- 权限按需申请，不申请超出功能需要的宽权限。
- 所有用户可见文案进入统一的文案/资源管理，新增和修改必须同步检查全部支持的语言。禁止在业务代码中散落面向用户的硬编码字符串。
- 交互控件必须有可访问名称和可操作状态，触控目标满足平台最小尺寸；支持系统字体缩放和系统外观设置。

**理由**：安全、本地化和可访问性不是发布前补丁，而是功能的基本完成条件。

## Required Change Artifacts

用户可见功能完成时，变更目录至少包含：

```text
specs/<NNN>-<feature-slug>/
├── spec.md             # 用户故事、需求、验收、边界、成功标准
├── plan.md             # 技术上下文、架构、宪法检查、复杂度记录
├── research.md        # 有争议/外部依赖的决策记录（如需要）
├── data-model.md      # 数据、状态和迁移（如需要）
├── contracts/         # API、事件、埋点和测试 fixtures（如需要）
├── quickstart.md      # 可执行验收步骤
└── tasks.md           # 带故事标签、依赖和精确路径的任务
```

同时遵守：

- 影响用户可见范围、配置或验证状态时，更新 `README.md` 和相关模块文档。
- `tasks.md` 的每个任务包含故事标签（`[US1]`、`[Foundation]`、`[Polish]`）、准确文件路径、测试和依赖；实现后及时勾选，并记录当前机器的命令、日期、结果和遗留项。

## Governance

- 本 Constitution 优先于临时聊天指令、旧计划和未经记录的个人习惯。
- 根 `AGENTS.md` 解释 Agent 如何执行本 Constitution。两者冲突时，以本文件的原则为准，并在同一变更中修正文档。
- Constitution 的修改必须说明动机、影响范围、迁移要求和版本变化；原则新增或实质扩展升 Minor，删除/改义升 Major，澄清性修改升 Patch。修改 Constitution 时同步检查 Spec Kit 的 constitution template 和 Agent 指引。
- 每次评审至少检查：Spec 是否完整、API/埋点/异常/测试是否有契约、是否触及安全红线、实际验证是否可复现。未解释的原则违反阻塞交付。

**Version**: 1.0.0 | **Ratified**: 2026-08-14 | **Last Amended**: 2026-08-14
