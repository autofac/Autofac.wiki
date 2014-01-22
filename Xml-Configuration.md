# XML configuration is useful for components that depend on the deployment environment.

# Introduction

Most IoC containers provide a programmatic interface as well as XML configuration support, and Autofac is no exception.

Autofac encourages programmatic configuration through the `ContainerBuilder` class. Using the programmatic interface is central to the design of the container. XML is recommended when concrete classes cannot be chosen or configured at compile-time.

*Before diving too deeply into XML configuration, be sure to read [[Structuring With Modules]] - this explains how to handle more complex scenarios than the basic XML component registration will allow.*

# Syntax

Autofac can read standard .NET application config files. These are the ones called *!AppName*.config.

You need to declare a section handler somewhere near the top of your config file.

    <?xml version="1.0" encoding="utf-8" ?>
    <configuration>
    	<configSections>
    		<section name="autofac" type="Autofac.Configuration.SectionHandler, Autofac.Configuration"/>
    	</configSections>

Then, provide a section describing your components:

    	<autofac defaultAssembly="Autofac.Example.Calculator.Api">
    		<components>
    			<component
    				type="Autofac.Example.Calculator.Addition.Add, Autofac.Example.Calculator.Addition"
    				service="Autofac.Example.Calculator.Api.IOperation" />
    
    			<component
    				type="Autofac.Example.Calculator.Division.Divide, Autofac.Example.Calculator.Division"
    				service="Autofac.Example.Calculator.Api.IOperation" >
    				<parameters>
    					<parameter name="places" value="4" />
    				</parameters>
    			</component>

The `defaultAssembly` attribute is optional, allowing namespace-qualified rather than fully-qualified type names to be used. This can save some clutter and typing, especially if you use one configuration file per assembly (see Additional Config Files below.)

## Valid 'component' Attributes

The following can be used as attributes on the `component` element (defaults are the same as for the programmatic API):

<table>
  <tr><td>**Attribute Name**</td><td>**Description**</td><td>**Valid Values**</td></tr>
  <tr><td>`type`</td><td>The only required attribute. The concrete class of the component (assembly-qualified if in an assembly other than the default.)</td><td>Any .NET type name that can be created through reflection.</td></tr>
  <tr><td>`service`</td><td>A service exposed by the component. For more than one service, use the nested `services` element.</td><td>As for `type`.</td></tr>
  <tr><td>`instance-scope`</td><td>Instance scope - see [[Instance Scope]].</td><td>`per-dependency`, `single-instance` or `per-lifetime-scope`</td></tr>
  <tr><td>`instance-ownership`</td><td>Container's ownership over the instances - see the `InstanceOwnership` enumeration.</td><td>`lifetime-scope` or `external`</td></tr>
  <tr><td>`name`</td><td>A string name for the component.</td><td>Any non-empty string value.</td></tr>
  <tr><td>`inject-properties`</td><td>Enable property (setter) injection for the component.</td><td>`yes`, `no`.</td></tr>
</table>

## Valid 'component' Nested Elements

<table>
  <tr><td>**Element**</td><td>**Description**</td></tr>
  <tr><td>`services`</td><td>A list of `service` elements, whose element content contains the names of types exposed as services by the component (see the `service` attribute.)</td></tr>
  <tr><td>`parameters`</td><td>A list of explicit constructor parameters to set on the instances (see example above.)</td></tr>
  <tr><td>`properties`</td><td>A list of explicit property values to set (syntax as for `parameters`.)</td></tr>
  <tr><td>`metadata`</td><td>A list of `item` nodes with `name`, `value` and `type` attributes.</td></tr>
</table>

There are some features missing from the XML configuration syntax that are available through the programmatic API - for example registration of generics. Using modules is recommended in these cases.

# Modules

Configuring the container using components is very fine-grained and can get verbose quickly. Autofac has support for packaging components into [[Structuring With Modules|Modules]] in order to encapsulate implementation while providing flexible configuration. 

Modules are registered by type:

    <modules>
      <module type="MyModule" />

You can add nested `parameters` and `properties` to a module registration in the same manner as for components above.

# Additional Config Files

You can include additional config files using:

    <files>
      <file name="Controllers.config" section="controllers" />

# Configuring the Container

First, you must **reference Autofac.Configuration.dll in from your project**.

To configure the container use a `ConfigurationSettingsReader` initialised with the name you gave to your XML configuration section.

    var builder = new ContainerBuilder();
    builder.RegisterModule(new ConfigurationSettingsReader("mycomponents"));
    // Register other components and call Build() to create the container...

The container settings reader will override default components already registered; you can write your application so that it will run with sensible defaults and then override only those component registrations necessary for a particular deployment.

## Multiple Files or Sections

You can use multiple settings readers in the same container, to read different sections or even different config files if the filename is supplied to the `ConfigurationSettingsReader` constructor.