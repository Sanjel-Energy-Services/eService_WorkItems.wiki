# Batch Request (ProductHaulLoad)

## Business Rule 1: If a batch request is created from a job, it must be set OnLocation if the job is completed. 
- Through product haul
- Go with Crew and completed with job
- Scheduled and stored in bulk plant, hauled by multiple hauls.

**Scenario 1: There some of ProductHaulLoad effective record's ProductHaulLoadLifeStatus isis in (1,3,4,15,16)  -- (Scheduled to BlendCompleted). If it is associated rig job's joblifestatus is 8 which means Completed, the ProductHaulLoad record's ProductHaulLoadLifeStatus needs to be set as 2 which means OnLocation. The ProductHaulLoad and RigJob are linked by callsheetId.**

### Pre‑execution check (what would be fixed?)

Lists effective ProductHaulLoad rows that are currently ProductHaulLoadLifeStatus is in (1,3,4,15,16)  -- (Scheduled to BlendCompleted) and whose associated effective RigJob (by CallSheetId) has JobLifeStatus = 8 (Completed). Optional filter: @BulkPlantId. 


```sql
DECLARE @BulkPlantId INT = 2347;  -- set to a specific BulkPlantid (e.g., 123) or leave NULL for all

DECLARE @MaxDt DATETIME2(7) = '9999-12-31 23:59:59.0000000';

SELECT
    p.Id                    AS ProductHaulLoadId,
    p.[version]             AS CurrentVersion,
    p.BulkPlantid,
    p.CallSheetId,
    p.ProductHaulLoadLifeStatus,
    r.Id                    AS RigJobId,
    r.JobLifeStatus
FROM dbo.ProductHaulLoad p
JOIN dbo.RigJob r
  ON r.CallSheetId = p.CallSheetId
WHERE
    -- PHL effective row
    p.entity_status = 0
    AND p.effective_end_datetime = @MaxDt
    AND p.ProductHaulLoadLifeStatus in (1,3,4,15,16)  -- Scheduled to BlendCompleted
    -- RigJob effective & Completed
    AND r.entity_status = 0
    AND r.effective_end_datetime = @MaxDt
    AND r.JobLifeStatus = 8              -- Completed
    -- optional filter by BulkPlant
    AND (@BulkPlantId IS NULL OR p.BulkPlantid = @BulkPlantId)
	AND r.callsheetId <> 0
ORDER BY p.BulkPlantid, p.Id;
```

#### Stored procedure (version‑safe, set‑based fix)

Closes each current effective offending ProductHaulLoad row at the same timestamp.
Inserts a new effective version with all business columns copied and only ProductHaulLoadLifeStatus changed to 2 (OnLocation).
Sets modified_user_id, modified_user_name, modified_datetime = @Now.
Filterable to one BulkPlantId (or all plants when NULL).
Idempotent: if no matches, it exits cleanly.
Uses XACT_ABORT, transactional checks, and a light invariant check.
Schema/columns are from your DDLs. 


```sql
CREATE OR ALTER PROCEDURE dbo.Fix_ProductHaulLoadLifeStatus_ForCompletedRigJobs
    @modified_user_id    INT,
    @modified_user_name  NVARCHAR(255),
    @BulkPlantId         INT = NULL   -- NULL = all bulk plants
AS
BEGIN
    SET XACT_ABORT ON;
    SET NOCOUNT ON;

    DECLARE @Now   DATETIME2(7) = GetDate();
    DECLARE @MaxDt DATETIME2(7) = '9999-12-31 23:59:59.0000000';

    IF OBJECT_ID('tempdb..#ToFix') IS NOT NULL DROP TABLE #ToFix;

    CREATE TABLE #ToFix (
        Id             INT           NOT NULL PRIMARY KEY,
        CurrentVersion INT           NOT NULL,
        NextVersion    INT           NOT NULL
    );

    --------------------------------------------------------------------------------
    -- 1) Identify the effective PHL rows that require fixing (optionally by plant)
    --------------------------------------------------------------------------------
    WITH EffectivePHL AS (
        SELECT p.*
        FROM dbo.ProductHaulLoad p WITH (READCOMMITTEDLOCK)
        WHERE p.entity_status = 0
          AND p.effective_end_datetime = @MaxDt
    AND p.ProductHaulLoadLifeStatus in (1,3,4,15,16)  -- Scheduled to BlendCompleted
          AND (@BulkPlantId IS NULL OR p.BulkPlantid = @BulkPlantId)
		  AND P.callsheetId <> 0
    ),
    EffectiveRigJob AS (
        SELECT r.*
        FROM dbo.RigJob r WITH (READCOMMITTEDLOCK)
        WHERE r.entity_status = 0
          AND r.effective_end_datetime = @MaxDt
          AND r.JobLifeStatus = 8              -- Completed
		  AND r.callsheetId <> 0
    )
    INSERT #ToFix (Id, CurrentVersion, NextVersion)
    SELECT p.Id,
           p.[version]      AS CurrentVersion,
           p.[version] + 1  AS NextVersion
    FROM EffectivePHL p
    JOIN EffectiveRigJob r
      ON r.CallSheetId = p.CallSheetId
    GROUP BY p.Id, p.[version];

    IF NOT EXISTS (SELECT 1 FROM #ToFix)
    BEGIN
        -- Nothing to do
        RETURN;
    END

    --------------------------------------------------------------------------------
    -- 2) Close the current effective rows
    --------------------------------------------------------------------------------
    BEGIN TRAN;

    UPDATE p WITH (ROWLOCK)
    SET p.effective_end_datetime = @Now,
        p.modified_user_id       = @modified_user_id,
        p.modified_user_name     = @modified_user_name,
        p.modified_datetime      = @Now
    FROM dbo.ProductHaulLoad p
    JOIN #ToFix f
      ON f.Id = p.Id
    WHERE p.entity_status = 0
      AND p.effective_end_datetime = @MaxDt;

    -- Invariant: exactly one row closed per Id we intend to fix
    IF EXISTS (
        SELECT f.Id
        FROM #ToFix f
        LEFT JOIN dbo.ProductHaulLoad p
          ON p.Id = f.Id
         AND p.effective_end_datetime = @Now
        GROUP BY f.Id
        HAVING COUNT(p.Id) <> 1
    )
    BEGIN
        ROLLBACK;
        THROW 50020, 'Invariant breach: failed to close exactly one effective ProductHaulLoad row per Id.', 1;
    END

    --------------------------------------------------------------------------------
    -- 3) Insert next version with ProductHaulLoadLifeStatus = 2 (OnLocation)
    --    Copy all business fields from the just-closed row (end time = @Now).
    --------------------------------------------------------------------------------
    INSERT dbo.ProductHaulLoad (
        Id, [version], effective_start_datetime, effective_end_datetime, entity_status,
        owner_id, name, description,             -- NOTE: system_id is IDENTITY; do not insert
        modified_user_id, modified_user_name, modified_datetime, operation_type,
        Binid, BinName, BinDescription, BinSystemId,
        BlendCategoryid, BlendCategoryName, BlendCategoryDescription, BlendCategorySystemId,
        BlendChemicalid, BlendChemicalName, BlendChemicalDescription, BlendChemicalSystemId,
        BulkPlantid, BulkPlantName, BulkPlantDescription, BulkPlantSystemId,
        Customerid, CustomerName, CustomerDescription, CustomerSystemId,
        JobTypeid, JobTypeName, JobTypeDescription, JobTypeSystemId,
        Laboratoryid, LaboratoryName, LaboratoryDescription, LaboratorySystemId,
        ProductHaulid, ProductHaulName, ProductHaulDescription, ProductHaulSystemId,
        Rigid, RigName, RigDescription, RigSystemId,
        ServicePointid, ServicePointName, ServicePointDescription, ServicePointSystemId,
        SourceStorageid, SourceStorageName, SourceStorageDescription, SourceStorageSystemId,
        TotalTonnageUnitid, TotalTonnageUnitName, TotalTonnageUnitDescription, TotalTonnageUnitSystemId,
        Unitid, UnitName, UnitDescription, UnitSystemId,
        BaseBlendWeight, BlendSectionId, BlendShippingStatus, BlendTestingStatus, BulkVolume,
        CallSheetId, CallSheetNumber, ClientRepresentative, Comments, Density,
        DispatchBy, DriverName, EstmatedLoadTime, ExpectedOnLocationTime, IsBlendTest,
        IsGoWithCrew, IsTotalBlendTonnage, JobDate, LoadSheetSerialNumber, MixWater,
        OnLocationTime, PodIndex, ProductHaulLoadLifeStatus, ProgramId, RemainsAmount,
        SackWeight, TotalBlendWeight, WellLocation, Yield, ProgramVersion,
        IsAirborneHazard, NeedFlush, BlendRequestType, RefBlendRequestId, BatchNumber,
        DistrictApprovalStatus, DistrictApprovedBy, RegionApprovalStatus, RegionApprovedBy, RiskMatrix,
        RiskColor, ClientApprovalStatus, ClientApprovedBy, EngineerApprovalStatus, EngineerApprovedBy,
        IntervalNumber, ExecuteOrder
    )
    SELECT
        p.Id,
        f.NextVersion,
        @Now,              -- start
        @MaxDt,            -- end
        0,                 -- effective
        p.owner_id, p.name, p.description, 
        -- system_id is IDENTITY; exclude from column list above (kept here for clarity)
        @modified_user_id, @modified_user_name, @Now, p.operation_type,
        p.Binid, p.BinName, p.BinDescription, p.BinSystemId,
        p.BlendCategoryid, p.BlendCategoryName, p.BlendCategoryDescription, p.BlendCategorySystemId,
        p.BlendChemicalid, p.BlendChemicalName, p.BlendChemicalDescription, p.BlendChemicalSystemId,
        p.BulkPlantid, p.BulkPlantName, p.BulkPlantDescription, p.BulkPlantSystemId,
        p.Customerid, p.CustomerName, p.CustomerDescription, p.CustomerSystemId,
        p.JobTypeid, p.JobTypeName, p.JobTypeDescription, p.JobTypeSystemId,
        p.Laboratoryid, p.LaboratoryName, p.LaboratoryDescription, p.LaboratorySystemId,
        p.ProductHaulid, p.ProductHaulName, p.ProductHaulDescription, p.ProductHaulSystemId,
        p.Rigid, p.RigName, p.RigDescription, p.RigSystemId,
        p.ServicePointid, p.ServicePointName, p.ServicePointDescription, p.ServicePointSystemId,
        p.SourceStorageid, p.SourceStorageName, p.SourceStorageDescription, p.SourceStorageSystemId,
        p.TotalTonnageUnitid, p.TotalTonnageUnitName, p.TotalTonnageUnitDescription, p.TotalTonnageUnitSystemId,
        p.Unitid, p.UnitName, p.UnitDescription, p.UnitSystemId,
        p.BaseBlendWeight, p.BlendSectionId, p.BlendShippingStatus, p.BlendTestingStatus, p.BulkVolume,
        p.CallSheetId, p.CallSheetNumber, p.ClientRepresentative, p.Comments, p.Density,
        p.DispatchBy, p.DriverName, p.EstmatedLoadTime, p.ExpectedOnLocationTime, p.IsBlendTest,
        p.IsGoWithCrew, p.IsTotalBlendTonnage, p.JobDate, p.LoadSheetSerialNumber, p.MixWater,
        p.OnLocationTime, p.PodIndex,
        2 /* OnLocation */,
        p.ProgramId, p.RemainsAmount,
        p.SackWeight, p.TotalBlendWeight, p.WellLocation, p.Yield, p.ProgramVersion,
        p.IsAirborneHazard, p.NeedFlush, p.BlendRequestType, p.RefBlendRequestId, p.BatchNumber,
        p.DistrictApprovalStatus, p.DistrictApprovedBy, p.RegionApprovalStatus, p.RegionApprovedBy, p.RiskMatrix,
        p.RiskColor, p.ClientApprovalStatus, p.ClientApprovedBy, p.EngineerApprovalStatus, p.EngineerApprovedBy,
        p.IntervalNumber, p.ExecuteOrder
    FROM dbo.ProductHaulLoad p WITH (HOLDLOCK)
    JOIN #ToFix f
      ON f.Id = p.Id
    WHERE p.effective_end_datetime = @Now;  -- the rows we just closed

    COMMIT;

    --------------------------------------------------------------------------------
    -- 4) Return a summary of what changed
    --------------------------------------------------------------------------------
    SELECT f.Id               AS ProductHaulLoadId,
           f.CurrentVersion   AS OldVersion,
           f.NextVersion      AS NewVersion
    FROM #ToFix f
    ORDER BY f.Id;
END
GO
```

### Execute the fix 

```sql
EXEC dbo.Fix_ProductHaulLoadLifeStatus_ForCompletedRigJobs
     @modified_user_id   = 0,
     @modified_user_name = N'Data Cleanup 260203',
     @BulkPlantId        = 2347;     -- NULL to all plants
```


## Rule 2 - Effective record should not be more than ONE

```sql
CREATE OR ALTER PROCEDURE [dbo].[usp_FixProductHaulLoadDuplicateEffectiveRecords]
    @DryRun BIT = 1   -- 1 = preview only, 0 = apply fix
AS
BEGIN
    SET NOCOUNT ON;

    -- -------------------------------------------------------------------------
    -- Identify defect records:
    --   For every id that has more than one row with effective_end_datetime in
    --   the future, all rows except the highest version are defective.
    --   Each defective row's effective_end_datetime should be the
    --   effective_start_datetime of the immediately following version.
    -- -------------------------------------------------------------------------

    IF OBJECT_ID('tempdb..#DefectRecords') IS NOT NULL
        DROP TABLE #DefectRecords;

    ;WITH EffectiveRows AS (
        SELECT
            system_id,
            id,
            version,
            effective_start_datetime,
            effective_end_datetime,
            -- The start of the next version becomes the corrected end of this one
            LEAD(effective_start_datetime) OVER (
                PARTITION BY id
                ORDER BY version ASC
            )                                        AS new_effective_end_datetime,
            COUNT(*) OVER (PARTITION BY id)          AS effective_count
        FROM dbo.ProductHaulLoad
        WHERE effective_end_datetime > GETDATE()
    )
    SELECT
        system_id,
        id,
        version,
        effective_start_datetime,
        effective_end_datetime          AS current_effective_end_datetime,
        new_effective_end_datetime
    INTO #DefectRecords
    FROM EffectiveRows
    WHERE effective_count > 1           -- id has duplicate effective rows
      AND new_effective_end_datetime IS NOT NULL;  -- exclude the last (kept) version

    -- -------------------------------------------------------------------------
    -- Report / Apply
    -- -------------------------------------------------------------------------

    IF @DryRun = 1
    BEGIN
        -- Summary
        SELECT
            COUNT(DISTINCT id)  AS affected_id_count,
            COUNT(*)            AS defect_row_count
        FROM #DefectRecords;

        -- Detail
        SELECT
            dr.id,
            dr.system_id,
            dr.version,
            dr.effective_start_datetime,
            dr.current_effective_end_datetime,
            dr.new_effective_end_datetime,
            'effective_end_datetime will be set to new_effective_end_datetime' AS proposed_fix
        FROM #DefectRecords dr
        ORDER BY dr.id, dr.version;
    END
    ELSE
    BEGIN
        UPDATE phl
        SET    phl.effective_end_datetime = dr.new_effective_end_datetime
        FROM   dbo.ProductHaulLoad          phl
        INNER JOIN #DefectRecords           dr  ON phl.system_id = dr.system_id;

        DECLARE @Fixed INT = @@ROWCOUNT;
        PRINT CAST(@Fixed AS VARCHAR(10)) + ' defect record(s) fixed.';
    END

    DROP TABLE #DefectRecords;
END;
GO

-- -------------------------------------------------------------------------
-- Usage
-- -------------------------------------------------------------------------
-- Preview (default):
EXEC dbo.usp_FixProductHaulLoadDuplicateEffectiveRecords @DryRun = 1;

-- Apply fix:
-- EXEC dbo.usp_FixProductHaulLoadDuplicateEffectiveRecords @DryRun = 0;

```



