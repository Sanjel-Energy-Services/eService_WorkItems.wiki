# Sanjel 项目管理（中文）
## 1.Sanjel项目组织架构
```mermaid
graph TD
    %% 样式定义
    classDef chief fill:#f8d7da,stroke:#c9302c,stroke-width:2px,color:#000,font-weight:bold
    classDef pm fill:#ffeeba,stroke:#ffdf7e,stroke-width:2px,color:#000,font-weight:bold
    classDef leader fill:#cce5ff,stroke:#004085,stroke-width:2px,color:#000,font-weight:bold
    classDef dev fill:#d4edda,stroke:#155724,stroke-width:2px,color:#000
    classDef ba fill:#e2e3e5,stroke:#6c757d,stroke-width:2px,color:#000
    classDef test fill:#f5c6cb,stroke:#721c24,stroke-width:2px,color:#000

    %% 中心节点 - 动态任务中心
    A[🔄 动态任务中心<br> Issue Board / 项目看板 <br>任务分配 · 状态跟踪 · 协作驱动]

    %% 核心角色
    B[Adam<br>总架构师 🧭<br>技术总控 / 任务发布 / 交付验收]:::chief
    C[项目经理组<br>Alex / Baiwenjie1990<br>计划管理 · 资源调度 · 进度协调]:::pm
    D[技术负责人组<br>Bela / Taoqf<br>架构设计 · 代码审查 · CI/CD质量]:::leader
    E[开发工程师池 👩‍💻👨‍💻<br>Zhangyuan5 / ShwanHub / Julia 等<br>模块开发 · 单元&集成测试]:::dev
    F[业务分析师（BA）📊<br>Sandyyangchen<br>需求收集 · 用例设计 · 业务验证]:::ba
    G[客户验收测试 ✅<br>反馈验证 · 持续改进]:::test

    %% 关系定义
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G

    %% 工作流方向
    F --> A
    B --> A
    D --> A
    E --> A
    A --> G

```
## 2.组织人员角色分工
```mermaid
graph LR
    %% 定义节点样式
    classDef chief fill:#f8d7da,stroke:#c9302c,stroke-width:2px,color:#000,font-weight:bold
    classDef pm fill:#ffeeba,stroke:#ffdf7e,stroke-width:2px,color:#000,font-weight:bold
    classDef leader fill:#cce5ff,stroke:#004085,stroke-width:2px,color:#000,font-weight:bold
    classDef dev fill:#d4edda,stroke:#155724,stroke-width:2px,color:#000
    classDef ba fill:#e2e3e5,stroke:#6c757d,stroke-width:2px,color:#000
    classDef test fill:#f5c6cb,stroke:#721c24,stroke-width:2px,color:#000

    %% 顶层
    A[Adam <br>项目总架构师<br>任务发布 / 交付验收 / 技术总控]:::chief

    %% 第二层
    B[Alex （陈信利）、Baiwenjie1990（白文杰） <br>项目经理 📋<br>计划管理 / 沟通协调 / 资源调度等]:::pm
    A --> B

    %% 第三层 - 两个项目小组 Leader
    C1[Bela（赵宝红） <br>01 项目组Leader 🧱<br>架构设计 / 代码审查 / CI/CD质量保障等]:::leader
    C2[Taoqf（陶秋峰）<br>02 项目组Leader 🧱<br>架构设计 / 代码审查 / CI/CD质量保障等]:::leader
    B --> C1
    B --> C2

    %% 第四层 - 组1成员
    D1[Bela（赵宝红） 、Zhangyuan5（张院） 、ShwanHub（邵保卫） <br>开发工程师 👨‍💻 <br>模块开发 / 单元+集成测试]:::dev
    D2[Sandyyangchen（杨晨） <br>（业务分析师）  📊<br>需求收集 / 用例设计 / 验证测试]:::ba
    D3[客户验收测试 ✅<br>系统验收 / 反馈验证]:::test
    C1 --> D1
    C1 --> D2
    C1 --> D3

    %% 第四层 - 组2成员
    E1[Taoqf（陶秋峰）、Julia（xyj-3） <br>开发工程师 👩‍💻<br>模块开发 / 单元+集成测试]:::dev
    E2[Sandyyangchen（杨晨） <br> BA（业务分析师） 📈<br>需求收集 / 用例设计 / 验证测试]:::ba
    E3[客户验收测试 ✅<br>系统验收 / 反馈验证]:::test
    C2 --> E1
    C2 --> E2
    C2 --> E3

```

## 3. 角色职责详细说明
### 3.1 Adam - 项目总架构师
- 核心职责：技术决策最终审批、架构标准制定、项目交付验收

- 具体工作：

  - 审批系统架构设计方案

  - 制定技术标准和开发规范

  - 最终代码合并审批

  - 项目里程碑验收确认

  - 技术风险评估和管理

### 3.2 项目经理
- 核心职责：项目整体管理、资源协调、进度跟踪

- 具体工作：

  - 制定项目计划和排期

  - 管理GitHub Projects看板

  - 组织每日站会和评审会议

  - 资源分配和团队协调

  - 风险管理和问题管理

### 3.3 项目小组leader（架构师）
- 核心职责：技术架构设计、代码质量保障、团队技术指导

- 具体工作：

  - 系统架构设计和文档编写

  - 代码审查（Pull Request Review）

  - CI/CD流水线维护和优化

  - 自动化测试框架设计

  - 技术问题解决指导

### 3.4 开发工程师
- 核心职责：功能开发、单元测试、代码实现

- 具体工作：

  - 功能模块开发和实现

  - 编写单元测试和集成测试

  - 解决分配的GitHub Issues

  - 代码优化和性能调优

  - 技术文档编写

### 3.5 BA业务分析师
- 核心职责：需求分析、业务验证、测试用例设计

- 具体工作：

  - 需求收集和分析

  - 用户故事和验收标准编写

  - 业务验证测试执行

  - 测试用例设计和维护

  - 客户需求沟通协调

 
## 4. 每日工作流程
### 4.1 每日站会（腾讯会议，30分钟）
- 时间：工作日早上10:30-11:00

- 参会人员：全体项目成员

- 会议结构：
```text
10:30-11:32 项目经理开场，同步整体进度
10:33-10:55 各成员轮流汇报（每人3分钟）
10:55-11:00 问题协调和今日重点安排
```

### 4.2 成员汇报模板：

```text
### 昨日完成
- 完成Issue #123 用户登录功能
- 修复Bug #45 数据验证问题

### 今日计划
- 开始开发Issue #124 用户注册功能
- 代码审查PR #67

### 阻塞问题
- 需要BA确认用户注册流程细节
- 环境配置问题影响测试
```
## 5. GitHub工作流程和任务管理 
参考 [GitHub 任务管理流程图 ](https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki/GitHub-Task--Management-Flowchart)