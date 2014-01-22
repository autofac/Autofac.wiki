# Autofac provides facilities for creating and consuming component metadata.

If you’re familiar with the Managed Extensibility Framework (MEF) you have probably seen examples using component metadata.

Metadata is information about a component, stored with that component, accessible without necessarily creating a component instance.

# Adding Metadata to a Component Registration

Values describing metadata are associated with the component at registration time. Each metadata item is a name/value pair:

    builder.Register(c => new ScreenAppender())
        .As<ILogAppender>()
        .WithMetadata("AppenderName", "screen");

The same thing can be represented in XML:

    <component
       type="MyApp.Components.Logging.ScreenAppender, MyApp"
       service="MyApp.Services.Logging.ILogAppender, MyApp" >
        <metadata>
            <item name="AppenderName" value="screen" type="System.String" />
        </metadata>
    </component>

# Consuming Metadata

Unlike a regular property, a metadata item is independent of the component itself.

This makes it useful when selecting one of many components based on runtime criteria; or, where the metadata isn’t intrinsic to the component implementation. Metadata could represent the time that an `ITask` should run, or the button caption for an ICommand.

Other components can consume metadata using the `Meta<T>` type.

    public class Log
    {
        readonly IEnumerable<Meta<ILogAppender>> _appenders;
    
        public Log(IEnumerable<Meta<ILogAppender>> appenders)
        {
            _appenders = appenders;
        }
    
        public void Write(string destination, string message)
        {
            var appender = _appenders.First(a => a.Metadata["AppenderName"].Equals( destination));
            appender.Value.Write(message);
        }
    }

To consume metadata without creating the target component, use `Meta<Lazy<T>>` or the .NET 4 `Lazy<T, TMetadata>` types as shown below.

# Strongly-Typed Metadata

To avoid the use of string-based keys for describing metadata, a metadata class can be defined with a public read/write property for every metadata item:

    public class AppenderMetadata
    {
        public string AppenderName { get; set; }
    }

At registration time, the class is used with the overloaded `WithMetadata` method to associate values:

    builder.Register(c => new ScreenAppender())
        .As<ILogAppender>()
        .WithMetadata<AppenderMetadata>(m =>
            m.For(am => am.AppenderName, "screen"));

Notice the use of the strongly-typed `AppenderName` property.

Registration and consumption of metadata are separate, so strongy-typed metadata can be consumed via the weakly-typed techniques and vice-versa.

You can also provide default values using the DefaultValue attribute:

    public class AppenderMetadata
    {
        [DefaultValue("screen")]
        public string AppenderName { get; set; }
    }

If you are able to reference `System.ComponentModel.Composition` you can use the `System.Lazy<T, TMetadata>` type for consuming values from the strongly-typed metadata class:

    public class Log
    {
        readonly IEnumerable<Lazy<ILogAppender, LogAppenderMetadata>> _appenders;
    
        public Log(IEnumerable<Lazy<ILogAppender, LogAppenderMetadata>> appenders)
        {
            _appenders = appenders;
        }
    
        public void Write(string destination, string message)
        {
            var appender = _appenders.First(a => a.Metadata.AppenderName == destination);
            appender.Value.Write(message);
        }
    }

Another neat trick is the ability to pass the metadata dictionary into the constructor of your metadata class:

    public class AppenderMetadata
    {
        public AppenderMetadata(IDictionary<string, object> metadata)
        {
            AppenderName = (string)metadata["AppenderName"];
        }
    
        public string AppenderName { get; set; }
    }

# Interface-Based Metadata

If you have access to `System.ComponentModel.Composition` and include a reference to the [Autofac.Mef](http://nuget.org/packages/Autofac.Mef) package you can use an interface for your metadata instead of a class.

The interface should be defined with a readable property for every metadata item:

    public interface IAppenderMetadata
    {
        string AppenderName { get; }
    }

You must also call the `RegisterMetadataRegistrationSources` method on the container builder before registering the metadata against the interface type.

    builder.RegisterMetadataRegistrationSources();

At registration time, the interface is used with the overloaded `WithMetadata` method to associate values:

    builder.Register(c => new ScreenAppender())
        .As<ILogAppender>()
        .WithMetadata<IAppenderMetadata>(m =>
            m.For(am => am.AppenderName, "screen"));

Resolving the value can be done in the same manner as for class based metadata.

# Attribute-Based Metadata

The `Autofac.Extras.Attributed` package enables metadata to be specified via attributes as well as allowing components to filter incoming dependencies using attributes.

See the AttributeMetadata page for a detailed description of this feature.