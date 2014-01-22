# Definition of terms used in the Autofac code and documentation.

The goal of this page is to help keep documentation, discussions, and APIs consistent.

<table>
  <tr><td>**Term**</td><td>**Meaning**</td></tr>
  <tr><td>*Activator*</td><td>Part of a *Registration* that, given a *Context* and a set of *Parameters*, can create a *Component Instance* bound to that *Context*</td></tr>
  <tr><td>*Argument*</td><td>A formal argument to a constructor on a .NET type</td></tr>
  <tr><td>*Component*</td><td>A body of code that declares the *Services* it provides and the *Dependencies* it consumes</td></tr>
  <tr><td>*Instance*</td><td>A .NET object obtained by *Activating* a *Component* that provides *Services* within a *Container* (also *Component Instance*)</td></tr>
  <tr><td>*Container*</td><td>A construct that manages the *Components* that make up an application</td></tr>
  <tr><td>*Context*</td><td>A bounded region in which a specific set of *Services* is available</td></tr>
  <tr><td>*Dependency*</td><td>A *Service* required by a *Component*</td></tr>
  <tr><td>*Lifetime*</td><td>A duration bounded by the *Activation* of an *Instance* and its disposal</td></tr>
  <tr><td>*Parameter*</td><td>Non-*Service* objects used to configure a *Component*</td></tr>
  <tr><td>*Registration*</td><td>The act of adding and configuring a *Component* for use in a *Container*, and the information associated with this process</td></tr>
  <tr><td>*Scope*</td><td>The specific *Context* in which *Instances* of a *Component* will be shared by other *Components* that depend on their *Services*</td></tr>
  <tr><td>*Service*</td><td>A well-defined behavioural contract shared between a providing and a consuming *Component*</td></tr>
</table>

Admittedly this seems a bit low-level to fit with the typical idea of a 'universal language', but within the domain of IoC containers and specifically Autofac these can be viewed as concepts rather than implementation details.

Wild deviations from these terms in the API or code should be fixed or raised as issues to fix in a future version.

The terms *Application*, *Type*, *Delegate*, *Object*, *Property* etc. have their usual meaning in the context of .NET software development.