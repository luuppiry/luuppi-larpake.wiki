# Dev database and migrations

## 1. Download tools

Download and install postgres: https://www.postgresql.org/download/windows/

Download and install .NET 9 sdk: https://dotnet.microsoft.com/en-us/download

## 2. Set environment variables

Add postgres to environment PATH variables, default path is "C:\Program Files\PostgreSQL\17\bin"
![image](https://github.com/user-attachments/assets/1006c2c7-cc71-427b-8d2f-63748255af2f)


## 3. Create connection string

i) Open postgres client in cmd:  

```ps
psql -h localhost -d postgres -U postgres
```

ii) Give default password "postgres"

iii) Create user: 
```ps
CREATE USER dev WITH PASSWORD 'dev';
```

iv) Create database: 
```
CREATE DATABASE larpake;
```

v) Open the database: 
```ps 
\c larpake
```

vi) Give permissions to created user (do this in dev only): 
```ps
GRANT ALL ON schema public TO dev;
```

vii) Now we have following connection string (Don't run this)
```ps
Host=localhost; Port=5432; Database=larpake; Username=dev;Password=dev
```

## Configure migrations

Clone git repo
```
git clone https://github.com/henrivain/Larpake.git
```

Change branch 
```
git checkout postgres
```

Open MigrationsService project and create file `MigrationsService\appsettings.Development.json`.

Paste configuration 
```json
{
  "ConnectionStrings": {
    "Default": "Host=localhost; Port=5432; Database=larpake; Username=dev;Password=dev"
  }
}
```

## Run 

In MigrationsService folder run 
```
dotnet run build
```




