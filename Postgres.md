Select all tables:
- `SELECT * FROM pg_catalog.pg_tables`

Run a query from the command line:
- `psql -hlocalhost -Uusername database -c "SELECT * FROM table"`

Pids of connected clients:
- `select * from pg_stat_activity`

Drop a database:
- `dropdb $dbname -U$user -h$host`

Start server (OS X):
- `pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start`

Select WEEK from `created_at`:
- `SELECT COUNT(*), EXTRACT(YEAR FROM created_at) ||  EXTRACT(WEEK FROM created_at)`