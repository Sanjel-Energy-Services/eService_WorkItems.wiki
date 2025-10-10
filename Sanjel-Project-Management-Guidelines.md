# Sanjel 项目管理（中文）
## 1.Sanjel任务驱动的动态资源管理组织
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
    C[项目经理👩‍💻<br>Alex_陈信利 / Baiwenjie1990_白文杰<br>计划管理 · 资源调度 · 进度协调]:::pm
    D[技术负责人👨‍💻<br>Bela_赵宝红 / Taoqf_陶秋峰<br>架构设计 · 代码审查 · CI/CD质量]:::leader
    E[开发工程师 👩‍💻<br>Bela_赵宝红 / Taoqf_陶秋峰/Zhangyuan5_张院 / ShwanHub_邵保卫 / Julia 等<br>模块开发 · 单元测试&集成测试]:::dev
    F[业务分析师（BA）📊<br>Sandyyangchen_杨晨<br>需求收集 · 用例设计 · 业务验证测试]:::ba
    G[客户验收测试 ✅<br>反馈验证 · 持续改进]:::test

    %% 关系定义
    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G

    %% 工作流方向
    B --> A
    C --> A
    D --> A
    E --> A
    F --> A
    G --> A

```

## 2. 角色职责详细说明
### 2.1 Adam - 项目总架构师
- 核心职责：技术决策最终审批、架构标准制定、项目交付验收

- 具体工作：

  - 审批系统架构设计方案

  - 制定技术标准和开发规范

  - 最终代码合并审批

  - 项目里程碑验收确认

  - 技术风险评估和管理

### 2.2 项目经理
- 核心职责：项目整体管理、资源协调、进度跟踪

- 具体工作：

  - 制定项目计划和排期

  - 管理GitHub Projects看板

  - 组织每日站会和评审会议

  - 资源分配和团队协调

  - 风险管理和问题管理

### 2.3 技术负责人_架构师
- 核心职责：技术架构设计、代码质量保障、团队技术指导

- 具体工作：

  - 系统架构设计和文档编写

  - 代码审查（Pull Request Review）

  - CI/CD流水线维护和优化

  - 自动化测试框架设计

  - 技术问题解决指导

### 2.4 开发工程师
- 核心职责：功能开发、代码实现、单元测试、集成测试

- 具体工作：

  - 功能模块开发和实现

  - 编写单元测试和集成测试

  - 解决分配的GitHub Issues

  - 代码优化和性能调优

  - 技术文档编写

### 2.5 BA业务分析师
- 核心职责：需求分析、业务验证、测试用例设计

- 具体工作：

  - 需求收集和分析

  - 用户故事和验收标准编写

  - 业务验证测试执行

  - 测试用例设计和维护

  - 客户需求沟通协调

 
## 3. 每日工作流程
### 3.1 每日站会（腾讯会议，30分钟）
- 时间：工作日早上10:30-11:00

- 参会人员：全体项目成员

- 会议结构：
```text
10:30-11:32 项目经理开场，同步整体进度
10:33-10:55 各成员轮流汇报（每人3分钟）
10:55-11:00 问题协调和今日重点安排
```

### 3.2 成员汇报模板：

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
## 4. GitHub任务管理和工作流程
参考 [GitHub 任务管理规范 ](https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki/Sanjel-GitHub-Issues--Management--Guidelines)