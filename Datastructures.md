# Most Notable Data Structures Used

## Permissions [Enum, int, Flags]

User permissions are stored as Enum flags based on int (Meaning Permissions object is int and every bit represents one permission role). To see which bits represent which permissions see [`LarpakeServer/Identity/Permissions.cs`](https://github.com/henrivain/Larpake/blob/master/LarpakeServer/Identity/Permissions.cs)

This way of representing permissions enables easy validation and way of combining different permissions. You can also give specific permissions to single user instead of creating entire role. 

At the bottom of the file you can find 4 `Roles` or permission combinations that should be used most of the time. Pipe operator '|' (bitwise or) combines one permission with another.

```
Freshman = CommonRead | AttendEvent,

Tutor = Freshman | CompleteAttendance | CreateSignature
    | AddGroupMembers | CreateGroupEvent | ReadAllData,

Admin = Tutor | CreateGroup | CreateEvent | DeleteEvent
    | SeeHiddenMembers | EditAttendance | DeleteAttendance
    | ManageTutorPermissions | UpdateUserInformation | DeleteUser
    | ReadRawUserInfomation | ReadStatistics,

Sudo = int.MaxValue
```