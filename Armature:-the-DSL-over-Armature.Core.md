# Tuners: Customizing Dependency Injection with a Fluent API

## Overview
Armature's Tuner concept provides a powerful and intuitive way to customize the dependency injection process using a fluent API. Tuners allow you to define specific rules and behaviors for how objects are created, injected, and configured.

Armature offers a hierarchy of tuner interfaces, each catering to a specific aspect of dependency injection customization:

`ISubjectTuner`: specifies what to tune

`IBuildingTuner<T>`: tunes what exactly should be built when object of type `T` is required.

`ICreationTuner`: focuses on the creation aspect of a unit, offering options to choose the creation strategy (e.g., by default, by reflection).

`IContextTuner`: allows you to modify the behavior of dependencies that are built within a specific context (e.g., when a particular type is being built).

`IDependencyTuner<T>`: Used to tune how dependencies are injected into a unit. This includes specifying which constructor parameters or properties should be injected, and how those dependencies should be resolved.

`IAllTuner`: A special tuner that applies to all units, regardless of their type or context.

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

```
As you can see the methods provided by the various tuner interfaces in Armature are designed to be self-explanatory, with their names clearly indicating their purpose and effect. This makes the API intuitive and easy to use, reducing the need for extensive documentation. 

For a comprehensive list of available methods and their parameters, please see the code, tests, and xml doc.

A few more examples:
```
builder.TreatOpenGeneric(typeof(Base<>)).AsCreated(typeof(Child<>));

builder.TreatInheritorsOf<Base<int>>().Using(Constructor.Parameterless()); 
```
Armature provides following options to specify, but you can easily write your own of any complexity
```
Constructor
  WithMaxParametersCount() : IInjectionPointSideTuner
  MarkedWithInjectAttribute(object? injectionPointTag) : IInjectionPointSideTuner
Parameterless() : IInjectionPointSideTuner
WithParameters<T1>() : IInjectionPointSideTuner
WithParameters<T1,T2>() : IInjectionPointSideTuner
WithParameters<T1,T2,T3>() : IInjectionPointSideTuner
WithParameters<T1,T2,T3,T4>() : IInjectionPointSideTuner
WithParameters(params Type[] parameterTypes) : IInjectionPointSideTuner
```