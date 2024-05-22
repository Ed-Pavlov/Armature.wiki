# Tuners: Customizing Dependency Injection with a Fluent API

## Overview
Armature's Tuner concept provides a powerful and intuitive way to customize the dependency injection process using a fluent API. Tuners allow you to define specific rules and behaviors for how objects are created, injected, and configured.

Armature offers a hierarchy of tuner interfaces, each catering to a specific aspect of dependency injection customization:

`ISubjectTuner`: specifies what to tune

`IBuildingTuner<T>`: tunes what exactly should be built when object of type `T` is required.

`ICreationTuner`: focuses on the creation aspect of a unit, offering options to choose the creation strategy (e.g., by default, by reflection).

`IContextTuner`: allows you to modify the behavior of dependencies that are built within a specific context (e.g., when a particular type is being built).

`IDependencyTuner<T>`: Used to tune how dependencies are injected into a unit. This includes specifying which constructor parameters or properties should be injected, and how those dependencies should be resolved.

and so on...

## Examples

```
builder
  .Treat<IFoo>()
  .AsCreated<Foo>() // Use Foo as the implementation for IFoo
  .UsingArguments(
     ForParameter.OfType<string>().UseValue("specific foo value"),   // Inject a specific string value into a parameter of type 'string'
     ForParameter.WithInjectPoint().UseInjectPointTag())            // Inject a value based on the tag of an injection point attribute on the parameter
  .AsSingleton();                                                   // Make the created Foo instances singletons


builder.TreatOpenGeneric(typeof(Base<>)).AsCreated(typeof(Child<>));

builder.TreatInheritorsOf<Base<int>>().Using(Constructor.Parameterless(), ForPropety.OfType<int>().UseFactoryMethod(...));

```
As you can see, the methods provided by the various tuner interfaces in Armature are designed to be self-explanatory, with their names clearly indicating their purpose and effect. This makes the API intuitive and easy to use, reducing the need for extensive documentation.


Armature provides many options to specify out of the box, but you can easily write your own of any complexity.
```
Constructor
  WithMaxParametersCount()
  MarkedWithInjectAttribute(object? injectionPointTag)
  Parameterless()
  WithParameters<T1,...>()
  WithParameters(params Type[] parameterTypes)

ForProperty
  OfType<T>()
  OfType(Type type)
  Named(params string[] names)
  ByInjectPointTag(params object?[] tags)

ForParameter
  OfType(Type type)
  OfType<T>() : MethodArgumentTuner<T>
  Named(string parameterName)
  WithInjectPoint(object? injectPointId)

ArgumentTuner
  UseValue(T value)
  UseFactoryMethod(Func<T> factoryMethod)
  UseFactoryMethod<TR>(Func<TR,object?> factoryMethod)
  UseFactoryMethod<T1,T2,...>(Func<T1,T2,...,object?> factoryMethod)
  UseTag(object tag)
  UseInjectPointTag()
```

# Build Actions
In Armature.Core, Build Actions are the fundamental units of work that perform the actual construction and configuration of objects during the dependency injection process. They encapsulate the specific steps needed to create, inject dependencies into, and finalize the desired object. Armature tuners create corresponding build actions and add them into created under the hood corresponding Build Stack Patterns.

## What Build Actions do
Armature.Core provides a variety of built-in build actions to cover common dependency injection scenarios, including:

`CreateByReflectionBuildAction`: Creates a new instance of a type using reflection.
`CreateWithFactoryMethodBuildAction`: Creates a new instance using a specified factory method.
`InjectDependenciesIntoProperties`: Injects a dependency into a property.
`RedirectToBuildAction`: Redirects the build process to another unit, e.g. requesting of `IFoo` will be redirecting to requestion of `FooImpl`.
`SingletonBuildAction`: Ensures that only a single instance of a unit is created.

## Custom Build Actions
Of course, you can easily create your own build actions by implementing the IBuildAction interface. This allows for tailoring the build process to specific application requirements and integrating with other frameworks or libraries.

# Customization
Many classes in Armature and Armature.Core implement the `IInternal<out T1, ... >` interface to expose all their internal properties without cluttering IntelliSense with rarely used attributes. This provides an unprecedented level of extensibility.

# Under the hood

```
  builder
   .Treat<ISubject>()
   .As<Subject>()
   .CreatedByReflection()
   .UsingInjectionPoints(Constructor.MarkedWithInjectAttribute(Subject.StringCtor));
```
This code creates Build Stack Pattern Tree, Unit Patters, Build Actions and feel the builder with all these entities needed by Armature.Core.

Something like this.

```
var iUnitPattern = new UnitPattern(typeof(ISubject), null);
builder.GetOrAddNode(
  new IfFirstUnit(iUnitPattern, weight + WeightOf.UnitPattern.ExactTypePattern + Core.WeightOf.BuildStackPattern.IfFirstUnit)
     .UseBuildAction(new Redirect(new UnitId(typeof(Subject, tag)), BuildStage.Create)
  );

var tUnitPattern = new UnitPattern(typeof(Subject), null);
builder
  .GetOrAddNode(new IfFirstUnit(tUnitPattern, weight + WeightOf.UnitPattern.ExactTypePattern + Core.WeightOf.BuildStackPattern.IfFirstUnit))
  .GetOrAddNode(
    new IfFirstUnit(iUnitPattern, weight + WeightOf.UnitPattern.ExactTypePattern + Core.WeightOf.BuildStackPattern.IfFirstUnit)
        .UseBuildAction(new CreateByReflection(), BuildStage.Create)
  );

builder
  .GetOrAddNode(new IfFirstUnit(new IsConstructor(), WeightOf.InjectionPoint.ByInjectPointId + Core.WeightOf.BuildStackPattern.IfFirstUnit))
  .GetOrAddNode(new IfFirstUnit(tUnitPattern, weight + WeightOf.UnitPattern.ExactTypePattern + Core.WeightOf.BuildStackPattern.IfFirstUnit))
  .GetOrAddNode(
    new IfFirstUnit(iUnitPattern, weight + WeightOf.UnitPattern.ExactTypePattern + Core.WeightOf.BuildStackPattern.IfFirstUnit)
       .UseBuildAction(new GetConstructorByInjectPoint(Subject.StringCtor), BuildStage.Create)
  );
```