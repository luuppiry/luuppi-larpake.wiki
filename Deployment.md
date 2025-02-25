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

### 3) RUN MIGRATIONS 

STEP: `larpake_migrations_production`

DEPENDS ON: `larpake_pg_create_users` with status `service_completed_successfully`

This step runs available database migrations like table changes and such.  

`POSTGRES_MIGRATIONS_CONNECTION_STRING`

[parsed]** 

### 4) RUN SERVER

`docker-compose.yml` step name `larpake_api_production`. This step runs the main server and depends on run migrations -step to be successfully completed.



## Notations Explanations

* [any] = you can choose this value yourself

** [parsed] = created with already in use data


## Common templates

```
"Host=larpake_pg_production; Port=5432; Database=<db_name>; Username=<username>; Password='<pwd>';"
```


