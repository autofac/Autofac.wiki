# Visual Basic provides all the language features needed to effectively use Autofac for dependency injection.

Most of the examples shown in the wiki are in C# but Autofac works great with Visual Basic, too. Below is a simple example showing the syntax. For more detail on the concepts seen here and other functionality available with Autofac, check out the rest of the wiki.

# Component Registration

Let's say you have an interface `IVehicle`, like this:

    Public Interface IVehicle
      Sub TransportTo(ByVal destination As String)
    End Interface

That's the *service* - the "base type" of your dependency. You might implement a "car" version of that interface like this:

    Public Class Car
      Implements IVehicle
    
      Public Sub TransportTo(ByVal destination As String)
        Console.WriteLine("Driving to " & destination & "... Vroom!")
      End Sub
    End Class

That's a *component* - an implementation of your service.

When you register your component-to-service mapping in Autofac, it would look like this:

    'Include an "Imports Autofac" directive, then...
    
    Dim builder = ContainerBuilder()
    builder.RegisterType(Of Car)().As(Of IVehicle)()
    Dim container = builder.Build()

# Service Resolution

Once you have your components registered and your container built, you can resolve services easily:

    Dim vehicle container.Resolve(Of IVehicle)()
    vehicle.TransportTo("Byron Bay")

The code above writes to the console: `Driving to Byron Bay... Vroom!`

# Registering Expressions

The `Register()` example above uses the `Car` type and reflection to create cars. Let's say our `Car` class needs to be constructed with a color for its paint job:

    Imports System.Drawing
    
    Public Class Car
      Implements IVehicle
    
      Public Sub New(ByVal color As Color)
        ...

The code we've written above won't work anymore, because Autofac doesn't know which color the car should be.

To get around this, use a lambda expression to register the `Car` component:

    builder.Register(Function(c) New Car(Color.Orange)).As(Of IVehicle)()

The parameter to the expression `c` provides access back into the container, so that `Car` can be initialized with other services that would themselves be resolved if necessary.

The call to `Car.New()` won't happen until we resolve an instance, however the parameters we've provided will be kept around until needed.