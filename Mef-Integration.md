# Autofac can host MEF extensions via this integration.

# Introduction

The MEF integration allows you to expose extensibility points in your Autofac applications using the [Managed Extensibility Framework](http://msdn.microsoft.com/en-us/library/dd460648(VS.100).aspx).

# Referenced Assemblies

To use MEF in an Autofac application, you must reference both `System.ComponentModel.Composition.dll` and `Autofac.Integration.Mef.dll`.

# Consuming MEF Extensions in Autofac

The Autofac/MEF integration allows MEF catalogs to be registered with the `ContainerBuilder`.

First, the `Autofac.Integration.Mef` namespace must be included:

```csharp
using Autofac.Integration.Mef; 
```

Catalogs containing extensions are registered with the `RegisterCatalog()` method:

```csharp
var builder = new ContainerBuilder();
var catalog = new DirectoryCatalog("C\MyExtensions");
builder.RegisterComposablePartCatalog(catalog);
```

All MEF catalog types are supported:

- `TypeCatalog`
- `AssemblyCatalog`
- `DirectoryCatalog`

Once MEF catalogs are registered, exports within them can be resolved through the Autofac container or by injection into other components:

```csharp
[Export(typeof(IFoo))]
public class Foo : IFoo { }

// ...

var fooCatalog = new TypeCatalog(typeof(Foo));
builder.RegisterComposablePartCatalog(fooCatalog);
var container = builder.Build();
var foo = container.Resolve<IFoo>();
```

# Providing Autofac Components to MEF Extensions

Autofac components aren't automatically available for MEF extensions to import.

To provide an Autofac component to MEF, the `Exported()` method must be used:

```csharp
builder.RegisterType<Foo>()
       .Exported(x => x.As<IFoo>().WithMetadata("Bar", 42));
```