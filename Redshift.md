## Bulk load CSVs in Parallel
Specifying the "folder" path prefix will parallel load all CSVs inside

```
COPY engagements FROM 's3://redshift-bucket/records-backfill/' CREDENTIALS 'aws_access_key_id=REDACTED;aws_secret_access_key=REDACTED' CSV QUOTE '"' DELIMITER '|' NULL AS 'NULL';
-- INFO:  Load into table 'records_backfill' completed, 1000000 record(s) loaded successfully.
```