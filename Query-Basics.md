Data retrieval operations are usually more common in most apps than state persistence operations. That is, most apps will generally read more from the database than they'll write to it. 


Drapper exposes 23 different overloads of the Query method which allow you to retrieve a simple primitive type to composing very complex object graphs in a consistent and easy way.

###23? That's quite a few...###

Yep, it is. But these 23 overloads provide all the flexibility you need to accomplish basic to complex tasks. Many of the overloads are simply to accommodate additional generic type constraints to compose more complex types (e.g. `Func<T1, TResult>/Func<T1, T2, TResult>`/etc. 

Each overload accepts an optional `Type` parameter as well. Having this type parameter provides you with more flexibility in calling specific queries from within your code. 


**The Signatures**

The signatures fall into 3 categories:

* _Query_ : Used to query simple types and primitives. Returns `IEnumerable<T>`. Supports parameters for filtering.

* _Multimap_ _Query_ : Compose a complex type using up to 7 joins in a SQL statement. 

* _Multiple_ _Query_ : Compose a complex type using up to 16 types. Although Drapper supports up to 16 types for mapping, the syntax supports a mapping function which allows to you create graphs of potentially any shape or size. 


The method signatures for Query always follow the pattern:

```
Query([Map], [Parameters], [Type], [Method])
```

Where:

_[Map]_ is a mapping function used to compose a complex type in mutlimap/multiples.
 
_[Parameters]_ is a type (anonymous or complex) used to pass values to a SQL query. 

_[Type]_ is the type to use as a lookup value to find a `CommandSetting` collection.

_[Method]_ is the name of the `CommandSetting` to locate. 

##Query Examples##

All these examples assume that you have an instance of the `IDbCommander` called `_commander`. We'll be using a conceptually simple, albeit contrived complex type (`Country`) to demonstrate. We've added additional types to the Query Multiple/Multimap examples to demonstrate how to compose more complex object graphs. 


The complex types used in the examples are deliberately simple so that the focus remains on the features of Drapper. Although these types are generally mutable (public getters/setters on properties), Drapper does support immutable types as well. 


```
// assuming the Country type is defined as 
public class Country
{
    // 2 digit ISO code
    public string Code { get; set; }
    
    // the country name
    public string Name { get; set; }

    // currency type (complex)
    public Currency { get; set; }

    // official language 
    public string Language { get; set; }

    // provinces (complex collection)
    public IEnumerable<Provinces> Provinces { get; set; }
}

```

Using Drapper to query the data source for Country types is simple - 

```
// return all countries
return _commander.Query<Country>();

// return a single currency.
var countryCode = "ZA";
return _commander.Query<Country>(new { countryCode }).SingleOrDefault();

// return a list of countries based on a condition in your SQL, 
// e.g. select * from [CountryTable] where [Language] > @language;
var language = "English";
return _commander.Query<Country>(new { language });
```

**QueryAsync**

Drapper also provides async counterparts to the (synchronous) Query methods. 

_NOTE:_ When using a QueryAsync method, it's recommend to use the Type overload to explicitly let Drapper know how to look up the `CommandSetting`. 

```
// return all countries
return await _commander.QueryAsync<Country>(type:typeof(CurrencyRepository));

// return a single currency.
var countryCode = "ZA";
return await _commander.QueryAsync<Country>(new { countryCode }, type:typeof(CurrencyRepository)).SingleOrDefault();

// return a list of countries based on a condition in your SQL, 
// e.g. select * from [CountryTable] where [Language] > @language;
var language = "English";
return await _commander.QueryAsync<Country>(new { @language }, type:typeof(CountryRepository));
```