# GitHub Task Analysis and Management Flowchart
```mermaid
graph TD
    A[Claim or Assign Task] --> B[Analyze and Evaluate Task]
    B --> C{Does the task need to be split?}
    C -- Yes --> D[Split Task]
    D --> E[Create Subtasks]
    E --> F[Create sub-issue or Add existing issue]
    F --> G[Fill Subtask Information]
    G --> H[Iteration, Estimate Hours, Remain Hours, Category...]
    C -- No --> I[Fill Task Information]
    I --> J[Iteration, Estimate Hours, Remain Hours, Category...]
    J --> K{Does the task require hours?}
    H --> K{Does the task require hours?}
    K -- Yes --> L[Category as Task]
    K -- No --> M[Category as Summary]
    L --> N[Select Repository Publish  Convert to Issue]
    M --> N[Select Repository Publish  Convert to Issue]
    N --> O[Task Analysis Completed]
```
#  GitHub 月度每日早会任务管理
```mermaid
graph TD
    A[每月1日创建本月早会任务Ticket 名称如:Feb 2025 meetings.  ] --> B[填写该ticket的如下信息: Iteration, Estimate Hours, 0, Remain Hours, Category 为 Misc]
    B --> C{参加每日早会}
    C -- 不参加 --> J[不用登记工时和任务信息]
    J -- 第二日 --> C{参加每日早会}
    C -- 参加 --> D[What was completed yesterday?]
    C -- 参加 --> E[ What is planned for today?]
    C -- 参加 --> F[Any issues or blockers?]
    D --> G[每日StandUp会议后填写任务工时信息和讨论内容]
    E --> G[每日StandUp会议后填写任务工时信息和讨论内容]
    F --> G[每日StandUp会议后填写任务工时信息和讨论内容]
    G --> H{结束早会}
    G --> C{参加每日早会}
    H --> I[每月清理任务]
```