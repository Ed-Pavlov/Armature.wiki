# Key Concepts at a Glance
Armature.Core introduces several key concepts that form the foundation of its mechanism of building a "Unit".
The following is a brief overview of the core concepts that underpin Armature.Core. Each concept will be explored in greater detail in the subsequent sections.

**Unit**: is an abstraction representing the final product of a build process.

**Unit Id**: is a record struct `UnitId(object? Kind, object? Tag)` used to uniquely identify a Unit.

**Unit Pattern**: is a pattern that matches Unit Ids, determining if a Unit is relevant to a particular build context. Its logic can be as simple as comparing `Kind` and `Tag`, but also can be more complex. E.g. `CanBeInstantiated` - determines if Unit Id represents a type and instances of this type can be created.

**Build Stack**: A sequence representing the current path of unit construction, with the topmost item being the "Target Unit" under construction.
Different build stacks provide context for how the same unit might be built differently.

**Build Stack Pattern**: is a pattern that matches a part of the Build Stack.

**Build Stack Pattern Tree**: build stack patterns merged into hierarchical structure.

**Build Action**: an actions to be performed during a build session. These actions encompass the specific steps to construct and finalize a unit.

**Build Stage**: a distinct phase in the build process: e.g. Cache, Intercept, Initialize, Aware, Create. Each stage executes relevant build actions to achieve its specific goal.

**Build Session**: the central orchestrator of the build process. It maintains the context of the build, executes the necessary build actions based on the build stack patterns, and manages the resulting built units.

**Builder**: serves as a convenient container for grouping and managing the various components needed for the dependency injection process. It provides a simplified interface for configuring and executing build operations, streamlining the creation of complex object graphs.

**Tag**: distinguishing Units with additional metadata.

These interconnected concepts work together to create a powerful and adaptable dependency injection framework, allowing for precise control and customization of object creation and management.

Now, let's delve into the most complex concepts in detail. For our examples, we'll use the instantiation of a class instance and its dependencies.

# Build Stack
A Build Stack in Armature.Core is a dynamic, ordered sequence of Units representing the current path of dependency resolution. It serves as a contextual snapshot of the build process, guiding how Armature should create and assemble objects.

The topmost item on the stack is the Target Unit, the unit currently being constructed by Armature. The remaining units in the stack form the context for this construction. This context is crucial as it influences how dependencies are resolved and injected.

## Example: Building an IFoo Instance

Consider a scenario where you request an instance of an interface IFoo. Armature might resolve this request by creating an instance of a concrete class FooImpl. However, FooImpl might itself depend on an interface IBar, which is then resolved to BarImpl. This process forms a build stack:

`IFoo ⇒ FooImpl ⇒ IBar ⇒ BarImpl`

In this stack:

`BarImpl` is the Target Unit (currently being built).
`IBar`, `FooImpl`, and `IFoo` provide the context for building `BarImpl`.

## Contextual Variations

The same unit might be built differently depending on the context. For example, consider another build stack:

`IBaz ⇒ BazImpl ⇒ IBar ⇒ BarImpl`

Here, `BarImpl` is again the Target Unit, but the context is different due to the presence of `IBaz` and `BazImpl`. This might lead to `BarImpl` being constructed with different dependencies or configurations compared to the previous example.

Furthermore, the same request could result in a completely different unit being built in another context:

`IQux ⇒ QuxImpl ⇒ IBar ⇒ OtherBar`

In this case, the context leads to the creation of OtherBar instead of BarImpl to satisfy the dependency on IBar.

# Build Stack Pattern
A Build Stack Pattern in Armature.Core can be thought of as a parser. It receives a sequence of Unit Ids as input, and if the pattern matches part of the Build Stack, it can either pass the remaining Build Stack to subsequent patterns or provide a build action to be executed.

Currently, Armature.Core implements only three build stack patterns covering most scenarious: `IfFirstUnit`, `SkipTillUnit`, and `SkipWhileUnit`.
You can create your own patterns with logic of any complexity.

## Pattern Evaluation
Let's illustrate how Build Stack Patterns work in practice using the Build Stack from our previous example: `IFoo ⇒ FooImpl ⇒ IBar`.  In this scenario, Armature is in the process of building a dependency for an instance of `FooImpl`

Consider the following set of Build Stack Patterns:
```
Pattern 1:
IfFirstUnit is IBar
  SkipTillUnit is FooImpl
     IfFirstUnit is IFoo: call Build Action create BarImpl

Pattern 2:
IfFirstUnit is IBar
  SkipTillUnit is QuxImpl: call Build Action create OtherBar
```
Pattern 1:

The `IfFirstUnit is IBar` condition is met because `IBar` is the topmost unit. Pass the rest of the Build Stack further.
The `SkipTillUnit is FooImpl` condition is also met. Pass the rest of the Build Stack further.
The final `IfFirstUnit is IFoo` condition is met since IFoo is the next unit. No further patterns and contains a Build Action.

Pattern 2:

The first condition, `IfFirstUnit is IBar` is met.
However, the child node `SkipTillUnit is QuxImpl` fails to find a match in the build stack.
As a result, this pattern does not match the build stack and does not return any Build Action.

## Build Stack Pattern Trees
As demonstrated in the previous example, multiple Build Stack Patterns can share common initial conditions. This presents an opportunity for optimization by merging these patterns into a tree structure.

Let's take the previous example.
These two sequences can be merged into a single tree where the common `IfFirstUnit is IBar` condition forms the root node. This tree structure not only reduces redundancy but also enables efficient traversal during pattern matching.
```
IfFirstUnit is IBar
  SkipTillUnit is FooImpl
     IfFirstUnit is IFoo: call Build Action create BarImpl
  SkipTillUnit is QuxImpl: call Build Action create OtherBar
```

Armature maintains a collection of such trees, to store and organize all the rules for building units. When a build request is made, Armature traverses these trees, starting from the root, and evaluates the conditions at each node against the current build stack.

# Build Actions: The Workhorses of Building a Unit
In Armature.Core, Build Actions are the fundamental units of work that perform the actual construction and configuration of objects during the dependency injection process. They encapsulate the specific steps needed to create, inject dependencies into, and finalize the desired object.

## The IBuildAction Interface
The IBuildAction interface defines the contract for all build actions. It consists of two methods:

`Process(IBuildSession buildSession)`: this method is called during the main build phase to perform the core actions required to create or modify the target unit. For example, a build action might instantiate a new object, inject its dependencies, or set its properties.

`PostProcess(IBuildSession buildSession)`: this method is called after the main build phase, allowing for finalization or post-processing of the unit. This might involve tasks such as registering the unit with a container, subscribing it to events, or performing any other necessary cleanup.

# Build Session: Orchestrating the Build Process
The Build Session is the central conductor of the building a Unit process in Armature.Core. It serves as a contextual container, encapsulating the state and logic required to construct a requested unit and its dependencies.

* It stores the current build stack, which tracks the chain of dependencies being resolved. It also holds any relevant configuration settings or parameters for the build process.
* It uses the build stack and the provided build stack pattern trees to identify the appropriate build actions for constructing the requested unit.
* It orchestrates the execution of the gathered build actions in the defined build stages.

# Build Stage
The execution order of found Build Actions is determined by their assigned build stage. The `Process` method of each build action is executed in the order of the Build Stages. Afterward, the `PostProcess` method of each Build Action is executed in reverse order.

**Example**

Build Stages: `Cache ⇒ Initialize ⇒ Create`

Build a Unit: first call
```
CacheBuildAction.Process ⇒ InitializeBuildAction.Process ⇒ CreateBuildAction.Process
   does nothing                       does nothing               creates an instance

CacheBuildAction.PostProcess ⇐ InitializeBuildAction.PostProcess ⇐ CreateBuildAction.PostProcess
   cache created instance         inject dependencies                  does nothing
```

Build a Unit: second call
```
CacheBuildAction.Process ⇏ further Build Actions are not called, due to result is alredy set
returns cached instance

CacheBuildAction.PostProcess
   does nothing

```
# Building a Unit Altogether

```
B ⇒ u ⇒ i ⇒ l ⇒ d ⇒ S ⇒ t ⇒ a ⇒ c ⇒ k
  Build
    Stack
      Pattern
	Tree
	  ↪ Cache:      CacheBuildAction
	    Intercept:  SubscribeEventsBuildAction
            Initialize: InjectToPropertyBuildAction
            Create:     CreateWithFactoryMethodBuildAction
 Process    ⇒    Process    ⇒    Process    ⇒ Process |
PostProcess ⇐ PostProcess ⇐ PostProcess ⇐ PostProcess ↵
```

# Builder
A Builder encapsulates the following key elements:

* Build Stack Pattern Tree: This is the heart of the configuration, containing the rules and patterns that determine how dependencies are resolved and injected.
* Build Stages: This defines the sequence of phases in the build process, ensuring that each action is performed at the appropriate time.
* Parent Builders (Optional): If the builder cannot fulfill a dependency request, it delegates it to parent builders, enabling hierarchical dependency resolution.

## Creating and Configuring a Builder

```
var builder = new Builder("Global scope container", BuildStage.Cache, BuildStage.Initialize, BuildStage.Create);
builder.Treat<IFoo>().AsCreated<FooImpl>()
builder.Treat<BarImpl>().AsIs();
```

## Building Units
Once configured, the builder can be used to build units:

```
var foo = builder.BuildUnit(new UnitId(typeof(IFoo)));

var collecion = builder.BuildAllUnits(new UnitId(typeof(IEnumerable<MyItem>)));
```

## Parent Builders
If a builder cannot resolve a dependency, it can delegate the task to its parent builders. This allows for complex dependency graphs where different layers of tiers of the application may be configured with different builders.

```
var globalScope = new Builder("Global scope", ...);
...
var dalScope = new Builder("Dal scope", ..., globalScope);

```

## Multiple Parent Builders
It's allowed to have more then one parent builder. When a builder has multiple parent builders, it will try to resolve a dependency by querying each parent in the order they were specified during the builder's creation. If one parent builder cannot resolve the dependency, the next parent is consulted, and so on.

```
var globalScope = new Builder("Global scope", ...);
var dalScope = new Builder("Dal scope", ..., globalScope);
var guiGlobalScope = new Builder("GUI global scope", ..., globalScope);
...
var acmeViewScope = new Builder("Acme view scope", ..., dalScope, guiGlobalScope);
```

# Tag
In Armature, a Tag is an optional piece of metadata that can be associated with a UnitId to further differentiate units within the dependency injection process. While the Kind of a UnitId (typically its type or interface) is the primary means of identification, Tags provide an additional layer of specificity.

Let's get away for a moment from the fact that Armature.Core is a universal mechanism for building everything, and consider the purpose of tags on the example of a classic dependency injection.

## Why Use Tags?
Tags are particularly useful in scenarios where you need to distinguish between multiple implementations of the same interface or type. For example, you might have two different implementations of a logging interface, one for development and one for production. By assigning different tags to these implementations, you can easily instruct Armature to inject the appropriate one based on the current environment.

## How Tags Work
A Tag can be any object. It is stored as part of the UnitId struct, alongside the Kind. When resolving dependencies, Armature considers both the Kind and the Tag to determine the most suitable unit to inject.
