# Autofac easily integrates with WCF RIA services.

# Required References

Domain services integration is in the `Autofac.Extras.DomainServices.dll` assembly. It makes use of some of the Autofac web integration components.

Your project will need to add references to...
- Autofac.dll
- Autofac.Integration.Web.dll
- Autofac.Extras.!DomainServices.dll
- System.!ServiceModel.!DomainServices.Server.dll

# Create Your Services

Create your domain services as you normally would, but your constructors can take dependencies that will be resolved by Autofac. Here's a simple example:

    public class MyDomainService : DomainService
    {
      private readonly ISession _session;
      public MyDomainService(ISession session)
      {
        this._session = session;
      }
    
      // ...and your other service methods
      // that use the _session field...
    }

# Application Startup

At application startup you need to...
- Register your domain services with Autofac.
- Register your service dependencies with Autofac.
- Set Autofac to initialize your domain service instances.
- Set the domain service factory to use Autofac to create service instances.

The following is an example `Global.asax` that shows these steps:

    public class Global : HttpApplication, IContainerProviderAccessor
    {
      // The IContainerProviderAccessor and IContainerProvider
      // interfaces are part of the web integration and are used
      // for registering/resolving dependencies on a per-request
      // basis.
      private static IContainerProvider _containerProvider;
      public IContainerProvider ContainerProvider
      {
        get { return _containerProvider; }
      }
    
      protected void Application_Start(object sender, EventArgs e)
      {
        var builder = new ContainerBuilder();
    
        // Register your domain services.
        builder
          .RegisterAssemblyTypes(Assembly.GetExecutingAssembly())
          .AssignableTo<DomainService>();
    
        // Register dependencies required by services.
        // This "ISession" shows how it might look if we were
        // working with our sample domain service, above.
        builder.RegisterType<MySession>().As<ISession>();
    
        // Add the RIA Services module so the "Initialize"
        // method gets called on your resolved services.
        builder.RegisterModule<AutofacDomainServiceModule>(); 		
    		 
        // Build the container and set the container provider
        // as in standard web integration.
        var container = builder.Build();
        _containerProvider = new ContainerProvider(container);
    		 
        // Replace the DomainService.Factory with
        // AutofacDomainServiceFactory so things get resolved.
        var factory = new AutofacDomainServiceFactory(_containerProvider);
        DomainService.Factory = factory;
      }
    }