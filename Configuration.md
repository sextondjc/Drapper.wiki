Drapper uses fully qualified type and method names to resolve the queries to be executed against a data source. As such, the configuration options for Drapper follow a similar approach to provide fine-grained control over the execution of your queries.

Drapper supports configuration for json, xml config files or from memory (i.e. you could have a settings class in your code). Implementing a new configuration store can be achieved by implementing the `ISettings` interface. 

The choice of configuration store is up to you. 

**Examples**

The following examples are intended to illustrate what Drapper settings might look like depending on your choice of using a JSON file or your application XML config file. 

**JSON Configuration**

```
{
  "Namespaces": [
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
              "Flags": 5
            }
          }
        }
      ]
    }
  ]
}
```

**XML configuration**
```
<configuration>
  <configSections>
    <section name="Drapper" type="Drapper.Configuration.Xml.DrapperConfigurationSection, Drapper"/>
  </configSections>

  <Drapper>
    <namespaces>      
      <namespace namespace="Drapper.Tests.Common">
        <connectionString providerName="System.Data.SqlClient" 
                          connectionString="Data Source=(LocalDb)\mssqllocaldb;Initial Catalog=DrapperTests;Integrated Security=true;" />
        <types>
          <type name="Drapper.Tests.Common.TableHelper">
            <commands>
              <command name="CreateTable">
                <commandSetting
                  commandText="dbo.usp_CreateTable"
                  commandTimeout="30"
                  commandType="StoredProcedure"
                  flags="None" >                  
                </commandSetting>
              </command>
            </commands>
          </type>
        </types>
      </namespace>
    </namespaces>
  </Drapper>  
```


***Configuration Levels***

Drapper exposes 3 configuration levels, with each specific setting taking precedence over broader settings. E.g. `CommandSettings` take precedence over type settings, type settings take precedence over namespace settings. 

**Namespace Setting** 

Settings applied across all types in a namespace. This could be connection string information for all types in a namespace or the base path to look for flat files which hold type settings or command settings. 


The individual settings are:

_Namespace_: The fully qualified namespace to which the configuration applies. 

_ConnectionString_: (Optional) A Drapper `ConnectionStringSetting` object. Connection strings configured at this level are available to all types within the namespace which make use of the `IDbCommander`.

_Path_: (Optional) A `PathSetting` object which allows you to configure a root directory where `TypeSetting` configuration files can be found. Using this setting allows you to store type settings in any directory as individual files per type. 

_Types_: (Optional) An `IEnumerable<TypeSettings>` collection. 

Although _Path_ and _Types_ are both optional, at least one of these must be chosen. Depending on your requirements you could store all settings in a single file or spread them across multiple folder locations. The _Path_ property can be especially useful where you need to physically separate type settings from each other, possibly for security reasons.

**Type Setting**

Settings to be applied to a specific type. Type settings will take precedence over Namespace settings. 

The individual settings are:

_Name_: The fully qualified type name.

_Path_: (Optional) Configures the path to a single file holding the `CommandSetting` objects for this type.

_ConnectionString_: (Optional) A `ConnectionStringSetting` object which applies to this type. Connection strings configured at this level are available to all methods in the type.

_Commands_: An `IDictionary<string, CommandSetting>` collection of the `CommandSetting` objects which apply to this type. The key in this dictionary corresponds to the method in the type, e.g. if you have a method called `RetrieveAll` on your class, the `CommandSetting` should be assigned to the "RetrieveAll" key in the dictionary. 

**Command Setting**

A collection of `CommandSetting` objects can be applied to an individual type. This includes being able to set a connection string on an individual `CommandSetting` which allows you to have a single method execute against a completely different database than the rest of your class. 