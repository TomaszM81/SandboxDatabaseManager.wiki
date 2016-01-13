<h4>Compare Database</h4>
Compare Database functionality will allow you to compare row data between two databases/snapshots on the same server.

To use the functionality you need to navigate to Compare Database section where you will select a server and two databases/snapshots to compare (Depending on your permissions not all servers might be available). Using the available controls you may optionally limit the comparison to tables bellow specified row count or specify a comma separated table list to compare (the list can use partial table names). The comparison engine will run parallel threads and utilize hashing to find row data differences. Not all column types are compared and results is limited to 100 rows per table. After the comparison is complete and aggregated a final results report will be presented.

Like all task also the Compare Database is executing in the background and does not need and active browser session so as the comparison starts you may close the browser and later review the results in <em>Personal Tasks</em> section. Also as the task has potential to be time consuming you have an option to abort it during execution by pressing the Request Abort link on the task progress screen.

Internally each child thread is using a timeout threshold of 30 minutes for each thread performing the comparison between two tables.

&nbsp;

<img class="aligncenter wp-image-272 size-full" src="http://sandboxdatabasemanager.com/wp-content/uploads/2015/11/CompareDatabase.gif" alt="CompareDatabase" width="1280" height="877" />

&nbsp;