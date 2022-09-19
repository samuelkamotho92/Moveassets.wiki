Moveassest provides two privileged user account tiers, Admin and Superadmin, and a wide variety of more granular permissions for non-admin/non-superadmin users.
<html>
<body>
<!--StartFragment-->

Role | Permission
-- | --
Superadmin | Can edit ALL admin settings, create new Groups, Locations, Status Labels, etc, and is NOT constrained by Company scoping when Full Company Support is enabled.
Admin | Can NOT access Admin Settings, and IS constrained by Company scoping when Full Company Support is enabled, but can perform all functions (create, edit, delete, etc) for all other aspects of the app.
Other | Can NOT access Admin Settings. All other privileges are granted on a group-level or individual level.

<!--EndFragment-->
</body>
</html

All other permissions, for example, the ability to add or view users, the ability to create, edit, or delete assets, and so on, are assumed at the admin/superadmin level, but must be granted individually to non-admin/non-superadmin users.

In general, it will be easier if you use [Permission Groups](https://snipe-it.readme.io/docs/permissions) (Admin > Groups) to manage the permissions of your users in a role-based context.

Users inherit permissions from the permission groups they are in, unless implicitly denied or granted permission on their user account.

📘
IMPORTANT:

When you grant Admin or Superadmin permissions to a user or group, all other more granular permissions are ignored.









