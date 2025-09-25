## Preparation for deployment

### Find last IDs 

1. Query SanjelData to find follwing ids.

```sql
select top(1) Id from ProductHaulLoad where effective_end_datetime>getdate() order by id desc;
select top(1) Id from BlendSample where effective_end_datetime>getdate() order by id desc;
select top(1) Id from CallSheet order by id desc;
select top(1) Id from sld_LabSample where effective_end_datetime>getdate() order by id desc;
select top(1) Id from sld_TestRequest where effective_end_datetime>getdate() order by id desc;
select top(1) Id from rigjob where effective_end_datetime>getdate() order by id desc;

```
2.Update Newest IDs  table by using above values

PowerAutomate --> Solutions --> Blending App --> Tables --> Newest IDs

