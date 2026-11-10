## 2026

### eServiceExpress PLC Uploading Enhancement

<details><summary>2.1.5.5 Changes</summary>

The changes are primarily focused on more reliable PLC/local-data transmission, database migration and cleanup, and a set of printing and job-data fixes.

- **Transmission and resend reliability:** Refactored local-data resending and added handling for failed PLC/local-data transmission records, including records without associated messages. PLC sending now prioritizes non-idle data, avoids sending while the server is disconnected, and improves cursor and database-lock handling. 
- **Database migration and cleanup:** Added a database-cleanup utility and moved transmission records into a dedicated Transmission database. Migration and post-migration cleanup were strengthened, and purging now better protects data that has not been fully synced. 
- **PLC data handling:** PLC records now include the sending computer and server-send timestamp. Archiving and transmission-reset behavior were also adjusted for improved compatibility and reliability.
- **Job and report fixes:** Corrected pumped-volume and revenue formatting in post-job reports, improved report printing, and synchronized job data to the job tag when a package is saved as Ready. 
- **Logging and release maintenance:** Improved migration/cleanup logging, changed the Serilog minimum level to Verbose, and updated related library versions.

This is a cumulative summary of the tagged release range; it omits intermediate merge and version-bump commits.

</Details>

### Other Changes in October 2026
<details><summary>Application Changes</summary>

- Reviewed and updated applications to support the email domain transition from sanjel.com to step-es.com [540](
https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/540)
- Application Maintenance & Enhancements
  - Fixed incorrect product displays across job types in eProgram (Mini Project 9)[59](https://github.com/Sanjel-Energy-Services/SanjelClientSolutionTool/issues/59)
  - Resolved logging and data archiving issues in the new eServiceExpress version (Mini Project 9)[303](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/303)
  - Fixed exceptions during Job Tag updates when saving job packages [208](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/208)
  - Addressed Alberta time zone changes[539](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/539)
  - Reviewed .NET 10 upgrade requirements and compatibility [546](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/546)
-PLC Data Improvements
  - Improved PLC data archiving efficiency and compatibility with legacy and new transmission records [312](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/312)
  - Prepared test data for CSV-based PLC data import and archiving validation [308](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/308)
> Database change



</details>


### Mini project 10


<details><summary>Application Changes</summary>

### 1.LabTesting Authentication and Authorization — LabDatabase [#238](https://github.com/Sanjel-Energy-Services/LabDatabase/issues/238)
Refactored the LabTesting authentication and authorization architecture to use the SanjelData data source, improving the consistency and maintainability of user authentication and access control.
Changes include:
- Updated API controllers to work with the refactored authentication and authorization logic. [#602](https://github.com/Sanjel-Energy-Services/LabDatabase/issues/602)
- Implemented UserGroup-to-UserRole mapping to support role-based access control.[#604](https://github.com/Sanjel-Energy-Services/LabDatabase/issues/604)
- Migrated the required authentication and authorization data. [#603](https://github.com/Sanjel-Energy-Services/LabDatabase/issues/603)
- Removed the dependency on the separate LabDatabase database. [#608](https://github.com/Sanjel-Energy-Services/LabDatabase/issues/608)

### 2.Bug fix and Enhance Functionality
#### 2.1 eServiceCloud

- Improved the consistency of client names displayed on the Job Status and Bulk Plant pages [#900](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/900)
- Bulk Plant Page — Corrected font color issues on the Bulk Plant page to improve text visibility and readability [#903](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/903)
- Fix bug :Reschedule Product Haul and Cancel Product Haul Menus Incorrect [#949](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/949)
- Fix bug : Limit Decimal Places to Three in Cancel Product Haul Confirmation Message[#947](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/947)
- Enabled cancellation of scheduled Product Hauls after a job has been completed [#910](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/910)
- Improved handling of Product Haul scheduling and timing on Bulk Plant Page [#909](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/909)
- Job Status Page — Improved the Job Status page by addressing navigation and filtering issues
    - Added the missing Job Status menu entry in eServiceCloud [#2445](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2445)
    - Fixed the Bulk Plant filter on the Job Status page so users can filter job information by the selected Bulk Plant [#905](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/905)
    -  Corrected the Prehydration indicator on the Job Status Board to display prehydration information for applicable blended products [#904](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/904)

#### 2.2 eServiceOnline

- Improved handling of Product Haul scheduling and timing  on eServiceOnline[#657](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/657)
- Dry Blend Comparison：Updated Dry Blend comparison handling across eServiceOnline and eServiceCloud to improve consistency when comparing blend information [#658](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/658)
- Fixed an issue where BlendUnloadSheet information was lost when a Product Haul was rescheduled. [#589](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/589)
- Fixed an issue that prevented users from transferring blends on a Rig Bin in eServiceOnline [#625](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/625)
- Restricted special characters in the Rig Name field in Call Sheets to prevent errors in the Digital Resource Board (DRB). Rig names now accept only letters, numbers, and spaces. [#668](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/668)

#### 2.3 eService

- Add validation so that the data/time in the treatment report cannot be greater than now [#200](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/200)
- fix -eServiceExpress version exception handling [#216](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/216)

#### 2.4 DRB

- Fix: BUG - ActivePageCircuitManager.OnConnectionUpAsync throw exception #2440
- Perf: 2425
- Fix: DRB Employee filter made security management not working #2448
- Pref: Reduce Call To GetHeighestVersion #2393
- Fix: remove getheighestversion #2463
- Fix: Job Status menu was not added in DRB #2445
- feat: add email address field to user creation and editing forms with validation #2453
- Fix dropdown select Usergroup and other dropdown releated #2460
- Fix: all missing modified_username #2347


### 3.Data Integrity and System Logging Improvements

#### 3.1 Data Integrity and Audit Tracking

 Ensure modified_username Is Recorded [#771](https://github.com/Sanjel-Energy-Services/eServiceCloud/issues/771)

#### 3.2 System Logging and Diagnostics

Enhanced logging coverage to improve troubleshooting and system diagnostics across multiple applications and services. [#535](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/535)

#### 











> Database change
```sql

```

</details>


### Mini project 9

<details><summary>Application Changes</summary>

### Flush Enhancement - **eServiceOnline:**

 - Enhance the DetermineNeedFlush [#634](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/634)
 - Enhance the DetermineFlushProduct [#636](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/636)
 - Enhance the GetLoadSheetBundle API (Enhance DetermineNeedFlush & DetermineFlushProduct) [#641](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/641)

### BP Flush - plug types - **eServiceOnline & eServiceCloud & E-Program & SanjelEService & LabDataBase**

 - Import Plug Type per interval to program [#52](https://github.com/Sanjel-Energy-Services/SanjelClientSolutionTool/issues/52)

 - Update create batch request process to add Plug Type [#50](https://github.com/Sanjel-Energy-Services/SanjelCommonLibrary/issues/50) [#162](https://github.com/Sanjel-Energy-Services/eServiceMDM/issues/162) [#632](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/632)

 - Add Validation for Required Plug Type When Job Interval Type Is Plug
[#178](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/178jel-Energy-Services/SanjelEService/issues/169)


### LocalData & PLCData Transmission Enhancement - **eServiceExpress:**

 - Avoid sending message to MQ when server is not connected [#186](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/186)
 - Move plc sending cursor out of EseFlag table [#198](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/198)


### SanjelData DB Enhancement

 - Create Procedure to find Duplicate Valid Records per Id in SanjelData DB [#2405](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2405)
 - Create Procedure to cleanup Duplicate Valid Records per Id in SanjelData DB [#2405](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2405)

### Bug Fix
 - ChangeRequest is not attached to Job Package correctly [#185](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/185)
 - Fix #660 bug [#619](https://github.com/Sanjel-Energy-Services/eServiceOnline/issues/619)
> Database change
```sql

--eService6
Use eService6_
GO
-- part 1
-- Add PLUG_TYPE to BLEND_SCTNS

ALTER TABLE dbo.PRG_BLEND_SCTNS
	ADD PLUG_TYPE_ID INT NULL,
		PLUG_TYPE_NAME NVARCHAR(255) NULL;
GO

ALTER TABLE dbo.PUMP_BLEND_SCTNS
	ADD PLUG_TYPE_ID INT NULL,
		PLUG_TYPE_NAME NVARCHAR(255) NULL;
GO

ALTER TABLE dbo.PSPT_BLEND_SCTNS
	ADD PLUG_TYPE_ID INT NULL,
		PLUG_TYPE_NAME NVARCHAR(255) NULL;
GO

--part 2

Use SanjelData_
Go
--Create PlugType Table & Insert PlugType Data

CREATE TABLE [dbo].[PlugType] (
    [id] int NOT NULL,
    [system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY,
    [version] int NULL,
    [owner_id] int NULL,
    [name] nvarchar(100) NULL,
    [description] nvarchar(500) NULL,
    [entity_status] int NULL,
    [operation_type] int NULL,
    [modified_user_id] int NULL,
    [modified_user_name] nvarchar(255) NULL,
    [modified_datetime] datetime2(7) NULL,
    [effective_start_datetime] datetime2(7) NULL,
    [effective_end_datetime] datetime2(7) NULL
)

-- Step 1: Enable IDENTITY_INSERT for the PlugType table
SET IDENTITY_INSERT [dbo].[PlugType] ON;

-- Step 2: Insert data into the PlugType table (reflecting the new column order)
INSERT INTO [dbo].[PlugType] (
    [id],
    [system_id],
    [version],
    [owner_id],
    [name],
    [description],
    [entity_status],
    [operation_type],
    [modified_user_id],
    [modified_user_name],
    [modified_datetime],
    [effective_start_datetime],
    [effective_end_datetime]
)
VALUES 
(1, 1, 1, NULL, N'', N'', 0, 1, '1002348', N'bela', GETDATE(), GETDATE(), '9999-12-31 23:59:59.0000000'),
(2, 2, 1, NULL, N'Abandonment', N'Abandonment', 0, 1, '1002348', N'bela', GETDATE(), GETDATE(), '9999-12-31 23:59:59.0000000'),
(3, 3, 1, NULL, N'Whipstock', N'Whipstock', 0, 1, '1002348', N'bela', GETDATE(), GETDATE(), '9999-12-31 23:59:59.0000000'),
(4, 4, 1, NULL, N'Loss Circulation', N'Loss Circulation', 0, 1, '1002348', N'bela', GETDATE(), GETDATE(), '9999-12-31 23:59:59.0000000'),
(5, 5, 1, NULL, N'Well Stability', N'Well Stability', 0, 1, '1002348', N'bela', GETDATE(), GETDATE(), '9999-12-31 23:59:59.0000000');

-- Step 3: Disable IDENTITY_INSERT for the PlugType table
SET IDENTITY_INSERT [dbo].[PlugType] OFF;
GO

select * from [dbo].[PlugType]

--Alter ProductHaulLoad Table
ALTER TABLE [ProductHaulLoad] ADD [PlugTypeId] INT;
ALTER TABLE [ProductHaulLoad] ADD [PlugTypeSystemId] INT;
ALTER TABLE [ProductHaulLoad] ADD [PlugTypeName] NVARCHAR(255);
ALTER TABLE [ProductHaulLoad] ADD [PlugTypeDescription] NVARCHAR(500);
GO

--Alter TestIterationBlendSection Table
ALTER TABLE [sld_TestIterationBlendSection] ADD [PlugTypeId] INT;
ALTER TABLE [sld_TestIterationBlendSection] ADD [PlugTypeSystemId] INT;
ALTER TABLE [sld_TestIterationBlendSection] ADD [PlugTypeName] NVARCHAR(255);
ALTER TABLE [sld_TestIterationBlendSection] ADD [PlugTypeDescription] NVARCHAR(500);
GO



--Update CallSheetBlendSection View

IF NOT EXISTS ( SELECT 1 FROM sys.synonyms WHERE name = 'SYN_ES_PUMP_BLEND_SCTNS' )
BEGIN
    CREATE SYNONYM [SYN_ES_PUMP_BLEND_SCTNS] FOR [eservice6UAT].[dbo].[PUMP_BLEND_SCTNS];
END;

GO

CREATE OR ALTER VIEW [dbo].[CallSheetBlendSection]
with view_metadata
AS
select 
	PBD.id as Id,
    cast(0 as int) as entity_status,
    cast(PBD.ROOT_ID as int) as owner_id,
    cast(null as varchar(100)) as name,
    cast(null as varchar(500)) as description,
	cast(BAMU.id as int) as BlendAmountUnitid,
	cast(BAMU.name as varchar(100)) as BlendAmountUnitName,
	cast(BAMU.description as varchar(500)) as BlendAmountUnitDescription,
	cast(BAMU.system_id as int) as BlendAmountUnitSystemId,
	cast(PBD.BLEND_CATEGORY_ID as int) as BlendCategoryid,
	cast(PBD.BLEND_CATEGORY_NAME as varchar(100)) as BlendCategoryName,
	cast(PBD.BLEND_CATEGORY_NAME as varchar(100)) as BlendCategoryDescription,
	cast(0 as int) as BlendCategorySystemId,
	cast(PBD.BLEND_FLUID_TYPE_ID as int) as BlendFluidTypeid,
	cast(PBD.BLEND_FLUID_TYPE_NAME as varchar(100)) as BlendFluidTypeName,
	cast(null as varchar(500)) as BlendFluidTypeDescription,
	cast(0 as int) as BlendFluidTypeSystemId,
	cast(PBD.ROOT_ID as int) as CallSheetid,
	cast(CS.CallSheetNumber as varchar(100)) as CallSheetName,
	cast(null as varchar(500)) as CallSheetDescription,
	cast(PBD.EVENT_NUMBER as int) as EventNumber,
	cast(PBD.NEED_FIELD_TESTING as bit) as IsNeedFieldTesting,
	cast(PBD.IS_NEED_HUAL as bit) as IsNeedHaul,
	cast(PBD.PILOT_TEST_ID as varchar(100)) as PilotTestId,
	cast(PBD.PILOT_TEST_ITERATION as int) as PilotTestIteration,
	cast(PBD.QUANTITY as float) as Quantity,
	cast(PBD.BLEND_HAULED_ON as varchar(100)) as BlendHaulOn,
	cast(PBD.DENSITY as float) as Density,
	cast(PBD.INTERVAL as int) as Interval,
	cast(PBD.IS_CLIENT_APPROVAL_REQUIRED as bit) as IsClientApprovalRequired,
	cast(PBD.ORIGINAL_QUANTITY as float) as OriginalQuantity,
	cast(PBD.MIX_WATER_REQUIREMENT as float) as MixWaterRequirement,
	cast(PBD.YIELD as float) as Yield,
	cast(PBD.SACK_WEIGHT as float) as SackWeight,
	cast(PBD.PROGRAM_ID as varchar(20)) as ProgramId,
	cast(PBD.REVISION as int) as Revision,
	cast(PBD.IS_ACTIVE as bit) as IsActive,
	cast(PBD.BLEND_INDEX as int) as BlendIndex,
	cast(PBD.REF_BLEND_SECTION_ID as int) as RefBlendSectionId,
	--cast(PBD.PLUG_TYPE_ID as int) as PlugTypeId,
	--cast(PBD.PLUG_TYPE_ID as int) as PlugTypeSystemId,
	----cast(0 as int) as PlugTypeSystemId,
	--cast(PBD.PLUG_TYPE_NAME as varchar(255)) as PlugTypeName,
	--cast(PBD.PLUG_TYPE_NAME as varchar(500)) as PlugTypeDescription
	cast(PBD.PLUG_TYPE_ID as int) as PlugTypeId,
	cast(PT.system_id as int) as PlugTypeSystemId,
	cast(PT.name as varchar(100)) as PlugTypeName,
	cast(PT.description as varchar(500)) as PlugTypeDescription
from SYN_ES_PUMP_BLEND_SCTNS PBD 
Join BlendAdditiveMeasureUnit BAMU on PBD.BLEND_AMOUNT_UNIT_ABBR = BAMU.Abbreviation and BAMU.effective_end_datetime > GETDATE()
LEFT Join PlugType PT on PBD.PLUG_TYPE_ID = PT.ID and PT.effective_end_datetime > GETDATE()
Join CallSheet CS on PBD.ROOT_ID = CS.ID
GO

--Update JobDesignBlendSection View


IF NOT EXISTS ( SELECT 1 FROM sys.synonyms WHERE name = 'SYN_ES_PRG_BLEND_SCTNS' )
BEGIN
    CREATE SYNONYM [SYN_ES_PRG_BLEND_SCTNS] FOR [eservice6UAT].[dbo].[PRG_BLEND_SCTNS];
END;
GO	

CREATE OR ALTER VIEW [dbo].[JobDesignBlendSection]
with view_metadata
AS
select 
	PBD.id as Id,
    cast(0 as int) as entity_status,
	cast(PBD.PARENT_ID as int) as owner_id,
    cast(null as varchar(100)) as name,
    cast(null as varchar(500)) as description,
	cast(BAMU.id as int) as BlendAmountUnitid,
	cast(BAMU.name as varchar(100)) as BlendAmountUnitName,
	cast(BAMU.description as varchar(500)) as BlendAmountUnitDescription,
	cast(BAMU.system_id as int) as BlendAmountUnitSystemId,
	cast(PBD.BLEND_CATEGORY_ID as int) as BlendCategoryid,
	cast(PBD.BLEND_CATEGORY_NAME as varchar(100)) as BlendCategoryName,
	cast(PBD.BLEND_CATEGORY_NAME as varchar(100)) as BlendCategoryDescription,
	cast(0 as int) as BlendCategorySystemId,
	cast(PBD.BLEND_FLUID_TYPE_ID as int) as BlendFluidTypeid,
	cast(PBD.BLEND_FLUID_TYPE_NAME as varchar(100)) as BlendFluidTypeName,
	cast(null as varchar(500)) as BlendFluidTypeDescription,
	cast(0 as int) as BlendFluidTypeSystemId,
	cast(PBD.PARENT_ID as int) as JobDesignPumpingJobSectionid,
	cast(null as varchar(100)) as JobDesignPumpingJobSectionName,
	cast(null as varchar(500)) as JobDesignPumpingJobSectionDescription,
	cast(PBD.EVENT_NUMBER as int) as EventNumber,
	cast(PBD.NEED_FIELD_TESTING as bit) as IsNeedFieldTesting,
	cast(PBD.[IS_NEED_HUAL] as bit) as IsNeedHaul,
	cast(PBD.PILOT_TEST_ID as varchar(100)) as PilotTestId,
	cast(PBD.PILOT_TEST_ITERATION as int) as PilotTestIteration,
	cast(PBD.QUANTITY as float) as Quantity,
	cast(PBD.BLEND_HAULED_ON as varchar(200)) as BlendHaulOn,
	cast(PBD.DENSITY as [float]) as Density,
	cast(PBD.INTERVAL as int) as Interval,
	cast(PBD.IS_CLIENT_APPROVAL_REQUIRED as bit) as IsClientApprovalRequired,
	cast(PBD.ORIGINAL_QUANTITY as float) as OriginalQuantity,
	cast(PBD.MIX_WATER_REQUIREMENT as float) as MixWaterRequirement,
	cast(PBD.YIELD as float) as Yield,
	cast(PBD.SACK_WEIGHT as float) as SackWeight,
	cast(PBD.PROGRAM_ID as varchar(20)) as ProgramId,
	cast(PBD.REVISION as int) as Revision,
	cast(PBD.IS_ACTIVE as bit) as IsActive,
	cast(PBD.BLEND_INDEX as int) as BlendIndex,
	cast(PBD.REF_BLEND_SECTION_ID as int) as RefBlendSectionId,
	--cast(PBD.PLUG_TYPE_ID as int) as PlugTypeId,
	--cast(PBD.PLUG_TYPE_ID as int) as PlugTypeSystemId,
	----cast(0 as int) as PlugTypeSystemId,
	--cast(PBD.PLUG_TYPE_NAME as varchar(255)) as PlugTypeName,
	--cast(PBD.PLUG_TYPE_NAME as varchar(500)) as PlugTypeDescription
	cast(PBD.PLUG_TYPE_ID as int) as PlugTypeId,
	cast(PT.system_id as int) as PlugTypeSystemId,
	cast(PT.name as varchar(100)) as PlugTypeName,
	cast(PT.description as varchar(500)) as PlugTypeDescription
from dbo.SYN_ES_PRG_BLEND_SCTNS PBD 
Join BlendAdditiveMeasureUnit BAMU on PBD.BLEND_AMOUNT_UNIT_ABBR = BAMU.Abbreviation and BAMU.effective_end_datetime > GETDATE()
LEFT Join PlugType PT on PBD.PLUG_TYPE_ID = PT.ID and PT.effective_end_datetime > GETDATE()
GO

-- BC/FX migration
ALTER TABLE [ClientCompany] ADD [SbsAccountNumber] [nvarchar](255) NULL;
ALTER TABLE [ClientCompany] ADD [BcId] [nvarchar](255) NULL;

-- PLC uploading enhancement
ALTER TABLE [PlcData] ADD [ComputerName] [nvarchar](255) NULL;
ALTER TABLE [PlcData] ADD [SendToServerTimeStamp] datetime NULL;
ALTER TABLE [PlcData] ADD [ReceivedOnServerTimeStamp] datetime NULL;



-- Part 3

--Update TYPE_VALUES View

--USE eService6_
--GO

IF NOT EXISTS ( SELECT 1 FROM sys.synonyms WHERE name = 'SYN_SD_PlugType' )
BEGIN
    CREATE SYNONYM [dbo].[SYN_SD_PlugType] FOR [SanjelDataUAT].[dbo].[PlugType];
END;


/****** Object:  View [dbo].[TYPE_VALUES]    Script Date: 7/20/2026 10:30:59 PM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER OFF
GO



-- This view does the following :
-- 1. Pulls BlendFluidType (TYPE_ID=5) and AdditiveType (TYPE_ID=4) data from MDM database
-- 2, Identifies BlendFluidType and AdditiveType old records that are in eService table (dbo.TYPE_VALUES originally, renamed to TYPE_VALUES_ConvertedToView) but not in MD
-- 3. Union all records from steps 1 & 2 and, also, all other (not BlendFluidType or AdditiveType) records from TYPE_VALUES_ConvertedToView

CREATE OR ALTER   VIEW [dbo].[TYPE_VALUES]
AS

with
eservice_full as 
(
    select * from dbo.TYPE_VALUES_ConvertedToView
)
,mdm_126 as 
(
    select
        6128000 + id        ID
        ,id                        TYPE_INDEX
        ,126                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,1                   VERSION
        ,'A'  STATUS
        ,0          LAST_MODIFIED_USER_ID
        ,'MDM'        LAST_MODIFIED_USER_NAME
        ,GETDATE()          LAST_MODIFIED_DATE_TIME
        ,1            LAST_OPERATION_TYPE
        ,GETDATE()   EFFECTIVE_START_DATE_TIME
        ,'9999-12-31 23:59:59.0000000'    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from dbo.SYN_SD_hse_PrimaryIncident
),mdm_m as 
(
    select
        6127000 + id        ID
        ,id                        TYPE_INDEX
        ,125                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,1                   VERSION
        ,'A'  STATUS
        ,0          LAST_MODIFIED_USER_ID
        ,'MDM'        LAST_MODIFIED_USER_NAME
        ,GETDATE()          LAST_MODIFIED_DATE_TIME
        ,1            LAST_OPERATION_TYPE
        ,GETDATE()   EFFECTIVE_START_DATE_TIME
        ,'9999-12-31 23:59:59.0000000'    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from dbo.SYN_SD_RemedialObjective
)
,mdm_l as 
(
    select
        6126000 + id        ID
        ,id                        TYPE_INDEX
        ,119                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,1                   VERSION
        ,'A'  STATUS
        ,0          LAST_MODIFIED_USER_ID
        ,'MDM'        LAST_MODIFIED_USER_NAME
        ,GETDATE()          LAST_MODIFIED_DATE_TIME
        ,1            LAST_OPERATION_TYPE
        ,GETDATE()   EFFECTIVE_START_DATE_TIME
        ,'9999-12-31 23:59:59.0000000'    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from dbo.SYN_SD_WellObjective
)
,mdm_k as 
(
    select
        6125000 + id        ID
        ,id                        TYPE_INDEX
        ,84                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,1                   VERSION
        ,'A'  STATUS
        ,0          LAST_MODIFIED_USER_ID
        ,'MDM'        LAST_MODIFIED_USER_NAME
        ,GETDATE()          LAST_MODIFIED_DATE_TIME
        ,1            LAST_OPERATION_TYPE
        ,GETDATE()   EFFECTIVE_START_DATE_TIME
        ,'9999-12-31 23:59:59.0000000'    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from dbo.SYN_SD_WellType
)
,mdm_j as 
(
    select
        6124000 + system_id        ID
        ,id                        TYPE_INDEX
        ,124                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_PlugLoadingHeadSpecialty) a
    where 
        rowNum = 1
)
,mdm_i as 
(
    select
        6123000 + system_id        ID
        ,id                        TYPE_INDEX
        ,123                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_PlugManufacture) a
    where 
        rowNum = 1
)
,mdm_h as 
(
    select
        6122000 + system_id        ID
        ,id                        TYPE_INDEX
        ,122                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_PlugLoadingHeadManufacture) a
    where 
        rowNum = 1
)
,mdm_g as 
(
    select
        6121000 + system_id        ID
        ,id                        TYPE_INDEX
        ,121                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_hse_QualityObservationType) a
    where 
        rowNum = 1
)
,mdm_f as 
(
    select
        6120000 + system_id        ID
        ,id                        TYPE_INDEX
        ,120                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_hse_PotentialSeverity) a
    where 
        rowNum = 1
)
,mdm_117 as 
(
    select
        6117000 + system_id        ID
        ,id                        TYPE_INDEX
        ,117                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_hse_PerformanceMetric) a
    where 
        rowNum = 1
)
,es_117_extra as 
(
    select 
        e.* 
    from
        eservice_full e
        left join mdm_117 m on m.TYPE_INDEX = e.TYPE_INDEX
    where 
        e.TYPE_ID in (117)
        and m.TYPE_INDEX is null
)
,mdm_116 as 
(
    select
        6116000 + system_id        ID
        ,id                        TYPE_INDEX
        ,116                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_hse_IncidentType) a
    where 
        rowNum = 1
)
,es_116_extra as 
(
    select 
        e.* 
    from
        eservice_full e
        left join mdm_116 m on m.TYPE_INDEX = e.TYPE_INDEX
    where 
        e.TYPE_ID in (116)
        and m.TYPE_INDEX is null
)
,mdm_115 as 
(
    select
        6115000 + system_id        ID
        ,id                        TYPE_INDEX
        ,115                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_hse_SeverityMatrixtype) a
    where 
        rowNum = 1
)
,es_115_extra as 
(
    select 
        e.* 
    from
        eservice_full e
        left join mdm_115 m on m.TYPE_INDEX = e.TYPE_INDEX
    where 
        e.TYPE_ID in (115)
        and m.TYPE_INDEX is null
)
,mdm_b as 
(
    select
        5000000 + system_id        ID
        ,id                        TYPE_INDEX
        ,5                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_BlendFluidType) a
    where 
        rowNum = 1
)
,es_b_extra as 
(
    select 
        e.* 
    from
        eservice_full e
        left join mdm_b m on m.TYPE_INDEX = e.TYPE_INDEX
    where 
        e.TYPE_ID in (5)
        and m.TYPE_INDEX is null
)
,mdm_a as 
(
    select
        4000000 + system_id        ID
        ,id                        TYPE_INDEX
        ,4                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_AdditiveType) a
    where 
        rowNum = 1
)
,es_a_extra as 
(
    select 
        e.* 
    from 
        eservice_full e 
        left join mdm_a m on m.TYPE_INDEX = e.TYPE_INDEX
    where 
        e.TYPE_ID in (4)
        and m.TYPE_INDEX is null
)
,mdm_6 as 
(
    select
        6006000 + system_id        ID
        ,id                        TYPE_INDEX
        ,6                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_BlendCategory) a
    where 
        rowNum = 1
)
,mdm_28 as 
(
    select
        6028000 + system_id        ID
        ,id                        TYPE_INDEX
        ,28                         TYPE_ID
        ,IsNull(name, description) DESCRIPTION
        ,version                   VERSION
        ,iif(effective_end_datetime > getdate(), 'A', 'T')  STATUS
        ,modified_user_id          LAST_MODIFIED_USER_ID
        ,modified_user_name        LAST_MODIFIED_USER_NAME
        ,modified_datetime         LAST_MODIFIED_DATE_TIME
        ,operation_type            LAST_OPERATION_TYPE
        ,effective_start_datetime  EFFECTIVE_START_DATE_TIME
        ,effective_end_datetime    EFFECTIVE_END_DATE_TIME
        --, entity_status
        --, owner_id
    from 
        (select ROW_NUMBER() OVER (Partition By Id ORDER BY Version desc) as rowNum, * from dbo.SYN_SD_PlugType) a
    where 
        rowNum = 1
)
--select * from eservice
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_126
 union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_m
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_l
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_k
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_j
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_i
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_h
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_g
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_f
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_117
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from es_117_extra
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_116
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from es_116_extra
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_115
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from es_115_extra
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_b
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from es_b_extra
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_a
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from es_a_extra
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_6
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from mdm_28
    union
select ID, TYPE_INDEX, TYPE_ID, DESCRIPTION, STATUS, VERSION, LAST_MODIFIED_USER_ID, LAST_MODIFIED_USER_NAME, LAST_MODIFIED_DATE_TIME, LAST_OPERATION_TYPE, EFFECTIVE_START_DATE_TIME, EFFECTIVE_END_DATE_TIME
from eservice_full
where TYPE_ID not in (4, 5,120,121,122,123,124,115,116,117, 84, 119, 125, 126, 6, 28);

GO





```sql
--SanjelData


-- ============================================================
-- SECTION : Stored procedure  dbo.sp_FindDuplicateData
-- ============================================================

CREATE OR ALTER PROCEDURE dbo.sp_FindDuplicateData
AS
BEGIN
    SET NOCOUNT ON;

    IF OBJECT_ID('tempdb..#SpFindResult') IS NOT NULL DROP TABLE #SpFindResult;
    CREATE TABLE #SpFindResult
    (
        TableName      NVARCHAR(255) NOT NULL,
        DuplicateId    INT           NOT NULL,
        DuplicateCount INT           NOT NULL
    );

    DECLARE @tbl NVARCHAR(255);
    DECLARE @sql NVARCHAR(MAX);

    DECLARE @Tables TABLE (TableName NVARCHAR(255) NOT NULL);
    INSERT INTO @Tables (TableName) VALUES
    ('AdditionMethod'), ('AdditiveBlendMethod'), ('AdditiveFunction')
    , ('AdditiveType'), ('ArchivePlcData')
    , ('Bin'), ('BinInformation'), ('BinLoadHistory'), ('BinNote'), ('BinType')
    , ('BlendAdditiveMeasureUnit'), ('BlendAdditiveSection'), ('BlendCategory')
    , ('BlendChemical'), ('BlendChemicalSection'), ('BlendCostItem'), ('BlendCut')
    , ('BlendFluidType'), ('BlendLog'), ('BlendPrimaryCategory'), ('BlendRecipe')
    , ('BlendSample'), ('BlendSection'), ('BlendShippingFacade'), ('BlendTankLog')
    , ('BlendTransfer'), ('BlendUnloadSheet'), ('BonusPosition'), ('BulkerCrewLog')
    , ('CallSheet'), ('CallSheetBlendAdditiveSection'), ('CallSheetBlendSection')
    , ('Certificate'), ('ChartDefinition'), ('ClientCompany'), ('ClientConsultant')
    , ('Company'), ('ContractorCompany'), ('Country')
    , ('Crew'), ('CrewPosition'), ('CrewType'), ('CutDetail'), ('CutSize')
    , ('DcFlag'), ('DrillingCompany'), ('DrillOrder')
    , ('Employee'), ('EmployeeNote'), ('EmployeeProfile')
    , ('EntityUid'), ('EseFlag'), ('EstimateJob')
    , ('fld_BlendConsumption'), ('fld_BlendReport'), ('fld_ChangeRequest')
    , ('fld_FluidReturnSection'), ('fld_HSEIncidentDetailsServiceSection')
    , ('fld_HSEInformation'), ('fld_JobTag'), ('fld_MaintenanceNote')
    , ('fld_PostJobReport'), ('fld_ServiceReport'), ('fld_StorageInfo')
    , ('fld_UnitSection'), ('FreightCost')
    , ('GeneralWellLocation'), ('GeoWellLocation')
    , ('hse_IncidentType'), ('hse_IncidentTypePerformanceMetric')
    , ('hse_PerformanceMetric'), ('hse_PotentialSeverity'), ('hse_PrimaryIncident')
    , ('hse_PrimaryIncidentActualSeverity'), ('hse_PrimaryIncidentIncidentType')
    , ('hse_PrimaryIncidentPerformanceMetric'), ('hse_QualityObservationType')
    , ('hse_SeverityMatrixType')
    , ('JobBase'), ('JobDesign'), ('JobDesignBlendAdditiveSection')
    , ('JobDesignBlendSection'), ('JobDesignPumpingJobSection'), ('JobIntervalType')
    , ('JobLog'), ('JobMonitorSetting'), ('JobOrder'), ('JobRole')
    , ('JobTimeReport'), ('JobType')
    , ('Laboratory'), ('LocalDataTransmissionRecord'), ('LocationLookup')
    , ('Manifold'), ('ManifoldInformation'), ('ManifoldType')
    , ('MaterialInventory'), ('MeasureUnitSystem'), ('MeasureUnitType')
    , ('Note'), ('NTSWellLocation'), ('Nubbin'), ('NubbinInformation')
    , ('NubbinSize'), ('NubbinThreadType')
    , ('Person'), ('PlcData'), ('PlcDataCalculationFormula')
    , ('PlcDataTransmissionRecord'), ('PlcParameter')
    , ('PlugLoadingHead'), ('PlugLoadingHeadInformation')
    , ('PlugLoadingHeadManufacture'), ('PlugLoadingHeadSize')
    , ('PlugLoadingHeadSpecialty'), ('PlugLoadingHeadSub')
    , ('PlugLoadingHeadSubInformation'), ('PlugLoadingHeadSubSize')
    , ('PlugLoadingHeadSubThreadType'), ('PlugLoadingHeadThreadType')
    , ('PlugLoadingHeadType'), ('PlugManufacture'), ('PlugType'), ('PlugType'), ('PlugType'), ('PlugType'), ('PlugType'), ('PodLoad')
    , ('PrintingSetting'), ('ProcessedScmPlcLog')
    , ('Product'), ('ProductHaul'), ('ProductHaulFacade'), ('ProductHaulLoad')
    , ('ProductLoadSection'), ('Profile'), ('ProgramRequest')
    , ('ProvinceOrState'), ('PurchasePrice')
    , ('RemedialObjective'), ('Rig'), ('RigJob'), ('RigJobSanjelCrewSection')
    , ('RigJobThirdPartyBulkerCrewSection'), ('RigNote'), ('RigSize'), ('RigSizeType')
    , ('RigWorkReport'), ('RotationTemplate')
    , ('SalesProject'), ('SalesProjectStatusHistory'), ('SalesProjectUpdateHistory')
    , ('SalesSpecialtyProduct'), ('SanjelCompany'), ('SanjelCrew'), ('SanjelCrewNote')
    , ('SanjelCrewSchedule'), ('SanjelCrewTruckUnitSection'), ('SanjelCrewWorkerSection')
    , ('SanjelUser'), ('Schedule'), ('SeriesDefinition'), ('ServiceLine')
    , ('ServicePoint'), ('ServicePointNote'), ('ShiftType'), ('ShippingLoadSheet')
    , ('sld_LabDatabaseView'), ('sld_LabSample'), ('sld_LabTest'), ('sld_QualityControl')
    , ('sld_TestData'), ('sld_TestIteration'), ('sld_TestIterationBlendAdditiveSection')
    , ('sld_TestIterationBlendSection'), ('sld_TestIterationLabSampleSection')
    , ('sld_TestIterationLabTest'), ('sld_TestOutput'), ('sld_TestRequest')
    , ('sld_TestRequestBatchRequest'), ('sld_TestRequirement'), ('sld_TestRequirementLabTest')
    , ('sld_TestResult'), ('sld_TestResultFile'), ('sld_WaterAnalysis')
    , ('SpecialtyProduct'), ('StickDiagramTemplate'), ('StoragePod')
    , ('Swedge'), ('SwedgeInformation'), ('SwedgeSize'), ('SwedgeThreadType')
    , ('ThirdPartyBulkerCrew'), ('ThirdPartyBulkerCrewNote'), ('ThirdPartyBulkerCrewSchedule')
    , ('ThreadType'), ('TopDriveAdaptor'), ('TopDriveAdaptorSize')
    , ('TopDrivceAdaptorInformation'), ('TopDrviceAdaptorThreadType')
    , ('TorrenWellLocation'), ('TruckUnit'), ('TruckUnitNote')
    , ('UnitCalculationFormula'), ('UnitCount'), ('UnitLocation'), ('UnitMainType')
    , ('UnitOfMeasure'), ('UnitOfMeasureSystemOfUnits'), ('UnitOfMeasureType')
    , ('UnitSchedule'), ('UnitSubType'), ('UploadLog'), ('UsaWellLocation')
    , ('UserGroup'), ('UserGroupSanjelUser'), ('UserGroupUserPermission'), ('UserPermission')
    , ('ValueUnitType'), ('VesselCount')
    , ('vp_BaseVariablePaySchedule'), ('vp_BTrainPaySchedule'), ('vp_ChemVanPaySchedule')
    , ('vp_CrewEfficiencyBonusPaySchedule'), ('vp_ExtendTravelPaySchedule')
    , ('vp_EXTLPaySchedule'), ('vp_HotShotPaySchedule')
    , ('vp_MonthlyJobCountIncentiveSchedule'), ('vp_PayArea'), ('vp_PayEntry')
    , ('vp_PayPeriod'), ('vp_PayPeriodSummary'), ('vp_PayPosition')
    , ('vp_PayPositionMapping'), ('vp_PayrollExportMapping'), ('vp_PaySummary')
    , ('vp_PaySummaryType'), ('vp_PayType'), ('vp_ProductHaulPaySchedule')
    , ('vp_RTBAPaySchedule'), ('vp_SelfLoadPaySchedule'), ('vp_StandbyPaySchedule')
    , ('WellLocation'), ('WellObjective')
    , ('wfr_AssignedPlan'), ('wfr_AssignedPlanComment'), ('wfr_AssignedPlanItem')
    , ('wfr_AssignedPlanItemStatus'), ('wfr_AssignedPlanMentor')
    , ('wfr_AssignedPlanNotification'), ('wfr_AssignedPlanStatus')
    , ('wfr_AssignedPlanTimeLine'), ('wfr_Plan'), ('wfr_PlanItem'), ('wfr_PlanItemNote')
    , ('wfr_PlanType'), ('wfr_PositionFamily')
    , ('WitsBox'), ('WitsBoxInformation'), ('WitsData')
    , ('wld_AerWellLicenseStaging'), ('wld_CasingHistory'), ('wld_CasingHistoryStaging')
    , ('wld_CasingPipe'), ('wld_JobCasingPipeStaging'), ('wld_JobHistoryStaging')
    , ('wld_JobOpenHoleStaging'), ('wld_OpenHole'), ('wld_PipeSegment'), ('wld_Well')
    , ('wld_Wellbore'), ('wld_WellboreSegment'), ('wld_WellChallenge'), ('wld_WellType')
    , ('WorkAssignment'), ('WorkerSchedule'), ('WorkType');

    DECLARE cur CURSOR LOCAL FAST_FORWARD FOR
        SELECT TableName FROM @Tables ORDER BY TableName;

    OPEN cur;
    FETCH NEXT FROM cur INTO @tbl;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        IF OBJECT_ID(@tbl, 'U') IS NOT NULL
        BEGIN
            BEGIN TRY
                SET @sql = N'INSERT INTO #SpFindResult (TableName, DuplicateId, DuplicateCount) '
                         + N'SELECT N''' + REPLACE(@tbl, N'''', N'''''') + N''', Id, COUNT(Id) '
                         + N'FROM ' + QUOTENAME(@tbl)
                         + N' WHERE effective_end_datetime > GETDATE() AND entity_status = 0 '
                         + N'GROUP BY Id HAVING COUNT(Id) > 1;';
                EXEC sp_executesql @sql;
            END TRY
            BEGIN CATCH
                -- Table lacks expected columns; skip silently
            END CATCH
        END
        FETCH NEXT FROM cur INTO @tbl;
    END

    CLOSE cur;
    DEALLOCATE cur;

    SELECT TableName, DuplicateId, DuplicateCount
    FROM   #SpFindResult
    ORDER BY TableName, DuplicateId;

    DROP TABLE #SpFindResult;
END;

GO




-- ============================================================
-- SECTION : Stored procedure  dbo.sp_CleanDuplicateData
-- ============================================================
CREATE OR ALTER PROCEDURE dbo.sp_CleanDuplicateData
AS
BEGIN
    SET NOCOUNT ON;

    IF OBJECT_ID('tempdb..#CleanLog') IS NOT NULL DROP TABLE #CleanLog;
    CREATE TABLE #CleanLog
    (
        TableName    NVARCHAR(255) NOT NULL,
        DeletedRows  INT           NOT NULL DEFAULT 0,
        ErrorMessage NVARCHAR(MAX) NULL
    );

    DECLARE @tbl          NVARCHAR(255);
    DECLARE @sql          NVARCHAR(MAX);
    DECLARE @totalDeleted INT          = 0;
    DECLARE @batchDeleted INT          = 0;
    DECLARE @errMsg       NVARCHAR(MAX);

    DECLARE @Tables TABLE (TableName NVARCHAR(255) NOT NULL);
    INSERT INTO @Tables (TableName) VALUES
    ('AdditionMethod'), ('AdditiveBlendMethod'), ('AdditiveFunction')
    , ('AdditiveType'), ('ArchivePlcData')
    , ('Bin'), ('BinInformation'), ('BinLoadHistory'), ('BinNote'), ('BinType')
    , ('BlendAdditiveMeasureUnit'), ('BlendAdditiveSection'), ('BlendCategory')
    , ('BlendChemical'), ('BlendChemicalSection'), ('BlendCostItem'), ('BlendCut')
    , ('BlendFluidType'), ('BlendLog'), ('BlendPrimaryCategory'), ('BlendRecipe')
    , ('BlendSample'), ('BlendSection'), ('BlendShippingFacade'), ('BlendTankLog')
    , ('BlendTransfer'), ('BlendUnloadSheet'), ('BonusPosition'), ('BulkerCrewLog')
    , ('CallSheet'), ('CallSheetBlendAdditiveSection'), ('CallSheetBlendSection')
    , ('Certificate'), ('ChartDefinition'), ('ClientCompany'), ('ClientConsultant')
    , ('Company'), ('ContractorCompany'), ('Country')
    , ('Crew'), ('CrewPosition'), ('CrewType'), ('CutDetail'), ('CutSize')
    , ('DcFlag'), ('DrillingCompany'), ('DrillOrder')
    , ('Employee'), ('EmployeeNote'), ('EmployeeProfile')
    , ('EntityUid'), ('EseFlag'), ('EstimateJob')
    , ('fld_BlendConsumption'), ('fld_BlendReport'), ('fld_ChangeRequest')
    , ('fld_FluidReturnSection'), ('fld_HSEIncidentDetailsServiceSection')
    , ('fld_HSEInformation'), ('fld_JobTag'), ('fld_MaintenanceNote')
    , ('fld_PostJobReport'), ('fld_ServiceReport'), ('fld_StorageInfo')
    , ('fld_UnitSection'), ('FreightCost')
    , ('GeneralWellLocation'), ('GeoWellLocation')
    , ('hse_IncidentType'), ('hse_IncidentTypePerformanceMetric')
    , ('hse_PerformanceMetric'), ('hse_PotentialSeverity'), ('hse_PrimaryIncident')
    , ('hse_PrimaryIncidentActualSeverity'), ('hse_PrimaryIncidentIncidentType')
    , ('hse_PrimaryIncidentPerformanceMetric'), ('hse_QualityObservationType')
    , ('hse_SeverityMatrixType')
    , ('JobBase'), ('JobDesign'), ('JobDesignBlendAdditiveSection')
    , ('JobDesignBlendSection'), ('JobDesignPumpingJobSection'), ('JobIntervalType')
    , ('JobLog'), ('JobMonitorSetting'), ('JobOrder'), ('JobRole')
    , ('JobTimeReport'), ('JobType')
    , ('Laboratory'), ('LocalDataTransmissionRecord'), ('LocationLookup')
    , ('Manifold'), ('ManifoldInformation'), ('ManifoldType')
    , ('MaterialInventory'), ('MeasureUnitSystem'), ('MeasureUnitType')
    , ('Note'), ('NTSWellLocation'), ('Nubbin'), ('NubbinInformation')
    , ('NubbinSize'), ('NubbinThreadType')
    , ('Person'), ('PlcData'), ('PlcDataCalculationFormula')
    , ('PlcDataTransmissionRecord'), ('PlcParameter')
    , ('PlugLoadingHead'), ('PlugLoadingHeadInformation')
    , ('PlugLoadingHeadManufacture'), ('PlugLoadingHeadSize')
    , ('PlugLoadingHeadSpecialty'), ('PlugLoadingHeadSub')
    , ('PlugLoadingHeadSubInformation'), ('PlugLoadingHeadSubSize')
    , ('PlugLoadingHeadSubThreadType'), ('PlugLoadingHeadThreadType')
    , ('PlugLoadingHeadType'), ('PlugManufacture'), ('PlugType'), ('PodLoad')
    , ('PrintingSetting'), ('ProcessedScmPlcLog')
    , ('Product'), ('ProductHaul'), ('ProductHaulFacade'), ('ProductHaulLoad')
    , ('ProductLoadSection'), ('Profile'), ('ProgramRequest')
    , ('ProvinceOrState'), ('PurchasePrice')
    , ('RemedialObjective'), ('Rig'), ('RigJob'), ('RigJobSanjelCrewSection')
    , ('RigJobThirdPartyBulkerCrewSection'), ('RigNote'), ('RigSize'), ('RigSizeType')
    , ('RigWorkReport'), ('RotationTemplate')
    , ('SalesProject'), ('SalesProjectStatusHistory'), ('SalesProjectUpdateHistory')
    , ('SalesSpecialtyProduct'), ('SanjelCompany'), ('SanjelCrew'), ('SanjelCrewNote')
    , ('SanjelCrewSchedule'), ('SanjelCrewTruckUnitSection'), ('SanjelCrewWorkerSection')
    , ('SanjelUser'), ('Schedule'), ('SeriesDefinition'), ('ServiceLine')
    , ('ServicePoint'), ('ServicePointNote'), ('ShiftType'), ('ShippingLoadSheet')
    , ('sld_LabDatabaseView'), ('sld_LabSample'), ('sld_LabTest'), ('sld_QualityControl')
    , ('sld_TestData'), ('sld_TestIteration'), ('sld_TestIterationBlendAdditiveSection')
    , ('sld_TestIterationBlendSection'), ('sld_TestIterationLabSampleSection')
    , ('sld_TestIterationLabTest'), ('sld_TestOutput'), ('sld_TestRequest')
    , ('sld_TestRequestBatchRequest'), ('sld_TestRequirement'), ('sld_TestRequirementLabTest')
    , ('sld_TestResult'), ('sld_TestResultFile'), ('sld_WaterAnalysis')
    , ('SpecialtyProduct'), ('StickDiagramTemplate'), ('StoragePod')
    , ('Swedge'), ('SwedgeInformation'), ('SwedgeSize'), ('SwedgeThreadType')
    , ('ThirdPartyBulkerCrew'), ('ThirdPartyBulkerCrewNote'), ('ThirdPartyBulkerCrewSchedule')
    , ('ThreadType'), ('TopDriveAdaptor'), ('TopDriveAdaptorSize')
    , ('TopDrivceAdaptorInformation'), ('TopDrviceAdaptorThreadType')
    , ('TorrenWellLocation'), ('TruckUnit'), ('TruckUnitNote')
    , ('UnitCalculationFormula'), ('UnitCount'), ('UnitLocation'), ('UnitMainType')
    , ('UnitOfMeasure'), ('UnitOfMeasureSystemOfUnits'), ('UnitOfMeasureType')
    , ('UnitSchedule'), ('UnitSubType'), ('UploadLog'), ('UsaWellLocation')
    , ('UserGroup'), ('UserGroupSanjelUser'), ('UserGroupUserPermission'), ('UserPermission')
    , ('ValueUnitType'), ('VesselCount')
    , ('vp_BaseVariablePaySchedule'), ('vp_BTrainPaySchedule'), ('vp_ChemVanPaySchedule')
    , ('vp_CrewEfficiencyBonusPaySchedule'), ('vp_ExtendTravelPaySchedule')
    , ('vp_EXTLPaySchedule'), ('vp_HotShotPaySchedule')
    , ('vp_MonthlyJobCountIncentiveSchedule'), ('vp_PayArea'), ('vp_PayEntry')
    , ('vp_PayPeriod'), ('vp_PayPeriodSummary'), ('vp_PayPosition')
    , ('vp_PayPositionMapping'), ('vp_PayrollExportMapping'), ('vp_PaySummary')
    , ('vp_PaySummaryType'), ('vp_PayType'), ('vp_ProductHaulPaySchedule')
    , ('vp_RTBAPaySchedule'), ('vp_SelfLoadPaySchedule'), ('vp_StandbyPaySchedule')
    , ('WellLocation'), ('WellObjective')
    , ('wfr_AssignedPlan'), ('wfr_AssignedPlanComment'), ('wfr_AssignedPlanItem')
    , ('wfr_AssignedPlanItemStatus'), ('wfr_AssignedPlanMentor')
    , ('wfr_AssignedPlanNotification'), ('wfr_AssignedPlanStatus')
    , ('wfr_AssignedPlanTimeLine'), ('wfr_Plan'), ('wfr_PlanItem'), ('wfr_PlanItemNote')
    , ('wfr_PlanType'), ('wfr_PositionFamily')
    , ('WitsBox'), ('WitsBoxInformation'), ('WitsData')
    , ('wld_AerWellLicenseStaging'), ('wld_CasingHistory'), ('wld_CasingHistoryStaging')
    , ('wld_CasingPipe'), ('wld_JobCasingPipeStaging'), ('wld_JobHistoryStaging')
    , ('wld_JobOpenHoleStaging'), ('wld_OpenHole'), ('wld_PipeSegment'), ('wld_Well')
    , ('wld_Wellbore'), ('wld_WellboreSegment'), ('wld_WellChallenge'), ('wld_WellType')
    , ('WorkAssignment'), ('WorkerSchedule'), ('WorkType');

    DECLARE cur CURSOR LOCAL FAST_FORWARD FOR
        SELECT TableName FROM @Tables ORDER BY TableName;

    OPEN cur;
    FETCH NEXT FROM cur INTO @tbl;

    WHILE @@FETCH_STATUS = 0
    BEGIN
        IF OBJECT_ID(@tbl, 'U') IS NOT NULL
        BEGIN
            BEGIN TRY
                -- Delete all active duplicates except the row with MAX(system_id) per Id.
                -- Runs as a single implicit-commit DELETE per table.
                SET @sql =
                      N'DELETE t '
                    + N'FROM '  + QUOTENAME(@tbl) + N' AS t '
                    + N'INNER JOIN ('
                    + N'    SELECT Id, MAX(system_id) AS Maxsystem_id '
                    + N'    FROM '  + QUOTENAME(@tbl)
                    + N'    WHERE effective_end_datetime > GETDATE() '
                    + N'    GROUP BY Id '
                    + N'    HAVING COUNT(Id) > 1'
                    + N') AS dup '
                    + N'    ON  t.Id       = dup.Id '
                    + N'    AND t.system_id <> dup.Maxsystem_id '
                    + N'WHERE t.effective_end_datetime > GETDATE();';

                EXEC sp_executesql @sql;

                SET @batchDeleted = @@ROWCOUNT;
                SET @totalDeleted = @totalDeleted + @batchDeleted;

                IF @batchDeleted > 0
                    INSERT INTO #CleanLog (TableName, DeletedRows)
                    VALUES (@tbl, @batchDeleted);
            END TRY
            BEGIN CATCH
                -- Capture the error and continue with remaining tables
                SET @errMsg = ERROR_MESSAGE();
                INSERT INTO #CleanLog (TableName, DeletedRows, ErrorMessage)
                VALUES (@tbl, 0, @errMsg);
            END CATCH
        END
        FETCH NEXT FROM cur INTO @tbl;
    END

    CLOSE cur;
    DEALLOCATE cur;

    -- Result set 1: per-table summary (tables with deletions or errors only)
    SELECT TableName, DeletedRows, ErrorMessage
    FROM   #CleanLog
    ORDER BY TableName;

    -- Result set 2: grand total
    SELECT @totalDeleted AS TotalDeletedRows;

    DROP TABLE #CleanLog;
END;

GO


```
</details>


### Mini project 8

<details><summary>Application Changes</summary>

### Post Job - Enhancements

 - **eServiceExpress:** Add Benchmark JobTag [#151](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/151)


 - Add Post Job Report attachment
    - **eServiceExpress:** Add Post Job Report Printing [#461](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/461)
    - **SanjelEService:** Auto attach PostJobReport PDF on Job Send [#156](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/156)
    - **SanjelEService:** Combining Job Post Job Reports and Charts [#158](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/158)


 - Add validations in Post Job
   - **SanjelEService:** Add validation of Post Job report for job complete and ready on Job Save. [#155](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/155)
    - **SanjelEService:** Set PostJobReport status(InProgress/Ready) on Save Job [#473](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/473)
    - **eServiceExpress:** Update PostJob page for Notes/Comments and validation [#156](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/156)

 - PostJobReport Data sync to Server(Update SanjelMessaging)
    - **SanjelMessaging:** Update SanjelData SanjelLibrary version(Only ExpressMessaging_Server need to deploy).

  - **SanjelEService:** Add Step footer to service ticket/service report print out [#169](https://github.com/Sanjel-Energy-Services/SanjelEService/issues/169)

### Architect Enhancement
 - **eServiceMDM:** Create SanjelData Model for Service Report [#459](https://github.com/Sanjel-Energy-Services/eService_WorkItems/issues/459)
 - **eServiceExpress:** Build up the SanjelData and eService mapping layer to allow eServiceExpress to access eService data. for migirating eService Model to SanjelData [#146](https://github.com/Sanjel-Energy-Services/eServiceExpress/issues/146)


> Database change
```sql
--eService6
INSERT INTO [dbo].[TYPE_VALUES_ConvertedToView] ([ID], [TYPE_INDEX], [TYPE_ID], [DESCRIPTION], [STATUS], [VERSION], [LAST_MODIFIED_USER_ID], [LAST_MODIFIED_USER_NAME], [LAST_MODIFIED_DATE_TIME], [LAST_OPERATION_TYPE], [EFFECTIVE_START_DATE_TIME], [EFFECTIVE_END_DATE_TIME]) 
VALUES (
    (SELECT ISNULL(MAX([ID]), 0) + 1 FROM [dbo].[TYPE_VALUES]),
    '10', '10', N'PostJobReport', NULL, '1', '1002348', N'bela', GETDATE(), '1', GETDATE(), '9999-12-31 23:59:59.0000000'
);
INSERT INTO [dbo].[TYPE_VALUES_ConvertedToView] ([ID], [TYPE_INDEX], [TYPE_ID], [DESCRIPTION], [STATUS], [VERSION], [LAST_MODIFIED_USER_ID], [LAST_MODIFIED_USER_NAME], [LAST_MODIFIED_DATE_TIME], [LAST_OPERATION_TYPE], [EFFECTIVE_START_DATE_TIME], [EFFECTIVE_END_DATE_TIME]) 
VALUES (
    (SELECT ISNULL(MAX([ID]), 0) + 1 FROM [dbo].[TYPE_VALUES]),
    '11', '10', N'Change Request', NULL, '1', '1002348', N'bela', GETDATE(), '1', GETDATE(), '9999-12-31 23:59:59.0000000'
);
```

```sql
--SanjelData
ALTER TABLE dbo.fld_JobTag
ADD EstimatedRevenue FLOAT NULL,
    CallSheetNumber INT NULL,
    ProgramId NVARCHAR(255) NULL,
    ProgramRevision INT NULL;

ALTER TABLE dbo.PostJobReport
ADD AdditionalProducts NVARCHAR(1000) NULL,
    HasAdditionalInformation INT NULL,
    HasAdditionalProducts INT NULL,
    HasMaintenanceNote INT NULL,
    HasDirectionRevised INT NULL,
    Status INT NULL;

UPDATE dbo.PostJobReport
SET HasDirectionRevised =
    CASE IsDirectionRevised
        WHEN 0 THEN 5
        WHEN 1 THEN 4
        ELSE NULL
    END;

UPDATE dbo.PostJobReport
SET CallSheetNumber = NULL
WHERE LTRIM(RTRIM(CallSheetNumber)) = '';
ALTER TABLE dbo.PostJobReport
ALTER COLUMN CallSheetNumber INT NULL;

--ALTER TABLE dbo.PostJobReport
--DROP COLUMN IsDirectionRevised;
GO
```

```sql
--SanjelData
CREATE TABLE [dbo].[fld_ServiceReport] (
[id] int NOT NULL ,
[system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY ,
[version] int NULL ,
[name] nvarchar(100) NULL ,
[description] nvarchar(500) NULL ,
[entity_status] int NULL ,
[owner_id] int NULL ,
[modified_user_id] int NULL ,
[modified_user_name] nvarchar(255) NULL ,
[modified_datetime] datetime2(7) NULL ,
[operation_type] int NULL ,
[effective_start_datetime] datetime2(7) NULL ,
[effective_end_datetime] datetime2(7) NULL ,
[JobNumber] nvarchar(255) NULL ,
[JobUniqueId] nvarchar(255) NULL ,
[DidFloatHold] int NULL ,
[IsFDASFunction] int NULL ,
[FDASFailReason] nvarchar(255) NULL
)
GO

CREATE TABLE [dbo].[fld_HSEInformation] (
[id] int NOT NULL ,
[system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY ,
[version] int NULL ,
[name] nvarchar(100) NULL ,
[description] nvarchar(500) NULL ,
[entity_status] int NULL ,
[owner_id] int NULL ,
[modified_user_id] int NULL ,
[modified_user_name] nvarchar(255) NULL ,
[modified_datetime] datetime2(7) NULL ,
[operation_type] int NULL ,
[effective_start_datetime] datetime2(7) NULL ,
[effective_end_datetime] datetime2(7) NULL ,
[QualityObservationTypeid] int NULL ,
[QualityObservationTypeSystemId] int NOT NULL ,
[QualityObservationTypeName] nvarchar(100) NULL ,
[QualityObservationTypeDescription] nvarchar(500) NULL ,
[ServiceReportid] int NULL ,
[ServiceReportSystemId] int NOT NULL ,
[ServiceReportName] nvarchar(100) NULL ,
[ServiceReportDescription] nvarchar(500) NULL ,
[IncidentsOnThisJob] int NULL ,
[WasJobDelayByCustomer] int NULL ,
[WasThereAnyQualityObservations] int NULL ,
[NumbersOfDelayHoursByCustomer] float NULL ,
[CommentForDelayByCustomer] nvarchar(255) NULL ,
[CommentForIncidentOnThisJob] nvarchar(255) NULL ,
[QualityObservationDetails] nvarchar(255) NULL
)
GO


CREATE TABLE [dbo].[fld_HSEIncidentDetailsServiceSection] (
[id] int NOT NULL ,
[system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY ,
[version] int NULL ,
[name] nvarchar(100) NULL ,
[description] nvarchar(500) NULL ,
[entity_status] int NULL ,
[owner_id] int NULL ,
[modified_user_id] int NULL ,
[modified_user_name] nvarchar(255) NULL ,
[modified_datetime] datetime2(7) NULL ,
[operation_type] int NULL ,
[effective_start_datetime] datetime2(7) NULL ,
[effective_end_datetime] datetime2(7) NULL ,
[HSEInformationid] int NULL ,
[HSEInformationSystemId] int NOT NULL ,
[HSEInformationName] nvarchar(100) NULL ,
[HSEInformationDescription] nvarchar(500) NULL ,
[IncidentTypeid] int NULL ,
[IncidentTypeSystemId] int NOT NULL ,
[IncidentTypeName] nvarchar(100) NULL ,
[IncidentTypeDescription] nvarchar(500) NULL ,
[PerformanceMetricid] int NULL ,
[PerformanceMetricSystemId] int NOT NULL ,
[PerformanceMetricName] nvarchar(100) NULL ,
[PerformanceMetricDescription] nvarchar(500) NULL ,
[PotentialSeverityid] int NULL ,
[PotentialSeveritySystemId] int NOT NULL ,
[PotentialSeverityName] nvarchar(100) NULL ,
[PotentialSeverityDescription] nvarchar(500) NULL ,
[PrimaryIncidentid] int NULL ,
[PrimaryIncidentSystemId] int NOT NULL ,
[PrimaryIncidentName] nvarchar(100) NULL ,
[PrimaryIncidentDescription] nvarchar(500) NULL ,
[PrimaryUnitNumberid] int NULL ,
[PrimaryUnitNumberSystemId] int NOT NULL ,
[PrimaryUnitNumberName] nvarchar(100) NULL ,
[PrimaryUnitNumberDescription] nvarchar(500) NULL ,
[SeverityMatrixTypeid] int NULL ,
[SeverityMatrixTypeSystemId] int NOT NULL ,
[SeverityMatrixTypeName] nvarchar(100) NULL ,
[SeverityMatrixTypeDescription] nvarchar(500) NULL ,
[ClientReactionAdviceNotification] nvarchar(255) NULL ,
[NonProductiveTime] int NULL ,
[EventsLeadingUpToIncident] nvarchar(255) NULL ,
[ImmediateActionsTaken] nvarchar(255) NULL ,
[DetailedIncidentDescription] nvarchar(255) NULL ,
[BriefIncidentDescription] nvarchar(255) NULL ,
[TimeOfOccurrence] datetime2(7) NULL
)
GO


CREATE TABLE [dbo].[fld_FluidReturnSection] (
[id] int NOT NULL ,
[system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY ,
[version] int NULL ,
[name] nvarchar(100) NULL ,
[description] nvarchar(500) NULL ,
[entity_status] int NULL ,
[owner_id] int NULL ,
[modified_user_id] int NULL ,
[modified_user_name] nvarchar(255) NULL ,
[modified_datetime] datetime2(7) NULL ,
[operation_type] int NULL ,
[effective_start_datetime] datetime2(7) NULL ,
[effective_end_datetime] datetime2(7) NULL ,
[FluidReturnType] int NULL ,
[ServiceReportid] int NULL ,
[ServiceReportSystemId] int NOT NULL ,
[ServiceReportName] nvarchar(100) NULL ,
[ServiceReportDescription] nvarchar(500) NULL ,
[IntervalNumber] int NULL ,
[IntervalName] nvarchar(255) NULL ,
[IsFluidReturn] int NULL ,
[FluidReturnVolume] float NULL ,
[FluidReturnTemperature] float NULL ,
[FluidReturnDensity] float NULL
)
GO


CREATE TABLE [dbo].[fld_UnitSection] (
[id] int NOT NULL ,
[system_id] int NOT NULL IDENTITY(1,1) PRIMARY KEY ,
[version] int NULL ,
[name] nvarchar(100) NULL ,
[description] nvarchar(500) NULL ,
[entity_status] int NULL ,
[owner_id] int NULL ,
[modified_user_id] int NULL ,
[modified_user_name] nvarchar(255) NULL ,
[modified_datetime] datetime2(7) NULL ,
[operation_type] int NULL ,
[effective_start_datetime] datetime2(7) NULL ,
[effective_end_datetime] datetime2(7) NULL ,
[ServiceReportid] int NULL ,
[ServiceReportSystemId] int NOT NULL ,
[ServiceReportName] nvarchar(100) NULL ,
[ServiceReportDescription] nvarchar(500) NULL ,
[TractorUnitid] int NULL ,
[TractorUnitSystemId] int NOT NULL ,
[TractorUnitName] nvarchar(100) NULL ,
[TractorUnitDescription] nvarchar(500) NULL ,
[TruckUnitid] int NULL,
[TruckUnitSystemId] int NOT NULL ,
[TruckUnitName] nvarchar(100) NULL ,
[TruckUnitDescription] nvarchar(500) NULL 
)
GO

```

</details>

### Mini project 7

<details><summary>Application Changes</summary>
- Put mosquitto log in application logging folder#19

- Add IsNewAdded in BlendSection #46

- Set and Sort CallSheet/Job BlendSection by EventNumber #148

- Split hauls are not loaded to post job report properly #143

- Call Sheet Update revision 4 times may set wrong IsActive flag #144

```sql
ALTER TABLE [PRG_BLEND_SCTNS] ADD [IS_NEW_ADDED] BIT DEFAULT 0;

ALTER TABLE [PUMP_BLEND_SCTNS] ADD [IS_NEW_ADDED] BIT DEFAULT 0;

ALTER TABLE [PSPT_BLEND_SCTNS] ADD [IS_NEW_ADDED] BIT DEFAULT 0;
```

</details>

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

- **Move UnitCount from view to table [#2371](https://github.com/Sanjel-Energy-Services/DigitalResourceBoard/issues/2371)**
    - `DRB: Performance Optimization`.

```sql
USE [SanjelDataUAT];
GO


drop view unitcount;
Go

CREATE TABLE [UnitCount] ([id] [int] IDENTITY(1,1) NOT NULL,[entity_status] [int] NULL,owner_id int NULL,name [nvarchar](100) NULL,description [nvarchar](500) NULL,[ScmsCount] int,[ScmtCount] int,[UnitStatus] int,[WorkDate] datetime,[ServicePointid] int,[ServicePointName] [nvarchar](100) NULL,[ServicePointDescription] [nvarchar](500) NULL,[ServicePointSystemId] [int] Not NULL);
Go

-- Refresh data daily @2am 

SET ANSI_NULLS ON;
GO
SET QUOTED_IDENTIFIER ON;
GO

;WITH 
service_points AS
(
    SELECT
        id,
        name
    FROM
        dbo.ServicePoint
    WHERE
        id NOT IN (62)
        AND effective_end_datetime > GETDATE()
),
all_units AS
(
    SELECT * 
    FROM
    (
        SELECT
            id,
            UnitNumber,
            ServicePointid,
            CASE
                WHEN UnitSubTypeid IN (276) AND UnitNumber LIKE '745___' THEN 'Pumper Tractor'
                WHEN UnitSubTypeid IN (276) AND UnitNumber LIKE '746___' THEN 'Bulker Tractor'
                WHEN UnitSubTypeid IN (205) THEN 'Pumper Trailer'
                WHEN UnitSubTypeid IN (15, 280) THEN 'B-train'
                WHEN UnitSubTypeid IN (101, 61, 27) THEN 'Bulker Trailer'
                WHEN UnitSubTypeid IN (62, 238, 71, 288, 291) THEN 'Pumper'
                WHEN UnitSubTypeid IN (93, 94, 95) THEN 'Pickup'
                ELSE 'NA'
            END AS Category,
            CASE
                WHEN UnitSubTypeid IN (205) THEN 'SCMT'
                WHEN UnitSubTypeid IN (238) THEN 'SCMS'
                ELSE 'NA'
            END AS Scmt_Scms,
            effective_end_datetime
        FROM
        (
            SELECT
                id,
                UnitNumber,
                effective_end_datetime,
                ServicePointid,
                UnitSubTypeid,
                ROW_NUMBER() OVER (PARTITION BY id ORDER BY version DESC) rn
            FROM
                dbo.TruckUnit
            WHERE
                UnitMainTypeid IN (1, 2, 3, 4, 5)
                AND UnitNumber IS NOT NULL
        ) u
        WHERE
            rn = 1
    ) a
    WHERE
        Scmt_Scms IN ('SCMT', 'SCMS')
),
scheduled_crews AS
(
    SELECT
        a.*
    FROM
    (
        SELECT
            id,
            SanjelCrewid,
            StartTime,
            EndTime,
            WorkingServicePointid,
            ROW_NUMBER() OVER (PARTITION BY SanjelCrewName, StartTime, EndTime ORDER BY id DESC, version DESC) rn
        FROM
            dbo.SanjelCrewSchedule
        WHERE
            [Type] IN (1)
            AND effective_end_datetime > GETDATE()
    ) a
    WHERE
        rn = 1
),
scheduled_pumpers AS
(
    SELECT
        s.id,
        s.TruckUnitid,
        s.TruckUnitName,
        s.SanjelCrewid,
        c.StartTime,
        c.EndTime,
        c.WorkingServicePointid,
        c.id AS CrewScheduleId,
        p.Scmt_Scms,
        p.ServicePointid
    FROM
        scheduled_crews c
        INNER JOIN dbo.SanjelCrewTruckUnitSection s ON s.SanjelCrewid = c.SanjelCrewid
        INNER JOIN all_units p ON p.id = s.TruckUnitid AND p.Scmt_Scms IN ('SCMT', 'SCMS')
    WHERE
        s.effective_end_datetime > GETDATE()
),
inactive_units AS
(
    SELECT
        SearchName COLLATE Latin1_General_CI_AS AS UnitNumber,
        Condition,
        ValidFromDateTime,
        IIF(ValidToDateTime = CAST(GETDATE() AS date), '2099-12-31', ValidToDateTime) AS ValidToDateTime
    FROM
        SYN_DW_AX_AssetsHistoricalConditions
    WHERE
        Condition <> 'Active'
),
Dates AS
(
    SELECT *
    FROM
    (
        SELECT TOP (DATEDIFF(day, '2022-10-01', '2029-12-31') + 1)
               CAST(DATEADD(day, ROW_NUMBER() OVER (ORDER BY a.object_id) - 1, '2022-10-01') AS date) AS [Date]
        FROM
            sys.all_objects a
            CROSS JOIN sys.all_objects b
    ) a
    WHERE
        [Date] < (SELECT MAX(EndTime) FROM scheduled_pumpers)
)

INSERT INTO dbo.UnitCount
(
    entity_status,
    owner_id,
    name,
    description,
    ScmsCount,
    ScmtCount,
    UnitStatus,
    WorkDate,
    ServicePointid,
    ServicePointName,
    ServicePointDescription,
    ServicePointSystemId
)
SELECT
    -- entity_status
    CAST(0 AS int) AS entity_status,
    -- owner_id
    CAST(0 AS int) AS owner_id,
    -- name
    CAST(NULL AS nvarchar(100)) AS name,
    -- description
    CAST(NULL AS nvarchar(500)) AS description,
    -- ScmsCount (note: table has ScmsCount then ScmtCount)
    CAST(ScmsCount AS int) AS ScmsCount,
    -- ScmtCount
    CAST(ScmtCount AS int) AS ScmtCount,
    -- UnitStatus
    CAST(UnitStatus AS int) AS UnitStatus,
    -- WorkDate
    CAST(WorkDate AS datetime) AS WorkDate,
    -- ServicePointid
    CAST(ServicePointId AS int) AS ServicePointid,
    -- ServicePointName
    CAST(ServicePointName AS nvarchar(100)) AS ServicePointName,
    -- ServicePointDescription
    CAST(NULL AS nvarchar(500)) AS ServicePointDescription,
    -- ServicePointSystemId
    CAST(0 AS int) AS ServicePointSystemId
FROM
(
    SELECT
        d.[Date] AS WorkDate,
        dd.id AS ServicePointId,
        dd.name AS ServicePointName,
        SUM(IIF(au.Scmt_Scms = 'SCMT', 1, 0)) AS ScmtCount,
        SUM(IIF(au.Scmt_Scms = 'SCMS', 1, 0)) AS ScmsCount,
        1 AS UnitStatus
    FROM
        Dates d
        JOIN service_points dd ON 1 = 1
        LEFT JOIN all_units au 
            ON au.ServicePointid = dd.id 
           AND d.[Date] < au.effective_end_datetime
        LEFT JOIN inactive_units ip 
            ON ip.UnitNumber = au.UnitNumber 
           AND d.[Date] >= ip.ValidFromDateTime 
           AND d.[Date] <= ip.ValidToDateTime
    WHERE
        ip.UnitNumber IS NULL
    GROUP BY
        d.[Date],
        dd.id,
        dd.name

    UNION

    SELECT
        d.[Date] AS WorkDate,
        dd.id AS ServicePointId,
        dd.name AS ServicePointName,
        SUM(IIF(sp.Scmt_Scms = 'SCMT', 1, 0)) AS ScmtCount,
        SUM(IIF(sp.Scmt_Scms = 'SCMS', 1, 0)) AS ScmsCount,
        2 AS UnitStatus
    FROM
        Dates d
        JOIN service_points dd ON 1 = 1
        LEFT JOIN scheduled_pumpers sp 
            ON sp.WorkingServicePointid = dd.id 
           AND d.[Date] >= sp.StartTime 
           AND d.[Date] <  sp.EndTime
    GROUP BY
        d.[Date],
        dd.id,
        dd.name
) a;
GO

```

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

</details>