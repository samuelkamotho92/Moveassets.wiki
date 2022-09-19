Assets tracking comes with GUI-based and command line based backup and restore utilities. You can generate or download a backup in Admin > Backups through the web interface:

![Screenshot (68)](https://user-images.githubusercontent.com/57526446/190968398-f5704f85-daab-415e-858e-05ad4ae80709.png)

 or you can use the command line tool:
`php artisan MoveAssets:backup`

The Assets tracking Backup utility will create a SQL dump of your database along with any images or file attachments you have uploaded, and zip them up with a timestamp.

For information on automating these backups to run periodically, see the [documentation on configuring alerts and backups].

The restore utility will take an existing backup that was generated through Assets tracking and will restore it to that point in time. This can be helpful if you made a mistake in importing and need to roll back to a previous known-good state, and can also be helpful if you're migrating Assets  from one server to another.


🚧
NOTE:

The restore utility will NOT modify an existing .env file. If there are settings in your old system that you need applied to the restored version, you will need to manually apply those changes in the .env.

❗️
Important!
As mentioned in the Backup & Restore screen, restoring will log you and everyone else out of the system.

