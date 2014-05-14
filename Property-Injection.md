# Property injection uses writeable properties rather than constructor parameters to perform injection.

# Introduction

If the component is a delegate, use an object initialiser.

```csharp
builder.Register(c => new A { B = c.Resolve<B>() });
```

To support circular dependencies, use an activated event handler:

```csharp
builder.Register(c => new A()).OnActivated(e => e.Instance.B = e.Context.Resolve<B>());
```

Via reflection, use the `PropertiesAutowired()` modifier to inject properties:

```csharp
builder.RegisterType<A>().PropertiesAutowired();
```

If you know the property name and value in advance, you can use `builder.WithProperty("propertyName", propertyValue)`.