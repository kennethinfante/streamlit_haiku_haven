# Database

```bash
# login in ubuntu with OS user
$ sudo -u postgres psql
postgres=# exit;

# create haiku_lord user
postgres=# CREATE ROLE haiku_lord WITH LOGIN CREATEDB PASSWORD 'haiku_pass';

postgres=# exit;

# login with haiku_lord
$ psql -U haiku_lord -d postgres
psql: error: connection to server on socket "/var/run/postgresql/.s.PGSQL.5432" failed: FATAL:  Peer authentication failed for user "haiku_lord"

# login with kenneth OS user
$ psql -U kenneth -d postgres

# login with postgres user kenneth - note the -h parameter
$ psql -h localhost -U kenneth -d postgres

# login with postgres user haiku_lord
$ psql -h localhost -U haiku_lord -d postgres

postgres=> exit;

```