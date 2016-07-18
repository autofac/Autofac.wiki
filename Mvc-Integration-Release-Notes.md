A list of changes and bug fixes included in recent versions.

# 4.0.0

- Updated to .NET 4.5 and the associated security model.
- Minimum requirement Autofac 4.0+.
- Added ability to set the default context accessor.
- Added property injection support to `ExtensibleActionInvoker`.

# 3.3.0

- Pushed the notion of per-request lifetime scope into Autofac core. Individual web/OWIN request mechanisms have been marked obsolete in favor of the new central method. (#466)

# 3.1.0

- Updated `InstancePerHttpRequest` to accept additional lifetime scope tags.