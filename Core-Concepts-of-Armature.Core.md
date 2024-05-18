

# Key Concepts at a Glance
Armature.Core introduces several key concepts that form the foundation of its mechanism of building a "Unit".
The following is a brief overview of the core concepts that underpin Armature.Core. Each concept will be explored in greater detail in the subsequent sections.

**Unit**: is an abstraction representing the final product of a build process.

**Unit Id**: is a record struct `UnitId(object? Kind, object? Tag)` used to uniquely identify a Unit.

**Unit Pattern**: is a pattern that matches Unit Ids, determining if a Unit is relevant to a particular build context.

**Build Stack**: A sequence representing the current path of unit construction, with the topmost item being the "Target Unit" under construction.
Different build stacks provide context for how the same unit might be built differently.

**Build Stack Pattern**: is a pattern that matches a part of the Build Stack.

**Build Stack Pattern Trie**: build stack patterns merged into hierarchical structure.

**Build Action**: an actions to be performed during a build session. These actions encompass the specific steps to construct and finalize a unit.

**Build Stage**: a distinct phase in the build process: e.g. Cache, Intercept, Initialize, Aware, Create. Each stage executes relevant build actions to achieve its specific goal.

**Build Session**: the central orchestrator of the build process. It maintains the context of the build, executes the necessary build actions based on the build stack patterns, and manages the resulting built units.

These interconnected concepts work together to create a powerful and adaptable dependency injection framework, allowing for precise control and customization of object creation and management.
