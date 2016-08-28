`Execute` is the method used for state changing operations (i.e., Create, Update or Delete operations). 

The `Execute` calls are flexible to account for the varied persistence scenarios we face in our day to day lives while writing software. There are only 2 overloads to the `Execute` method.

**Overloads**

The two overloads of `Execute` are shown below. The more commonly used overload returns bool. It's intended for single line operations, e.g. insert/update/delete a single object, call a single procedure, etc. 

The second overload returns `TResult`. This allows you the flexibility to determine what the return type should be when performing multiple execute statements together, for instance when using a pattern similar to the Unit Of Work pattern. 

```
// Executes a potentially state changing operation against the underlying data store (create/update/delete)
bool Execute<T>(T model, Type type = null, [CallerMemberName] string method = null);

// Executes any number of potentially state changing operations against an underlying data store. 
// This method will escalate to a distributed transaction if the operations spans more than one 
// database.
TResult Execute<TResult>(Func<TResult> map, Type type = null, [CallerMemberName] string method = null);

```

***Examples***

Let's think of a simple repository which manages the persistence and retrieval of a `Country` object. Our `Country` object includes a `Currency` property - another complex property. 


_Country_

```
public class Country 
{
    public string CountryCode { get; set; }
    public string Name { get; set; }
    public string Currency { get; set; }
}
```

_Currency_

```
public class Currency 
{
    public string AlphabeticCode { get; set; }
    public string NumericCode { get; set; }
    public string Name { get; set; }
}

```

_Persisting a "flat" object_

In the example below, we persist only the primitive type properties of the `Country` instance as these can be mapped to fields in our SQL insert statement. 

```
IDbCommander _commander;

// first example: persist a flat object
_commander.Execute<Country>(country);

```

_The SQL_

```
-- insert into the country table
insert into [dbo].[Country]([CountryCode], [Name])
select @CountryCode, @Name
```

_Persisting an object graph_

In the example below, we pass in a `Func<TResult>` predicate and reuse the existing instance of the `IDbCommander` to perform multiple execute statements. 

```
IDbCommander _commander;

// persist a complex object 
_commander.Execute(() => 
    {
        var firstOperation = _commander.Execute<Country>(country);
        var secondOperation = _commander.Execute<Currency>(country.Currency, method:"SaveCurrency");
        return firstOperation && secondOperation;
    });
```

In this contrived example above, you might want to store `Currency` data to a different table, only insert if the currency doesn't already exist, or to a different database altogether - the flexibility and choice is up to you. 

If either operation fails, both are rolled back.

```
if not exists(select * from [dbo].[Currency] where [NumericCode] = @NumericCode)
begin
    insert into [dbo].[Currency]([AlphabeticCode],[NumericCode],[Name])
    select @AlphabeticCode, @NumericCode, [Name]
end
else
begin
    update [dbo].[Currency]
    set [AlphabeticCode] = @AlphabeticCode
       ,[Name] = @Name
    where [NumericCode] = @NumericCode
end

```

These examples are deliberately simple to illustrate the feature. 