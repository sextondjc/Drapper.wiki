It's a common practice in a number of systems to use an auto-incrementing to identify a record. While I have reservations about this, it's a reality that can't be ignored (I believe identities should be more descriptive of the model, but that's another discussion).


I've been getting some feedback from a couple of folks who've started to use Drapper and this question has come up more than once "The `Execute` method returns _bool_ - how do I get the identity?"


The short answer is "_Execute_ won't return it for you". And the reason is really simple. In fact, it's in the wording of the question "How do I _get_/_return_ the identity?" 


**SCOPE_IDENTITY is a two part process** 

Although we've come to associate scope_identity with persisting a new object, the reality is that when we use scope_identity (or similar) we are both persisting the object _and_ returning it's identifier. So in this scenario, we're not only expecting a state changing operation but a data retrieval operation as well. 

Drapper supports this inherently. As you supply the SQL to be executed, neither the `Execute` nor  the `Query` commands actually _care_ about the content of the query - they simply try to execute it against the provider you specify. In other words `_commander.Query<int>()` will execute a state changing operation which returns a scope_identity for you (provided, of course, that you actually return a scope_identity). You can easily try this out with a simple stored procedure. 

**What about transactions?**

The `Query` overloads don't inherently offer a transaction object but the `Execute` overloads do. This is by design. There is, however, an `Execute` overload that accepts an anonymous function argument which will open a transaction for you and allow you to wrap your query method within that transaction. Best part of that? The method returns type T, so no matter what type you want to return as the identifier, you can. 

```C#
_commander.Execute(() => 
    {
        return _commander.Query<int>();
    });
```

Control is everything. Drapper gives you control. 