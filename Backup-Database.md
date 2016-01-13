Backup Database functionality will allow you to create a database backup for a selected database in specified location. The target backup location might be local or remote depending on your permissions. Database backups are performed as full backups to a single file with compression and copy only options enabled. To create a database backup file you need to navigate to either the _Databases_ or _Personal Databases_ sections and locate the database you wish to create backup file for. You may use filtering pane to narrow down or expand the selection of databases available on screen (you might not see all databases on all servers as it depends on your permissions). After you have made you pick expand the details row (by clicking on the green plus icon) and press the _Backup This Database..._ button. Here again depending on your permissions the _Backup This Database..._ button might be disabled for you on a particular server. Pressing the button will take you to _Backup Database Details_ page where you will specify comments, file name and location for your new backup file. 

![Backup Database Details](https://github.com/mutobo/SandboxDatabaseManager/blob/master/ImagesForWiki/Backup-Database-Details.jpg)

*   _Backup File Description_ field will allow you to specify short information added directly to backup file name.
*   _Backup Comment _field holds the comment added internally to SQL Server backup file.
*   _Backup Destination_ drop down will allow you to pick from one of the available destination locations (depending on your permissions not all locations might be available).

| [icon icon=icon-info-sign size=14px color=#548bf7] | <span style="color: #548bf7;">_There is a possibility to manually specify custom backup file location and name but this requires a specific permissions for your account within Sandbox Database Manager tool, contact your administrator if such functionality is required_</span> |

Pressing the Backup Database button will start the backup operation in the background.   

![Backup Database](https://github.com/mutobo/SandboxDatabaseManager/blob/master/ImagesForWiki/Backup-Database.gif)