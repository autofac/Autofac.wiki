# An automatic configuration parser/reader for Microsoft Enterprise Library 5 that reads registrations into an Autofac container.

[The Autofac.Extras.EnterpriseLibraryConfigurator package](http://www.nuget.org/packages/Autofac.Extras.EnterpriseLibraryConfigurator/) provides a way to use Autofac as the backing store for dependency injection in [Microsoft Enterprise Library 5](http://entlib.codeplex.com/releases/view/43135) instead of using Unity. It does this in conjunction with the Autofac CommonServiceLocator implementation.

*In Enterprise Library 6, Microsoft removed the tightly-coupled dependency resolution mechanisms from the application blocks so there's *no more need for this configurator past Enterprise Library 5.**

# Using the Enterprise Library Configurator

The simplest way to use the configurator is to set up your Enterprise Library configuration in your `app.config` or `web.config` and use the `RegisterEnterpriseLibrary` extension. This extension parses the configuration and performs the necessary registrations. You then need to set the `EnterpriseLibraryContainer.Current` to use an Autofac CommonServiceLocator.

    var builder = new ContainerBuilder();
    builder.RegisterEnterpriseLibrary();
    var container = builder.Build();
    var csl = new AutofacServiceLocator(container);
    EnterpriseLibraryContainer.Current = csl;

# Specifying a Registration Source

The `RegisterEnterpriseLibrary` extension does allow you to specify your own `IConfigurationSource` so if your configuration is not in `app.config` or `web.config` you can still use Autofac.

    var config = GetYourConfigurationSource();
    var builder = new ContainerBuilder();
    builder.RegisterEnterpriseLibrary(config);
    var container = builder.Build();
    var csl = new AutofacServiceLocator(container);
    EnterpriseLibraryContainer.Current = csl;