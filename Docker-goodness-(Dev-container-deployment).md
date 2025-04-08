# Dev API containerization

## Simple Instructions

### 1) Start [Docker desktop](https://docs.docker.com/desktop/setup/install/windows-install/)

### 2) Create network for Larpake containers

On terminal run 
```
docker network create weba-network
```

### 3) Configure you `dev.env``

Follow instructions down below

### 4) Run docker compose

Normally you can use command

```
docker compose -f docker-compose-dev.yml up -d
```

-f (file) flag is used to define specific compose file
-d (detach) flag is used to detach docker process from blocking your terminal when the API container is up and running

If this command does not work, try `docker compose -f docker-compose-dev.yml up --build`. This command is used when docker file is changed and rebuilds the image from ground up.

### You should now have something like image below and you should find web page at `http://localhost:5502/openapi`

![image](https://github.com/user-attachments/assets/5d7419b9-5e44-4452-9690-5fa087119938)
 
<br/>

<br/>

## `dev.env` config

Fill values for all variables in the dev.env`` file in repository root folder

Notes:
Change values inside <brackets> to your own values. Same tag inside <brackets> means same value.
Passwords used should be strong and kept secret if used in production. API key should never be leaked!
If API key is leaked, notify webmaster@luuppi.fi immidiately! Everyone makes mistakes so it should be ok, if you act immidiately.

Entra values and api key are the only external values you cannot choose. Note that connection string passwords must be inside single quotes ''.
```
# database name is larpake_dev with dev containers

POSTGRES_NAME=larpake_dev
POSTGRES_ADMIN_PASSWORD=<your-db-admin-password>
POSTGRES_ADMIN_USERNAME=postgres_sudo
PG_API_MIGRATIONS_PASSWORD=<your-mig-password>
PG_API_CLIENT_PASSWORD=<your-client-password>

JWT_SECRET=<jwt-password>
JWT_AUDIENCE=larpake.luuppi.fi
JWT_ISSUER=larpake.luuppi.fi

LUUPPI_API_KEY=<your-api-key>

ENTRA_TEDANT_ID=<azure-auth-tedant-password>
ENTRA_CLIENT_ID=<azure-auth-client-id>

POSTGRES_MIGRATIONS_CONNECTION_STRING="Host=larpake_pg_dev; Port=5432; Database=larpake_dev; Username=migrations_user_dev; Password='<your-mig-password>';"
POSTGRES_API_CONNECTION_STRING="Host=larpake_pg_dev; Port=5432; Database=larpake_dev; Username=api_user_dev; Password='<your-client-password>';"

ENTRA_SUDO_USERS=<entra-auth-user-uuid-for-admins>
```

