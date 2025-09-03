Program Request Management
# Purpose

The Program Request Management module automates and standardizes the intake, assignment, prioritization, approval, and completion of job design programs. This process ensures:
Elimination of manual assignments.
Automatic assigning of requests to Engineers.
Transparency for all stakeholders.
Approvals based on service line and complexity matrix.
Timely notifications to Sales once a program is ready for pricing.
Full audit history of requests, reviews, approvals, and outcomes.

# Workflow Diagram

```mermaid 
flowchart TD
  A[Start: Program Request Submitted] --> B[System logs request<br/>Generate Program ID]
  B --> C{Client has Assigned Engineer?}
  C -- Yes --> D[Auto-assign to Assigned Engineer]
  C -- No --> E[Route to Manager Engineering for assignment]

  D --> F[Notify Assigned Engineer via email and Teams]
  E --> F

  F --> G{Off-hours or urgent?}
  G -- No --> H[Proceed with normal assignment]
  G -- Yes --> I[Reassign to On-Call Engineer and Notify]

  H --> J[Status: Assigned]
  I --> J
  J --> K[Create Review/Approval Task Shell empty until prioritized]
  K --> L[End handoff to Prioritization]


