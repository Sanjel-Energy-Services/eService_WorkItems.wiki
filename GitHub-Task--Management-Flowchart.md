# GitHub Task Analysis and Evaluate Flowchart
```mermaid
graph TD
    A[Claim or Assign Task] --> B[Analyze and Evaluate Task]
    B --> C{Does the task need to be split?}
    C -- Yes --> D[Split Task]
    D --> E[Create Subtasks]
    E --> F[Create sub-issue or Add existing issue]
    F --> G[Fill Subtask Information]
    G --> H[Fill in the ticket details: Iteration, Estimate Hours, Remain Hours, Category...]
    C -- No --> I[Fill Task Information]
    I --> J[Fill in the ticket details: Iteration, Estimate Hours, Remain Hours, Category...]
    J --> K{Does the task require hours?}
    H --> K{Does the task require hours?}
    K -- Yes --> L[Category as Task]
    K -- No --> M[Category as Summary]
    L --> N[Select Repository Publish  Convert to Issue]
    M --> N[Select Repository Publish  Convert to Issue]
    N --> O[Task Analysis Completed]
```

# GitHub Monthly Daily Standup Task Management Flowchart
```mermaid
graph TD
    A[On the 1st of each month, create a monthly stand-up meeting ticket e.g., Feb 2025 meetings] --> B[Fill in the ticket details: Iteration, Estimate Hours , Remain Hours, Category as Misc]
    B --> C{Attend daily stand-up meetings}
    C -- Not attending --> J[No need to log work hours or task details]
    J -- Next day --> C{Attend daily stand-up meetings}
    C -- Attending --> D[What was completed yesterday?]
    C -- Attending --> E[What is planned for today?]
    C -- Attending --> F[Any issues or blockers?]
    D --> G[Log work hours and discussion details after the stand-up meeting]
    E --> G[Log work hours and discussion details after the stand-up meeting]
    F --> G[Log work hours and discussion details after the stand-up meeting]
    G --> H{End stand-up meeting}
    G --> C{Attend daily stand-up meetings}
    H --> I[Monthly ticket cleanup]
```

#  GitHub Pull Request Process Flowchart
```mermaid
graph TD
    subgraph Pull Request Process
        A[创建任务分支] -->|新功能/大版本| B[基于 develop 分支创建]
        A -->|Bug修复/小改进| C[基于 release 分支创建]
        B & C --> D[实现变更并更新 ReleaseData.cs]
        D --> E[创建 Pull Request]
        E --> F[添加审查者]
        E --> G[关联任务 closes #<task_num>]
        E --> H[自动触发构建和测试]
        H --> I{测试通过?}
        I -->|否| J[修复测试/代码]
        J --> H
        I -->|是| K{审查通过?}
        K -->|否| L[处理审查意见]
        L --> K
        K -->|是| M{目标分支是 release→develop?}
        M -->|是| N[普通合并]
        M -->|否| O[Squash and Merge]
        N & O --> P[删除分支]
        P --> Q[自动部署到 Dev/Pre-UAT]
    end

    classDef decision fill:#f9f,stroke:#333,stroke-width:2px;
    classDef action fill:#bbf,stroke:#333,stroke-width:2px;
    classDef subprocess fill:#f96,stroke:#333,stroke-width:2px;
    class I,K,M decision;
    class A,B,C,D,E,F,G,H,J,L,N,O,P,Q action;
    class Pull_Request_Process,Release_Process subprocess;
```