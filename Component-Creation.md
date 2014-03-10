# The container provides several built in options to create components

Components can be created using lambda expressions, by reflection, or by providing a ready-made instance. `ContainerBuilder` provides the `Register()` family of methods to set this up.

Components are wired to services using the `As()` methods on `ContainerBuilder`:

```csharp
var builder = new ContainerBuilder();

builder.RegisterType<ConsoleLogger>().As<ILogger>();

builder.RegisterType<NHPersonRepository>()
    .As<IFindPerson, IRepository<Person>>();
```    

Using `As()` in a component registration overrides the default service for that component, so:

```csharp
container.Resolve<ILogger>();
```

will succeed in the above scenario, but:

```csharp
container.Resolve<ConsoleLogger>();
```

will not.

# Reflection

Autofac is capable of inspecting a type, choosing an appropriate constructor, and creating an instance through reflection. The `RegisterType<T>()` and `RegisterType(Type)` methods set a component up this way:

```csharp
builder.RegisterType<A>();  // Create A using reflection
builder.RegisterType(typeof(B)); // Non-generic version
```

The process of choosing a constructor and instantiating dependencies is discussed further in [[Autowiring]].

**Default Service**

The default service for reflection-created components is the implementation type (`A` above will provide the service `A`.)

# Expressions

Reflection is a pretty good default choice for component creation. Things get messy though when component creation logic goes beyond a simple constructor call.

Autofac can accept a delegate or lambda expression to be used as a component creator:

```csharp
builder.Register(c => new A(c.Resolve<B>()));
```

The parameter `c` provided to the expression is the container in which the component is being created. It is important to use this rather than a closure to access the container so that [[deterministic disposal]] and nested containers can be supported correctly.

Additional dependencies can be satisfied using this parameter - in the example, `A` requires a constructor parameter of type `B`.

Below are examples of some requirements met poorly by reflective component creation.

## Complex Parameters

Constructor parameters can't always be declared with simple constant values. Rather than puzzling over how to construct a value of a certain type using an XML configuration syntax, use C#:

```csharp
builder.Register(c => new UserSession(DateTime.Now.AddMinutes(25)));
```

(Of course, session expiry is probably something you'd want to specify in a configuration file - but you get the gist ;))

## Property Injection

The preferred approach is to use property initialisers for this. The `IComponentContext.ResolveOptional()` method can be handy:

```csharp
builder.Register(c => new A(){ MyB = c.ResolveOptional<B>() });
```

Alternatively, the `PropertiesAutowired()` configuration method will cause property injection:

```csharp
builder.RegisterType<X>().PropertiesAutowired();
```

Property injection is not, however, recommended in the majority of cases. Alternatives like the *Null Object* pattern, overloaded constructors or constructor parameter default values make it possible to create cleaner, "immutable" components with optional dependencies using constructor injection.

## Selection of an Implementer based on a Parameter Value

One of the great benefits of isolating component creation is that the concrete type can be varied. This is often done at runtime, not just configuration time:

```csharp
builder.Register<CreditCard>((c, p) => {
    var accountId = p.Named<string>("accountId");
    if (accountId.StartsWith("9"))
      return new GoldCard(accountId);
    else
      return new StandardCard(accountId);
  });
```

In this example, `CreditCard` is implemented by two classes, `GoldCard` and `StandardCard` - which class is instantiated depends on the account id provided at runtime.

Parameters are provided to the creation function through an optional second parameter named `p` in this example.

Using this registration would look like:

```csharp
var card = container.Resolve<CreditCard>(new NamedParameter("accountId", "12345"));
```

A cleaner, type-safe syntax can be achieved if a delegate to create `CreditCard`s is declared and [[a delegate factory|Delegate Factories]] is used.

**Default Service**

The default service provided by an expression-created component is the inferred return type of the expression.

# Provided Instances

When integrating Autofac into an existing application there will sometimes be cases where a singleton instance already exists and needs to be used by components in the container. Rather than tying those components directly to the singleton, it can be registered with the container as an instance:

```csharp
builder.RegisterInstance(MySingleton.Instance).ExternallyOwned();
```

This ensures that the static singleton can eventually be eliminated and replaced with a container-managed one.

**Default Service**

The default service exposed by an instance is the concrete type of the instance.

# Open Generic Types

Autofac supports open generic types. Use the `RegisterGeneric()` builder method:

```csharp
builder.RegisterGeneric(typeof(NHibernateRepository<>))
  .As(typeof(IRepository<>))
  .InstancePerLifetimeScope();
```

When a matching service type is requested from the container, Autofac will map this to an equivalent closed version of the implementation type:

```csharp
// Autofac will return an NHibernateRepository<Task>
var tasks = container.Resolve<IRepository<Task>>();
```

Registration of a specialised service type (e.g. `IRepository<Person>`) will override the open generic version.

# Default Registrations

If more than one component exposes the same service, Autofac will use the last registered component as the default provider of that service.

To override this behaviour, use the `PreserveExistingDefaults()` modifier:

```csharp
builder.Register<X1>().As<IX>();
builder.Register<X2>().As<IX>().PreserveExistingDefaults();
```

In this scenario, `X1` will be the default for `IX` (without the `PreserveExistingDefaults()` modifier, `X2` would be the default because it is registered last.)