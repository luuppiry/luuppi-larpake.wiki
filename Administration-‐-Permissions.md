# Permissions

All numeric permission values are values from 15.4.2025 and should always be checked from development team when user permissions need to be changed.

Lärpäke Server handles its own user permissions, meaning it doesn't read permissions from other systems like luuppi.fi. By default user has no permissions when they log in to their luuppi.fi account for the first time. 

## Permission types

Lärpäke has two types of Permissions, `User permissions` and `group permissions`. User permissions are user specific limitations on what user can do in the system. Group permissions are group specific and user can have multiple group permissions. User permissions are always in the higher position compared to group permissions. This means that even though user can have group permissions to tutor activities, they might not be able to do them as they don't have required user permissions.

## User permissions

User permissions are stored in 32-bit number, where all bits represent single permission. 1 means user has the permission and 0 that user does not have the permission. You can read more about the data structure [here](https://github.com/luuppiry/luuppi-larpake/wiki/Datastructures)

### Permission Change

#### First log in

By default logged in user has no permissions (value: 0). User cannot do anything in the system.

#### Group join

When user is added into group, user will gain permissions (value: 6) to do Fuksi stuff. User can for example see their own Lärpäke and ask for task completion. 

#### Higher permissions

Higher permissions tutor (766), admin (4194302) and sudo (2147483647) can be set on the Lärpäke admin panel. Actually Sudo users can only be set in the runtime environment configuration. 

### Group permissions

Group permissions are group and user specific. Meaning that user can have different permissions in different groups. 

#### Group permission roles

There are currently two (three) roles for groups: Fuksi, Tutor and Hidden Tutor. Note that these roles require at least matching user permission to function. 

Explanations:
- Fuksi: Can attend task and see their own Lärpäke. Competes in Lärpäke of their group.
- Tutor: Can mark fuksi tasks as completed. Cannot compete in Lärpäke of their group. Sees more data. 
- (Hidden Tutor: Same as tutor, but only show up to admins. (For Luuppi Hatos))

<br/>

<br/>

## [DEV] Runtime permissions configuration

You can find runtime configuration files from `LarpakeServer/appsettings*.json` and server root folder `.env`. On the server env-file always runs over appsettings-files, meaning .env-files should be used. 

Sudo users can be set at .env `ENTRA_SUDO_USERS`. You should provide entra user ids of the users you want to promote to sudo role separated by semicolon ';'. Note that user must log in at least once and then server restart to put this configuration into action.  