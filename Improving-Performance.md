# Tips for getting the best mileage out of Autofac

Before doing any performance optimization, always run a profiler like [SlimTune](http://code.google.com/p/slimtune/), [dotTrace](http://www.jetbrains.com/profiler/), or [ANTS](http://www.red-gate.com/products/dotnet-development/ants-performance-profiler/) to see where time is truly being spent. It might not be where you think.

# Register Once, Resolve Many

Don't register components during units of work; it is more expensive to register a component than resolve one. Use nested lifetime scopes to keep per-unit-of-work instances separate.

# Register Frequently-Used Components with Delegates

If you do need to squeeze extra performance out of Autofac, your best bet is to identify the most frequently-created components and register them using an expression rather than by type, e.g.:

    builder.RegisterType<A>();

Becomes:

    builder.Register(c => new A());

This can yield an improvement of up to 10x faster `Resolve()` calls, but only makes sense for components that appear in many object graphs. Get activation counts using [Whitebox](http://code.google.com/p/whitebox/) to determine which components are worth switching.