## Development environment

Before you start:

- Install [.NET Core SDK](https://dotnet.microsoft.com/)
- Install [PostgreSQL](https://www.postgresql.org/) or
  [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)
- Install [VS Code](https://code.visualstudio.com/) (or your preferred editor)

### Using PostgreSQL

To create/drop a PotgreSQL database on Linux:

```bash
# Create database
bash .sh/db/postgresql/create.sh /path/to/file.conf

# Drop database
bash .sh/db/postgresql/drop.sh /path/to/file.conf
```

```bash
#file.conf

PGHOST=""
PGPORT=""
PGUSER=""
PGPASSWORD=""
DBNAME=""
```