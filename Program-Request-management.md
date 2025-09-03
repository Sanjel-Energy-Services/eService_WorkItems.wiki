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
## Request Intake & Assign Program Request to Engineer
**User Story – Request Intake & Assignment**

As a Sales/Client/Dispatch user
I want to submit a program request into the system and have it automatically assigned to the correct Engineer (or on-call/manager if needed)
So that I don’t need to manually chase assignments and the right Engineer gets notified instantly.

**Acceptance Criteria**

Given I am a Sales/Client/Dispatch user

When I submit a new program request with all required details

Then the system must:

Generate a unique Program ID

Log the request into the audit history

Auto-assign to the client’s assigned Engineer if mapping exists

If no mapping exists, assign to Manager–Engineering for routing

If submitted off-hours and urgent, route to On-Call Engineer

Send a notification (email + Teams) to the assigned Engineer

Update request status to Assigned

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

```


## Prioritization
**User Story – Prioritization**

As an Engineer
I want the system to calculate a priority and approval route for my assigned program based on due date and complexity matrix
So that I know the SLA and approval path I need to follow.

**Acceptance Criteria**

Given I am the assigned Engineer

When I open the assigned program request

Then the system must:

Display the due date (entered by requester or validated)

Calculate Complexity Score using the matrix (multi-job, multi-color, risk, etc.)

Derive a priority level (P1/P2/P3) based on due date + score

Display the color category (Green, Yellow, Red, Black)

Generate a Review/Approval Plan that defines:

Which roles must review/approve

The sequence of approvals

SLA timers for each step

Notify the Engineer + Manager of the assigned priority and approval route
```mermaid 
flowchart TD
 A[Input: Assigned Program] --> B[Capture/Validate Due Date]
  B --> C[Calculate Complexity Score via Complexity Matrix using inputs: multi-job, multi-color, risks]
  C --> D[Set Priority P1/P2/P3 based on Due Date and Score]
  D --> E[Populate Review/Approval Plan Template including required roles, sequence, and SLAs]
  E --> F[Notify Engineer and Manager: Priority and required approvals]
  F --> G[End handoff to Review and Approval]

```


## Review & Approval (Color-Matrix Driven)

**User Story – Review & Approval (Color-Matrix Driven)**

As an Approver (Peer Reviewer, Manager, Ops Exec, Sales Exec)
I want to receive a notification with direct access to the program document
So that I can review and record my decision based on the complexity (color-coded) approval path.

**Acceptance Criteria**

Given a program request has entered the Review & Approval workflow

When the system assigns me a review/approval task

Then the system must:

Send me a notification (email + Teams card)

Provide direct access to the document (in-app viewer or signed link)

Show the program ID, client, due date, and SLA timer

Allow me to take an action: Approve, Reject, Request Changes

Capture my decision, comments, timestamp, and identity

If approved: advance to the next approver in the route

If rejected/changes requested: notify the Engineer + Manager for rework

Once all required approvals are completed, update status to Approved

Matrix Logic Examples

Green = Peer Review or Engineer self-approval

Yellow = Peer Review + Engineering Manager approval

Red = Peer Review + Engineering Manager + Operations Executive

Black = Sales Executive + Operations Executive (sequential)

```mermaid 
flowchart TD
 A[Input: Priority + Review Plan] --> B{Color from Matrix?}
   B -- Green --> C1[Peer Review]
   B -- Yellow --> C2[Peer Review + Eng. Manager Approval]
   B -- Red --> C3[Peer Review + Eng. Manager Approval + Ops Exec Approval]
   B -- Black --> C4[Sales Exec Approval -> Ops Exec Approval sequentially]

  %% Document access decision (applies to every approval step)
   C1 --> D{How will approver access the document?}
   C2 --> D
   C3 --> D
   C4 --> D

   D -- In-App Viewer --> E[Open document in New App<br/>role-based access, watermark/lock]
   D -- External Link --> F[Open link to source SharePoint/eProgram/PumpingPDF<br/>signed URL + permissions check]

   E --> G[Reviewer/Approver Records Decision<br/>Approve/Reject/Request changes]
   F --> G

  %% Notifications per assignment and decision
   G --> H{Decision?}
   H -- Approve --> I[Advance to next required approver<br/>if any; Notify next approver]
   H -- Reject/Changes --> J[Notify Engineer + Manager; track rework; loop back]

   I --> K{More approvals required?}
   K -- Yes --> L[Assign next approval task + Notify assignee]
   L --> D
   K -- No --> M[All approvals complete]

   M --> N[Status: Approved]
   J --> O[Rework in Progress]

   N --> P[End handoff to Completion & Sales Notify]

```

## Completion & Sales Notification (per Client’s Assigned Rep)
**User Story – Completion & Sales Notification**

As an Assigned Sales Representative
I want to be notified when a program is approved and completed
So that I can proceed with client pricing and next steps without delay.

**Acceptance Criteria**

Given a program request has been approved by all required reviewers

When the Engineer publishes the final deliverable package

Then the system must:

Freeze and version the approved package

Publish to the official repository (eProgram/PumpingPDF or App repo)

Notify the Assigned Sales Rep with:

Program ID, client, completion timestamp

Link to final deliverable

SLA compliance info (if applicable)

If no assigned Sales Rep exists, notify the Sales Manager for routing

Optionally notify the Client (per policy)

Update request status to Completed

Record distribution list in audit trail
```mermaid
flowchart TD
 A[Input: Status = Approved] --> B[Engineer finalizes deliverable package]
  B --> C[Publish to Operations location]
  C --> D[Resolve Review tasks; freeze version; update audit]
  D --> E{Client has an Assigned Sales Rep?}
  E -- Yes --> F[Notify Assigned Sales Rep: ready for pricing + links]
  E -- No --> G[Notify Sales Manager for routing + tag to client]
  F --> H[Optionally notify Client if policy allows]
  G --> H
  H --> I[Status: Completed; record distribution list]
  I --> J[End]

```



