Select all tables:
- `SELECT * FROM pg_catalog.pg_tables`

Query a remote server and output results to STDOUT:
```
psql -hlocalhost -Uusername database -A -F"," -c "SELECT * FROM table"
```

Query a remote server and output results to local CSV:
```
\copy (SELECT * FROM table) TO '/tmp/test.csv' WITH CSV [HEADER]
```
_Note: `copy` dumps the file server-side, but `\copy` dumps the file locally_

Load CSV file into a table:
```
COPY table FROM '/tmp/test.csv' DELIMITER ',' CSV
```

Show active connection pids
- `select * from pg_stat_activity`

Drop a database:
- `dropdb $dbname -U$user -h$host`

Start server (OS X):
- `pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start`

Select WEEK from `created_at`:
- `SELECT COUNT(*), EXTRACT(YEAR FROM created_at) ||  EXTRACT(WEEK FROM created_at)`

Grant create db permission to user:
```sql
postgres=# alter user hired with superuser ;
postgres=# grant all privileges on database hired_development to hired ;
postgres=# # create database hired_development owner hired ;
```

##### Create new superuser
```
$ psql
psql (9.6.4)
Type "help" for help.

adam=# create role my_app_user with superuser login password 'redacted';
```

All permissions: http://www.postgresql.org/docs/8.2/static/sql-alterrole.html

### Common Problems
```
psql: could not connect to server: No such file or directory
    Is the server running locally and accepting
    connections on Unix domain socket "/var/pgsql_socket/.s.PGSQL.5432"?
```
Solution:
```
PGHOST=localhost PGUSER=username psql databasename
```

### aggregate by timestamp rounded to day
```
select date_trunc('day', updated_at) as d, count(*) as c from (select * from orders  where orders.created_at > NOW() - interval '2 month') as orders group by d order by c;
```

### manually start/stop on OSX via Brew install
Start manually:
```
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```

Stop manually:
```
pg_ctl -D /usr/local/var/postgres stop -s -m fast
````