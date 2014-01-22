# Integrating with ASP.NET SignalR.

# Project Setup

To add the Autofac ASP.NET SignalR integration to your project, at a minimum you need to:
- Add references to the Autofac assemblies
- Register your hubs/dependencies
- Set the `IDependencyResolver`

## Add References

The easiest way to add references to the required assemblies is to use !NuGet. The instructions for that are below. If you are unable to use !NuGet, instructions are also provided for manually adding the references

**For !NuGet, install the [Autofac.SignalR](https://nuget.org/packages/Autofac.SignalR) package.** The appropriate references will be added to your project.

**For manual references** [download](https://code.google.com/p/autofac/downloads/list) Autofac and add references to:
- `Autofac.dll`
- `Autofac.Integration.SignalR.dll`

## Quick Start

The code below shows how to register your hubs and its dependencies. You should configure the dependency resolver in the `PostApplicationStart` (using WebActivator) or in `Global.asax` when hosting in IIS, or before configuring and starting the `WebApplication` when self-hosting.

    // Create the container builder.
    var builder = new ContainerBuilder();
    
    // Register the SignalR hubs.
    builder.RegisterHubs(Assembly.GetExecutingAssembly());
    
    // Register other dependencies.
    builder.Register(c => new Logger()).As<ILogger>().InstancePerDependency();
    
    // Build the container.
    var container = builder.Build();
    
    // Create the depenedency resolver.
    var resolver = new AutofacDependencyResolver(container);
    
    // Configure SignalR with the dependency resolver.
    GlobalHost.DependencyResolver = resolver;

## Register Hubs

You can use a provided extension method to register all the hubs in an assembly all at once:

    var builder = new ContainerBuilder();
    builder.RegisterHubs(Assembly.GetExecutingAssembly());

If you would prefer to register your hubs manually make sure they are registered as `ExternallyOwned`. The reasons are explained in the Limitations section.

    var builder = new ContainerBuilder();
    builder.RegisterType<ChatHub>().ExternallyOwned();

## Limitations

There is currently no mechanism provided in SignalR to create a lifetime scope per hub invocation. This means that you will need to carefully manage the lifetime scope of your components. Hub registrations should be marked with `ExternallyOwned` to inform the container that the hubs will be disposed by SignalR and not the container. The following section describes a workaround for managing the lifetime scope of your hub dependencies.

## Managing Dependencies

To make managing your hub dependencies easier you can have the root lifetime scope injected into the constructor of your hub. Next, create a child lifetime scope that you can use for the duration of your hub invocation and resolve the required services. Finally, make sure you dispose the child lifetime when the hub is disposed by SignalR.

    public class MyHub : Hub
    {
        readonly ILifetimeScope _hubLifetimeScope;
        readonly ILogger _logger;
    
        public MyHub(ILifetimeScope lifetimeScope)
        {
            // Create a lifetime scope for the hub.
            _hubLifetimeScope = lifetimeScope.BeginLifetimeScope();
    
            // Resolve dependencies from the hub lifetime scope.
            _logger = _hubLifetimeScope.Resolve<ILogger>();
        }
    
        public void Send(string message)
        {
            // You can use your dependency field here!
            _logger.Write("Received message: " + message);
    
            Clients.All.addMessage(message);
        }
    
        protected override void Dispose(bool disposing)
        {
            // Dipose the hub lifetime scope when the hub is disposed.
            if (disposing && _hubLifetimeScope != null)
                _hubLifetimeScope.Dispose();
    
            base.Dispose(disposing);
        }
    }