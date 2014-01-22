# An implementation of the Microsoft Common Service Locator interface backed by an Autofac container.

The Autofac.Extras.CommonServiceLocator package allows you to use Autofac in places where you require [Microsoft Common Service Locator](http://www.nuget.org/packages/CommonServiceLocator/) integration, like in [[Enterprise Library Configurator|Microsoft Enterprise Library.]]

# Usage

Build your Autofac container as normal, then simply set the current service locator to an `AutofacServiceLocator`.

    // Build your container as normal...
    var builder = new ContainerBuilder();
    // Perform registrations
    var container = builder.Build();
    
    // Set the service locator to an AutofacServiceLocator
    var csl = new AutofacServiceLocator(container);
    ServiceLocator.SetLocatorProvider(() => csl);