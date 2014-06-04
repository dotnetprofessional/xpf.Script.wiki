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

This will add a Web.Config or an App.Config file to your project, if one doesn't exist otherwise it will add the necessary elements to your existing config file. This will conatain the boiler plate data access code you need to access your database. You can setup multiple database connections as per how the [Enterprise Library Data Access](http://msdn.microsoft.com/en-us/library/dn440726(v=pandp.60).aspx) works. The following code is added to your config file:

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

> _Due to a bug with the NuGet package if you're already using the Enterprise Library and have the required configuration. The package will add an addition dataConfiguration element and connection string element. The additional dataConfiguration element will cause the build to fail. You must remove this additional element. Also note this may apply if you remove then add the NuGet package again. We are working on a fix for this issue._


#### WithConnectionString
By default 
#### WithTimeout

#### TakeSnapshot (comming soon)

#### ExecuteReader
