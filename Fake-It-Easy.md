# Extras package for auto faking with FakeItEasy

This extras package uses the Autofac container and [FakeItEasy](https://github.com/FakeItEasy/FakeItEasy) to automatically create fake dependencies for both concrete and fake abstract instances in unit tests.

Get it at [NuGet](https://nuget.org/packages/Autofac.Extras.FakeItEasy).

# Getting started

Given you have a system under test and a dependency:

    public class SystemUnderTest
    {
        public SystemUnderTest(IDependency dependency)
        {
        }
    }
    
    public interface IDependency
    {
    }

When writing your unit test you can create your system under test with a fake dependency automatically injected:

    [Test]
    public void Test()
    {
        using (var fake = new AutoFake())
        {
            // injects a fake IDependency into the SystemUnderTest constructor
            var sut = fake.Create<SystemUnderTest>();
        }
    }

# Fake configuration and assertion

You can configure the automatic fakes and/or assert calls on them as you would normally:

    [Test]
    public void Test()
    {
        using (var fake = new AutoFake())
        {
            // arrange
            A.CallTo(() => fake.Create<IStrings>().ReallyEasy()).Returns("Really easy!"); // ** configure the fake!
            var sut = fake.Create<Judge>();
    
            // act
            var howEasy = sut.HowEasy();
    
            // assert (usually you'd only perform one assertion per test)
            A.CallTo(() => fake.Create<IStrings>().ReallyEasy()).MustHaveHappened();      // ** assert on the fake!
            Assert.AreEqual("Really easy!", howEasy);
        }
    }
    
    public class Judge
    {
        private readonly IStrings dependency;
    
        public Judge(IStrings strings)
        {
            this.dependency = strings;
        }
    
        public string HowEasy()
        {
            return this.dependency.ReallyEasy();
        }
    }
    
    public interface IStrings
    {
        string ReallyEasy();
    }

# Configuring specific dependencies

Configure the !AutoFake to provide a specific instance for a given service type:

    var dependency = new Dependency();
    fake.Provide(dependency);

Configure the !AutoFake to provide a specific implementation type for a given service type:

    fake.Provide<IFoo, ConcreteFoo>();                  // ConcreteFoo has an empty constructor
    fake.Provide<IBar, ConcreteBar>("baz", 123, false); // parameters for ConcreteBar's constructor

# Specifying fake options

Specify options for fake creation using optional constructor parameters:

    using(var fake = new AutoFake(
        strict: true,                // create fakes with strict behaviour (unconfigured calls throw exceptions)
        callsBaseMethods: true,      // calls to fakes of abstract types will call the base methods on the abstract types
        callsDoNothing: true,        // calls to fake methods will return null rather than generated fakes
        onFakeCreated: f => { ... }, // an action to perform upon the creation of each fake
        ))
    {
    }