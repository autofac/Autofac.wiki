# Given an open generic type, Autofac can provide closed implementations.

Open generic types are registered with open generic services. Given a service type and an implementation type:

```csharp
public interface IRepository<T> { }

public class NHibernateRepository<T> : IRepository<T> { }
```

Use the `RegisterGeneric()` method to configure the container:

```csharp
builder.RegisterGeneric(typeof(NHibernateRepository<>))
   .As(typeof(IRepository<>));
```

When concrete service types are resolved, the implementation type will be closed appropriately:

```csharp
// Returns NHibernateRepository<User>
var userRepo = container.Resolve<IRepository<User>>();
```

### Constraints

Autofac respects generic type constraints. If a constraint on the implementation type makes it unable to provide a service the implementation type will be ignored.

### Parameter Mapping

Some complex parameter mapping is supported. Generic parameters may be reordered. Implementations may specialise service types (see [these test cases](https://github.com/autofac/Autofac/blob/4c5f4ca554137f184cb705035011c3a0261c1128/Core/Tests/Autofac.Tests/Features/OpenGenerics/GenericsForNullableScenarioTests.cs).)