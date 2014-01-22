# Help integrating Autofac and log4net

# Sample Module

While there is no specific assembly for log4net support, you can easily inject log4net.ILog values using a very small custom module.

Configure Autofac to inject ILog parameters based on the type of the component being activated.

    public class LoggingModule : Autofac.Module
    {
      private static void InjectLoggerProperties(object instance)
      {
        var instanceType = instance.GetType();
    
        // Get all the injectable properties to set.
        // If you wanted to ensure the properties were only UNSET properties,
        // here's where you'd do it.
        var properties = instanceType
          .GetProperties(BindingFlags.Public | BindingFlags.Instance)
          .Where(p => p.PropertyType == typeof(ILog) && p.CanWrite && p.GetIndexParameters().Length == 0);
    
        // Set the properties located.
        foreach (var propToSet in properties)
        {
          propToSet.SetValue(instance, LogManager.GetLogger(instanceType), null);
        }
      }
    
      private static void OnComponentPreparing(object sender, PreparingEventArgs e)
      {
        var t = e.Component.Activator.LimitType;
        e.Parameters = e.Parameters.Union(
          new[]
          {
            new ResolvedParameter((p, i) => p.ParameterType == typeof(ILog), (p, i) => LogManager.GetLogger(t)),
          });
      }
    
      protected override void AttachToComponentRegistration(IComponentRegistry componentRegistry, IComponentRegistration registration)
      {
        // Handle constructor parameters.
        registration.Preparing += OnComponentPreparing;
    
        // Handle properties.
        registration.Activated += (sender, e) => InjectLoggerProperties(e.Instance);
      }
    }

A previous version of this module was shown here that only supported constructor injection. It has been updated to show how property injection can also be supported.

# Performance Note

At the time of this writing, calling `LogManager.GetLogger(type)` has a slight performance hit as the internal log manager locks the collection of loggers to retrieve the appropriate logger. An enhancement to the module would be to add caching around logger instances so you can reuse them without the lock hit in the `LogManager` call.

### Special Thanks

**Original idea/contribution by Rich Tebb/Bailey Ling:**

*To that end, I hereby donate a revamped bit of code that instantiates
an appropriate log4net ILog instance. The original was for Autofac v1,
but this is a reworking for v2. I can't post on the original thread
(http://groups.google.com/group/autofac/msg/704f926779cbe8b3) where it
belongs, but credits to Bailey Ling for the original idea.*