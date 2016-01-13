## **Installation**

Sandbox Database Manager is composed of three separate components that require installation:

*   Sandbox Database Manager web app
*   Sandbox Database Manager helper service
*   Sandbox Database Manager SQL Server database

_Sandbox Database Manager web app_ is a web application created with Microsoft ASP.NET MVC technology that provides the core functionality. Single instance of this component will need to be installed across your organization. _Sandbox Database Manager helper service_ is a windows service created with Microsoft .Net technology, it is not required to get the core database management functionality but it provides all the input into monitoring functions. You will need to install an instance of this service on each server you wish to monitor. _Sandbox Database Manager SQL Server database_ is a database provides the core functionality on SQL Server instance side. You will need to install an instance of a database on each database server instance you wish to be handled by Sandbox Database Manager. Your organization should have a working windows domain configured.

:information_source: | _It is possible setup Sandbox Database Manager without a working domain but installation instructions as of present will not be provided. A sound windows professional should be able to get by without it_.
|:---|:---|

### **Software Requirements**

#### **Sandbox Database Manager web app**

*   Windows Server 2008 or up (registered within a domain)
    *   Internet Information Services (IIS)
    *   .Net Framework 4.5.2 or up

#### **Sandbox Database Manager helper service**

*   Net Framework 4.0 or up

#### **Sandbox Database Manager SQL Server database**

*   SQL Server 2008 or up with mixed authentication (_recommended Developer or Enterprise edition to use snapshots functionality_)

### **Installation and Configuration**

The Sandbox Database Manager software is build from two solutions:

*   **SandboxDatabaseManager** _(folder) - holds binaries and files for web application_
*   **SandboxDatabaseManagerService** _(folder) - holds setup install file for helper service_
*   **SandboxDatabaseManagerDB_Create.sql** _- script to create a database_

#### **Sandbox Database Manager SQL Server database**

The first recommended installation step is the database. The supplied SandboxDatabaseManagerDB_Create.sql is to be executed on every SQL Server instance you wish to access from Sandbox Database Manager. The script can be run from SQL Server Management Studio with SQLCMD mode enabled (enable it from menu Query\SQLCMD mode) or sqlcmd.exe command line tool. It will create an empty Sandbox Database Manager database with all required components including the user and login at server level. Sysadmin permissions are required during execution of the script. Before the execution you might open up the script and change the default SandboxDatabaseManagerDB database name and password for login sbLogin (the password is sbLogin by default).

:information_source: | After execution the database should be available and listed on the server. The only login able to reach the database would be the sbLogin which only has select and execute permissions at database level. All operations are executed by stored procedures in context of sa special login that is set as an owner of the database (database has TRUSTWORTHY option enabled). Login sbLogin is not able to perform any server level activity directly.
|:---|:---|

##### Database Configuration

Sandbox Database Manager database holds both tool configuration and user access settings, in the following section only the configuration settings will be covered as user access settings has a separate section bellow. Configuration setting at database level are stored in **dbo.Configuration** table which is only to store one row.  Each column within **dbo.Configuration** table is responsible for one configuration setting. If the setting is not used the column should be set to null (or the table can be empty if no settings are configured at all). Following are the columns/settings available:

*   **RestorePathData** - _destination path for data files of restored databases, if not configured default SQL Server instance configuration values will be used._

*   **RestorePathLog** - _destination path for log files of restored databases, if not configured default SQL Server instance configuration values will be used._

*   **SetRecoveryModelToSimpleDefault** - _determines if by default the restored databases should be altered to use simple recovery and have their log files shrunk._

*   **VersionColumnSchemaTemplate -** _definition of additional columns being part of database listing grids on web app user interface, more info bellow._

*   **VersionColumnUpdateStatementPart -** _partial update statement used to populate values for columns specified in **VersionColumnSchemaTemplate.**_

**Cutom restore database paths** The **RestorePathData** and ****RestorePathLog** **can be configured to reside under quota folder (requires [File Server Resource Manager](https://technet.microsoft.com/en-us/library/cc732431.aspx) Windows Server feature) so that other more critical databases are not affected by Sandbox Database Manager restores taking too much space. The quota free space can also be monitored and reported with help from Sandbox Database Manager helper service. **Custom columns on database listing grid** The **VersionColumnSchemaTemplate** and** VersionColumnUpdateStatementPart** can be used to provide custom columns to be displayed on database listing grids of web application. Those custom columns can be used to present anything but best practice would be to retrieve your product specific database version making it very useful for end users. For example to get following output:   


![](http://sandboxdatabasemanager.com/wp-content/uploads/2015/10/CustomColumns.jpg)

Following values have been used for **VersionColumnSchemaTemplate** and **VersionColumnUpdateStatementPart** columns (provided here as update scripts ready to be executed)**:**

<pre>UPDATE dbo.Configuration set VersionColumnSchemaTemplate = '[Data_Ver] NVARCHAR(10) NULL, [Schema_Ver] NVARCHAR(10) NULL';
UPDATE dbo.Configuration set VersionColumnUpdateStatementPart = 
'UPDATE #ListOfDatabases SET 
 [Data_Ver] = (SELECT TOP 1 data_ver FROM dbo.upgrade_hist WHERE type = 1 ORDER BY id DESC), 
 [Schema_Ver] = (SELECT TOP 1 data_ver FROM dbo.upgrade_hist WHERE type = 2 ORDER BY id DESC)';</pre>

*   **VersionColumnSchemaTemplate** value holds definition of columns to be added to final result set.

*   **VersionColumnUpdateStatementPart** value holds partial update statement to get values for columns defined in **VersionColumnSchemaTemplate** that will run in context of a specific database. The partial update statement should always include **UPDATE #ListOfDatabases SET** followed by a list of columns as specified in **VersionColumnSchemaTemplate** along with SQL statements for their values. Itwill always be updated to include a where clause before execution so it is important not to specify it. Depending on the source of data for the custom columns it might be required to use dynamic SQL and/or custom variables, in that case the **UPDATE #ListOfDatabases SET** can be prefixed by any valid SQL script which can introduce custom variables later referenced by **UPDATE #ListOfDatabases SET** statement.

In order to test custom columns it is helpful to manually execute database listing procedure with **@Debug = 1** parameter value**:**

<pre>exec dbo.ListDatabases @DatabaseNameFilter=default,@DatabaseOwner=default, @Debug = 1</pre>

##### Excluding existing databases from an instance

If it is required to exclude some databases on a particular SQL Server instance from being shown and available in Sandbox Database Manager tool it is possible to so by inserting their names in **dbo.RestrictedDatabases** table. By default all system databases will not be available.  

#### **Sandbox Database Manager helper service**

It is required to install and configure an instance of _Sandbox Database Manager helper service_ on each machine you wish to monitor. An _SandboxDatabaseManagerServiceSetup.exe_ setup installation file is located in _SandboxDatabaseManagerService_ folder of the installation package. The setup file will take care of installation process and once completed new service will be running.

##### **Sandbox Database Manager helper service configuration file**

Once the service is installed it is possible to customize monitored counters to suit specific needs by editing the _SandboxDatabaseManagerService.exe.config_ configuration file in service installation location. The monitored performance counters are listed in _MonitoredCountersList_ section of the configuration file_._ The supplied configuration file contains following sample commented out entries:

<pre style="font-size: 11px;">&lt;MonitoredCountersList&gt;
&nbsp;&nbsp;&lt;!--&lt;Counter&nbsp;CategoryName="Memory"&nbsp;CounterName="Available&nbsp;MBytes"&nbsp;InstanceName=""&nbsp;FriendlyName="Available&nbsp;RAM"&nbsp;DotNetFormatString="{0:F0}&nbsp;MB"&nbsp;ChartYAxisSufix="&nbsp;MB"&nbsp;DivideRawCounterValueBy=""&nbsp;/&gt;
&nbsp;&nbsp;&lt;Counter&nbsp;CategoryName="Processor"&nbsp;CounterName="%&nbsp;Processor&nbsp;Time"&nbsp;InstanceName="_Total"&nbsp;FriendlyName="CPU&nbsp;Usage"&nbsp;DotNetFormatString="{0:F0}&nbsp;%"&nbsp;ChartYAxisSufix="&nbsp;%"&nbsp;DivideRawCounterValueBy=""&nbsp;/&gt;
&nbsp;&nbsp;&lt;Counter&nbsp;CategoryName="PhysicalDisk"&nbsp;CounterName="Disk&nbsp;Bytes/sec"&nbsp;InstanceName="_Total"&nbsp;FriendlyName="Disk&nbsp;Transfer"&nbsp;DotNetFormatString="{0:F2}&nbsp;MB/s"&nbsp;ChartYAxisSufix="&nbsp;MB/s"&nbsp;DivideRawCounterValueBy="1048576"&nbsp;/&gt;
&nbsp;&nbsp;&lt;Counter&nbsp;CategoryName="PhysicalDisk"&nbsp;CounterName="%&nbsp;Disk&nbsp;Time"&nbsp;InstanceName="_Total"&nbsp;FriendlyName="Disk&nbsp;Usage"&nbsp;DotNetFormatString="{0:F0}&nbsp;%"&nbsp;ChartYAxisSufix="&nbsp;%"&nbsp;DivideRawCounterValueBy="1024"&nbsp;/&gt;
&nbsp;&nbsp;&lt;Counter&nbsp;CategoryName="LogicalDisk"&nbsp;CounterName="Free&nbsp;MegaBytes"&nbsp;InstanceName="D:"&nbsp;FriendlyName="Disk&nbsp;D&nbsp;Free&nbsp;Space"&nbsp;DotNetFormatString="{0:F2}&nbsp;GB"&nbsp;ChartYAxisSufix="&nbsp;GB"&nbsp;DivideRawCounterValueBy="1024"&nbsp;/&gt;
&nbsp;&nbsp;&lt;Counter&nbsp;CategoryName="SQLServer:Buffer&nbsp;Manager"&nbsp;CounterName="Buffer&nbsp;cache&nbsp;hit&nbsp;ratio"&nbsp;InstanceName=""&nbsp;FriendlyName="Buff&nbsp;Cache&nbsp;Hit&nbsp;Ratio"&nbsp;DotNetFormatString=""&nbsp;ChartYAxisSufix=""&nbsp;DivideRawCounterValueBy=""&nbsp;/&gt;--&gt;
&lt;/MonitoredCountersList&gt;</pre>


Each counter must be represented as a separate Counter element with following attributes:

*   **CategoryName** - _counter category as seen in Windows Performance Monitor_

*   **CounterName** - _counter name as seen in Windows Performance Monitor_

*   **CounterInstance** -  _counter instance as seen in Windows Performance Monitor, empty string if not available_

*   **FriendlyName** - _a name to be used by Sandbox Database Manager, FriendlyName must be unique across all entries of MonitoredFSRMQuotaList + MonitoredCountersList_

*   **DotNetFormatString** - _a custom .Net format string used to format counter value before displaying it on left pane of Sandbox Database Manager web app, empty string if not used_

*   **ChartYAxisSufix** - _a string suffix to be added to the name of Y axis of the chart displayed by Sandbox Database Manager web app, empty string if not used_

*   **DivideRawCounterValueBy** - _a custom integer value used to divide raw readings of performance counter values before reporting, can be used to convert units, _empty string if not ___used_____

*   **LowWarningValue** - _a custom integer value to be used as a low warning threshold for counter values, if configured and retrieved counter value is lower than LowWarningValue (the comparison will be made after division by DivideRawValueBy is applicable) the counter value will be reported in red color on left pane of web tool making it easy to spot_, empty string if not used__

*   **HighWarningValue** - _a custom integer value to be used as a high warning threshold for counter values, if configured and retrieved counter value is higher than HighWarningValue (the comparison will be made after division by DivideRawValueBy is applicable) the counter value will be reported in red color on left pane of web tool making it easy to spot_, _empty string if not used___

_MonitoredFSRMQuotaList_ configuration section can be used to monitor quota free space of specific folders.  Folders must be configured with quota using [File Server Resource Manager](https://technet.microsoft.com/en-us/library/cc732431.aspx) Windows Server feature. The _FSRM quota monitoring _can be used if it is desired to restore all the non-critical sandbox databases in a specific folder under hard quota limit and at the same time keep all remaining ordinary databases unaffected by lack of free space caused by sandbox restores. _MonitoredFSRMQuotaList_ section with commented out sample entry:

<pre style="font-size: 11px;">&lt;MonitoredFSRMQuotaList&gt;
&nbsp;&nbsp;&lt;!--&lt;MonitoredFSRMQuota&nbsp;FSRMQuotaFolder="C:\SandboxDatabases"&nbsp;FriendlyName="Sandbox&nbsp;Free"&nbsp;DotNetFormatString="{0:F2}&nbsp;GB"&nbsp;ChartYAxisSufix="&nbsp;GB"&nbsp;DivideRawValueBy="1073741824"&nbsp;LowWarningValue=""&nbsp;HighWarningValue=""&nbsp;/&gt;--&gt;
&lt;/MonitoredFSRMQuotaList&gt;</pre>

Each quota folder entry must be represented as separate MonitoredFSRMQuota element with following attributes:

*   **FSRMQuotaFolder** - _a path to quota folder as configured in [File Server Resource Manager](https://technet.microsoft.com/en-us/library/cc732431.aspx) _

*   **FriendlyName** - _a name to be used by Sandbox Database Manager,  FriendlyName must be unique across all entries of MonitoredFSRMQuotaList + MonitoredCountersList_

*   **DotNetFormatString** - __a custom .Net format string used to format quota value before displaying it on left pane of Sandbox Database Manager web app, empty string if not used__

*   **ChartYAxisSufix** - _a string suffix to be added to the name of Y axis on the chart displayed by Sandbox Database Manager web app, empty string if not used_

*   **DivideRawValueBy** - _a custom integer value used to divide raw readings of quota values before reporting, can be used to convert units, empty if not used_

*   **LowWarningValue** - _a custom integer value to be used as a low warning threshold for quota values, if configured and retrieved quota value is lower than LowWarningValue (the comparison will be made after division by DivideRawValueBy is applicable) the quota value will be reported in red color on left pane of web tool making it easy to spot_, _empty string if not used___

*   **HighWarningValue** - _a custom integer value to be used as a high warning threshold for quota values, if configured and retrieved quota value is higher than HighWarningValue (the comparison will be made after division by DivideRawValueBy is applicable) the quota value will be reported in red color on left pane of web tool making it easy to spot_, _empty string if not used___

  _Sandbox Database Manager helper service_ uses TCP port 9087 by default, the port number can be altered by modifying following entry in configuration file:

<pre style="font-size: 11px;">&lt;appSettings&gt; 
   &lt;add key="TCP_Port_Num" value="9087"/&gt;
&lt;/appSettings&gt;</pre>

After every modification of configuration file it is required to restart the service and check log file for possible configuration errors.

<table style="height: 5px;" width="95%">

<tbody>
<tr>
<td style="width: 20px; text-align: left; vertical-align: top;">:information_source:</td>
<td style="text-align: left; vertical-align: top;">_<span style="color: #548bf7;">It is highly recommended to install helper service and monitor free hard drive space/quota free space on every server being used as a target of database restores. A counter/quota can then be associated with specific database server and used to display available free space in target server selection drop downs:</span>_ ![free space](http://sandboxdatabasemanager.com/wp-content/uploads/2015/10/free-space.jpg)</td>
</tr>
</tbody>
</table>

#### **Sandbox Database Manager web app**

The recommended last installation step is to install a single instance of web application where all the users will connect. Internet Information Services (IIS) installation will need to have the following components enabled:

*   Security
    *   Windows Authentication
*   Application Development
    *   .NET Extensibility _(4.5 if available)_
    *   ASP.NET _(4.5 if available)_
    *   ISAPI Extensions
    *   ISAPI Filters

It is required to have _.Net Framework 4.5.2_ or newer installed and registered in IIS. 1\. The first step would be to copy the SandboxDatabaseManager folder from installation package to a location where you will configure IIS site. 2\. Next you will open IIS manager and expand to _Default Web Site_ on the left pane 3\. Clicking right on the _Default Web Site_ you will select _Add Application.._ from context menu 4\. On the _Add Application_ screen you will provide the following and confirm by OK button:

*   _SandboxDatabaseManager_ as alias
*   _NET v4.5_ application pool (or v4.0 in Windows Server 2008 ) (Pipeline mode: Integrated) (You may also consider creating a new dedicated app pool on IIS)
*   In Physical path a path to the place where SandboxDatabaseManager folder has been copied (path must point inside SandboxDatabaseManager folder )

5\. Now you should have focus onto your newly created web app. Next you will configure Windows Authentication on the right pane. 6\. On the right pane open up the Authentication node under IIS section. 7\. In the Authentication node leave only Windows Authentication enabled. 8\. Next you will need to change the identity used by app pool. You will need to use some dedicated domain account. Remember to provide sufficient privileges to access SandboxDatabaseManager folder (_full control_) as well as remote locations _(**CopyDatabaseNetworkSharePath **path specified for every server in web app configuration file, full control)_.

<table style="height: 5px;" width="95%">

<tbody>

<tr>

<td style="width: 20px; text-align: left; vertical-align: top;">:information_source:</td>

<td style="text-align: left; vertical-align: top;"><span style="color: #548bf7;">Sandbox Database Manager is periodically accessing file shares on remote locations to remove temporary database backup files (results of Copy Database functionality) therefore is it required to change the default app pool identity to make it run under a dedicated domain account which will be able to access and remove files from remote file shares (**CopyDatabaseNetworkSharePath **path specified for every server in web app configuration file)</span></td>

</tr>

</tbody>

</table>

  9\. On the left pane you will need to select the _Application Pools_ node and next on right pane right click and select _Advanced Settings..._ of the pool you have hosted web app at point 4. 10\. On the _Advanced Settings..._ screenyou will provide the credentials of your selected domain account in Identity field under Process Model section. 11\. While on the _Advanced Settings..._ screen you will also make some adjustments to the pool in order to stop it from recycling.

<table style="height: 5px;" width="95%">

<tbody>

<tr>

<td style="width: 20px; text-align: left; vertical-align: top;">[icon icon=icon-info-sign size=14px color=#548bf7]</td>

<td style="text-align: left; vertical-align: top;"><span style="color: #548bf7;">_Sandbox Database Manager is periodically querying remote installations of helper service to get readings from performance counters. The counter values are stored at database level for later analysis. If you do not change the recycle settings IIS will shut down Sandbox Database Manager web app pool after some period of inactivity stopping this process. This will cause gaps in performance readings on chars rendered by monitoring feature._</span></td>

</tr>

</tbody>

</table>

  12\. Following settings need to be changed to stop app pool from recycling:

*   under _CPU_ section change _Limit Interval (minutes)_ to 0
*   under _Process Model_ section change _Idle Time-out (minutes)_ to 0
*   under _Recycling_ section change _Regular Time Interval (minutes)_ to 0

Alter performing all those actions the IIS management console can be closed.

##### **Sandbox Database Manager web app config file**

The _Web.config_ file of Sandbox Database Manager web app needs to include all database servers, monitored machines and custom backup locations you wish to access from within the tool. The file among other contains three sections responsible for specific entries:

*   MonitoredServersList - _List of monitored servers on which the helper service is installed (provides values for the performance statistics pane on the left of the web app)_
*   DatabaseServersList - _List of database servers that can be accessed/managed._
*   DatabaseBackupFileLocationsList - _List of additional locations of database backup files that can be accessed for restore purposes._

  **MonitoredServersList** MonitoredServersList section contains information about all the installations of helper service with remote addresses and friendly names used as machine identifiers. For each monitored server a **Server** element will need to be provided. The **FriendlyName **tag will provide friendly server name to be used on web tool user interface while the **RemoteAddress** will specify helper service network location. Sample commented out entries are provided in configuration file as reference.

<pre style="font-size: 11px;">&lt;MonitoredServersList&gt;
  &lt;!--&lt;Server FriendlyName="DBSRV01" RemoteAddress="net.tcp://localhost:9087/SandboxDatabaseManagerService"/&gt;
  &lt;Server FriendlyName="PROD_DBSRV01" RemoteAddress="net.tcp://192.168.0.17:9087/SandboxDatabaseManagerService"/&gt;
  &lt;Server FriendlyName="PROD_DBSRV02" RemoteAddress="net.tcp://192.168.0.18:9087/SandboxDatabaseManagerService"/&gt;--&gt;
&lt;/MonitoredServersList&gt;</pre>

  **DatabaseServersList** DatabaseServersList section contains information about all database server installations that are available from withing the web app. An additional administrative step is required to create and configure network shares for each database server being a part of Sandbox Database Manager infrastructure. The network share paths will be listed in specific entries of DatabaseServersList section as **CopyDatabaseNetworkSharePath** and **BackupDatabaseNetworkSharePath** attributes. The **CopyDatabaseNetworkSharePath** path is used by copy database function as target path to create temporary full database backups, restore from those backup and finally remove backup files. Database server selected as a source of the copied database will write a backup file into **CopyDatabaseNetworkSharePath **location of another server selected as a target. It is important to understand that all SQL Servers (the accounts running SQL Server processes to be more precise) taking part in Sandbox Database Manager infrastructure must be able to write and read files to all **CopyDatabaseNetworkSharePath **paths specified for every server. Also the account running the web application pool itself must be able to access and remove files from every **CopyDatabaseNetworkSharePath **path, this is required as the Sandbox Database Manager web app is responsible for removing temporary backup files once no longer needed. The **BackupDatabaseNetworkSharePath **is used by backup database function as target path to create a full database backup file. Database server selected as a source of the copied database will write a backup file into **BackupDatabaseNetworkSharePath **location of another server selected as a target. Here also write/read permissions are required to be added to accounts running SQL Server processes. Given the permission requirements for **CopyDatabaseNetworkSharePath** and **BackupDatabaseNetworkSharePath** shares it is best practice to run all SQL Servers on the same dedicated domain level service account. If it is not possible to achieve that the workaround would be to use Windows Credential Manager and configure credentials for remote locations to be used by local account running SQL Server. If your SQL Server installation is running under Local System or Network Service account it can still access network resources under special <domain name>\<computer name>$ account (assuming your server is part of domain). Each database server is represented as separate _server _entry with following attributes:

*   **Name** - _name of the server to be used in user interface_

*   **ConnectionString** - _.net connection string to the database server targeting the Sandbox Database Manager database and using the configured login/password combination. It is possible to configure windows authentication using credentials of IIS app pool._

*   **IsPrimary** - _a single server entry within DatabaseServersList section must have **IsPrimary** attribute set to **true**. This particular Sandbox Database Manager database instance will server as a primary database responsible for determining if a user has access to Sandbox Database Manager web app. The database will not hold permissions for every other server it will only specify who is able to access the web application. The primary database will also store all counter values from monitored servers. Can be specified as “true” or “false” string values._

*   **MonitoredServerFriendlyNameForFreeSpace** - _here it is possible to specify **FriendlyName** of the monitored server entry from **MonitoredServersList** section. This will be used to display storage free space in target database server drop downs._

*   **MonitoredServerCounterFriendlyNameForFreeSpace** - _here it is possible to specify__ counter/quota **FriendlyName** as defined in specific helper service configuration file (pointed by **MonitoredServerFriendlyNameForFreeSpace** entry). _This will be used to display storage free space in target database server drop downs.__

*   **CopyDatabaseNetworkSharePath** - _UNC path pointing to a location where Sandbox Database Manager will create/restore from/remove temporary database backup files. _

*   **BackupDatabaseNetworkSharePath  **- _UNC path pointing to a location where Sandbox Database Manager will create/restore from database backup files. _

*   **UseForBackupFileScan** - _ is an indicator that a machine can be used to scan the content of database backup files, this setting is required as some of the servers will be of lower version than others making then unable to scan SQL Server backup files from higher versions. During the backup file scan process all servers with **UseForBackupFileScan** = **true** are considered as one pool and fully utilized in hope of speeding up the scan process. Can be specified as "true" or "false" string values._

Sample commented out entries are provided in configuration file as reference.

<pre style="font-size: 11px;">&nbsp;&nbsp;&lt;DatabaseServersList&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;!--&lt;Server&nbsp;Name="DBSRV01"&nbsp;ConnectionString="Data&nbsp;Source=TOMEK-PC;Initial&nbsp;Catalog=SandboxDatabaseManagerDB;User&nbsp;ID=sbLogin;Password=sbLogin"&nbsp;IsPrimary="true"&nbsp;MonitoredServerFriendlyNameForFreeSpace="DBSRV01"&nbsp;MonitoredServerCounterFriendlyNameForFreeSpace="Disk&nbsp;D&nbsp;Free&nbsp;Space"&nbsp;CopyDatabaseNetworkSharePath="\\192.168.0.9\TargetFolder"&nbsp;BackupDatabaseNetworkSharePath="\\192.168.0.9\TargetBackupFolder"&nbsp;UseForBackupFileScan="true"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Server&nbsp;Name="DBSRV_INT01"&nbsp;ConnectionString="Data&nbsp;Source=TOMEK-PC\TERTIARY;Initial&nbsp;Catalog=SandboxDatabaseManager;User&nbsp;ID=sbLogin;Password=sbLogin"&nbsp;IsPrimary="false"&nbsp;MonitoredServerFriendlyNameForFreeSpace="DBSRV01"&nbsp;MonitoredServerCounterFriendlyNameForFreeSpace="Disk&nbsp;D&nbsp;Free&nbsp;Space"&nbsp;CopyDatabaseNetworkSharePath="\\192.168.0.9\TargetFolder"&nbsp;BackupDatabaseNetworkSharePath="\\192.168.0.9\TargetBackupFolder_Another" UseForBackupFileScan="false" /&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Server&nbsp;Name="PROD_DBSRV01"&nbsp;ConnectionString="Data&nbsp;Source=192.168.0.17;Initial&nbsp;Catalog=SandboxDatabaseManager;User&nbsp;ID=sbLogin;Password=sbLogin"&nbsp;IsPrimary="false"&nbsp;MonitoredServerFriendlyNameForFreeSpace="PROD_DBSRV01"&nbsp;MonitoredServerCounterFriendlyNameForFreeSpace="Disk&nbsp;C&nbsp;Free&nbsp;Space"&nbsp;CopyDatabaseNetworkSharePath="\\192.168.0.17\TargetFolder"&nbsp;BackupDatabaseNetworkSharePath="\\192.168.0.17\TargetBackupFolder" UseForBackupFileScan="false"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;Server&nbsp;Name="PROD_DBSRV02"&nbsp;ConnectionString="Data&nbsp;Source=192.168.0.18;Initial&nbsp;Catalog=SandboxDatabaseManager;User&nbsp;ID=sbLogin;Password=sbLogin"&nbsp;IsPrimary="false"&nbsp;MonitoredServerFriendlyNameForFreeSpace="PROD_DBSRV02"&nbsp;MonitoredServerCounterFriendlyNameForFreeSpace="Disk&nbsp;C&nbsp;Free&nbsp;Space"&nbsp;CopyDatabaseNetworkSharePath="\\192.168.0.18\TargetFolder"&nbsp;BackupDatabaseNetworkSharePath="\\192.168.0.18\TargetBackupFolder" UseForBackupFileScan="false"/&gt;--&gt;
&nbsp;&nbsp;&lt;/DatabaseServersList&gt;</pre>

  **DatabaseBackupFileLocationsList** DatabaseBackupFileLocationsList section contains additional paths to be used as a source of database backup files. Only read access is required to those locations by all accounts running SQL Server processes as Sandbox Database Manager is only able to restore from those locations. Each path is represented as **FileLocation** element with **Name **attribute to provide a user friendly name and **Path** attribute to provide a UNC path. Sample commented out entries are provided in configuration file as reference.

<pre style="font-size: 11px;">&nbsp;&nbsp;&lt;DatabaseBackupFileLocationsList&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;!--&lt;FileLocation&nbsp;Name="Custom&nbsp;Location&nbsp;2"&nbsp;Path="\\TOMEK-PC\TargetBackupFolder_Override"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;FileLocation&nbsp;Name="TargetBackupFolder_CustomLocation"&nbsp;Path="\\TOMEK-PC\TargetBackupFolder_CustomLocation"/&gt;--&gt;
&nbsp;&nbsp;&lt;/DatabaseBackupFileLocationsList&gt;</pre>

### **User Access Configuration**

If Sandbox Database Manager has already been correctly installed and configured the only remaining action item would be to configure user access and permissions. User access configuration is stored at Sandbox Database Manager database level in **dbo.Users** table. An instance of **dbo.Users** table is only responsible for user access configuration regarding hosting SQL Server instance. Each row within the table represents access permissions for one user. The table includes two special columns with **PrimaryOnly **prefix which are only considered if a particular server has been marked with **IsPrimary** attribute set to **true** in **DatabaseServersList** section of web application configuration file. Table structure with column explanations:

<table style="height: 333px; border-color: #d6d6d6;" border="0" width="100%" cellspacing="0" cellpadding="3">

<tbody>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">**Name**</td>

<td style="width: 120px; vertical-align: top;">**Data Type**</td>

<td style="vertical-align: top;">**Description**</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">ID</td>

<td style="width: 120px; vertical-align: top;">INT</td>

<td>_Auto-generated identity key column._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">DomainUserName</td>

<td style="width: 120px; vertical-align: top;">NVARCHAR(128)</td>

<td>_Full domain user name in convention Domain\User as identified by web application. A login for the same domain user should be created on SQL Server instance level (More info bellow *)._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">PrimaryOnlyHasSandboxDatabaseManagerAccessPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user has access to the Sandbox Database Manager web application. Does not hold any other permissions. Only considered if a particular server is marked as **IsPrimary = true**._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">PrimaryOnlyHasOverwriteBackupDestinationPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user can specify database backup file manually, SQL Server service account will have to be able to access provided path with write permissions. Only considered if a particular server is marked as **IsPrimary = true**._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">HasCopyAndSearchFromPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user is able to take copies and search databases hosted on this server, this is a prerequisite for HasBackupFromPermission as the server will not be listed on the database selection pages._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">HasBackupFromPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user is able to perform backups of databases hosted on this server._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">HasRestoreFromPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user is able to restore from backup files hosted on this server._</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">HasRestoreToPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user is able to restore onto this server from backup files or use this server as a target for storing database copies  _(More info bellow **).__</td>

</tr>

<tr style="border-bottom: 1px solid lightgray;">

<td style="width: 400px; vertical-align: top;">HasBackupToPermission</td>

<td style="width: 120px; vertical-align: top;">BIT</td>

<td>_Determines if a user is able to write database backup files to this server._</td>

</tr>

</tbody>

</table>

  * Regarding the existence of **DomainUserName**sas SQL Logins at SQL Server instance level. When a user has restored a database using Sandbox Database Manager tool he is considered an owner of that particular database copy. The ownership is only stored in **dbo.Databases** table while the database itself is owned by sa. This alone does not give the user any permissions on that database so after the restore process a special **dbo.AddUserToDatabase** store procedure is executed with **DatabaseName** and **DomainUserName** as values for **@DatabaseName** and **@DatabaseOwner** parameters. The procedure will try to locate a SQL Server login named as passed **@DatabaseOwner** parameter value and create a SQL user at database level with db_owner permissions (with deny backup database permission configured explicitly) so that the database owner has total freedom at database level. If a particular SQL Server instance if not part of domain or your organization is not using domain authentication on database servers the **dbo.AddUserToDatabase** can be manually customized to create some other database users based on passed **@DatabaseOwner** value, best practice here is to create a separate database schema and refer to a custom object/procedure from dbo schema so that the upgrade process does not destroy much of your customization work. ** If a user does not have **HasRestoreToPermission** permission He/She is not able to create database copies on a server. He/She can still however be given a database copy from another user by the use of **Transfer Ownership** function. Each database ownership transfer is logged in dbo.DatabaseOwnerTransfers table. User permissions are refreshed every 60 minutes, in order to get the changes immediately the web application needs to be restarted.  

## **Security Concerns**

Sandbox Database Manager is designed with security in mind, in this section you will find descriptions of selected functionalities from security perspective.

### **Sysadmin permission elevation for server operations.**

Certain operations in Sandbox Database Manger (like database restore, kill connections) require elevated server permissions. Credentials to access such high privilege account are not stored anywhere in the tool. Sandbox Database Manager is using elevated permissions through stored procedures at SandboxDatabaseMangerDB database level. SandboxDatabaseMangerDB is marked as TRUSTWORTHY and owner by system administrator login (sa) at the same time all the procedures responsible for performing server level operations are created with execute with owner option. This way the account accessing SandboxDatabaseMangerDB can be a low privileged account only able to execute specific stored procedures at SandboxDatabaseMangerDB level, the account is not able to alter the procedure nor perform any action that is not hard-coded within stored procedure T-SQL code. It is also perfectly transparent for end user (You) as to what actions are performed by Sandbox Database Manger at server level.

### **Search Data permissions.**

The Sandbox Database Manger search data functionality does not use elevated permissions while executing sql select statement. Internally a special  _reader_ExecuteStatementProxy _login-less user is added to every database being subject of search operation, the special user is granted _db_datareader_ database role membership and the search statement is executed in context of that user (without the possibility to revert context).

### **Limiting access to specific databases at server level.**

I you want want to exclude some databases from being available/accessed by Sandbox Database Manger you may do so by inserting their names into _dbo.RestrictedDatabases_ table. All system databases are excluded by default.