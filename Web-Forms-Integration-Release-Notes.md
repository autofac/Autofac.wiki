# 4.0.0

- Updated to use .NET 4.5 including .NET 4.5 security.
- Verified Autofac 4.0 compatibility.

# 3.2.0

- Pushed the notion of per-request lifetime scope into Autofac core. Individual web/OWIN request mechanisms have been marked obsolete in favor of the new central method. ([#466](https://github.com/autofac/Autofac/issues/466))

# 3.1.0

- Updated `InstancePerHttpRequest` to accept additional lifetime scope tags.