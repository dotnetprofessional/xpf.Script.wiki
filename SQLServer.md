#xpf.Script.SQLServer
This component is an implementation of the [xpf.Script](https://github.com/dotnetprofessional/xpf.Script/wiki) for SQL Server. As this documentation builds off the [xpf.Script](https://github.com/dotnetprofessional/xpf.Script/wiki) documentation, you should reference that prior to reading this documentation.

This library is used to execute SQL scripts against a MS SQL Server database. It can be very useful for integration testing or any other instance where you want to execute sql scripts.

The following example demonstrates how easy it is to execute multiple scripts with input and output parameters. The library takes care of defining the correct DECLARE and direction for parameters supplied.

**example**
```csharp
1. var result = new Script()
2.     .Database() // Specifies to use the SQL Server Scripting engine
3.     .UsingScript("Scripts.AddCustomerRecord.sql")
4.     .WithIn(new {CustomerName = "John", Address = "124 Street"})
5.     .UsingCommand("SELECT @RowCount = COUNT(*) FROM Customer WHERE Name = @Name")
6.     .WithIn(new {Name = "John"})
7.     .WithOut(new { RowCount = DbType.Int32})
8.     .Execute();
```

Each line in the above script performs the following actions:

    Line 1: an instance to the core Scipt which provides access to the Database method
    Line 2: Informs the Script that we want to use the SQL Database scripting engine
    Line 3: Uses an embedded resource as the source of the script
    Line 4: Defines the input parameters for the script
    Line 5: Adds a second script that is pure SQL
    Line 6: Defines the input parameters for the second script
    Line 7: Defines the output parameters for the second script
    Line 8: Executes both scripts synchronously 
    
See the following sections for more details on each command.



#### Setup
To install the library you can use the following NuGet package

```powershell
PM> Install-Package xpf.Script.SQLDatabase
```

**for runnable projects**
```powershell
PM> Install-Package xpf.Script.SQLDatabase.Config
```
This script is only needed for projects that have or need an App.Config or Web.Config, such as a web project, console app or a unit test project. As the library is often used within class libraries it is not necessary for these projects to have a config file. However, for those that do, installing this package will add a Web.Config or an App.Config file to your project, if one doesn't exist otherwise it will add the necessary elements to your existing config file. This will conatain the boiler plate data access code you need to access your database. You can setup multiple database connections as per how the [Enterprise Library Data Access](http://msdn.microsoft.com/en-us/library/dn440726(v=pandp.60).aspx) works. The following code is added to your config file:

```xml
<configSections>
    <section name="dataConfiguration"
	type="Microsoft.Practices.EnterpriseLibrary.Data.Configuration.DatabaseSettings,Microsoft.Practices.EnterpriseLibrary.Data" />
</configSections>

<dataConfiguration defaultDatabase="default" />
	
<connectionStrings>
	<add name="default" providerName="System.Data.SqlClient" connectionString="Data Source=[DATABASE SERVER NAME];Initial Catalog=[DATABASE NAME];Trusted_Connection=yes;" />
</connectionStrings>
```
You need to update the following parts for your solution:

1. [DATABASE SERVER NAME] : The server name where your database exists
2. [DATABASE NAME] : The name of the database to connect to

You an add additional databases by adding more connection string elements with a unique name. When using the library without specifying a database name, it will make use of the name defined by this section of the config:

``` xml
<dataConfiguration defaultDatabase="default" />
```

> _Due to a bug with the NuGet package if you're already using the Enterprise Library and have the required configuration from a previous version. The package will add an addition dataConfiguration element and connection string element. The additional dataConfiguration element will cause the build to fail. You must remove this additional element. Also note this may apply if you remove then add the NuGet package again._

> _Note that this package is not necessary if you decide to use .WithConnectionString as this the config file wont be used to select the connection string settings._

#### WithConnectionString
By default the engine will make use of the database name specified using the Database constructor, or the default defined wihin the config file. However, there may be occasions, when you need to source the connection string from an alternative source such as when integrating with other frameworks. This method allows you to specify the connection string.

``` CSharp
.WithConnectionString("Data Source=.;Initial Catalog=xpfScript;Trusted_Connection=yes;")
```
#### WithTimeout
When scripts take a long time to execute, it may be necessary to increase the timeout value so that the script doesn't exit prior the script completion. This method allows the ability to specify the timeout value in seconds.

``` CSharp
.WithTimeout(60)
```

#### UseCatalog
Some database operations require that they be run against a specific catalog. When specifying a connection string you can only use a single catalog. This method allows you to override the default catalog of the connection string to any other. This allows you to specify a single connection string that can be used against multiple catalogs.

``` CSharp
.UseCatalog("Products")
```


#### UseMaster
Some database operations require that they be run against the master catalog. This method specifies that execution should be against the Master catalog. This is really a convenience method for the <code>.UseCatalog</code> method as the same can be achieved by specifying <code>Master</code> as the catalog name of <code>.UseCatalog</code>.

``` CSharp
.UseMaster

// Same as doing the following
.UseCatalog("Master")
```
#### ExecuteReader
This method is like the [Execute](https://github.com/dotnetprofessional/xpf.Script/wiki#execute) method of the core library except, that it returns a <code>ReaderResult</code>. Unlike the Execute method, this result has an open database connection so its important to dispose of the object once you're finished with it. The easiest way to achieve that is to wrap your code within a using statement as shown in the example. The result of the ExecuteReader has the following properties:

``` CSharp
// The samples in this section assume the following class
public class Customer
{
    public string CustoemrName {get;set;}
    public string Address {get;set;}
}    

// The samples in this section assume this script was executed.
using (var result = new Script()
    .Database()
    .UsingCommand("SELECT CustomerName, Address FROM Cutomers WHERE Id >= 1234")
    .ExecuteReader())
{
     // Access result here...
}
```

__Field__

Provides access to the result column/field via dynamic typing. Which means the field can be specified directly without having to go via a collection.
``` CSharp
var customerName = result.Field.CustomerName; // Using dynamic property
```

__Fields__

Provides access to the column/field via a collection who's indexer accepts either the field name or index.
``` CSharp
var customerName = result.Field[0].Value; // Using indexer 
var customerName = result.Fields["CustomerName"].Value; // Using indexer 
```

__RecordsAffected__

Returns the number of affected records for the executed script. This can be useful to confirm that update or delete scripts actually updated or deleted anything.

``` CSharp
var affectedRecords = result.AffectedRecords; 
```

__NextRecord__

Moves to the next record in the result set and returns the value <code>True</code> if a record exists otherwise <code>False</code>. It is necessary to call this method prior to using the <code>Field</code> or <code>Fields</code> properties.

``` CSharp
int count = 0;
while (result.NextRecord())
    count++;
```

__NextResult__
 
When multiple result sets are returned, calling this method will move to the next result set. If a result set exists it will return the value <code>True</code> otherwise <code>False</code>. 

``` CSharp
int count = 0;
while (result.NextResult())
    count++;
```

__ToInstance\<T>__

This is a convenience method that will automatically convert a result set into an instance of a <code>List\<T></code>, where <code>T</code> is a class that has the same property names as the result set.

``` CSharp
.ToInstance<Customer>();
```

__FromXmlToInstance<T>__

This is a convenience method that will automatically convert a FOR XML result set into an instance of a <code>\<T></code>, where <code>T</code> is a class that has the same property names and structure as the result set. This can be very useful for populating hierachies out of a database. Unlike the <code>ToInstance\<T></code> method, this method can handle complex types. For more information see the [FOR XML PATH](http://msdn.microsoft.com/en-us/library/ms189885.aspx) documentation.

``` CSharp
.FromXmlToInstance<List<Customer>>();
```

### Snapshoting
When performing integration testing it can be difficult to restore the database to the known state prior to each test run. However, using the Snapshoting features it can be done very easily. Firstly you would call <code>TakeSnapshot</code>, do your work, then call <code>RestoreSnapshot</code> which would restore the database back to the same state it was in at the time the snapshot was taken. Once you have finished with the database you can call <code>DeleteSnapshot</code> which will remove the Snapshot from the database.

> NOTE: This feature is ONLY supported with the Enterprise and Developer versions of SQL Server.

#### TakeSnapshot
This command has an optional parameter that allows you to specify if an existing snapshot should be restored prior to a new snapshot being taken. The default is <code>true</code> as this prevents snapshots that haven't been restored being the basis of a new snapshot. To illustrate if a snapshot was taken and data was written to the database, taking another snapshot before restoring would put the new data in the new snapshot. Specifying <code>restoreExistingSnapshot=true</code> however would force a restore before the snapshot was taken, thereby returning back to the unaltered state. Should you not want to have this behavior, specifying <code>restoreExistingSnapshot=false</code> will not perform the restore.
 
``` CSharp
.TakeSnapshot().Execute();

// Use existing dirty database if a restore is active
.TakeSnapshot(false).Execute();
```
#### RestoreSnapshot 
Discards any changes made to the database and returns the database to the state of the snapshot. The actual snapshot is still active, and any new writes can be further restored if necessary.

``` CSharp
.RestoreSnapshot().Execute();
```
#### DeleteSnapshot 
This command has an optional parameter that allows you to specify if a restore should be performed prior to deleting the snapshot. The default is <code>true</code> as this prevents data written after a snapshot from being left. This is because deleting a snapshot deletes the snapshot (read-only) database not the active database (read-write). As the typical intent is to restore back to the original snapshot version prior to deletion the default value of true is most used. See <code>TakeSnapshot</code> for further details.

``` CSharp
// Restore performed prior to deletion
.DeleteSnapshot().Execute();

// No restore performed prior to deletion
.DeleteSnapshot(false).Execute();
```
Its important to note that you can only perform one of these operations per execute. Also not that you must call the <code>Execute()</code> method for the action to take place. 

### Suggested usage with Testing Frameworks
As taking a snapshot and restoring can be a little expensive (a few seconds for a restore) depending on your database. Its recommended that you take a snapshot once per set of tests.

All the major testing frameworks support the ability to run code before and after a test. They also support the ability to run code once for a whole assembly of tests. Using these features you can eliminate the need to put snapshotting code in any of your actual tests. Here is the suggested usage for MSTest, but you can find alternative attributes for other frameworks [here](http://blogs.msdn.com/b/nnaderi/archive/2007/02/01/mstest-vs-nunit-frameworks.aspx).

``` CSharp
// This class is only needed once per project/assembly
[TestClass]
public class AssemblyInitialize
{
    [AssemblyInitialize]
    public static void Initialize(TestContext context)
    {
        new Script().Database().TakeSnapshot().Execute();
    }

    [AssemblyCleanup]
    public static void Cleanup()
    {
        new Script().Database().DeleteSnapshot().Execute();
    }
}
```

``` CSharp
// Include this method in each Test class
[TestInitialize()]
public void Initialize()
{
    new Script().Database().RestoreSnapshot().Execute();
}
```
### Considerations when using snapshots
Snapshots can be a great feature for integration type tests. However, they do come with a downside as well. When a restore is performed it has to kill all existing connections to the database. This means anyone who is connected via SQL Management Studio for example will have their sessions killed. Its therefore recommended that when performing these types of tests that you either have an integration server or each developer use their own local copy of the database. This will reduce the issues with using snapshots.

> Tip if you're using SQL Server Management Studio with an open connection to the database just snapshotted, it will return an error if you attempt to execute a query in an active windows. However, if you execute it a second time the connection will be restored and work as expected.
