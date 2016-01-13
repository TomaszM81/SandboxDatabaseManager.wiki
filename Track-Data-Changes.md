Track Data Changes allows you to review/investigate row data changes on your sandbox database. As data changes in your database and you have tracking enabled you will be able to very quickly investigate the results of your data manipulations. If you have a difficult to understand complex business process you may enable tracking for your database run the business process against it and get a full report detailing all data changes to the database. Same could have been obtained by using Compare Database feature but Track Data Changes is much more efficient as it relies on tracking tables instead of scanning all rows. There are some limitations to this functionality like a requirement of a primary key on tracked tables but nevertheless Track Data Changes is invaluable in terms of understanding or validating your business processes.

To use the feature you need to press <em>Track Data Changes... </em>button in the details view of a database you wish to track which takes you to the <em>Track Data Changes</em> screen. If tracking is not yet enabled for your database the only control available on the screen will be the <em>Enable Tracking</em> button. Pressing <em>Enable Tracking</em> button will immediately start a background task which enables tracking for all suitable tables in the database and once completed returns to the <em>Track Data Changes</em> screen. You might use <em>Enable Tracking</em> button to add tracking capabilities to any new tables introduced to the database.

<img class="size-full wp-image-313 aligncenter" src="https://github.com/mutobo/SandboxDatabaseManager/blob/master/ImagesForWiki/Tracking_01.jpg" alt="Tracking_01" width="1280" height="303" />

After tracking has been enabled for your database the <em>Track Data Changes</em> screen will include additional components allowing you to retrieve tracking data.

&nbsp;

<img class="size-full wp-image-319 aligncenter" src="https://github.com/mutobo/SandboxDatabaseManager/blob/master/ImagesForWiki/Tracking_021.jpg" alt="Tracking_02" width="1280" height="508" />

Using the <em>List of tables to include </em>text box you can narrow down the returned tracking information only to predefined table list.

<em>Show changes since </em><i>revision </i>is used to specify bottom revision number to retrieve data changes. Internally Track Data Changes is using database scope revision number that starts with 0 (when you enabled tracking) and is incremented with each committed transaction (everything in SQL Server is embedded in transaction even if you do not specify it explicitly). For example if you have just enabled tracking and executed an update statement the database will be in revision 1 (0 after the tracking was enabled and 1 after the update statement). So if you would like to see all the changes since the tracking was enabled you need to specify 0 in the <em>Show changes since </em><i>revision</i> field, if you are interested only in changes after your update statement you need to specify 1.

<em>Get Current Revision</em> button will retrieve current revision from database into <em>Show changes since </em><i>revision </i>field. The idea is to retrieve the current revision from database before you attempt to execute some business process so that after the process is complete you only need to press the <em>Show Changes </em>without worrying about the bottom revision number.

<em>Show Changes </em>button will query the database and show tracking information.

&nbsp;

<img class="aligncenter wp-image-320 size-full" src="https://github.com/mutobo/SandboxDatabaseManager/blob/master/ImagesForWiki/Tracking.gif" alt="Tracking" width="1280" height="877" />

&nbsp;