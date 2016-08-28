The Query multiple feature allows you to map the results from multiple select statements into a single object. Think of it similarly to having multiple data tables in a data set returned from a database. Returning the results of multiple select statements saves you from additional round trips to the database and can help you reduce the overall complexity of your code. 

The signatures for multiple queries expect `IEnumerable<T>` input types and will return an `IEnumerable<TResult>` result. This helps to distinguish the multiple queries from the multimap queries. An earlier version of Drapper attempted to accommodate `IEnumerable<T>` inputs with a `TResult` output but it lead to overload hell. Expecting `IEnumerable<TResult>` to be returned also maintains a more consistent experience from the Query API, with every call returning an `IEnumerable` type. 

While the `Query` method could be renamed more specifically to something like "QueryMultiple" (as it is in Dapper), there's a couple of fringe benefits to keeping it the same name. Neatness and simplicity is one of the main reasons. Essentially, Query methods are all the same in that their purpose is to return data from a database. Methods which perform the same conceptual function should rather not have different names. 

Another benefit is you could potentially store mapping functions in a completely separate assembly if you wished. This would allow them to be independently tested & helps keep refactoring to a minimum - changes to a mapping function in a separate assembly would not require a change to the repository class. 


**Example**

Consider a scenario where you need to implement pagination of a large table from a client side control. 
In this example, we'll implement basic pagination for a list of currencies held in a SQL Server database. 

**Types**

_Pagination_

The Pagination type is used to hold our pagination values. 

```
/// <summary>
/// Simple class to hold pagination values. 
/// </summary>
public class Pagination
{
    /// <summary>
    /// Gets or sets the page value. 
    /// </summary>        
    public int Page { get; set; } = 1;

    /// <summary>
    /// Gets or sets the size of the result set to be 
    /// returned. 
    /// </summary>        
    public int Size { get; set; } = 10;

    /// <summary>
    /// Gets or sets the total number of records in
    /// the underlying table. This allows you to determine
    /// how many pages there will be in the set. 
    /// </summary>        
    public int Total { get; set; }

}
```

_PagedResult_

The PagedResult<T> type is where we combine the pagination data with the paged result. 

```
/// <summary>
/// A class to support pagination of data, perhaps from a 
/// client side control.
/// </summary>
public class PagedResult<T>
{
    /// <summary>
    /// Gets or sets the pagination "metadata".
    /// </summary>
    /// <remarks>
    /// This class is implemented separately 
    /// to allow extending it without having to alter 
    /// pagination support.
    /// </remarks>
    public Pagination Meta { get; set; }

    /// <summary>
    /// Gets or sets the result set of values in the 
    /// pagination operation. 
    /// </summary>        
    public IEnumerable<T> Values { get; set; }
}
```

_Currency_

```
/// <summary>
/// Simple representation of a currency.
/// </summary>
public class Currency
{
    /// <summary>
    /// Gets or sets the ISO 4217 numeric code.
    /// </summary>        
    public string NumericCode { get; set; }

    /// <summary>
    /// Gets or sets the ISO 4217 alphabetic code.
    /// </summary>
    public string AlphabeticCode { get; set; }

    /// <summary>
    /// Gets or sets the currency name.
    /// </summary>        
    public string Name { get; set; }
}
```

_CurrencyRepository_

The `CurrencyRepository` uses a mapping function to map the results from the pagination query and the paginated currency list into the result type. The mapping function expects `IEnumerable<T>` inputs and an `IEnumerable<TResult>` to distinguish this overload from a multimap query. 

```
/// <summary>
/// Repository to retrieve currency information from 
/// a database. 
/// </summary>
public class CurrencyRepository : IDisposable
{
    // injected instance of the IDbCommander. 
    private readonly IDbCommander _commander;

    /// <summary>
    /// Initializes a new instance of the <see cref="CurrencyRepository"/> class.
    /// </summary>
    /// <param name="commander">Injected instance of the IDbCommander.</param>
    public CurrencyRepository(IDbCommander commander)
    {
        _commander = commander;
    }

    /// <summary>
    /// Retrieves all currencies from the database in a paginated list. 
    /// </summary>
    /// <param name="page">The page (defaults to 1)</param>
    /// <param name="size">The size (defaults to 10)</param>
    public PagedResult<Currency> RetrieveAll(int page = 1, int size = 10)
    {
        // uses a mapping function to map the pagination data and the 
        // result set into a single PagedResult<T>. 
        return _commander.Query(Map.PagedCurrency, new { page, size }).Single();
    }

    public void Dispose()
    {
        _commander.Dispose();
    }

    private static class Map
    {
        /// <summary>
        /// Mapping function to support mapping the pagination data 
        /// and the paginated values into a collection for returning 
        /// to the Query call. 
        /// </summary>
        internal static 
            Func<IEnumerable<Pagination>, 
            IEnumerable<Currency>, 
            IEnumerable<PagedResult<Currency>>> PagedCurrency = (pages, currencies) =>
            {                
                return new List<PagedResult<Currency>>
                {
                    new PagedResult<Currency>
                    {
                        Meta = pages.SingleOrDefault(),
                        Values = currencies
                    }
                };
            };
        }
}
```

_CommandSetting_

In this example, I've opted to use JSON to configure the `CommandSetting`. This could easily be done in XML or in memory as well. 

Notice how the CommandType is set to 4 (instead of 1) which specifies that this should be executed as a stored procedure and not text. 

Notice also that no parameters are passed to the procedure. These will be appended to the call automatically. 

```
{
  "Namespaces": [    
    {
      "Namespace": "Drapper.Tests.Examples",
      "ConnectionString": {
        "ProviderName": "System.Data.SqlClient",
        "ConnectionString": "Data Source=(LocalDb)\\mssqllocaldb;Initial Catalog=DrapperTests;Integrated Security=true"
      },
      "Types": [
        {
          "Name": "Drapper.Tests.Examples.CurrencyRepository",
          "Commands": {
            "RetrieveAll": {
              "CommandText": "[dbo].[usp_GetCurrencies]",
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

_SQL_

And finally, our example stored procedure. 

```
create procedure [dbo].[usp_GetCurrencies] (
     @page int = 1
    ,@size int = 10)
begin
    set nocount on;

    -- return pagination data
    declare @meta table (
	[Page] int
	,[Size] int
	,[Total] int);
	
    -- table variable to hold our 
    -- paginated results
    declare @result table (
	[NumericCode] varchar(3)
	,[AlphabeticCode] varchar(3)
	,[Name] varchar(125));

    -- source our paginated data 
    -- from the underlying table.
    insert into @result (
	[NumericCode]
	,[AlphabeticCode]
	,[Name])	
    select [NumericCode]
	,[AlphabeticCode]
	,[Name]
    from [dbo].[Currencies]
    order by [AlphabeticCode] offset ((@page - 1) * @size) rows 
    fetch next @size rows only;

    -- get the total number of 
    -- rows in the table
    declare @total int;
    
    select @total = count(1)
    from [dbo].[Currencies];

    -- build up the pagination data
    insert into @meta (
	[Page]
	,[Size]
	,[Total])
    select @page
	,@size
	,@total;

    -- return pagination data.
    select [Page]
	,[Size]
	,[Total]
    from @meta;

    -- return paged data
    select [NumericCode]
	,[AlphabeticCode]
	,[Name]
    from @result;	
end
go
```