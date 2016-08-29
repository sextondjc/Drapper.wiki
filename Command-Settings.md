The `CommandSetting` is how Drapper separates SQL from .NET code and is essential to how Drapper functions. As a construct, it correlates very closely to Dapper's _CommandDefinition_ struct.

The primary purpose of a `CommandSetting` is to hold the query to be executed against a data source as well as provide settings to control that execution. Each `CommandSetting` can be executed by one (or more) methods. It's a configuration object which exposes a number of settings to give you fine-grained control over how the query is executed. It's also possible to use multiple `CommandSetting` definitions within a single method. 

A powerful setting available to the `CommandSetting` is the ability to set a connection string on a given entry, allowing you to target multiple database instances within a single repository/data access class or even within a single method. 

***Settings***

_CommandText_: The query to be executed. 

_CommandTimeout_: The time to wait, in seconds, for a query to execute. Defaults to 30 seconds.

_CommandType_: Either Text, StoredProcedure or TableDirect. 

_Flags_: See Dapper's documentation on _CommandFlags_.

_Split_: Used by multimap queries to specify which field to split on. Defaults to Id. See Multimap Queries.

_ConnectionString_: This is a Drapper `ConnectionStringSetting` object. It's an optional property which allows you the ability to set a specific connection string against an individual command. This is extremely useful in cases where you might have both read and write operations in a single data access class which target different database instances. For instance, if you have a repository class which accepts one type for write operations and returns a different type for read operations (perhaps using a CQRS/CQRS-like pattern).

This is an _optional_ setting on a CommandSetting. Entries without a connection string setting will attempt to use a connection string defined at a higher level (i.e. either at type or namespace level). For instance, if you had a method fully qualified as _CompanyName.ProductName.Namespace.Type.Method()_ and defined a connection string at the namespace level (_CompanyName.ProductName.Namespace_) all types in that namespace can share that connection string setting, optionally overriding it at type or method level. 

_IsolationLevel_: This is the standard transaction locking behaviour enumeration from the System.Data namespace (see [here](https://msdn.microsoft.com/en-us/library/system.data.isolationlevel(v=vs.110).aspx). 

This property only applies to Execute methods and defaults to Serializable. Query methods do not currently support this behaviour as Query methods in Drapper are inherently transactionless. It is however, possible to call one or more Query methods from within the `Execute(Func<T>`) method, e.g:


```
IDbCommander _commander;

public IEnumerable<Currency> RetrieveAll()
{
    // in this scenario, you would need to define two CommandSetting
    // entries. One called "QueryWithTransaction" that defines the 
    // IsolationLevel, and then a second entry to define the SQL 
    // which returns the Currency (or whatever) result set.
    _commander.Execute((method: "QueryWithTransaction") => 
    {
        var result = _commander.Query<Currency>();
        return result;
    });
}
```

_NOTE_: when using this property in JSON config the enum value is required. In XML config, the enum name is required, e.g.

```
{
      "Namespace": "Drapper.Tests.Common",
      "ConnectionString": {
        "ProviderName": "System.Data.SqlClient",
        "ConnectionString": "Data Source=(LocalDb)\\mssqllocaldb;Initial Catalog=DrapperTests;Integrated Security=true"
      },
      "Types": [
        {
          "Name": "Drapper.Tests.Common.TableHelper",
          "Commands": {
            "CreateTable": {
              "CommandText": "dbo.usp_CreateTable",
              "CommandTimeout": 30,
              "CommandType": 4,
              "Flags": 5,
              "IsolationLevel": 65536
            }
          }
        }
      ]
    }
```


```
<namespace namespace="Drapper.Tests.Common">
        <connectionString 
          providerName="System.Data.SqlClient" 
          connectionString="Data Source=(LocalDb)\mssqllocaldb;Initial Catalog=DrapperTests;Integrated Security=true;"/>
        <types>
          <type name="Drapper.Tests.Common.TableHelper">
            <methods>
              <method name="CreateTable">
                <commandSetting commandText="dbo.usp_CreateTable" 
                                 commandTimeout="30" 
                                 commandType="StoredProcedure" 
                                 flags="None"
                                 isolationLevel="RepeatableRead">                  
                </commandSetting>
              </method>
            </methods>
          </type>
        </types>
      </namespace>
```