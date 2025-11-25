## Nov 25

### eServiceOnline


```sql
  
--Add Table Laboratory
CREATE TABLE [dbo].[Laboratory] (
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
[effective_end_datetime] datetime2(7) NULL 
)
GO

-- ALTER TABLE ProductHaulLoad,BlendSample,LabSample,TestRequest

ALTER TABLE [ProductHaulLoad] ADD [LaboratoryId] INT;
ALTER TABLE [ProductHaulLoad] ADD [LaboratorySystemId] INT;
ALTER TABLE [ProductHaulLoad] ADD [LaboratoryName] NVARCHAR(255);
ALTER TABLE [ProductHaulLoad] ADD [LaboratoryDescription] NVARCHAR(500);

ALTER TABLE [BlendSample] ADD [LaboratoryId] INT;
ALTER TABLE [BlendSample] ADD [LaboratorySystemId] INT;
ALTER TABLE [BlendSample] ADD [LaboratoryName] NVARCHAR(255);
ALTER TABLE [BlendSample] ADD [LaboratoryDescription] NVARCHAR(500);

ALTER TABLE [sld_LabSample] ADD [LaboratoryId] INT;
ALTER TABLE [sld_LabSample] ADD [LaboratorySystemId] INT;
ALTER TABLE [sld_LabSample] ADD [LaboratoryName] NVARCHAR(255);
ALTER TABLE [sld_LabSample] ADD [LaboratoryDescription] NVARCHAR(500);

ALTER TABLE [sld_TestRequest] ADD [LaboratoryId] INT;
ALTER TABLE [sld_TestRequest] ADD [LaboratorySystemId] INT;
ALTER TABLE [sld_TestRequest] ADD [LaboratoryName] NVARCHAR(255);
ALTER TABLE [sld_TestRequest] ADD [LaboratoryDescription] NVARCHAR(500);

GO


-- Init Table Laboratory data

-- Enable identity insert
SET IDENTITY_INSERT [dbo].[Laboratory] ON;
-- Insert Laboratory records
INSERT INTO [dbo].[Laboratory] (
    [id],
    [system_id],
    [version],
    [name],
    [description],
    [entity_status],
    [owner_id],
    [modified_user_id],
    [modified_user_name],
    [modified_datetime],
    [operation_type],
    [effective_start_datetime],
    [effective_end_datetime]
)
VALUES
-- Calgary Laboratory
(1, 1, 1, 'Calgary', 'CGY', 0, 0, 0, NULL, GETDATE(), 1, GETDATE(), '9999-12-31 23:59:59.0000000'),

-- Grande Prairie Laboratory  
(2, 2, 1, 'Grande Prairie', 'GP', 0, 0, 0, NULL, GETDATE(), 1, GETDATE(), '9999-12-31 23:59:59.0000000'),

-- Edmonton Laboratory
(3, 3, 1, 'Edmonton', 'EDM', 0, 0, 0, NULL, GETDATE(), 1, GETDATE(), '9999-12-31 23:59:59.0000000');

-- Disable identity insert
SET IDENTITY_INSERT [dbo].[Laboratory] OFF;
GO

```