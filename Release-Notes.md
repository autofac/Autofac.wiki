A list of changes and bug fixes included in recent versions of core Autofac.

#4.1.1
- Fixed [#728](https://github.com/autofac/Autofac/issues/728): `AnyConcreteTypeNotAlreadyRegisteredSource` now ignores string parameters.
- Fixed [#790](https://github.com/autofac/Autofac/issues/790): `ContravariantRegistrationSource` now correctly ignores value types.
- Fixed [#794](https://github.com/autofac/Autofac/issues/794): Incorrect handling of generic parameter constraints.
- Fixed [#799](https://github.com/autofac/Autofac/issues/799): Inject unset properties now handles exceptions thrown during property get operations.

#4.1.0
- Fixed [#789](https://github.com/autofac/Autofac/issues/789): Property injection was incorrectly considering parameters during resolution. `InjectProperties` now allows parameters to be passed if that functionality is required.

#4.0.1
- Updated minimum specific .NET framework target to be .NET 4.5.
- Removed specific `uap10.0` framework target since it's covered by `netstandard1.1`.

#4.0.0

- **New target platform set `netstandard1.1`**. This includes support for .NET Core and UWP (Universal Windows Platform). You can read more about the new `netstandard` target framework monikers and the associated compatibility [on the .NET Core documentation](https://docs.microsoft.com/en-us/dotnet/articles/standard/library).

- Implementation of the `Microsoft.Extensions.DependencyInjection` abstraction. This can be found in the [`Autofac.Extensions.DependencyInjection`](https://www.nuget.org/packages/Autofac.Extensions.DependencyInjection) NuGet package.

- The `PreserveExistingDefaults` option now works correctly across lifetime scopes when registrations are added during the creation of a child lifetime scope.

- The ability to provide an `IPropertySelector` to choose which properties should be property injected.

- More type and component registration descriptions to exception messages for easier debugging.

- `AsImplementedInterfaces` now includes the actual interface being registered preventing the need to call `AsSelf` as well.

- Performance improvements in a number of core components.

- A backwards-compatibility polyfill for the `Serializable` attribute so that .NET 4.5.1 consumers can serialize `DependencyResolutionException` across `AppDomain` etc. as was possible prior to migrating to PCL.

- Details are provided on the specific registration that fails when a tagged lifetime scope can't be found.

- A `DependencyResolutionException` is thrown if an `InstancePerLifetimeScope` service attempts to create an instance of itself during its construction.

- Added assembly scanning overloads of `AsClosedTypesOf` that accepts a `serviceKey` or `serviceKeyMapping` for keyed registrations.

#3.5.0

 - Resolved [issue 512](https://github.com/autofac/Autofac/issues/512): Added Windows Phone 8.1 (`wpa81`) target to NuGet package and switched to build under Profile328 (`portable-net4+sl5+netcore45+wpa81+wp8+MonoAndroid1+MonoTouch1`)

# 3.4.0

- Resolved issue [issue 466](https://github.com/autofac/Autofac/issues/466): Pushed the notion of per-request lifetime scope into Autofac core. Individual web/OWIN request mechanisms have been marked obsolete in favor of the new central method.

# 3.3.0

## Bug Fixes

- Resolved issue [issue 269](https://github.com/autofac/Autofac/issues/269): Func<T,U,...> should not be resolvable if any parameter types are duplicated.

# 3.2.0

## Bug Fixes

- Resolved issue [issue 462](https://github.com/autofac/Autofac/issues/462): Switched `ContainerBuilder.Update` optional parameter to two separate method overloads.

## Changes

- Resolved Issue [issue 474](https://github.com/autofac/Autofac/issues/474): Added a new `IModuleRegistrar` interface so module registrations can be chained off of a `ContainerBuilder` in a fluent fashion.

# 3.1.4

## Bug Fixes

- Resolved [issue 464](https://github.com/autofac/Autofac/issues/464): `InjectProperties` now ignores properties that contain a collection of value types (includes `IList`, `ICollection` and `IReadOnlyCollection`).

# 3.1.3

## Bug Fixes

- Resolved issue [issue 454](https://github.com/autofac/Autofac/issues/454): Added support for `AutoActivate/IStartable` on `Update`.

## Changes

- Added support for `IList`, `ICollection`, `IReadOnlyList` and `IReadOnlyCollection` to the `CollectionRegistrationSource`.

# 3.1.1

## Bug Fixes

- [Issue 450](https://github.com/autofac/Autofac/issues/450): DynamicProxy2 integration is broken after upgrade to Autofac 3.1.

# 3.1.0

## Changes

- The package name and version is written into the `AssemblyDescription` attibute. This allows the package information to be seen in Visual Studio avoiding confusion with the assembly version that remains at the major.

- Added ability to configure `AnyConcreteTypeNotAlreadyRegisteredSource` registrations.

    builder.RegisterSource(new AnyConcreteTypeNotAlreadyRegisteredSource()
        .WithRegistrationsAs(rb => rb.InstancePerLifetimeScope()));

- Moved `Autofac.Configuration` to a separate NuGet package.

- Added non-generic overload for `ResolveKeyed`.

## Bug Fixes

- [Issue 413](https://github.com/autofac/Autofac/issues/413): Resolving a `SingleInstance` registration locks during subsequent resolves, even if the instance has already been created.

# 3.0.2

## Changes

- Enabled XML documentation for all projects and added missing comments.
- Minor performance improvements in reflection based activation.

## Bug Fixes

- Resolved [issue 414](https://github.com/autofac/Autofac/issues/414): Made sure the result from `MetadataViewProvider` is captured in the closure created for the delegate registration instead of being created on each invocation.
- Resolved [Issue 421](https://github.com/autofac/Autofac/issues/421): Generic parameters constrained with complex generic types fail to resolve.

# 3.0.1

## Changes

- Rollback of Issue 397 (Nested lifetime scopes aren't disposed when the parent is disposed) due to memory leak.

# 3.0.0

## Changes

- Added [SignalR Integration](https://nuget.org/packages/Autofac.SignalR).
- Updated Newtonsoft.Json package to the latest.
- Added the inner exception message to `DependencyResolutionException` message for easier troubleshooting.

## Bug Fixes

- [Issue 310](https://github.com/autofac/Autofac/issues/310): Resolve fails on MEF export of type `object`
- [Issue 352](https://github.com/autofac/Autofac/issues/352): Security exception in Silverlight 5
- [Issue 394](https://github.com/autofac/Autofac/issues/394): `ContainerBuilder.RegisterAssemblyType` depends on assembly list order
- [Issue 326](https://github.com/autofac/Autofac/issues/326): If MEF contract type has generics the MEF integration fails
- [Issue 343](https://github.com/autofac/Autofac/issues/343): Include inner exception message in outer exception message when wrapping exceptions from constructors

# 3.0.0 Beta 2

## Changes

- Added `AutoActivate()` registration extension to flag components to be automatically resolved on container build.
- Added an `InterceptTransparentProxy` registration extension that allows transparent proxy instances to be intercepted using `ProxyGenerator.CreateInterfaceProxyWithTargetInterface`.
- Added `AutofacInstanceContext.Current` static method akin to the MVC `AutofacDependencyResolver.Current`. Made `OperationLifetime` publicly gettable to allow for `AutofacInstanceContext.Current.OperationLifetime` access.
- Added a `RegisterTypes` extension equivalent to `RegisterAssemblyTypes` but which allows you to pass in a specific list of types rather than simply scanning assemblies.
- Removed the now confusing (Beta) suffix from the MVC 4 and Web API integration NuGet package titles.
- The same registration can now be used to register a MVC and Web API filter. Multiple filter types on a single registration are also supported.
- Updated all dependencies to the latest versions.
- Switched Autofac.Extras.CommonServiceLocator to a portable class library.

## Bug Fixes

- [Issue 303](https://github.com/autofac/Autofac/issues/303): `AutofacDomainServiceFactory` creates instances in the root container.
- [Issue 305](https://github.com/autofac/Autofac/issues/305): Add `RegisterAssemblyTypes` overload which gets a list of types.
- [Issue 365](https://github.com/autofac/Autofac/issues/365): Configured Nested Containers Lose `LimitType` on Component Registrations - Affects WCF Service Resolution.
- [Issue 391](https://github.com/autofac/Autofac/issues/391): Cannot use `ActionFilterFor` for both MVC and Web API controllers on the same registration.
- [Issue 396](https://github.com/autofac/Autofac/issues/396): `ExtensibleActionInvoker` incorrectly holds attachment to expired lifetime scope in MVC4.
- [Issue 339](https://github.com/autofac/Autofac/issues/339): Improve the way Autofac.Integration.Wcf exposes the `LifetimeScope`.
- [Issue 351](https://github.com/autofac/Autofac/issues/351): `Autofac.Integration.Mvc` fails when Glimpse.Mvc3 is installed.
- [Issue 355](https://github.com/autofac/Autofac/issues/355): AutofacContrib.DynamicProxy2: Internal interfaces are not intercepted (and no exception).
- [Issue 361](https://github.com/autofac/Autofac/issues/361): DynamicProxy interception does not work for WCF clients.
- [Issue 397](https://github.com/autofac/Autofac/issues/397): Nested lifetime scopes aren't disposed when the parent is disposed.
- [Issue 388](https://github.com/autofac/Autofac/issues/388): Wrapper around `IStartable` to make a component implicitly activated.

# 3.0.0 Beta

## Changes

- Portable Class Library. You will be able to target the following frameworks with Autofac 3.0:
- .NET Framework 4 and higher
- Silverlight 5
- .NET for Windows Store apps
- Windows Phone 8
- Single Solution (Core and Extras)
- Semantic Versioning
- SymbolSource support
- Class based metadata
- Improved XML Configuration
- Matching multiple lifetime scopes
- ASP.NET MVC 4 support
- ASP.NET Web API support

## Bug Fixes

- [Issue 389](https://github.com/autofac/Autofac/issues/389): Exception thrown in `AutofacFilterProvider` when other filter instances registered in the container
- [Issue 379](https://github.com/autofac/Autofac/issues/379): There is an errror when using Autofac.Integration.Mvc, Autofac.Integration.WebApi and Autofac.Integration.Web together
- [Issue 376](https://github.com/autofac/Autofac/issues/376): Exception while trying to throw an exception in Metro app
- [Issue 368](https://github.com/autofac/Autofac/issues/368): MVC `ExtensibleActionInvoker.GetParameterValue` Can't Be Disabled
- [Issue 386](https://github.com/autofac/Autofac/issues/386): Support configuration reading from XML file that is not app.config
- [Issue 271](https://github.com/autofac/Autofac/issues/271): Could not register more then one `Module` with the same type but with different parameters in XmlConfiguration
- [Issue 378](https://github.com/autofac/Autofac/issues/378): Make `Container.Empty` immutable
- [Issue 358](https://github.com/autofac/Autofac/issues/358): Portable build warnings in a Metro style app
- [Issue 352](https://github.com/autofac/Autofac/issues/352): Provide Silverlight 5 Support
- [Issue 287](https://github.com/autofac/Autofac/issues/287): Guidance for building AutofacContrib packages and moving to nuget
- [Issue 252](https://github.com/autofac/Autofac/issues/252): Single solution for Autofac + AutofacContrib

# 2.6.3.862

## Changes

- ASP.NET MVC 4 Integration (pre-release NuGet package).
- ASP.NET Web API Integration (pre-release NuGet package).

## Bug Fixes

- [Issue 373](https://github.com/autofac/Autofac/issues/373): The `ConstructorParameterBinding` now uses a `ConcurrentDictionary` for caching `ConstructorInvoker` instances to support multiple containers being present in the same `AppDomain`.

# 2.6.2.859

## Changes

- Module Scanning feature.
- Performance Improvements.
- ASP.NET MVC 4 RC Integration.
- ASP.NET Web API RC Integration.

# 2.6.1

## Changes

- The ASP.NET MVC integration package gets a bug fix for recursive views, `UrlHelper` and `RequestContext` registered by `AutofacWebTypesModule`, and an explicit method for registering model binders.
- The WCF integration package gets much improved support for services with `InstanceContextMode.Single`.
- A new helper `InstancePerOwned<T>()` makes it easier to control lifetime when using `Owned<T>`.
- Autofac can now be used with .NET Portable Class Libraries (download only on the project site. (The Windows Phone 7 build now uses this configuration too.)
- Autofac.dll is now clear of any issues found by SecAnnotate.exe.

# 2.5

## Changes

- `RegisterAssemblyTypes(...).WithMetadataFrom<T>()` simplifies extraction of metadata from attribute properties.
- `Module.ThisAssembly` simplifies implementation of modules that scan their own assembly.
- Windows Phone 7 and 7.1 support.
- `ILifetimeScope` without affecting the parent scope.
- Introduced `ContainerBuildOptions` to control invocation of `IStartable.Start()` under unit tests.
- `Container.Empty` is now a property rather than a field (protection from inadvertent updates.
- Removed broken/obsolete examples from source tree (better examples are available elsewhere online).
- Host configuration features for `AutofacHostFactory` in WCF integration.
- `ComponentRegistry.Register()` is now safe for use under multiple threads
- Additional web abstractions are now registered by the MVC3 `AutofacWebTypesModule`.
- Tightened up behavior when correct constructor to use under reflection activator is ambiguous (now throws rather than choosing nondeterministically).
- Improved exception messages.

## Bug Fixes

- [Issue 329](https://github.com/autofac/Autofac/issues/329): types are filtered by compatibilty before invoking key mapping functions when scanning assemblies.
- [Issue 333](https://github.com/autofac/Autofac/issues/333): enable `RegisterAssemblyTypes(...).PreserveExistingDefaults()`.
- [Issue 312](https://github.com/autofac/Autofac/issues/312): allow `ContainerBuilder.Update()` on the `ComponentRegistry` of any.
- [Issue 327](https://github.com/autofac/Autofac/issues/327): allow autowiring of enum properties.
- [Issue 319](https://github.com/autofac/Autofac/issues/319): support list and dictionary literals in XML configuration.
- [Issue 330](https://github.com/autofac/Autofac/issues/330): corrections to generic type constraint checking where the constraint type is an interface.
- [Issue 331](https://github.com/autofac/Autofac/issues/331): fix build warnings and runtime issues using Moq integration.
- [Issue 227](https://github.com/autofac/Autofac/issues/227): breaking change additional options (and enum rather than boolean parameter) for `PropertiesAutowired()`.
- [Issue 311](https://github.com/autofac/Autofac/issues/311): fixed potential lifetime issues when injecting into MVC filter attributes.
- [Issue 309](https://github.com/autofac/Autofac/issues/309): fixed some issues in `TypeExtensions.IsClosedTypeOf()`.

# 2.4.5

## Changes

- Several bug fixes and improved exception messages.
- The Multi-tenant contrib package work better with the new ASP.NET MVC3 integration.
- The awkward but very useful `IContainerAwareComponent` introduced in 2.4 has been deprecated and morphed into a much friendlier and more useful Startable implementation.
- Autofac now consistently throws `DependencyResolutionException` (or a subclass) whenever fatal errors occur during composition.

# 2.4

## Changes

- ASP.NET MVC Integration no longer requires special interfaces on `HttpApplication`, Web.config file edits, static properties in the application class and multiple different extension points to configure.
- Complete NuGet Packages for Autofac and its sub-features.
- NuGet packages for MEF and WCF integration are now in their own packages Autofac.Mef and Autofac.Wcf respectively.
- Improved Decorator Support.
- Removed Older Silverlight Versions from Supported Builds.
- Events and Interfaces to Support Tracing.
- `.AsImplementedInterfaces()` is now supported on non-scanning registrations.
- `IDisposable` is no longer considered a service by `.AsImplementedInterfaces()`.
- Additional eager checks for generic type/service compatibility at registration time.
- An additional `.WithParameter()` overload has been added, accepting predicate and value accessor like `ResolvedParameter`.
- Extension methods for common predicates on `System.Type` are now public for use with scanning, e.g. `Except(t => t.IsClosedTypeOf(x))`.
- MVC `ExtensibleActionInvoker` does not inject action method parameters by default.
- `ILifetimeScope` rather than `IContainer` is now accepted by `ServiceHostBase` (WCF integration).
- `AutofacInstanceContext` has been made public so that current scope can be retrieved when needed (WCF integration).
- Dependencies upgraded e.g. Castle Core and NHibernate.

## Bug Fixes

- Bug fixes and enhancements in AutofacContrib.Multitenant and AutofacContrib.Attributed.
- Fixed bug [issue 288](https://github.com/autofac/Autofac/issues/288) – resolve all failing in customised lifetime scopes when one component supports multiple interfaces.