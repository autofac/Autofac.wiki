# Given an open generic type, Autofac can provide closed implementations.

Open generic types are registered with open generic services. Given a service type and an implementation type:

    public interface IRepository<T> { }
    
    public class NHibernateRepository<T> : IRepository<T> { }

Use the `RegisterGeneric()` method to configure the container:

    builder.RegisterGeneric(typeof(NHibernateRepository<>))
       .As(typeof(IRepository<>));

When concrete service types are resolved, the implementation type will be closed appropriately:

    // Returns NHibernateRepository<User>
    var userRepo = container.Resolve<IRepository<User>>();

### Constraints

Autofac respects generic type constraints. If a constraint on the implementation type makes it unable to provide a service the implementation type will be ignored.

### Parameter Mapping

Some complex parameter mapping is supported. Generic parameters may be reordered. Implementations may specialise service types (see [these test cases](http://code.google.com/p/autofac/source/browse/src/Test/Autofac.Tests/Features/OpenGenerics/GenericsForNullableScenarioTests.cs?r=37d4aaa8a6a71ac34243e976a6d1d3b196595bb5).)