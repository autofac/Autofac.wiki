# Integrating with ASP.NET Web API.

# Project Setup

To add Autofac ASP.NET Web API integration to your project, at a minimum you need to:
- Add references to the Autofac assemblies
- Register your controllers/dependencies
- Set the `IDependencyResolver`

## Add References

The easiest way to add references to the required assemblies is to use NuGet. The instructions for that are below. If you are unable to use NuGet, instructions are also provided for manually adding the references

**For NuGet, install the [Autofac.WebApi](https://nuget.org/packages/Autofac.WebApi) package.** The appropriate references will be added to your project.

**For manual references** download Autofac and add references to:
- `Autofac.dll`
- `Autofac.Integration.WebApi.dll`

## Quick Start

The code below is all that is required to get the Web API integration up and running. When hosting in IIS this code is added to the `Application_Start` method on the `HttpApplication`. In a self-hosting scenario this code should be executed before opening the `HttpSelfHostServer`. Each step will be further described in the subsequent sections.

```csharp
// Create the container builder.
var builder = new ContainerBuilder();

// Register the Web API controllers.
builder.RegisterApiControllers(Assembly.GetExecutingAssembly());

// Register other dependencies.
builder.Register(c => new Logger()).As<ILogger>().InstancePerRequest();

// Build the container.
var container = builder.Build();

// Create the depenedency resolver.
var resolver = new AutofacWebApiDependencyResolver(container);

// Configure Web API with the dependency resolver.
GlobalConfiguration.Configuration.DependencyResolver = resolver;
```

## Register Controllers

Inside the Application_Start method in the `Global.asax.cs` register your controllers and their dependencies.

You can do this manually...

```csharp
var builder = new ContainerBuilder();
builder.RegisterType<ValuesController>().InstancePerApiRequest();
```

...or you can use a provided extension method to register all the controllers in an assembly all at once:

```csharp
var builder = new ContainerBuilder();
builder.RegisterApiControllers(Assembly.GetExecutingAssembly());
```

## Set the Dependency Resolver

After building your container pass it into a new instance of the `AutofacWebApiDependencyResolver` class. Finally, use the static `GlobalConfiguration.Configuration.DependencyResolver` property to let ASP.NET Web API know that it should locate services using the `AutofacWebApiDependencyResolver`. This is Autofac's implementation of the new `IDependencyResolver` interface.

```csharp
IContainer container = builder.Build();
var resolver = new AutofacWebApiDependencyResolver(container);
GlobalConfiguration.Configuration.DependencyResolver = resolver;
```

# Filters without attributes

Because attributes are created via the reflection API you don’t get to call the constructor yourself. That leaves you with no other option except for property injection when working with attributes. The Autofac integration with Web API provides a mechanism that allows you to create classes that implement the filter interfaces (`IAutofacActionFilter`, `IAutofacAuthorizationFilter` and `IAutofacExceptionFilter`) and wire them up to the desired controller or action method using the registration syntax on the container builder.

## Register the Filter Provider

You need to register the Autofac filter provider implementation because it is does the work of wiring up the filter based on the registration. This is done by calling the `RegisterWebApiFilterProvider` method on the container builder and providing a `HttpConfiguration` instance.

When hosting in IIS this will be `GlobalConfiguration.Configuration`.

```csharp
var builder = new ContainerBuilder();
builder.RegisterWebApiFilterProvider(GlobalConfiguration.Configuration);
```

For self-hosting you would pass in your `HttpSelfHostConfiguration` instance instead.

```csharp
var builder = new ContainerBuilder();
var configuration = new HttpSelfHostConfiguration("http://localhost:8080");
builder.RegisterWebApiFilterProvider(configuration);
```

## Implement the Filter interface

Instead of deriving from one of the existing Web API filter attributes your class implements the appropriate filter interface defined in the integration. The filter below is an action filter and  implements `IAutofacActionFilter` instead of `IActionFilter` from `System.Web.Http.Filters`. *The reason for the separate interface is explained in detail in a later section*.

```csharp
public class LoggingActionFilter : IAutofacActionFilter
{
    readonly ILogger _logger;
 
    public LoggingActionFilter(ILogger logger)
    {
        _logger = logger;
    }
 
    public void OnActionExecuting(HttpActionContext actionContext)
    {
        _logger.Write(actionContext.ActionDescriptor.ActionName);
    }
 
    public void OnActionExecuted(HttpActionExecutedContext actionExecutedContext)
    {
        _logger.Write(actionExecutedContext.ActionContext.ActionDescriptor.ActionName);
    }
}
```

## Register the Filter

For the filter to execute you need to register it with the container and inform it what controller, and optionally action, should be targeted. This is done using the `AsActionFilterFor`, `AsAuthorizationFilterFor` and `AsExceptionFilterFor` methods on the container builder.

These methods require a generic type parameter for the type of the controller, and an optional lambda expression that indicates a specific method on the controller the filter should be applied to. If you don’t provide the lambda expression the filter will be applied to all action methods on the controller in the same way that placing an attribute based filter at the controller level would.

In the example below the filter is being applied to the `Get` action method on the `ValuesController`.

```csharp
var builder = new ContainerBuilder();
 
builder.Register(c => new LoggingActionFilter(c.Resolve<ILogger>()))
    .AsWebApiActionFilterFor<ValuesController>(c => c.Get(default(int)))
    .InstancePerApiRequest();
```

When applying the filter to an action method that requires a parameter use the `default` keyword with the data type of the parameter as a placeholder in your lambda expression. For example, the `Get` action method in the example above required an `int` parameter and used `default(int)` as a strongly-typed placeholder in the lambda expression.

It is also possible to provide a base controller type in the generic type parameter to have the filter applied to all derived controllers. In addition, you can also make your lambda expression for the action method target a method on a base controller type and have it applied to that method on all derived controllers.

## Why not use the Web API filter interfaces?

If you are wondering why special interfaces were introduced this should become more apparent if you take a look at the signature of the `IActionFilter` interface in Web API.

```csharp
public interface IActionFilter : IFilter
{
    Task<HttpResponseMessage> ExecuteActionFilterAsync(HttpActionContext actionContext, CancellationToken cancellationToken, Func<Task<HttpResponseMessage>> continuation);
}
```

Now compare that to the Autofac interface that you need to implement instead.

```csharp
public interface IAutofacActionFilter
{
    void OnActionExecuting(HttpActionContext actionContext);
 
    void OnActionExecuted(HttpActionExecutedContext actionExecutedContext);
}
```

The problem is that the `OnActionExecuting` and `OnActionExecuted` methods are actually defined on the the `ActionFilterAttribute` and not on the `IActionFilter` interface. Extensive use of the `System.Threading.Tasks` namespace in Web API means that chaining the return task along with the appropriate error handling in the attribute actually requires a significant amount of code (the `ActionFilterAttribute` contains nearly 100 lines of code for that). This is definitely not something that you want to be handling yourself Autofac introduces the new interfaces to allow you to concentrate on implementing the code for your filter and not all that plumbing. Internally it creates custom instances of the actual Web API attributes that resolve the filter implementations from the container and execute them at the appropriate time.

Another reason for creating the internal attribute wrappers is to support the `InstancePerApiRequest` lifetime scope for filters. Unlike the filter provider in MVC the one in Web API does not allow you to specify that the filter instances should not be cached. This means that all filter attributes in Web API are effectively singleton instances that exist for the entire lifetime of the application.

# Per-controller Type Services in Web API

Web API has an interesting feature that allows you to configure the set of Web API specific services (those such as `IActionValueBinder`) that should be used per-controller type by adding an attribute that implements the `IControllerConfiguration` interface to your controller. Through the `Services` property on the `HttpControllerSettings` parameter passed to the `Initialize` method of that interface you can override the global set of services. This attribute based approach seems to encourage you to directly instantiate service instances and then override the ones registered globally. Autofac allows these per-controller type services to be configured through the container instead of being buried away in an attribute without DI support.

## AutofacControllerConfiguration Attribute

There is no escaping adding an attribute to the controller that the configuration should be applied to because that is the extension point defined by Web API. The Autofac integration includes an `AutofacControllerConfigurationAttribute` that you can apply to your Web API controllers to indicate that they require per-controller type configuration. The point to remember here is that the actual configuration of what services should be applied will be done when you build your container and there is no need to implement any of that in an actual attribute. In this case the attribute can be considered as purely a marker that indicates that the container will define the configuration information and provide the service instances.

```csharp
[AutofacControllerConfiguration]
public class ValuesController : ApiController
{
    // Implementation...
}
```

## Supported Services

The supported services can be divided into single-style or multiple-style services. For example, you can only have one `IHttpActionInvoker` but you can have multiple `ModelBinderProvider` services.

You can use dependency injection for the following single-style services:

- `IHttpActionInvoker`
- `IHttpActionSelector`
- `IActionValueBinder`
- `IBodyModelValidator`
- `IContentNegotiator`
- `IHttpControllerActivator`
- `ModelMetadataProvider`

The following multiple style services are supported:

- `ModelBinderProvider`
- `ModelValidatorProvider`
- `ValueProviderFactory`
- `MediaTypeFormatter`

In the list of the multiple-style services above the `MediaTypeFormatter` is actually the odd one out. Technically, it isn't actually a service and is added to the `MediaTypeFormatterCollection` on the `HttpControllerSettings` instance and not the `ControllerServices` container. We figred that there was no reason to exclude `MediaTypeFormatter` instances from dependency injection support and made sure that they could be resolved from the container per-controller type too.

## Service Registration

Here is an example of registering a custom `IHttpActionSelector` implementation as `InstancePerApiControllerType` for the `ValuesController`. When applied to a controller type all derived controllers will also receive the same configuration; the `AutofacControllerConfigurationAttribute` is inherited by derived controller types and the same behaviour applies to the registrations in the container. When you register a single-style services it will always replace the default service configured at the global level.

```csharp
builder.Register(c => new CustomActionSelector())
    .As<IHttpActionSelector>()
    .InstancePerApiControllerType(typeof(ValuesController));
```

## Clearing existing services

Multiple-style services are by default appended to the existing set of services configured at the global level. When registering multiple services with the container you can choose to clear the existing set of services so that only the ones you have registered as `InstancePerApiControllerType` will be used. This is done by setting the `clearExistingServices` parameter to `true` on the `InstancePerApiControllerType` method. Existing services of that type will be removed if any of the registrations for the multiple-style service indicate that they want that to happen.

```csharp
builder.Register(c => new CustomModelBinderProvider())
    .As<ModelBinderProvider>()
    .InstancePerApiControllerType(typeof(ValuesController), clearExistingServices: true);
```

## Limitations

It is not possible to take dependencies on services that are registered as `InstancePerApiRequest`. The problem is that Web API is caching these services and is not requesting them from the container each time a controller of that type is created. I don’t think it would be possible for Web API to do that without introducing the notion of a key (for the controller type) into the DI support and that would mean that all containers would need to support keyed services.