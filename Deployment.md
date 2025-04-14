# Lärpäke Server And Database Deployment

Lärpäke server can be containerized with Docker. 

### Requirements

[Docker desktop](https://www.docker.com/products/docker-desktop/) or equivalent Docker tool

## Environment

Environment requires secrets that are passed as `.env` file. This `.env` should be located in the same folder as the `docker-compose.yml`. The same file is used for all workflows in the containerization process. For better explanations for all variables are explaned later. You can see `.env` file structure below.

.env
```
POSTGRES_NAME=<name>
POSTGRES_ADMIN_PASSWORD=<password>
POSTGRES_ADMIN_USERNAME=<username>
PG_API_MIGRATIONS_PASSWORD=<password>
PG_API_CLIENT_PASSWORD=<password>

JWT_SECRET=<some-long-secret-key>
JWT_AUDIENCE=<website>
JWT_ISSUER=<website>

LUUPPI_API_KEY=<luuppi.fi>

ENTRA_TEDANT_ID=<azure-guid*>
ENTRA_CLIENT_ID=<azure-guid*>

POSTGRES_MIGRATIONS_CONNECTION_STRING="<connection-string>"
POSTGRES_API_CONNECTION_STRING="<connection-string>"

ENTRA_SUDO_USERS=<semicolon-separated-guids*>
```

\* Guid = UUID

<br/>

## Containerization Process

Containerization follows a 4 step process below

`1) Create Database -> 2) Create Database Users -> 3) Run Migrations -> 4) Run Server`

Steps are ran in numbered order and depend on each other.

### 1) CREATE DATABASE

STEP: `larpake_pg_production`. 

USES: Postgres container

This step creates a normal postgres database container. Step is fully defined in `docker-compose.yml`.

#### Variables

`POSTGRES_NAME`

[any]* Your main database name. You can choose any value, but `larpake` or `larpake_dev` are recommended.

`POSTGRES_ADMIN_PASSWORD`

[any] This is the main password for you database. If in production this should be kept highly secret as it enables full control for the database. You should choose your password wisely (any value). 

`POSTGRES_ADMIN_USERNAME`

[any] This is the username of your database sudo user (Same user that uses POSTGRES_ADMIN_PASSWORD). For example `postgres` or `postgres_sudo` are good values.

<br/>

### 2) CREATE DATABASE USERS

STEP: `larpake_pg_create_users`

DEPENDS ON: `larpake_pg_production` with status `service_started`. 

Uses: Postgres container

Step creates users with different permissions to access the database. Uses scipt `create-db.sh` for user creation. Step is also ran in normal posgtres container as it needs psql CLI tool to function.

#### NOTES:

- At the start of the bash script (SLEEP 10) script waits for 10 seconds to make sure the created postgres database has started correctly. As we discovered, if we don't wait this 10s, the script will always fail the first run as database haven't had time to start correctly.
- `export PGDATABASE=larpake` sets environment variable for default postgres database so that psql don't need to provide username and password for every command
- This script returns error codes for most of the commands if it has been ran before. This is ok as it doesn't affect step completion status. It would actually be enough to run this script only once in first database startup but this was the easier way. 

#### Variables

`POSTGRES_ADMIN_PASSWORD` & `POSTGRES_ADMIN_USERNAME` 

Same as last step

`PG_API_MIGRATIONS_PASSWORD`

[any] Password for database user `migrations_user` (created by `create-db.sh`). This user has access for modifying database tables in your database and is used in `MigrationsService` connection string. Should be unguessable and kept secret.

`PG_API_CLIENT_PASSWORD`

[any] Password for database user `api_user` (created by `create-db.sh`). This user has access to data in tables but no table modification permissions. Used by `LarpakeServer` connection string. Should be unguessable and kept secret.

<br/>

### 3) RUN MIGRATIONS 

STEP: `larpake_migrations_production`

DEPENDS ON: `larpake_pg_create_users` with status `service_completed_successfully`

USES: .NET Container

This step runs available database migrations like table changes and such. Step is defined in `migrations.Dockerfile`. 

`POSTGRES_MIGRATIONS_CONNECTION_STRING`

[parsed]** Connection string for migrations service app. Connection string needs permission to run migrations. See in the bottom of this document `Common templates -> Connection string`. Use `api_client` and its password.

<br/>

### 4) RUN SERVER

STEP: `larpake_api_production`

DEPENDS ON: `larpake_migrations_production` with status `service_completed_successfully`

USES: ASP.NET, .NET and Node Containers

This step compiles vite frontend and then runs the main WEB API. Step is defined in `api.Dockerfile`. 

`ENTRA_CLIENT_ID`

[obtained]*** Guid from Azure Entra Id admin panel. Used to sync authentication with external system.

`ENTRA_TEDANT_ID`

[obtained] Guid from Azure Entra Id admin panel. Used to sync authentication with external system.

`LUUPPI_API_KEY`

[obtained] Api key for Luuppi Api integration. Ask for webmaster(at)luuppi.fi for more.

`JWT_SECRET` 

[any] Secret string value that is combined with LarpakeServer json web tokens (JWT) to validate if token is valid. If this value is leaked, anyone can create valid tokens with their own values like permissions. Should be long and kept well secret.

`POSTGRES_API_CONNECTION_STRING`

[parsed] Connection string for LarpakeServer app. Connection string needs permission to run database queries. See in the bottom of this document `Common templates -> Connection string`. Use `api_client` and its password.

`ENTRA_SUDO_USERS`

[parsed] Semicolon `;` separated list of entra id user ids (Guid). These users are given all permissions in the system. This is not the place to put tutor or normal admin ids. THESE USERS ARE GIVEN ALL PERMISSIONS!

`JWT_ISSUER`

[any] Value for jwt issuer for tokens issued from LarpakeServer. This can be any value, but something like `larpake.luuppi.fi` or similar are adviced.

`JWT_AUDIENCE`

[any] Value for jwt audience for tokens issued from LarpakeServer. This can be any value, but something like `larpake.luuppi.fi` or similar are adviced.

## Other

- Default runs on: linux/x64
- Networks: Server internal `weba-network`
- Postgres data location: `/var/lib/postgresql/data/`
- Postgres ports: (5432 default, 5501 rerouted)
- LarpakeServer ports: (8080 default, 5502 rerouted)
- Docker script file: `./docker-compose.yml`
- Docker command: `docker compose up` (whilst Docker (desktop) is running)
- Configuration: `.env` file (but also `appsettings.json` with LarpakeServer and MigrationsService (inside those folders). These should be okay with default repo configuration. Providing .env file should be all needed by the pipeline)


## Common templates

### Connection string

Common dapper connection string template based on values used in this `docker-compose.yml`.

```
"Host=larpake_pg_production; Port=5432; Database=larpake; Username=<username>; Password='<pwd>';"
```

- Host = Here database container name
- Port = Default postgres port for database container
- Database = Name of database inside postgres, create-db.sh uses value `larpake` and it should be used here too. Note that POSTGRES_NAME is not the same value as this.
- Username = Username of the created postgres user that the connection will have access to. Possible options here are `migrations_user` and `api_user`.
- Password = Password of said user. Possible options are value of variables `PG_API_CLIENT_PASSWORD` or `PG_API_MIGRATIONS_PASSWORD` and should be paired with username above. Note that this value should be inside singular quotes `''` or the operation fails.

## Notations Explanations

\* [any] = you can choose this value yourself

** [parsed] = created with already in use data

*** [obtained] = value must be obtained outside this environment like api keys or other cross application variables. These values are not chosen by user, but are still configured as any other variable.

