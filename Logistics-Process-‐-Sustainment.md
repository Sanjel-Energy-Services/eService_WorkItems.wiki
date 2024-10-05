# # 1. Put logistics functionality in a single location

```mermaid

sequenceDiagram
    actor LogisticsDispatch as Logistics Dispatch
    participant RigBoard as Rig Board
    participant BulkPlant as Bulk Plant
    participant CrewMgmt as Crew Management
    participant JobBoard as Job Board

    LogisticsDispatch->>RigBoard: 1.1. Currently working on Rig board
    LogisticsDispatch->>BulkPlant: 1.2. Currently working on Bulk Plant
    LogisticsDispatch->>CrewMgmt: 1.3. Currently working on Crew Mgmt
    LogisticsDispatch->>JobBoard: 1.4. Currently working on Job Board

    LogisticsDispatch->>JobBoard: 2. Want to do more on the Job Board 
    LogisticsDispatch->>JobBoard: 2.1. Select from left side of bulker job board
    LogisticsDispatch->>JobBoard: 2.1.1. Select Product
    LogisticsDispatch->>JobBoard: 2.1.2. Select Crew
    LogisticsDispatch->>JobBoard: 2.1.3. Select Assign
    LogisticsDispatch->>JobBoard: 2.2. Determine Urgency
    LogisticsDispatch->>JobBoard: 2.2.1. Job Date/Time
    LogisticsDispatch->>JobBoard: 2.2.2. On location data/time
    LogisticsDispatch->>JobBoard: 3. Want all jobs to show up on the job board
    LogisticsDispatch->>JobBoard: 3.1. Jobs not flagged as need haul, still need to show up
    LogisticsDispatch->>JobBoard: 4. Logistics decides go with Bulker Crew

```

```mermaid
classDiagram
    class LogisticsDispatch {
        + doMoreOnJobBoard()
        + selectProduct()
        + selectCrew()
        + assign()
    }

    class RigBoard {
        + displayJobs()
        + updateStatus()
    }

    class BulkPlant {
        + manageInventory()
        + scheduleDelivery()
    }

    class CrewManagement {
        + assignCrew()
        + trackCrewStatus()
    }

    class JobBoard {
        + listAvailableJobs()
        + updateJobStatus()
    }

    LogisticsDispatch --> RigBoard
    LogisticsDispatch --> BulkPlant
    LogisticsDispatch --> CrewManagement
    LogisticsDispatch --> JobBoard

```