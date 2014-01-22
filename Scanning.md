# Autofac can use conventions to find and register components in assemblies.

# Component Discovery (Assembly Scanning)

Otherwise known as convention-driven registration or *scanning*, Autofac can register a set of types from an assembly according to user-specified rules:

    var dataAccess = Assembly.GetExecutingAssembly();
    
    builder.RegisterAssemblyTypes(dataAccess)
        .Where(t => t.Name.EndsWith("Repository"))
        .AsImplementedInterfaces();

Each `RegisterAssemblyTypes()` call will apply one set of rules only - multiple invocations of `RegisterAssemblyTypes()` are necessary if there are multiple different sets of components to register.

## Selecting Types

`RegisterAssemblyTypes()` accepts an array of assemblies. By default, all public, concrete classes in the assembly will be registered.

To filter the types that are registered, use `Where()`, as in:

        Where(t => t.Name.EndsWith("Repository"))

To exclude types from scanning, use `Except()`:

        Except<MyUnwantedType>()

Or, customise the registration for the excluded type with:

        Except<MyCustomisedType>(ct =>
            ct.As<ISpecial>().SingleInstance())

Multiple filters can be used, in which case they will be applied with logical AND.

## Specifying Services for Selected Types

The registration syntax for `RegisterAssemblyTypes()` is a superset of the registration syntax for single types, so methods like `As()` all work with assemblies as well, e.g.:

        As<IRepository>()

Additional overloads to `As()` and `Named()` accept lambda expressions that determine, for a type, which services it will provide:

        As(t => t.GetInterfaces()[0])

As with normal component registrations, multiple calls to `As()` are added together.

## Convenience Methods

A number of convenience methods make it easier to build up common conventions.

- `AsImplementedInterfaces()` - register the type as providing all of its public interfaces as services (excluding `IDisposable`).
- `AsClosedTypesOf(open)` - register types that are assignable to a closed instance of the open generic type.
- `AsSelf()` - the default: register types as themselves - useful when also overriding the default with another service specification.

## IIS Hosted Web Applications

When hosting applications in IIS all assemblies are loaded into the `AppDomain` when the application first starts, but when the `AppDomain` is recycled by IIS the assemblies are then only loaded on demand.

To avoid this issue use the `GetReferencedAssemblies` method on `System.Web.Compilation.BuildManager` to get a list of the referenced assemblies instead.

    var assemblies = BuildManager.GetReferencedAssemblies().Cast<Assembly>();

That will force the referenced assemblies to be loaded into the `AppDomain` immediately making them available for module scanning.

# Module Scanning

Module scanning is performed with the `RegisterAssemblyModules` registration method that does exactly what its name suggests. It scans through the provided assemblies for modules, creates instances of the modules, and then registers them with the current builder.

The two simple module classes below live in the same assembly and each register a single component: `AComponent` and `BComponent`.

    public class AModule : Module
    {
        protected override void Load(ContainerBuilder builder)
        {
            builder.Register(c => new AComponent()).As<AComponent>();
        }
    }
     
    public class BModule : Module
    {
        protected override void Load(ContainerBuilder builder)
        {
            builder.Register(c => new BComponent()).As<BComponent>();
        }
    }

The overload of `RegisterAssemblyModules` that does not accept a type parameter will register all classes implementing `IModule` found in the provided list of assemblies. In the example below both `AComponent` and `BComponent` are registered because `AModule` and `BModule` are both `IModule` implementations.

    var assembly = typeof(AComponent).Assembly;
    var builder = new ContainerBuilder();
    builder.RegisterAssemblyModules(assembly);

The overload with the generic type parameter allows you to specify a base type that the modules must derive from. In this example only `AComponent` is registered because the scanning is restricted to modules of type `AModule`.

    var assembly = typeof(AComponent).Assembly;
    var builder = new ContainerBuilder();
    builder.RegisterAssemblyModules<AModule>(assembly);

The final overload also allows the base type that the modules must derive from to be specified but uses a `Type` parameter instead.

    var assembly = typeof(AComponent).Assembly;
    var builder = new ContainerBuilder();
    builder.RegisterAssemblyModules(typeof(AModule), assembly);