#xpf.Script
A scripting engine abstraction that makes interacting with various scripting frameworks such as SQL Server, PowerShell and Razor easier and more consistent using a fluent API. The core of this library is supported on all C# environments, however the specific scripting engines are typically platform specific.

[Change List](https://github.com/dotnetprofessional/xpf.Script/blob/master/xpf.Script/ChangeLog.txt)

## API
The xpf.Script library provides a consistent base fluent API for executing scripts. Each script engine implementation, such as SQLServer makes use of the common API and provides extensions for specific features unique to that scripting engine. As an example the SQLServer implementation adds support for Snapshots and ExecuteReader. 

The scripting engine also supports the execution of multiple scripts by chaining the .UsingScript and/or the .UsingCommand via the fluent API. Also, each script gets its own set of input and output parameters and results. Any other attribute specified will be applied to the script execution as a whole and not to an individual script. The following example shows how the API is used with the SQL Database scripting engine.

**SQL Database example**
```
var result = new Script()
    .Database() // Specifies to use the SQL Server Scripting engine
    .UsingCommand("INSERT INTO Customer (Name, Address) VALUES(@CustomerName, @Address)")
    .WithIn(new {CustomerName = "John", Address = "124 Street"})
    .UsingCommand("SELECT @RowCount = COUNT(*) FROM Customer WHERE Name = @Name")
    .WithIn(new {Name = "John"})
    .WithOut(new { RowCount = DbType.Int32})
    .Execute();
```

The common features provided by all scripting engines are:

#### UsingScript
This method takes the name of an embedded resource file which contains the script to be executed. The script name is matched using EndsWith rather than the exact name. This allows specifying names in a more concise manner. You can supply as much of the fully qualified name as you like, thought its generally useful to just provide enough for context. Keeping names more concise also makes it easy to move scripts around without having to modify the code.

**example**
```
.UsingScript("Scripts.CreateCustomerRecord.sql")
```

#### UsingNestedScript
This method performs the same function as <code>UsingScript</code>, however adds the additional support for referencing child scripts. This allows scripts to reuse other scripts by simply referencing their name. The engine supports two types of syntax, both of which perform the same function, so its a matter of preference which is used:

**include syntax**
```
include Scripts.CreateCustomerRecord.sql
```

**:r syntax**
```
:r Scripts.CreateCustomerRecord.sql
```

>The reason for the additional method is due to the small additional overhead of processing script files for additional scripts.

#### UsingCommand
In some scenarios you may only want to execute a small amount of scripting code. So creating a resource file may be over-kill in these situations. This method allows you to supply any valid script for execution.

> *what constitutes a valid script depends on the scripting engine being used*

**example**
```
.UsingCommand("SELECT * FROM Customer")
```

#### AppendCommand
Use this method to either add additional SQL statements or to extend an existing SQL statement defined by a <code>.UsingCommand</code> or a <code>.UsingScript</code>. This can be helpful for adding dynamic WHERE clauses for filtering for example. 

**example**
```
..UsingCommand("SELECT * FROM Customer")
 .AppendCommand("WHERE Id = 1")
 .AppendCommand("OR Id = 2")
 .AppendCommand("OR Id=3")
```
**Produces**
```
SELECT * FROM Customer
WHERE Name Id = 1
OR Id =2
OR Id =3
```

#### DisableAppendFormatting
Used with <code>AppendCommand</code> to specify that a carriage return shouldn't be appended to the end of each <code>AppendCommand</code> statement.  This is useful when its necessary to have complete control over the appended SQL statement.

**example**
```
..UsingCommand("SELECT * FROM Customer")
 .AppendCommand(" WHERE Name='")
 .AppendCommand("John Doe")
 .AppendCommand("'")
 .DisableAppendFormatting
```
**Produces**
```
SELECT * FROM Customer WHERE Name='John Doe'
```

#### Execute
This method runs the script(s) using the supplied options and returns a Result instance which provides access to the script output. The result instance supports the following properties:

* Results: When executing multiple scripts, the results collection has a separate instance of ResultItem for each script executed. This class has the same Property and Properties properties of the Result class.

* Property : provides access to the input and output parameters via dynamic typing. Which means the parameter names can be specified directly without having to go via a collection.

* Properties : provides access to the input and output parameters via a collection who's indexer accepts either the property name or index.


**examples**
```
// Assuming SQL Database scripting engine
var result = new Script()
    .Database()
    .UsingCommand("SELECT @RowCount = COUNT(*) FROM TestTable WHERE Id >= @LastId")
    .WithIn(new {LastId = 10})
    .WithOut(new { RowCount = DbType.Int32})
    .Execute();
    
var rowCount = result.Property.RowCount; // Using dynamic property

var rowCount = result.Properties[0].Value; // Using indexer 
var rowCount = result.Properties["RowCount"].Value; // Using indexer 

var rowCount = result.Results[0].Property.RowCount; // Using results with dynamic property

var rowCount = result.Results[0].Properties[0].Value; // Using results with indexer 
var rowCount = result.Results[0].Properties["RowCount"].Value; // Using results with indexer 
```

#### WithIn
Use this method to specify input parameters. It takes a single [anonymous type](http://msdn.microsoft.com/en-us/library/bb397696.aspx) which specifies the names and values to be passed. The values can be any intrinsic type, unless the specific scripting engine has support for complex types.

**example**
```
.WithIn(new {Name = "John", Age = 30})
```

> Some providers also support more complex types such as Collections. Please refer to the providers documentation for details.

#### WithOut
Use this method to specify output parameters. It takes a single [anonymous type](http://msdn.microsoft.com/en-us/library/bb397696.aspx) which specifies the names and data type of the values being returned. Refer to the specific scripting engine for how to specify the data types.

**example**
```
.WithOut(new {Name = DbType.AnsiString, Age = DbType.Int32})
```
#### Bind
There are times when <code>.Within</code> won't be able to support your input requirements. An example would be supplying a list of values for an IN clause when using the SQLServer provider. This method allows for binding of any arbitrary text into the script. To support this feature the script just needs to be decorated with the binding syntax which will be replaced at runtime. Below is an example of an SQL script using an IN clause:

**example**
```
Select * from TestTable where Id IN ({#Id})
```
This example uses the sanitized binding format {#..} which will remove malicious statements based on the provider being used, such as reducing the likelihood of an SQLi attack for the SQLServer provider. However, there may be times when you are not accepting user input and don't want the input to be sanitized. In these cases the non-sanitized format {!..} can be used, with the explanation point signaling a warning that this form should be used with __extreme caution!__

Using the method in code is exactly the same as with the <code>.Within</code> method:

**example**
```
.Bind(new {Id= "1,2,3"})
```

#### UsingAssembly
By default the scripting engine will look for resources in the assembly that is used to call the library. However, in some cases this may not be the correct assembly. In this situation its necessary to tell the scripting engine which assembly contains the embedded script resources. This is necessary as not all platforms support the ability to scan all loaded assemblies. This method has two overloads one taking a class instance in the assembly or an assembly instance.

**example**
```
.UsingAssembly(this) // Using a class instance

.UsingAssembly(typeof(SomeClassInReferencedAssembly)
    .GetType().GetTypeInfo().Assembly) // Specifying assembly
```

#### EnableParallelExecution
There maybe situations in which running multiple scripts at the same time is required. However, due to how some scripting engines implement this option there maybe limitations. As an example the SQL Server engine prohibits ambient transactions being used with this option. 

**example**
```
.EnableParallelExecution()
```

#### EnableValidations()
This forces the execution to validate the scripts against their input/output parameters, to ensure required ones are supplied or if too many have been supplied. This feature is enabled by default if a debugger has been attached, and disabled by deault when not using a debugger. This feature aims to provide better diagnostics when debugging while providing top performance during normal execution. When sepcified explicitly, validations will be performed even when a debugger is not attached.

**example**
```
.EnableValidations()
```

##[xpf.Script.SQLServer](https://github.com/dotnetprofessional/xpf.Script/wiki/SQLServer)
An implementation of xpf.Script for SQL Server. See the [WiKi page](https://github.com/dotnetprofessional/xpf.Script/wiki/SQLServer) for details on how to install and use this implementation.