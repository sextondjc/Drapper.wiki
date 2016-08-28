By the end of this page you should know how to use Drapper to build an object graph from a query with multiple joins using the multimap feature. 

```
// populate a complex type comprised of both primitive
// and complex types
_commander.Query(Map.WithSixParameters);
```

Multimap queries allow you to map the results from a single query spanning multiple tables into a single complex type using a predicate as a mapping function. This is really useful when using joins in your SQL saving you from multiple calls to the database. 

This feature comes directly from Dapper. Dapper will map fields in a SQL result set to properties on a POCO object and the mapping function allows you to compose the complex type. While the `Query` signature in Drapper is deliberately similar to Dapper, Drapper differs in that your SQL and .NET code are kept entirely separate from each other.


**The Mapping Function**

The mapping function is a simple predicate. To demonstrate, we'll use a predicate with the signature `Func<T1, T2, TResult>`. In simple terms - given two generic type inputs (`T1` and `T2`), return a third type (`TResult`). The cool thing here is that `TResult` can be of type `T1` or `T2` or a completely different type altogether! 

**Example Types**

Coming up with a "real world" type which clearly and adequately illustrates this feature is difficult, so instead I'm using really contrived types to focus on the feature and not on the types themselves. 

**Mapping Primitives and Complex types**

Let's assume the following types:

```
// a complex type made up entirely of primitives. 
public class PocoA
{
    public int PocoA_Id { get; set; }
    public string Name { get; set; }
    public decimal Value { get; set; }
    public DateTime Modified { get; set; } 
}

// a complex type made up of both primitives and a complex type
public class MultiMapA
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Value { get; set; }

    public PocoA PocoA { get; set; }        
}
```

Your SQL query might look something like this:

```
select b.Id
	,b.Name 
	,b.Value
	,a.Id [PocoA_Id]
	,a.Name 
	,a.Value
	,a.Modified
from [TableA] a
join [TableB] b on b.Id = a.Id;
```

Mapping the result of this query back into the `MultiMapA` type would be as simple as: 

```
_commander.Query<MultiMapA, PocoA, MultiMapA>((multi, poco) => { multi.PocoA = poco; return multi; });
```

In this call, the primitive types of MultiMapA (T1) are populated first, followed by the primitive types of PocoA (T2). Once these are completed, the mapping function assigns the instance of PocoA as a property of MultiMapA and returns the instance of MultiMapA. 


Similarly, you can populate two distinct complex types and assign them to a third type - 

```
_commander.Query<PocoA, PocoB, MultiMapB>((pocoA, pocoB) => 
    { 
        // instantiate return type and 
        // assign populated instances as properties. 
        var result = new MultimapB();
        result.PocoA = pocoA;
        result.PocoB = pocoB;
        
        // return the result type
        return result;
    });
```

**Split in the CommandSetting**

The `CommandSetting` holds the _Split_ value which specifies which field of the result set to "split" on (i.e. where to separate the values of `MultiMapA` from `PocoA`). The _Split_ value supports a comma separated list of values to split each individual join on a given field. The default value is "Id".

```
{
  "WithTwoTypes": {
    "CommandText": "select b.Id,b.Name,b.Value,a.Id [PocoA_Id],a.Name,a.Value,a.Modified from [TableA] a join [TableB] b on b.Id = a.Id;",
    "CommandTimeout": 30,
    "CommandType": 1,
    "Flags": 5,
    "Split": "PocoA_Id"
  }
}
```

**Mapping Functions And Cleaner Code**

While the example above is very simplistic, Drapper will support multimap of up to 7 types. This is a limitation of Dapper deliberately carried through to Drapper. In addition, a query which joins more than 7 tables is considered to be bad practice and makes for overly complex mapping functions.  

One of the aims of Drapper is to promote cleaner, more readable code. While using a mapping function of only two or three types is unlikely to lead to poor readability, mapping with multiple types could lead to poor readability 

E.g. consider the difference between a mapping function of two distinct input types

```
Func<T1, T2, TResult>
```

and a function of seven distinct input types.

```
Func<T1, T2, T3, T4, T5, T6, T7, TResult>
```

Clearly the greater the number of input types to the mapping function, the hard it will become to read, maintain and test. 

My preferred approach is to separate mapping functions from Query calls. 

For instance, using the example above we could move our mapping functions into a separate class. This has the advantages of keeping your Query call simpler as well as encapsulating the logic of your mapping functions in separate - independently testable - methods.  

The mapping class might look something like this. 

```
// mapping functions moved to a separate mapping class. 
internal sealed class Map
{
    public static Func<MultiMapA, PocoA, MultiMapA> WithTwoParameters = (multi, pocoA) =>
    {
        multi.PocoA = pocoA;
        return multi;
    };

    public static Func<PocoA, PocoB, MultiMapB> WithTwoDistinctParameters = (pocoA, pocoB) =>
    {
        return new MultiMapB
        {
            PocoA = pocoA,
            PocoB = pocoB
        };
    };
}
```

This cleans up the code signficantly - 

```
_commander.Query(Map.WithTwoParameters);
```

Or 

```
_commander.Query(Map.WithTwoDistinctParameters);
```

These calls to the `Query` method are much more readable. If you so wished, the mapping functions could be hosted in a completely separate assembly, allowing you to alter the internal workings of your mapping functions without touching your data access code. 
