# Quick instructions how to use Jetbrains Datagrip ssh connection

How to access larpake production database server with datagrip using ssh connection. 

## Prerequisites

- [Jetbrains Datagrip](https://www.jetbrains.com/datagrip/)
- ssh
- you ssh public key on the server you want to access
- These instructions are for Windows 11

## Configuration

- Add new data source
- Choose postgres
- Press SSH/SSL

<img width="498" alt="image" src="https://github.com/user-attachments/assets/c3668f80-64d1-4294-80e6-fb43bf1707b1" />

- Check `Use SSH tunnel`
- Add new SSH configuration
- Insert you ssh server ip/domain on the `Domain` field, with current Luuppi Azure services, you can use `luuppi.fi`
- `Port` can be left on common ssh port `22`
- Insert ssh username as you would with normal ssh connection to server
- Select `Authentication type`: `Password`
- Check `Parse config file ~/.ssh/config`
- You can now press `Test Connection` which should show success
- You can see configuration example below

<img width="618" alt="image" src="https://github.com/user-attachments/assets/93f9ca63-f753-42b6-86ef-5fcd27bba85c" />

- Press OK, added SSH configuration should now be selected
- Insert `Local Port` (Port from docker container to extern network), for default production Lärpäke docker compose it should be `5501`

![image](https://github.com/user-attachments/assets/ea40b1a6-0ede-434c-9f40-72f2e3ff7818)

- Open `General` tab
- Set `Host` to localhost (this means localhost of the SSH:ed server)
- Set `Port` to same value as `Local Port` in last step `5501`
- (Database) `Authentication` to `User & Password`
- Set `User` to database user you want to use. For example in Lärpäke the owner user is `postgres_sudo`
- Insert `Password` for your used database user
- Set `Database` to database name you want to access. For Lärpäke it is `larpake`
- Test connection on press `OK`

<img width="413" alt="image" src="https://github.com/user-attachments/assets/481c0db3-cc0e-41b9-b0bd-629b73b19197" />

You should now see data source added to `Database Explorer` and you can start searching data

<img width="1010" alt="image" src="https://github.com/user-attachments/assets/39ea4981-6e43-4c8c-a3e3-e435d5898421" />


 