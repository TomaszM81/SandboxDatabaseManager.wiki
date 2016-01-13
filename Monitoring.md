<h3>Monitoring</h3>
Sandbox Database Manager can be accompanied by a helper service to provide monitoring capabilities and free space statistics from any number of servers using windows performance counters. The monitoring functionality is fully customizable and allows you to specify counters at machine level (helper service instance on monitored machine). Monitored counters are refreshed each 15 seconds and persisted at primary sandbox database level for 60 days. The storage of counter values at database level will allow you to establish baselines and/or compare to values from the past.

All monitored counters are available on left collapseable pane along with their most recent value. Clicking on each counter will take you to a detailed monitoring screen which includes chart and some additional controls to retrieve counter values from database. The lower smaller chart can be used to zoom-in on an interesting time period.

Sandbox Database Manager will keep counter values from the last hour in memory and use it to draw a default chart as you click on a counter name in the left pane.

&nbsp;

<img class="aligncenter wp-image-324 size-full" src="http://sandboxdatabasemanager.com/wp-content/uploads/2015/11/Monitoring.gif" alt="Monitoring" width="1280" height="877" />