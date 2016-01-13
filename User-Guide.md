[Link to Header](#User Guide)

[Link to Header](#Copy Database)

## User Guide

Sandbox Database Manager contains three sections of links that you may use to navigate within the tool ![guide1](http://sandboxdatabasemanager.com/wp-content/uploads/2015/10/guide11.jpg)  

**1.** Monitoring pane with live readings from custom configured performance counters from various servers/locations, counter names are user interactive links taking you to detailed monitoring pane with performance chart regarding specific counter.

**2.** Main navigational pane of the Sandbox Database Manager web application, here is where most of the actions will be performed.

*   **Databases ** - Presents a list of all available databases across all servers, here you can copy and restore database as a personal sandbox db or backup a database.
*   **Backup Files** - Lists all available database backup files (full backup files currently), here you can restore a personal database from available backup files.
*   **Search Data** - Here you will write a SQL statement and let it run across all servers and all databases, you will usually use this to locate an interesting database to copy/backup.
*   **Compare Databases** - This section will let you specify two databases on the same server and run data comparison engine against them, the result will show data differences between the two.
*   **Personal Databases** - This section lists all your personal databases and provides functionalities like changes tracking, database snapshots, etc. All databases listed here are exclusively yours to play with.
*   **Personal Tasks** - Almost all actions within Sandbox Database Manager are performed as background tasks, this section lists those tasks and as some of them offer results to investigate (like Compare Database) you may revisit them for information.
*   **About** - Some info about this Sandbox Database Manager instance, here you will find your licensing Information.

**3.** Statistics pane with information regarding your background tasks, clicking each item will show you detailed information.

*   **Running tasks** - Shows count of currently active background tasks, clicking the item will navigate to a list of tasks.
*   **Succeeded tasks** - Shows count of recently finished (with success) background tasks, as you click the item you will be taken to task list showing those tasks while the counter will reset to zero.
*   **Failed tasks** - Shows count of recently failed background tasks, as you click the item you will be taken to task list showing those tasks while the counter will reset to zero.

#### Copy Database

As the name implies Copy Database function is all about copying a database from one location to another but at the same time it offers more than just a simple copy. When the copy gets crated on your destination server of choice the database will be correctly setup in terms of security and added to your personal sandbox database list allowing for further more advanced actions (like snapshots, tracking etc). By default you will be granted db_owner permissions resulting in full control over your new sandbox database. To create your own sandbox database copy first thing to do is to locate a database you want to copy from. For this purpose you will use the _Databases_ tab or the _Personal Databases_ (when you want to clone one of yours). In _Databases_ tab you might not see all servers/databases as it depends on your permissions. On the tab using the upper filter pane you may narrow down the list of displayed databases, as you click the _List Databases_ button the displayed list gets repopulated. Once you have identified a candidate for your copy operation you need to expand the details section (by clicking onto the green plus icon) and select the _Copy Database..._ action. Next you will be moved to _Copy Database Details_ page where you specify the required: _Target Database Server_ and _Target Database Name_. Entries available in _Target Database Server_ drop down also depend on your permissions. After pressing _Copy Database_ button the copy operation will begin in the background (you may close your browser at this point if you wish to) and once finished the new sandbox database will appear in _Personal Databases_ section.

![](http://sandboxdatabasemanager.com/wp-content/uploads/2015/11/CopyDatabase1.gif)