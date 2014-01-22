# Method injection sets dependencies by calling a method.

You can inject dependencies into your services by calling methods in one of two ways:

# Use a Registration Lambda

Instead of just registering the type, use a delegate activator (lambda) to register your object and then just call the method in the activator:

    builder.Register(c => {
      var result = new MyObjectType();
      var dep = c.Resolve<TheDependency>();
      result.SetTheDependency(dep);
      return result;
    });

# Use an Activating Handler

If you can't use the registration lambda, you can add a handler for the Activating event. You can read more about this event in LifetimeEvents.

    builder
      .Register<MyObjectType>()
      .OnActivating(e => {
        var dep = e.Context.Resolve<TheDependency>();
        e.Instance.SetTheDependency(dep);
      });