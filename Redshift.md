### Bulk load CSVs in Parallel
Specifying the "folder" path prefix will parallel load all CSVs inside

```SQL
COPY engagements FROM 's3://redshift-bucket/records-backfill/' CREDENTIALS 'aws_access_key_id=REDACTED;aws_secret_access_key=REDACTED' CSV QUOTE '"' DELIMITER '|' NULL AS 'NULL';
-- INFO:  Load into table 'records_backfill' completed, 1000000 record(s) loaded successfully.
```


### Scope to 1 month
```SQL
WHERE r.created_at > CURRENT_DATE - '1 month'::interval
```

### Describe table
```SQL
SELECT * FROM PG_TABLE_DEF WHERE schemaname = 'public' AND tablename = 'tablename';
```