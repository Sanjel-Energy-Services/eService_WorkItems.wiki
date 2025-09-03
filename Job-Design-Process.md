### Current Process (AS IS) Summary 


```mermaid  
flowchart TD
   
    A["Receive email from Sales"] --> B["Acknowledge job request"]
    B --> C["Analyze Stick Diagram for required information"]
    C --> D["Open Job Design Template"]
    D --> E["Enter Stick Diagram info into Template"]
    E --> F["Search Lab Database for Required Blends"]
    F --> G{"Is updated pilot testing required?"}
    G -- Yes --> H["Create Test Request"]
    G -- No --> I["Skip Test Request"]
    H --> J["Enter Blends and Performance Data into Template"]
    I --> J
    J --> K{"Are procedures updated?"}
    K -- Yes --> L["Update Procedures"]
    K -- No --> M["Skip Procedure Update"]
    L --> N["Update Pricing as directed by Sales"]
    M --> N
    N --> O["Submit for Peer Review"]
    O --> P["Submit for Final Approval"]
    P --> Q["Approved"]
    

```
### Current Process (AS IS) Expanded 

```mermaid 
flowchart TD

%% Intake
A[Start] --> B[Receive Request - Via Email]
B --> C[Acknowledge Received]
C --> D{Enough Info?}
D -- No --> E[Request More Info] --> C
D -- Yes --> F[Open Template]

%% Template Flow
F --> G{Type of Template}
G -- Similar --> H{Similar Enough?}
H -- Yes --> I[Modify/Update Well Data]
H -- No --> J[Input Client/Well/Contact Info]
I--> K
G -- New --> J

J --> K{Area History Available?}
K -- No --> L[Gather More Info via SMEs]
L --> M[Review Blend Data Based on Well Parameters]
K -- Yes --> M

M --> N{Blend Data Available?}
N -- No --> O[Test Request]
O --> P{Does Blend Meet Specs?}
P -- No --> O
P -- Yes --> Q[Update Results]
N -- Yes --> R{Are Blend Properties Adequate?}
R -- No --> O
R -- Yes --> Q

Q --> S[Input Blend Data]
S --> T[Update Procedures]

%% Complexity and Simulation
T --> U[Update & Confirm Complexity Matrix Score]
U --> V{Simulation Required?}
V -- Yes --> W[Create Simulation]
W --> X[Update Procedures]
V -- No --> X

%% Costing
X --> Y{CS Approves Pricing?}
Y -- No --> Z[Perform Cost Analysis]
Z --> AA[Set Pricing - PC/PR/Discount]
AA --> AB[Update Complexity Matrix Score]
Y -- Yes --> AC[Create PDF]
AB --> AC

%% Review
AC --> AD[Review Job Design and Complexity Matrix]
AD --> AE{Job Design Correct?}
AE -- No --> AF[Modify/Revise Program] --> AC
AE -- Yes --> AG[Create Import File]

%% Submission
AG --> AH[Open eProgram]
AH --> AI[Import Program]
AI --> AJ{Import Ready?}
AJ -- No --> AK[Modify Program] --> AI
AJ -- Yes --> AL[Save PDF in Ops Folder]
AL --> AM[Email Client/CS]

%% CWOP / Updates
AM --> AN[Create CWOP Document]
AN --> AO{Job Design Update Required?}
AO -- Yes --> AF
AO -- No --> AP[End]

```


### Future Process (TO BE)

```mermaid 
flowchart TD
    
    subgraph "Program Request Management"
        A[Receive Program Request FreshService or a different App] --> B [Assign Program Request to Engineer]
        B --> C[Prioritize Program]
        C --> D[Review & Approval and Send Acknowledgement Notification to Sales]
    end

    subgraph "Job Design Initialization"
        D --> E[Import Stick Diagram using Integration Tool - e.g. Relay,Airtable e.t.c]
        E --> F[Extract & Populate Well Info - OH, Casing, Formation, etc.]
        F --> G[Auto-generate Well Diagram & Populate Template]
    end

    subgraph "Simulation Integration"
        G --> H{Simulation or Job Design First?}
        H -- "Start with Cementics Simulation" --> I[Run Simulation in Cementics]
        I --> J[Export Simulation Output for Job Design Tool]
        H -- "Start with Job Design" --> K[Build Initial Job Design]
        K --> L[Export Data to Cementics for Simulation]
        J --> M[Merge Data into Final Job Design Template]
        L --> M
        M --> N[Confirm Data Roundtrip Completeness]
    end

    subgraph "Design Development"
        N --> O[Pull Blends from Lab DB via Blend Selection Interface]
        O --> P{Is Blend Too Old?}
        P -- Yes --> Q[Auto-trigger Pilot Test Request]
        P -- No --> R[Use Existing Blend]
        Q --> S[Notify Lab of Upcoming Work]
        R --> S
        S --> T[Auto-fill Performance & Lab Blend ID in Template]
        T --> U[Run Volume & XS Calculations Automatically]
        U --> V[Add Well-specific Procedures, Key Instructions]
        V --> W[Apply Area-Specific or Client-Specific Procedures]
    end

    subgraph "Review & Approval"
        W --> X[Determine Review Level Based on CM Score]
        X --> Y{CM Score Color?}
        Y -- Green --> Z[Peer Review]
        Y -- Yellow --> AA[Manager Review]
        Y -- Red/Black --> AB[Manager & SLT Approval]
        Z --> AC[Approve Program in FreshService or Teams or the New app]
        AA --> AC
        AB --> AC
    end

    subgraph "Costing & Client Output"
        AC --> AD[Push Program to Costing Tool - Optional Integration]
        AD --> AE[Sales Team Updates Pricing]
        AE --> AF[Auto-generate Client Facing Document]
        AF --> AG[Select Document Type: Product Summary, Procedure, etc.]
        AG --> AH[Send Document to Client]
    end

    subgraph "Forecast & Reporting"
        AC --> AI[Link Program to Sales & Ops Forecast]
        AI --> AJ[Enable Program Per Well, Multiwell, or Pad]
        AJ --> AK[Update DRB Page & Ops Forecast Dashboard]
    end

```
click B "https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki/Program-Request-management#request-intake--assign-program-request-to-engineer"

click C "https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki/Program-Request-management#prioritization"

Click D "https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki/Program-Request-management#review--approval-color-matrix-driven"

Click "https://github.com/Sanjel-Energy-Services/eService_WorkItems/wiki/Program-Request-management#completion--sales-notification-per-clients-assigned-rep"

end 

