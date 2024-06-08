# What You Have Out of the Box
Here's a list of the various entities that Armature provides out of the box.
First look here before writing your own.

## Build Actions
`Singleton`
`GetConstructorByInjectPoint`
`GetConstructorByParameterTypes`
`GetConstructorWithMaxParametersCount`
`CreateByReflection`
`CreateWithFactoryMethod`
`CreateWithFactoryMethod<...>`
`Instance`
`BuildArgumentByParameterInjectPoint`
`BuildArgumentByParameterName`
`BuildArgumentByParameterType`
`BuildListArgumentForMethodParameter`
`BuildMethodArgumentsInDirectOrder`
`GetParameterDefaultValue`
`BuildArgumentByPropertyInjectPoint`
`BuildArgumentByPropertyName`
`BuildArgumentByPropertyType`
`BuildListArgumentForProperty`
`GetPropertyByType`
`GetPropertyListByNames`
`GetPropertyListByTags`
`InjectDependenciesIntoProperties`
`Redirect`
`RedirectOpenGenericType`
`TryInOrder`
`TryInOrderThreadSafe`

## Unit Patterns
`IsConstructor`
`IsServiceUnit`
`IsParameterAttributed`
`IsParameterInfo`
`IsParameterInfoArray`
`IsParameterNamed`
`IsParameterOfType`
`IsPropertyAttributed`
`IsPropertyInfo`
`IsPropertyInfoCollection`
`IsPropertyNamed`
`IsPropertyOfType`
`CanBeInstantiated`
`IsAssignableFromType`
`IsGenericOfDefinition`
`IsInheritorOf`

## Buld Stack Patterns
`IfFirstUnit`
`SkipTillUnit`
`SkipWhileUnit`

## Setting the Target of the Rule
`Building(Type type, object? tag = null)`
`Building<T>(object? tag = null)`
`Treat(Type type, object? tag = null)`
`Treat<T>(object? tag = null)`
`TreatOpenGeneric(Type openGenericType, object? tag = null)`
`TreatInheritorsOf(Type baseType, object? tag = null)`
`TreatInheritorsOf<T>(object? tag = null)`
`TreatAll()`

## Setting the Context of Building
`BuildingIt()`

## Tuning What to Build
`AsInstance(T instance)`
`As(Type type, object? tag = null)`
`As<TRedirect>(object? tag = null)`
`AsIs()`

## Tuning How to Build
`CreatedByDefault()`
`CreatedByReflection()`
`AsCreated(Type type, object? tag = null)`
`AsCreated<TRedirect>(object? tag = null)`
`AsCreatedWith(Func<T> factoryMethod)`
`AsCreatedWith<T1>(Func<T1, T> factoryMethod)`
`AsCreatedWith<T1, T2>(Func<T1, T2, ..., T> factoryMethod)`
`AsCreatedWith(Func<IBuildSession, T> factoryMethod)`


## Tuning Building of Arguments and Injection Points
`Using(params ISideTuner[] sideTuners)`
`UsingArguments(params object[] arguments)`
`UsingInjectionPoints(params IInjectionPointSideTuner[] injectionPoints)`

## The Rest
`AsSingleton()`
`AmendWeight(int delta)`

## Tuning Choosing of Constructor
`Constructor.WithMaxParametersCount()`
`Constructor.MarkedWithInjectAttribute(object? injectionPointTag)`
`Constructor.Parameterless()`
`Constructor.WithParameters<T1>()`
`Constructor.WithParameters<T1, T2>()`
`Constructor.WithParameters<T1, T2, T3>()`
`Constructor.WithParameters<T1, T2, T3, T4>()`
`Constructor.WithParameters(params Type[] parameterTypes)`

## Tuning Choosing of Property
`Property.OfType<T>()`
`Property.OfType(Type type)`
`Property.Named(params string[] names)`
`Property.ByInjectPointTag(params object?[] tags)`

## Tuning Building of Arguments
`ForParameter.OfType(Type type)`
`ForParameter.OfType<T>()`
`ForParameter.Named(string parameterName)`
`ForParameter.WithInjectPoint(object? injectPointId)`

`ForProperty.OfType(Type type)`
`ForProperty.OfType<T>()`
`ForProperty.Named(string propertyName)`
`ForProperty.WithInjectPoint(object? injectPointTag)`

`ArgumentTunerBase<T>.UseValue(T value)`
`ArgumentTunerBase<T>.UseFactoryMethod(Func<T> factoryMethod)`
`ArgumentTunerBase<T>.UseFactoryMethod<TR>(Func<TR, object?> factoryMethod)`
`ArgumentTunerBase<T>.UseFactoryMethod<T1, T2, ...>(Func<T1, T2, ..., object?> factoryMethod)`
`ArgumentTunerBase<T>.UseFactoryMethod<TR>(Func<IBuildSession, TR> factoryMethod)`

`MethodArgumentTuner<T>.UseTag(object tag)`
`MethodArgumentTuner<T>.UseInjectPointTag()`
`MethodArgumentTuner<T>.AmendWeight(int weight)`

`PropertyArgumentTuner<T>.PropertyArgumentTuner(TuneArgumentRecipient tuneArgumentRecipient)`
`PropertyArgumentTuner<T>.UseTag(object tag)`
`PropertyArgumentTuner<T>.UseInjectPointTag()`
`PropertyArgumentTuner<T>.AmendWeight(int weight)`
