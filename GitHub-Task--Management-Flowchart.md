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
flowchart TD
    A[Create a branch for your task] --> B[Name branch with meaningful name, e.g., '123-fix-for-wrong-header-on-scheduler']
    B --> C[Implement changes in your branch]
    C --> D[Add task note to 'ReleaseData.cs']
    D --> E[Create a pull request on GitHub targeting the correct branch]
    E --> F[Add reviewers in the top right section]
    F --> G[Add task to Development section or write 'closes #<task_num>']
    G --> H[PR triggers build and tests automatically]
    H --> I{Are tests passing and code reviewed?}
    I -->|Yes| J{Is PR from 'release' to 'develop'?}
    J -->|Yes| K[Plain Merge to keep history consistent]
    J -->|No| L[Squash and Merge if multiple commits]
    K --> M[Delete your branch after merging]
    L --> M
    I -->|No| N{Are there reviewer comments?}
    N -->|Yes| O[Fix comments in your branch and push changes]
    O --> H
    N -->|No| P{Are tests failing?}
    P -->|Yes| Q[Fix tests or implementation]
    Q --> H
    P -->|No| J
    M --> R[Merge to develop/release triggers build and deploy to Dev/Pre-UAT]
    R --> S[Additional actions needed for Test/UAT deployment]
```