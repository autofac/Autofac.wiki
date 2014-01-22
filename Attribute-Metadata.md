# Autofac extensions for registering dependency metadata via attributes.

[The Autofac.Extras.Attributed package](http://www.nuget.org/packages/Autofac.Extras.Attributed/) allows you to specify Autofac metadata using attributes rather than during registration time.

Before using the attributed metadata package, [[Metadata|you should be familiar with Autofac metadata and how it works]].

# Using Attributed Metadata

To get attributed metadata working in your solution, you need to perform the following steps:

1. Create your metadata attribute
1. Apply your metadata attribute to your component types
1. Apply metadata filters to your service consumers
1. Register components with the container and specify that they use attributed metadata / filters

# Create Your Metadata Attribute

A metadata attribute is a `System.Attribute` implementation that has the [System.ComponentModel.Composition.MetadataAttributeAttribute](http://msdn.microsoft.com/en-us/library/system.componentmodel.composition.metadataattributeattribute.aspx) applied.

Any publicly-readable properties on the attribute will become name/value attribute pairs - the name of the metadata will be the property name and the value will be the property value.

In the example below, the `AgeMetadataAttribute` will provide a name/value pair of metadata where the name will be `Age` (the property name) and the value will be whatever is specified in the attribute during construction.

    [MetadataAttribute]
    public class AgeMetadataAttribute : Attribute
    {
      public int Age { get; private set; }
    
      public AgeMetadataAttribute(int age)
      {
        Age = age;
      }
    }

# Apply Your Metadata Attribute

Once you have a metadata attribute, you can apply it to your component types to provide metadata.

    // Don't apply it to the interface (service type)
    public interface IArtwork
    {
      void Display();
    }
    
    // Apply it to the implementation (component type)
    [AgeMetadata(100)]
    public class CenturyArtwork : IArtwork
    {
      public void Display() { ... }
    }

# Use Metadata Filters on Consumers

Along with providing metadata via attributes, you can also set up automatic filters for consuming components. This will help wire up parameters for your constructors based on provided metadata.

You can filter based on [a service key](https://code.google.com/p/autofac/wiki/TypedNamedAndKeyedServices) or based on registration metadata.

## !WithKeyAttribute

The `WithKeyAttribute` allows you to select a specific keyed service to consume.

This example shows a class that requires a component with a particular key:

    public class ArtDisplay : IDisplay
    {
      public ArtDisplay([WithKey("Painting")] IArtwork art) { ... }
    }

That component will require you to register a keyed service with the specified name. You'll also need to register the component with the filter so the container knows to look for it.

    var builder = new ContainerBuilder();
    
    // Register the keyed service to consume
    builder.RegisterType<MyArtwork>().Keyed<IArtwork>("Painting");
    
    // Specify WithAttributeFilter for the consumer
    builder.RegisterType<ArtDisplay>().As<IDisplay>().WithAttributeFilter();
    ...
    var container = builder.Build();

## !WithMetadataAttribute

The `WithMetadataAttribute` allows you to filter for components based on specific metadata values.

This example shows a class that requires a component with a particular metadata value:

    public class ArtDisplay : IDisplay
    {
      public ArtDisplay([WithMetadata("Age", 100)] IArtwork art) { ... }
    }

That component will require you to register a service with the specified metadata name/value pair. You could use the attributed metadata class seen in earlier examples, or manually specify metadata during registration time. You'll also need to register the component with the filter so the container knows to look for it.

    var builder = new ContainerBuilder();
    
    // Register the service to consume with metadata.
    // Since we're using attributed metadata, we also
    // need to register the AttributedMetadataModule
    // so the metadata attributes get read.
    builder.RegisterModule<AttributedMetadataModule>();
    builder.RegisterType<CenturyArtwork>().As<IArtwork>();
    
    // Specify WithAttributeFilter for the consumer
    builder.RegisterType<ArtDisplay>().As<IDisplay>().WithAttributeFilter();
    ...
    var container = builder.Build();

# Ensure the Container Uses Your Attributes

The metadata attributes you create aren't just used by default. In order to tell the container that you're making use of metadata attributes, you need to register the `AttributedMetadataModule` into your container.

    var builder = new ContainerBuilder();
    
    // Register the service to consume with metadata.
    // Since we're using attributed metadata, we also
    // need to register the AttributedMetadataModule
    // so the metadata attributes get read.
    builder.RegisterModule<AttributedMetadataModule>();
    builder.RegisterType<CenturyArtwork>().As<IArtwork>();
    ...
    var container = builder.Build();

If you're using metadata filters (`WithKeyAttribute` or `WithMetadataAttribute` in your constructors), you need to register those components using the `WithAttributeFilter` extension. Note that if you're *only* using filters but not attributed metadata, you don't actually need the `AttributedMetadataModule`. Metadata filters stand on their own.

    var builder = new ContainerBuilder();
    
    // Specify WithAttributeFilter for the consumer
    builder.RegisterType<ArtDisplay>().As<IDisplay>().WithAttributeFilter();
    ...
    var container = builder.Build();