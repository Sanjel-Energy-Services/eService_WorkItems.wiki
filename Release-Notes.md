## , 2026

### Mini project 6

<details><summary>Application Changes</summary>

- **DRB: CPU/Memory Performance Optimization**
  - Fix: Dispose timer to avoid memory leaking [#2395](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2395).
    - `Bulker Assignment`.
  - Fix: Unregister event handlers to avoid memory leaking in DRB. [#2396](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2396).
    - `Bulker Assignment`.
    - `Pumper Assignment`.
    - `Bulker Schedule`.
    - `Pumper Schedule`.
    - `Sales Forecast`.
  - Feat: Cache main data as list to reduce CPU/Memory usage [#2391](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2391).
  - Feat: Lazy load data on page `Job Board` to reduce CPU/Memory usage [#2406](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2406).
    - `Bulker Assignment`.
  - Feat: Improve Data Query in `SanjelCrewScheduleService` [#153](https://github.com/Sanjel-Energy-Services/eServiceMDM/issues/153).
    - `Bulker Assignment`.
    - `Pumper Assignment`.
- **DRB: Sales Forcase Page**
  - Fix: Projects should be created correctly when Clients/Rigs/Programs are added [#409](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/409).
- **LabDataBase: Test request Page**
  - Fix: Show readable message when TestRequest is outdated [#576](https://github.com/Sanjel-Energy-Services/LabDatabase/issues/576).
- **eServiceOnline: Rig Board Page**
  - Fix: Validate Bin Must Be Empty Before Release on Rig Board [#606](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/606).
  - Fix: Hide tool tip when context menu show up in Rig Board [#610](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/610).
- **eServiceOnline: Bulk Plant Board Page Enhancement**
  - Fix: Save `WorkingServicePoint` in `UnitSchedule`,`WorkerSchedule` and `SheepingLoadSheet` when (Re)Schedule a ProductHaul whenever there is a real `ServicePoint` or not [#611](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/611).
- **eServiceClould: New Bulk Plant Board Page**
  - Feat!: New Bulk Plant Board Page released, TopMenu `Bulk Plant` of eServiceCloud, eServiceOnline and DRB will navigate to New Bulk Plant Board Page and `Old BP` will keep to the Old Bulk Plant Board Page. [#833](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/833).
  - Feat: Add Blend Classification Menu item in Bin Context menu [#814](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/814).
  - Fix: Validate Bin Must Be Empty Before Release [#825](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/825).
  - Feat: Set BinInformation blend classification as None when `Empty Bin` [#819](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/819).
  - Feat: Schedule blend request-Standardize Decimal Precision to 3 Digits in Alert Message [#853](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/853).
  - Feat: Optimize submenu text display when Reschedule/Cancel Product Haul [#854](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/854).
  - Fix: Show Rig when Haul Blend and there is a CallSheetNumber [#850](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/850).
  - Fix: Save `WorkingServicePoint` in `UnitSchedule`,`WorkerSchedule` and `SheepingLoadSheet` when (Re)Schedule a ProductHaul whenever there is a real `ServicePoint` or not [#835](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/835).
  - Feat: Show Full Blend Description and Weight with Unit in Tooltip of Bin. [#812](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/812).
  - Fix: Crew list should show only available crews when `Expected On Location Time` changes when Haul Blend in Bin[#837](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/837).

- **Product Haul Data Migration [#346](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/346)**
    - `DRB: Performance Optimization`.
</details>

### Mini project 5

<details><summary>Application Changes</summary> 

- **Job Status Page Enhancement** #636
  - Enhancement: Search by Batch Request ID + Display Blending Bulk Plant per Batch Request #656
  - Job Status: Show All Blends Regardless of Blending/Schedule Status #657
  - Display Test Tube Icon Based on Defined Rules on Job Status #659
  - Update Enforce Field Blend Test Logic Based on Latest Rules #660
  - Job Approval Button enable logic update #685
  - bug: DM IS / DM still not working properly #790
  - Job Status and Program update issue #779
     - Bug: Batch Request Test Tube Icon Disappears After call sheet update #785
     - Bug: ENG PRG Update & Dispatch Doc Update are Not Correct After Approved Batch Request Change Under Updated Program & Call Sheet #786
     - Bug: Job Approval Button Not Displayed When Batch Requests Created Under Updated Program Are Approved #787
     - Add ProgramUpdate and CallSheetUpdate flag to RigJob eServiceMDM#148
     - Set ProgramUpdate and CallSheetUpdate status for RigJob eService_WorkItems#428
- **Engineering would like to know which bin a specific batch was in.** #500
- **Job Status and Program update issue**
  - Bug: Batch Request Test Tube Icon Disappears After call sheet update #785
  - Bug: ENG PRG Update & Dispatch Doc Update are Not Correct After Approved Batch Request Change Under Updated Program & Call Sheet #786
  - Add ProgramUpdate and CallSheetUpdate flag to RigJob #136
- **RigJob update logic migration** #135
  - Update RigJob PreJobTesting and Rig Locations sqlscript migration
 #139
  - Set RigJob Listed db logic migration #140
- **Add CallSheet update log in RigJob** #129
  - Save RigJob.ChangeLog when update Call Sheet to New Program Revision#137
  - Show RigJob.ChangeLog in RigBoard #601
  - Show Callsheet update log in Job Status page #792
  - Update rigjob alert sign on RigBoard #602
- **Fix Rig is not populate correctly** #796
- **Program Revisions and Pricing updates required** #133
</details>

## Mar. 03, 2026
### Mini project 3 
<details><summary>Application Changes</summary> 

- **Job Status Page Enhancement** #636
  - Display Test Tube Icon Based on Defined Rules on Rig Board #597
- Add CallSheet update log in RigJob #129
- Move JobDesign and JobDesignPumpingJobSection code out of DependentDataRepository #2362
- BUG - DRB Bulker assignments order should use EstimatedLoadTime #2359
- Add time validation to call sheet #101
- eService Job Date/time - update to be accurate #125


</details>



## Jan 12, 2026


### Mini project 2

<details><summary>Application Changes</summary> 

- **Create a Composite Test Request by right-clicking on the bin** #561
  - Schedule Composite Test UI - Menu #567
  - Add Composite Test Request Page: UI and UI Validation Interaction #568
  - Composite Test Request: Add Submission Logic #569
  - Test request page: update for composite test request LabDatabase #548
  - Test iteration page: Add samples to the iteration LabDatabase #560
  - Add Entities for Composite Test Request eServiceMD #512
- Testing - Red & Black jobs #591
- Blend status is not correct if call sheet is update from new program revisio #556
- Add a water droplet & Hazard icon to the job status board to show which batches need pre-hydration/PRG update #454
- Add Batch Request # and Rig to Lab Request #547
- District Doc Update on Job Status Page #441
- Engineering and Dispatch Document Updates on Job Status Page #581
- Fix Issue of Missing Pod Capacity Value when Assign Bin #593


</details>

```sql
  
 
--Add Table StickDiagramTemplate
CREATE TABLE [dbo].[StickDiagramTemplate] (
[id] int NOT NULL ,
[system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY ,
[version] int NULL ,
[name] nvarchar(255) NULL ,
[description] nvarchar(500) NULL ,
[entity_status] int NULL ,
[owner_id] int NULL ,
[modified_user_id] int NULL ,
[modified_user_name] nvarchar(100) NULL ,
[modified_datetime] datetime2(7) NULL ,
[operation_type] int NULL ,
[effective_start_datetime] datetime2(7) NULL ,
[effective_end_datetime] datetime2(7) NULL ,
[TypeName] varchar(100) NULL ,
[TypeNamespace] nvarchar(200) NULL ,
[Json] NVARCHAR(MAX) NULL 
)
GO

IF EXISTS (SELECT 1 FROM sys.objects WHERE object_id = OBJECT_ID(N'dbo.JobDesignSDTemplate') AND type = 'U')
BEGIN
    DROP TABLE dbo.TableName;
END
GO


CREATE TABLE [sld_TestRequestBatchRequest] (
    [id] [int] IDENTITY(1,1) NOT NULL PRIMARY KEY ,
    [entity_status] [int] NULL,
    [owner_id] [int] NULL,
    [name] [nvarchar](100) NULL,
    [description] [nvarchar](500) NULL,
    [BatchRequestId] [int] NULL,
    [Ratio] [float] NULL,
    [TestRequestid] [int] NULL,
    [TestRequestName] [nvarchar](100) NULL,
    [TestRequestDescription] [nvarchar](500) NULL,
    [TestRequestSystemId] [int] NOT NULL
);
GO


CREATE TABLE [ProgramRequest] (
    [id] [int] IDENTITY(1,1) NOT NULL PRIMARY KEY ,
    [entity_status] [int] NULL,
    [owner_id] [int] NULL,
    [name] [nvarchar](255) NULL,
    [description] [nvarchar](500) NULL,
    [AssignToid] [int] NULL,
    [AssignToName] [nvarchar](200) NULL,
    [AssignToDescription] [nvarchar](500) NULL,
    [AssignToSystemId] [int] NOT NULL,
    [ClientCompanyid] [int] NULL,
    [ClientCompanyName] [nvarchar](200) NULL,
    [ClientCompanyDescription] [nvarchar](500) NULL,
    [ClientCompanySystemId] [int] NOT NULL,
    [Requesterid] [int] NULL,
    [RequesterName] [nvarchar](200) NULL,
    [RequesterDescription] [nvarchar](500) NULL,
    [RequesterSystemId] [int] NOT NULL,
    [DueDate] [datetime] NULL,
    [ProgramId] [nvarchar](255) NULL,
    [Subject] [nvarchar](255) NULL,
    [Priority] [int] NULL,
    [Status] [int] NULL,
    [StickDiagramPath] [nvarchar](255) NULL
);
GO


ALTER TABLE [StickDiagramTemplate] ADD [StickDiagramTemplatePath] NVARCHAR(255);

ALTER TABLE [ProgramRequest] ADD [ServicePointId] INT;
ALTER TABLE [ProgramRequest] ADD [ServicePointSystemId] INT;
ALTER TABLE [ProgramRequest] ADD [ServicePointName] NVARCHAR(255);
ALTER TABLE [ProgramRequest] ADD [ServicePointDescription] NVARCHAR(500);
GO



CREATE TABLE [AdditiveFunction] (
    [id] [int] IDENTITY(1,1) NOT NULL PRIMARY KEY ,
    [entity_status] [int] NULL,
    [owner_id] [int] NULL,
    [name] [nvarchar](255) NULL,
    [description] [nvarchar](500) NULL
);

ALTER TABLE [BlendChemical] ADD [AdditiveFunctionId] INT;
ALTER TABLE [BlendChemical] ADD [AdditiveFunctionName] NVARCHAR(255);
ALTER TABLE [BlendChemical] ADD [AdditiveFunctionDescription] NVARCHAR(500);
GO


```