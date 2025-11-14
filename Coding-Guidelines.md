# Coding Guidelines

> Goal: Focus on code-level standards (naming, async, error handling, return values, dependency injection, testability, logging, validation, etc.). Architectural layering and directory structure are intentionally omitted.

## 1. Dependency Injection & Visibility

| Item               | Standard                                                                    | Notes                                   |
| ------------------ | --------------------------------------------------------------------------- | --------------------------------------- |
| Injection approach | Prefer constructor; `[Inject]` only in UI components                        | Enables testing and easier replacements |
| Lifetime           | Page services / repositories: Scoped; pure computation / mapping: Singleton | Avoid unnecessary instantiation cost    |
| Visibility         | Members default to `private`; only expose `public` when required            | Prevent accidental misuse               |
| Abstraction        | Depend only on interfaces, never concrete types                             | Improves decoupling                     |

## 2. Async Standards

| Item                 | Standard                                           | Example                              |
| -------------------- | -------------------------------------------------- | ------------------------------------ |
| Method suffix        | Public async methods end with `Async`              | `LoadEmptyBinDataAsync`              |
| Initialization guard | Use a boolean to prevent concurrent initialization | `_dataInitialized`                   |
| State reset          | Use `try/finally` to restore `_isLoading`          | Form submit scenarios                |
| Cancellation         | Add `CancellationToken` to public async methods    | `UpdateBinInformationAsync(..., ct)` |
| Parallel fetch       | Use `Task.WhenAll` for combinable tasks            | Multi-source loading                 |

## 3. Error Handling & Return Values

| Item           | Standard                                               | Replace With                                         |
| -------------- | ------------------------------------------------------ | ---------------------------------------------------- |
| Catch scope    | Catch only at business entry points (submit/command)   | Preserve internal stack traces                       |
| Logging        | Structured logging instead of `Console.WriteLine`      | `logger.LogError(ex, "EmptyBin failed {BinId}", id)` |
| Return type    | Must express success/failure: `Result` or `Task<bool>` | Raw `Task` should be refactored                      |
| Error taxonomy | Distinguish business rule / validation / system        | Enables differentiated UI feedback                   |
| Retry strategy | Transient/timeouts handled by policy layer (Polly)     | Keep out of core business logic                      |

## 4. Naming

| Element        | Rule                                              | Notes                                     |
| -------------- | ------------------------------------------------- | ----------------------------------------- |
| Interface      | `I` prefix + business meaning                     | `IBinService`                             |
| Async method   | Verb + semantic + `Async`                         | `EmptyBinDataAsync`                       |
| ViewModel      | Domain + `ViewModel` suffix                       | `EmptyBinViewModel`                       |
| Private field  | Descriptive short name; `_` prefix optional       | `_isLoading` acceptable                   |
| Parameter      | Clear semantic; avoid ambiguous abbreviations     | `binInformationId` vs `binId` when needed |
| Event/delegate | Verb + target like `GetBinInformationByIdHandler` | Later may become interface                |

## 5. Method Signatures & Responsibility

| Item                  | Standard                                     | Notes                           |
| --------------------- | -------------------------------------------- | ------------------------------- |
| Single responsibility | Do one thing; separate read vs modify        | `Load` vs `Empty`               |
| Parameter object      | >4 parameters => request/command object      | Reduces long lists              |
| Defensive checks      | Null/range validation early                  | Throw domain exceptions         |
| Business entry        | Auth/validation only at service entry        | `BinService.EmptyBinDataAsync`  |
| Private helpers       | Isolate internal steps (e.g. zeroing fields) | `EmptyBin(BinInformation, ...)` |

## 6. ViewModel Usage

| Item           | Standard                                      | Notes                                  |
| -------------- | --------------------------------------------- | -------------------------------------- |
| Lightweight    | Only UI-needed fields                         | Current OK                             |
| No behavior    | No business methods                           | Pure data                              |
| Validation     | Add annotations only for user input scenarios | Not needed for Empty case              |
| Mapping source | Dedicated extension or mapping service        | `binInformation.ToEmptyBinViewModel()` |

## 7. Business Process (BinProcess Example)

| Item                  | Standard                                         | Notes                               |
| --------------------- | ------------------------------------------------ | ----------------------------------- |
| Pure logic            | No direct repository/service dependence          | Inject via delegates                |
| Immutability handling | Centralize state mutation in one private method  | Private `EmptyBin` zeroing fields   |
| Auditing              | Record `ModifiedUserName` + timestamp            | Add unified time source             |
| History               | Atomically create history objects inside process | Build `BinLoadHistory` then persist |
| Temp calculations     | Clear variable names (e.g. `rate`)               | Avoid magic numbers                 |
| Testability           | Replace delegates to mock external data          | Predictable outcomes                |

## 8. Repository Interface Standards

| Item                     | Standard                                           | Notes                     |
| ------------------------ | -------------------------------------------------- | ------------------------- |
| Naming                   | Verb + domain object + `Async` suffix              | `GetBinInformationAsync`  |
| Interface scope          | Avoid monolithic multi-domain interfaces           | Split query vs command    |
| Parameter simplification | Use parameter objects for complex operations       | HaulBlend methods         |
| Cancellation             | Add `CancellationToken` to long operations         | Enable abort              |
| Return model             | Return domain models / identifiers, not ViewModels | Maintain layer boundaries |

## 9. Logging & Auditing

| Item         | Standard                                             | Example                                                         |
| ------------ | ---------------------------------------------------- | --------------------------------------------------------------- |
| Structure    | Structured template + contextual properties          | `logger.LogInformation("EmptyBin {BinId} by {User}", id, user)` |
| Levels       | Info=normal, Warning=suspicious, Error=exception     | Classification aids search                                      |
| Correlation  | Capture `CorrelationId` / `OperationId`              | Cross-layer tracing                                             |
| Audit events | Publish events or call audit service for key actions | Empty / Transfer / Haul                                         |

## 10. Errors & Result Pattern

| Item                | Standard                                                         | Notes                      |
| ------------------- | ---------------------------------------------------------------- | -------------------------- |
| Result wrapper      | `IsSuccess` / `Errors` / `Value`                                 | Replace raw exception flow |
| Exception vs result | Predictable business failures => Result; unexpected => exception | Reduce exception noise     |
| Domain exceptions   | Use for rule violations (e.g. `BinLockedException`)              | Improve semantics          |
| Frontend message    | Include user-facing code/message in Result                       | Avoid leaking internals    |

## 11. Testing

| Type           | Focus                                          | Example                        |
| -------------- | ---------------------------------------------- | ------------------------------ |
| Unit (process) | State changes & history correctness            | `BinProcess.EmptyBin`          |
| Unit (service) | Repository call count & parameters             | `BinService.EmptyBinDataAsync` |
| Mapping        | Domain -> ViewModel consistency                | `ToEmptyBinViewModel`          |
| Exception      | Illegal states throw expected domain exception | Empty or locked bin            |
| Result         | Failure scenarios carry error codes            | No permission / Not found      |

## 12. Minimal Code Improvements

1. Pass caller-provided `emptyBinReason` in `BinService.EmptyBinDataAsync`.
2. Add `CancellationToken` to all public async methods.
3. Introduce `Result<T>` pattern replacing void `Task`.
4. Replace `Console.WriteLine` with structured logging.
5. Add null/state legality guard at start of `BinProcess.EmptyBin`.
6. Gradually migrate delegate handlers to interface dependencies.
7. Use semantic variable names (e.g. `blendToBaseRatio` over `rate`).
8. Unified time source via `IDateTimeProvider` for auditing.
9. Add invalid + boundary tests (e.g. quantity ~0.001).
10. Unified log context: `LogContext.PushProperty("BinId", id);`.

## 13. Delta vs Global Standards

| Global Item          | Current State                  | Needed Code Addition                             |
| -------------------- | ------------------------------ | ------------------------------------------------ |
| Result Pattern       | Not applied                    | Introduce `Result<T>` unified failure expression |
| Validation Pattern   | Not used here                  | Add FluentValidation if user input added         |
| CancellationToken    | Missing                        | Add to repository & service signatures           |
| Logging (Serilog)    | Console only                   | Inject `ILogger<T>` + structured context         |
| Async Initialization | Manual `_dataInitialized` flag | Consider lazy-load wrapper                       |

## 14. Quick File Index

| Item                     | File                                                        |
| ------------------------ | ----------------------------------------------------------- |
| Component sample         | `Pages/BulkPlant/RequestForm/EmptyBinForm.razor*`           |
| Service interface & impl | `Pages/BulkPlant/Services/IBinService.cs` / `BinService.cs` |
| Business process         | `BusinessProcess/BinProcess.cs`                             |
| Repository               | `Repositories/IBinInformationRepository.cs`                 |
| ViewModel                | `Pages/BulkPlant/_ViewModels/EmptyBinViewModel.cs`          |

## 15. Git Workflow & Commit Standards

| Item                  | Standard                                               | Example / Notes                         |
| --------------------- | ------------------------------------------------------ | --------------------------------------- |
| Branch naming         | `taskId-feature-name` (spaces auto -> `-` in some UIs) | `123-fix-for-wrong-header-on-scheduler` |
| Single responsibility | One feature/bug per branch                             | Avoid review complexity                 |
| TaskId presence       | Branch & commit message include task id                | Enables tracker automation              |
| Commit granularity    | Small semantic commits; one logical unit each          | Easier rollback/review                  |
| Commit message format | `#TaskId Description`                                  | `#1000 Implement list query`            |
| Content hygiene       | Exclude local config/temp files                        | Use `.gitignore`                        |
| PR timing             | After feature complete & local tests pass              | Run `dotnet test` + `dotnet format`     |
| PR description        | Motivation, summary, impact, test evidence             | Use template file                       |
| Rebase vs merge       | Prefer linear (rebase) if team agrees                  | Cleaner history for bisect              |
| Automation            | CI for build/test/format/security scan                 | Block merge on failure                  |

Minimal PR gates:

1. All unit tests pass
2. No formatting differences (after `dotnet format`)
3. Branch & commits contain task id
4. > =1 reviewer approval
5. No new high severity static analysis warnings

## 16. Database Naming & Operational Standards

| Item                  | Standard                                                 | Example / Notes                           |
| --------------------- | -------------------------------------------------------- | ----------------------------------------- |
| Table/column style    | Lowercase + digits, snake_case                           | `search_data`, `bin_load_history`         |
| Semantic clarity      | Avoid obscure abbreviations; maintain glossary if needed | `qty` only with glossary entry            |
| Primary key           | `<entity>_id` or unified `id` consistently               | `bin_information_id` / `id`               |
| Foreign key           | `<related_entity>_id`                                    | `product_haul_id`                         |
| Time columns          | Use `_utc` suffix for timezone clarity                   | `modified_utc`, `created_utc`             |
| Soft delete           | `is_deleted` (bit) instead of physical delete            | Default queries filter `is_deleted = 0`   |
| Status column         | Enum-like restricted domain                              | `status` = `active \| locked \| archived` |
| Index naming          | `ix_<table>_<column>`                                    | `ix_bin_load_history_bin_information_id`  |
| Unique constraint     | `uq_<table>_<column>`                                    | `uq_bin_information_code`                 |
| Composite index order | Filter columns first, sort columns later                 | `(bin_information_id, created_utc)`       |
| Default values        | Use DB time function for timestamps                      | `created_utc DEFAULT getutcdate()`        |
| Numeric precision     | Explicit DECIMAL precision                               | `DECIMAL(18,4)` for rates                 |
| NULL constraints      | Mark required columns `NOT NULL`                         | Data integrity                            |
| Comments              | Add table/column comments for key entities               | Data asset management                     |
| Migration files       | Atomic, one responsibility per migration                 | Easier rollback/review                    |

Minimal DB practices:

1. Naming follows lowercase snake_case.
2. All FK columns indexed.
3. Provide plan/data analysis before composite index creation.
4. No string-concatenated SQL (use parameters/repositories).
5. Batch large writes with configurable size & consider transaction boundaries.
6. History tables (e.g. `bin_load_history`) append-only; corrections via higher-level compensating records.

---

**Summary (Code Perspective):** EmptyBin code is readable in async state handling and responsibility separation, but lacks unified result expression, structured logging, cancellation tokens, and sufficient tests. Prioritize low-intrusion improvements (result pattern, logging, CT, parameter objects) before delegate replacement and domain exceptions to strengthen robustness & maintainability.

<!-- End English Full Translation -->

# 代码规范

> 目标：聚焦“代码级”规范（命名、异步、错误处理、返回值、依赖注入、可测试性、日志、验证等）。不再描述架构层级与目录结构。

## 1. 依赖注入与可见性

| 项         | 规范                                                | 说明                                 |
| ---------- | --------------------------------------------------- | ------------------------------------ |
| 注入方式   | 构造函数优先，其次 `[Inject]`（仅 UI 组件）         | 便于测试与替换实现                   |
| 作用域     | 页面服务/仓储使用 Scoped；纯计算/映射使用 Singleton | 避免不必要实例化成本                 |
| 可见性     | 成员默认 `private`; 仅必要时 `public`               | 减少意外滥用；避免“约定式前缀”强制化 |
| 不暴露实现 | 代码中只依赖接口，不依赖具体类                      | 提升解耦性                           |

## 2. 异步规范

| 项       | 规范                                         | 示例                                 |
| -------- | -------------------------------------------- | ------------------------------------ |
| 方法后缀 | 所有异步公开方法以 `Async` 结尾              | `LoadEmptyBinDataAsync`              |
| 加载保护 | 使用布尔标记防止重复并发初始化               | `_dataInitialized`                   |
| 状态恢复 | `try/finally` 保证 `_isLoading` 重置         | 表单提交场景                         |
| 取消支持 | 公开方法添加 `CancellationToken`（缺失需补） | `UpdateBinInformationAsync(..., ct)` |
| 并行获取 | 可组合任务用 `Task.WhenAll`                  | 多数据源加载                         |

## 3. 错误处理与返回值

| 项       | 规范                                        | 建议替换                                             |
| -------- | ------------------------------------------- | ---------------------------------------------------- |
| 捕获范围 | 仅业务入口（提交/命令）捕获异常             | 避免吞掉内部栈信息                                   |
| 记录方式 | 使用结构化日志而非 `Console.WriteLine`      | `logger.LogError(ex, "EmptyBin failed {BinId}", id)` |
| 返回类型 | 需能表达成功/失败：`Result` 或 `Task<bool>` | 现有 `Task` 应改造                                   |
| 错误分类 | 业务规则/验证/系统异常分级                  | 方便前端反馈差异化                                   |
| 重试策略 | 超时/瞬时失败可交由策略层（Polly）          | 非业务逻辑内部实现                                   |

## 4. 命名规范（代码层，不强制风格化前缀）

| 元素      | 规则                                             | 说明                                          |
| --------- | ------------------------------------------------ | --------------------------------------------- |
| 接口      | `I` 前缀 + 业务含义                              | `IBinService`                                 |
| 异步方法  | 动词 + 语义 + `Async`                            | `EmptyBinDataAsync`                           |
| ViewModel | 领域 + 后缀 `ViewModel`                          | `EmptyBinViewModel`                           |
| 私有字段  | 描述性短命名，不强制 `_` 前缀，但允许保留        | `_isLoading` 可接受                           |
| 参数名    | 语义清晰，避免缩写                               | `binInformationId` 而非 `binId`（如区分必要） |
| 事件/委托 | 使用动词+目标，如 `GetBinInformationByIdHandler` | 后续可改造为接口                              |

## 5. 方法签名与职责

| 项         | 规范                                   | 说明                            |
| ---------- | -------------------------------------- | ------------------------------- |
| 单一职责   | 方法只做一件事，不混合读取与修改       | `Load` vs `Empty` 分离          |
| 参数对象   | 超过 4 个参数改为命令/请求对象         | 减少长参数列表                  |
| 防御式编程 | 输入参数判空/范围校验                  | 提前抛出自定义异常              |
| 业务入口   | 只在入口层进行权限与合法性校验         | `BinService.EmptyBinDataAsync`  |
| 内部方法   | 私有辅助逻辑放入私有方法（如清空字段） | `EmptyBin(BinInformation, ...)` |

## 6. ViewModel 使用规范

| 项         | 规范                         | 说明                                   |
| ---------- | ---------------------------- | -------------------------------------- |
| 轻量化     | 只包含 UI 必需字段           | 当前实现符合                           |
| 不携带行为 | 不添加业务方法               | 保持纯数据载体                         |
| 验证       | 仅在用户输入场景添加数据注解 | Empty 场景不需要                       |
| 映射来源   | 专用转换扩展或映射服务       | `binInformation.ToEmptyBinViewModel()` |

## 7. 业务流程代码规范（以 BinProcess 为例）

| 项         | 规范                                   | 说明                         |
| ---------- | -------------------------------------- | ---------------------------- |
| 纯逻辑     | 不直接依赖仓储/外部服务                | 通过委托注入由外部提供       |
| 不变性处理 | 执行状态变更集中在一个私有方法         | `EmptyBin` 私有方法归零字段  |
| 审计       | 修改行为记录 `ModifiedUserName`/时间戳 | 需补充统一时间源             |
| 历史记录   | 在流程中原子生成对应历史对象           | 构建 `BinLoadHistory` 后提交 |
| 计算临时值 | 局部变量命名清晰（如 `rate`）          | 避免魔法数字                 |
| 可测试性   | 通过替换委托模拟外部数据               | 保持可预测性                 |

## 8. 仓储接口代码规范

| 项       | 规范                                   | 说明                     |
| -------- | -------------------------------------- | ------------------------ |
| 命名     | 动词 + 领域对象 + 后缀 `Async`         | `GetBinInformationAsync` |
| 职责聚合 | 单接口不宜承载过多领域（当前偏多）     | 考虑拆分查询与命令       |
| 参数简化 | 复杂操作使用参数对象封装               | 如 HaulBlend 相关方法    |
| 取消支持 | 每个长耗时方法添加 `CancellationToken` | 便于中断                 |
| 返回模型 | 返回领域模型或标识值，不混杂 ViewModel | 保持层次清晰             |

## 9. 日志与审计规范

| 项       | 规范                                        | 示例                                                            |
| -------- | ------------------------------------------- | --------------------------------------------------------------- |
| 日志结构 | 使用结构化模板 + 上下文字典                 | `logger.LogInformation("EmptyBin {BinId} by {User}", id, user)` |
| 级别划分 | Info=正常操作，Warning=业务可疑，Error=异常 | 分类利于检索                                                    |
| 关联标识 | 记录 `CorrelationId` / `OperationId`        | 便于跨层追踪                                                    |
| 审计事件 | 业务关键动作发布事件或调用审计服务          | Empty / Transfer / Haul                                         |

## 10. 错误与结果规范

| 项           | 规范                                        | 说明                  |
| ------------ | ------------------------------------------- | --------------------- |
| Result 模式  | 结果封装：`IsSuccess` / `Errors` / `Value`  | 替代裸异常流程        |
| 异常 vs 结果 | 业务可预期失败使用 Result；不可预期使用异常 | 降低异常膨胀          |
| 自定义异常   | 仅用于领域规则违背，如 `BinLockedException` | 提升语义性            |
| 前端消息     | Result 中附带用户可读错误码/消息            | UI 显示不暴露内部细节 |

## 11. 测试规范（代码层）

| 类型             | 关注点                       | 示例                           |
| ---------------- | ---------------------------- | ------------------------------ |
| 单元测试（流程） | 状态变更与历史记录正确性     | `BinProcess.EmptyBin`          |
| 单元测试（服务） | 仓储调用次数与参数正确       | `BinService.EmptyBinDataAsync` |
| 映射测试         | 领域 -> ViewModel 映射一致性 | `ToEmptyBinViewModel`          |
| 异常测试         | 非法状态抛出预期异常         | 空 bin 或锁定状态              |
| 结果测试         | 失败场景 Result 包含错误码   | 无权限 / 找不到资源            |

## 12. 最小代码改进建议（不涉及结构）

1. `BinService.EmptyBinDataAsync` 传递调用方提供的 `emptyBinReason`。
2. 为所有公开 async 方法添加 `CancellationToken`。
3. 引入通用 `Result<T>`（或已有模式）替换 `Task` 无返回。
4. 替换 `Console.WriteLine` 为结构化日志。
5. 在 `BinProcess.EmptyBin` 开头添加空值与状态合法性保护。
6. 将委托式 Handler 逐步迁移为接口依赖（利于发现未注册问题）。
7. 为计算类局部变量增加语义命名（如 `blendToBaseRatio` 而非 `rate`）。
8. 补充审计：操作时间使用统一 `IDateTimeProvider`。
9. 测试：增加 Invalid + Boundary 场景（数量接近 0.001 等）。
10. 日志上下文统一封装：`LogContext.PushProperty("BinId", id);`。

## 13. 与全局规范的代码层差异补充

| 全局规范条目       | 当前状态                    | 需代码层补充                          |
| ------------------ | --------------------------- | ------------------------------------- |
| Result Pattern     | 未落实                      | 引入 `Result<T>` 并统一失败表示       |
| Validation Pattern | 针对该用例未使用            | 若后续加入用户输入需 FluentValidation |
| CancellationToken  | 缺失                        | 增加到仓储与服务签名                  |
| Logging (Serilog)  | 未使用（Console）           | 注入 `ILogger<T>` + 结构化上下文      |
| 异步初始化         | 手工标记 `_dataInitialized` | 可优化为惰性加载封装方法              |

## 14. 快速文件索引（仅便于查阅规范对应代码）

| 项             | 文件                                                        |
| -------------- | ----------------------------------------------------------- |
| 组件代码示例   | `Pages/BulkPlant/RequestForm/EmptyBinForm.razor*`           |
| 服务接口与实现 | `Pages/BulkPlant/Services/IBinService.cs` / `BinService.cs` |
| 业务流程代码   | `BusinessProcess/BinProcess.cs`                             |
| 仓储接口       | `Repositories/IBinInformationRepository.cs`                 |
| ViewModel      | `Pages/BulkPlant/_ViewModels/EmptyBinViewModel.cs`          |

## 15. Git 操作与代码提交规范

| 项              | 规范                                              | 示例 / 说明                                                                                               |
| --------------- | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 分支命名        | `任务号-功能名称`（工具可自动将空格转为`-`）      | `123-fix-for-wrong-header-on-scheduler`；在 VS Code 可输入含空格：`123 fix for wrong header on scheduler` |
| 单一职责        | 一个分支仅开发一个功能/缺陷修复                   | 避免“大杂烩”增加审查复杂度                                                                                |
| 任务号前置      | 分支与提交信息均需包含任务号                      | 便于自动化追踪（Jira / Azure Boards）                                                                     |
| 提交粒度        | 语义化、小步提交；每次提交一个逻辑单元            | 方便回滚与代码审查                                                                                        |
| 提交信息格式    | `#任务号 功能名称`                                | `#1000 完成列表查询`                                                                                      |
| Commit 内容     | 不包含无关文件（本地配置/临时文件）               | 使用 `.gitignore` 控制                                                                                    |
| PR 时机         | 功能完成且本地测试通过后创建 PR                   | 先 `dotnet test` + `dotnet format`                                                                        |
| PR 描述         | 包含：动机、变更摘要、影响范围、测试证明          | 模板可在 `.github/pull_request_template.md` 统一                                                          |
| Rebase vs Merge | 主干保持线性历史优先（可使用 rebase），视团队约定 | 减少历史分叉，便于 bisect                                                                                 |
| 自动检查        | 启用 CI：构建、测试、格式化、漏洞扫描             | 失败阻止合并                                                                                              |

最小门禁（PR 必须满足）：

1. 所有单元测试通过
2. 无格式化差异（已执行 `dotnet format`）
3. 分支与提交均带任务号
4. 评审者至少 1 人通过
5. 无新增高严重级别静态分析告警

## 16. 数据库命名与操作规范

| 项               | 规范                                           | 示例 / 说明                               |
| ---------------- | ---------------------------------------------- | ----------------------------------------- |
| 表命名风格       | 大驼峰命名法(英文单词首字母大写+数字)          | `SearchData`, `BinLoadHistory`            |
| 系统字段命名风格 | 蛇形命名法(全小写英文+数字，单词用 `_` 分隔)   | `search_data`, `bin_load_history`         |
| 业务字段命名风格 | 大驼峰命名法                                   | `search_data`, `bin_load_history`         |
| 语义清晰         | 避免生僻缩写，必要时在文档列出缩写表           | `qty` -> 若必须使用需在术语表说明         |
| 主键命名         | 统一使用 `<实体>_id` 或单列 `id`（保持一致性） | `bin_information_id` / `id`               |
| 外键命名         | `<关联实体>_id`                                | `product_haul_id`                         |
| 时间列命名       | 使用 `_utc` 标识时区                           | `modified_utc`, `created_utc`             |
| 状态列           | 枚举使用 `status` + 受限值域（参考文档）       | `status` = `active \| locked \| archived` |
| 索引命名         | `ix_<表名>_<列>`                               | `ix_bin_load_history_bin_information_id`  |
| 唯一约束         | `uq_<表名>_<列>`                               | `uq_bin_information_code`                 |
| 复合索引顺序     | 频繁过滤列在前，排序列后                       | `(bin_information_id, created_utc)`       |
| 默认值           | 使用数据库默认时间函数统一时间来源             | `created_utc DEFAULT getutcdate()`        |
| 空间/数值精度    | 定义明确 DECIMAL 精度，避免隐式转换            | `DECIMAL(18,4)` for rates                 |
| NULL 约束        | 能明确必填的列设为 `NOT NULL`                  | 提升数据完整性                            |
| 注释             | 关键表/列添加注释（元数据）                    | 便于数据资产管理                          |
| 迁移文件         | 原子化，每次迁移一个责任变更                   | 便于回滚与审查                            |

最小数据库实践：

1. 表与列命名遵循大驼峰命令规则(系统字段除外，如 `id`, `created_utc`, `updated_utc`)。
2. 所有外键列必须建立索引。
3. 复合索引建立前提供执行计划或基准数据分析。
4. 禁止在应用层构造拼接 SQL（使用参数化 / 仓储接口）。
5. 大批量写入需分批（批次大小可配置）并考虑事务边界。
6. 涉及历史记录表（如 `BinLoadHistory`）只允许追加，不做更新；更改通过更高层逻辑补偿记录。

---

**总结（代码视角）：** EmptyBin 相关代码在异步状态管理与职责分离上基本可读，但缺乏统一的结果表达、结构化日志、取消令牌与测试保障。建议优先做“低侵入”改造（返回值模式、日志、CT、参数对象），再考虑委托替换与领域异常完善，以提高代码的健壮性与可维护性。
