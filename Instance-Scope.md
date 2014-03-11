# Instance scope determines how an instance is shared between requests for the same service

When a request is made for a service, Autofac can return a single instance (single instance scope), a new instance (per dependency scope) or a single instance within some kind of context, e.g. a thread or an HTTP request (per lifetime scope.)

This applies to instances returned from an explicit `Resolve()` call, and instances created internally by the container to satisfy the dependencies of another component.

For a deeper discussion read [an Autofac Lifetime Primer](http://nblumhardt.com/2011/01/an-autofac-lifetime-primer/).

# Instance Per Dependency

Also called 'transient' or 'factory' in other containers. Using per-dependency scope, a unique instance will be returned from each request for a service.

**This is the default** if no other option is specified.

```csharp
// This...
builder.RegisterType<X>();

// ...is the same as this:
builder.RegisterType<X>().InstancePerDependency();
```

# Single Instance

This is also known as 'singleton.' Using single instance scope, one instance is returned from all requests in the parent and all nested containers.

```csharp
builder.RegisterType<X>().SingleInstance();
```

# Per Lifetime Scope

This scope applies to nested lifetimes. A component with per-lifetime scope will have at most a single instance per [[nested lifetime scope|Deterministic Disposal]].

This is useful for objects specific to a single unit of work that may need to nest additional logical units of work. Each nested lifetime scope will get a new instance of the registered dependency.

```csharp
builder.RegisterType<X>().InstancePerLifetimeScope();
```

# Per Matching Lifetime Scope

Similar to the 'Per Lifetime Scope' concept, but allows more precise control over instance sharing.

When you create a nested lifetime scope, you have the ability to "tag" or "name" the scope. A component with per-lifetime scope will have at most a single instance per [[nested lifetime scope|Deterministic Disposal]] that matches a given name. This allows you to create a sort of "scoped singleton" where other nested lifetime scopes can share an instance of a component without declaring a global shared instance.

This is useful for objects specific to a single unit of work, e.g. an HTTP request, as a nested lifetime can be created per unit of work. If a nested lifetime is created per HTTP request, then any component with per-lifetime scope will have an instance per HTTP request.

The [[ASP.NET web forms|Asp Net Integration]], [[ASP.NET MVC|Mvc Integration3]], and [[WCF|Wcf Integration]] integrations use this mechanism to support per-request scope semantics.

In most applications, only one level of container nesting will be sufficient for representing the scope of units of work. If more levels of nesting are required (e.g. something like global->request->transaction) components can be configured to be shared at a particular level in the hierarchy using tags.

```csharp
builder.RegisterType<X>().InstancePerMatchingLifetimeScope(MyContextHierarchy.UserSession);
```

The supplied tag value is associated with a lifetime scope:

```csharp
var userSessionLifetime = container.BeginLifetimeScope();
userSessionLifetime.Tag = MyContextHierarchy.UserSession;
```

# Per Owned

The `Owned<T>` type creates new nested lifetime scopes. It is possible to scope dependencies to the owned instance using the InstancePerOwned lifetime scope.

```csharp
builder.RegisterType<MessageHandler>();
builder.RegisterType<ServiceForHandler>().InstancePerOwned<MessageHandler>();
```

In the example about the `ServiceForHandler` service will be scoped to the lifetime of the owned `MessageHandler` instance.