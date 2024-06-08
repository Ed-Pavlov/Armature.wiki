# Weighted Build Actions and Patterns: Prioritizing Resolution Paths
Armature.Core employs a weighting system to prioritize and guide the selection of build actions and patterns during the dependency injection process. This system assigns numerical weights to different actions and patterns, allowing the framework to make informed decisions when multiple options are available.

## The Role of Weights
Weights play a crucial role in several aspects of Armature.Core:

* Build Action Selection: When multiple build actions can fulfill a dependency request, the one with the highest weight is chosen. This allows you to define fallback mechanisms or prioritize certain actions over others.
* Build Stack Pattern Matching: Build stack patterns also have weights and related behaviour.
* Customizable Priorities: The weighting system is designed to be flexible and customizable. You can define a weight of any rule registration using `Tuners`, adjust the weights of built-in actions and patterns or define your own weights for custom ones.

## Weight Classes and Values
Armature.Core provides two main weight classes:

`WeightOf.BuildStackPattern`: This class defines weights for different types of build stack patterns (e.g., IfFirstUnit, SkipTillUnit, SkipWhileUnit). The values are carefully chosen to ensure that more specific patterns generally have higher weights than more general ones.
`WeightOf.UnitPattern`: This class defines weights for different types of unit patterns (e.g., exact type match, subtype match, open generic match). Similar to build stack patterns, more specific matches typically have higher weights.

The specific weight values can be found in the WeightOf class. You can override these values by inheriting from the WeightOf class and providing your own custom weights.

Example: Prioritizing Constructor Injection
You have a base class `BaseType` with multiple constructors, and several derived classes (`DerivedType1`, `DerivedType2`, etc.). You want to:

* Prioritize a specific constructor for all classes inheriting from BaseType.
* Override this behavior for DerivedType2, using a different constructor based on its parameter types.

```
builder
  .TreatInheritorsOf<BaseType>()
  .UsingInjectionPoints(Constructor.MarkedWithInjectAttribute("primary")); // The rule for all inheritors of the `BaseType`

builder
  .Treat<DerivedType2>() // Override for DerivedType2
  .AmendWeight(100) // increase the weight of this rule by 100
  .UsingInjectionPoints(Constructor.WithParameters<ILogger, IDatabaseConnection>());
```
