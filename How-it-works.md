Drapper is built around the idea of keeping SQL and .NET code separate from each other while still providing speed and flexibility. 

Many modern .NET applications will use repository classes of some sort. These repository classes generally expose methods for CRUD (**C**reate, **R**etrieve, **U**pdate, **D**elete) operations. Drapper uses the types and method names of these repository classes as lookup values to determine which queries to execute for these methods. 

Take for instance, the following example of a repository class which returns all Users in a database (comments deliberately ommitted).


```
namespace Drapper.Samples 
{
    public class UserRepository : IUserRepository
    {
        private readonly IDbCommander _commander;

        public UserRepository(IDbCommander commander)
        {
            _commander = commander;
        }

        public IEnumerable<User> RetrieveAll()
        {
            return _commander.Query<User>();
        }
    }
}
```

In this example the injected instance of the `IDbCommander` uses a single, one-liner to return an `IEnumerable<User>` collection to the caller. Behind the scenes, Drapper will use the type and method names to lookup a `CommandSetting` and execute the query within that entry against a data source. 

**How?**

When the `Query<T>` method is called, the `DbCommander` will inspect the stack to determine the calling type. In this case, the calling type is _Drapper.Samples.UserRepository_. Each Query<> overload also exposes an optional `[CallerMethodName]` attributed string argument with the default set to null, thereby passing the original method name ("RetrieveAll"). This is enough information for Drapper to determine that it should attempt to resolve a `CommandSetting` with the fully qualified name _Drapper.Samples.UserRepository.RetrieveAll_.

 
** What about overloads?**

What if I have two methods called `Retrieve`? Will I have to rename my method to find the `CommandSetting`? e.g.
```
Retrieve(int id);
Retrieve(int id, string category);
```

This is supported! You can specify exactly which `CommandSetting` you'd like to use for your overload(s) by explicitly setting the method name parameter on Query.

```
using Drapper;

namespace Drapper.Samples 
{
    public class UserRepository : IUserRepository
    {
        private readonly IDbCommander _commander;

        public UserRepository(IDbCommander commander)
        {
            _commander = commander;
        }

        public IEnumerable<User> Retrieve(int id)
        {
            return _commander.Query<User>(new { id });
        }
  
        public IEnumerable<User> Retrieve(int id, string category)
        {
            return _commander.Query<User>(new { id, category }, method: "RetrieveByIdAndCategory");
        }
    }
}
```

You could (of course) rename your method if you prefer but it's not a requirement. Drapper lets you write code the way that _you_ want. 
