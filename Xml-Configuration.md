# Introduction

Most IoC containers provide a programmatic interface as well as XML configuration support, and Autofac is no exception.

Autofac encourages programmatic configuration through the `ContainerBuilder` class. Using the programmatic interface is central to the design of the container. XML is recommended when concrete classes cannot be chosen or configured at compile-time.

*Before diving too deeply into XML configuration, be sure to read [[Structuring With Modules]] - this explains how to handle more complex scenarios than the basic XML component registration will allow.*

# Reference the Autofac.Configuration NuGet Package
To use the XML configuration facility, your application should reference the `Autofac.Configuration` NuGet package.

# Registering the XML
Autofac can read standard .NET application config files like `app.config` or `web.config`. Alternatively, you can use your own XML file not connected to your application configuration and manually push it through the configuration system.

## Using Application Configuration
If you want to put Autofac in your application configuration file, you need to declare a section handler somewhere near the top of your config file.

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
      <configSections>
        <section name="autofac" type="Autofac.Configuration.SectionHandler, Autofac.Configuration"/>
      </configSections>

Then your application configuration file should contain the named section (e.g., `autofac`) with the Autofac configuration XML.

In your application, you need to register the `Autofac.Configuration.ConfigurationSettingsReader` and tell it the name of your configuration section.

    var builder = new ContainerBuilder();
    builder.RegisterModule(new ConfigurationSettingsReader("autofac"));
    // Register other components and call Build() to create the container...

## Using Your Own XML File
If you don't want your Autofac config tied to your application configuration file, you can create a separate, standalone XML file with the Autofac XML configuration. The root node will be the same thing that you'd normally see in the application config, like...

    <?xml version="1.0" encoding="utf-8" ?>
    <autofac>
      <components>
        <!-- ... -->
      <components>
      <modules>
        <!-- ... -->
      </modules>
    </autofac>

In your application, you need to register the `Autofac.Configuration.XmlFileReader` and tell it the location of your file.

    var builder = new ContainerBuilder();
    builder.RegisterModule(new XmlFileReader("autofac.config"));
    // Register other components and call Build() to create the container...

# Syntax
Your Autofac XML configuration should describe components, modules, and referenced files:

    <autofac defaultAssembly="Autofac.Example.Calculator.Api">
      <components>
        <component
          type="Autofac.Example.Calculator.Addition.Add, Autofac.Example.Calculator.Addition"
          service="Autofac.Example.Calculator.Api.IOperation" />
        <component
          type="Autofac.Example.Calculator.Division.Divide, Autofac.Example.Calculator.Division"
          service="Autofac.Example.Calculator.Api.IOperation"
          inject-properties="yes">
          <parameters>
            <parameter name="places" value="4" />
          </parameters>
          <properties>
            <property name="EnableExceptions" value="true" />
          </properties>
        </component>
      </components>
      <modules>
        <module type="CalculationModule" />
      </modules>
      <files>
        <file name="Controllers.config" section="controllers" />
        <file name="Services.config" />
      </files>
    </autofac>
        

The `defaultAssembly` attribute is optional, allowing namespace-qualified rather than fully-qualified type names to be used. This can save some clutter and typing, especially if you use one configuration file per assembly (see "Additional Config Files," below).

## Registering Components
You can register individual components by adding `component` elements to the `components` section.

### `component` Attributes

The following can be used as attributes on the `component` element (defaults are the same as for the programmatic API):

|**Attribute Name**|**Description**|**Valid Values**|
|------------------|---------------|----------------|
|`type`|The only required attribute. The concrete class of the component (assembly-qualified if in an assembly other than the default.)|Any .NET type name that can be created through reflection.|
|`service`|A service exposed by the component. For more than one service, use the nested `services` element.|As for `type`.|
|`instance-scope`|Instance scope - see [[Instance Scope]].|`per-dependency`, `single-instance` or `per-lifetime-scope`|
|`instance-ownership`|Container's ownership over the instances - see the `InstanceOwnership` enumeration.|`lifetime-scope` or `external`|
|`name`|A string name for the component.|Any non-empty string value.|
|`inject-properties`|Enable property (setter) injection for the component.|`yes`, `no`.|

### `component` Nested Elements

|**Element**|**Description**|
|-----------|---------------|
|`services`|A list of `service` elements, whose element content contains the names of types exposed as services by the component (see the `service` attribute.)|
|`parameters`|A list of explicit constructor parameters to set on the instances (see example above.)|
|`properties`|A list of explicit property values to set (syntax as for `parameters`.)|
|`metadata`|A list of `item` nodes with `name`, `value` and `type` attributes.|

There are some features missing from the XML configuration syntax that are available through the programmatic API - for example registration of generics. Using modules is recommended in these cases.

## Registering Modules
Configuring the container using components is very fine-grained and can get verbose quickly. Autofac has support for packaging components into [[Structuring With Modules|modules]] in order to encapsulate implementation while providing flexible configuration. 

### `module` Attributes

|**Attribute Name**|**Description**|**Valid Values**|
|------------------|---------------|----------------|
|`type`|Required. The concrete class of the module to register.|Any .NET implementation of `Autofac.IModule` that can be created through reflection.|

### `module` Nested Elements

|**Element**|**Description**|
|-----------|---------------|
|`parameters`|A list of explicit constructor parameters to set on the modules see example above).|
|`properties`|A list of explicit property values to set (syntax as for `parameters`).|

## Referencing Additional Config Files
You can include additional config files by specifying `file` elements.

### `file` Attributes

|**Attribute Name**|**Description**|**Valid Values**|
|------------------|---------------|----------------|
|`name`|Required. The name of the XML configuration file that will be referenced.|A string with the filename. You may have to set this to an absolute path if Autofac can't find it.|
|`section`|An optional configuration section name, if the XML configuration file is in the same structure as application configuration files.|A string with the name of the section. Omit this attribute if the external config file is not in the same section format as application config files.|
