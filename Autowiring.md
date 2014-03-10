# Autowiring increases the flexibility of an application

Autowiring is the process of creating components by selecting a constructor according to the services available in the container.

This is done via reflection, so that in effect the container adapts its component creation behaviour to the configured environment.

# Choosing Constructors

Autofac automatically chooses the constructor with the **most parameters that are able to be obtained from the container**.

To select a different constructor, specify it when the component is registered:

```csharp
builder.RegisterType(typeof(MyFoo)).UsingConstructor(typeof(int));
```

This example will use the `MyFoo(int)` constructor regardless of the other constructors that are available.

# Additional Constructor Arguments

There are two ways that additional constructor arguments can be provided - at registration time and at resolve time. Both will be used when autowiring instances.

## At Registration

Use the `WithParameters()` method to associate parameters with a component that will be used every time the component is created:

```csharp
builder.RegisterType<MyFoo>()
  .WithParameters(
    new NamedParameter("message", "Hello!"),
    new NamedParameter("meaning", 42));
```

## At Resolve

You can pass `Parameter` instances to all of the `Resolve()` overloads.

## Precedence

Parameters provided at `Resolve()` time will override any other parameter with the same name.

Parameters provided at registration will override any possible service matches that exist in the container.

# Making Autowiring Work for You

By far the greatest use for Autowiring is cutting down on repetitive configuration. Wherever there are many similar components to register, Autowiring can be used with [[Scanning|scanning]]:

```csharp
var builder = new ContainerBuilder();
builder.RegisterAssemblyTypes(Assembly.Load("Commands"))
    .As<ICommand>();
```

This doesn't preclude you from subsequently overriding one of these registrations to meet special requirements or improve performance:

```csharp
builder.Register(c => new HelpCommand(Settings.HelpFile));
```