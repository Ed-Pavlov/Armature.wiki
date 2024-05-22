# InjectAttribute
The InjectAttribute in Armature is a versatile attribute used to explicitly mark members of your classes (constructors, methods, properties, parameters, fields, and events) as injection points. This attribute signals to Armature that these members should be considered for dependency injection during the build process.

# Usage
You can apply the InjectAttribute to any of the supported member types like so:
```
public class MyClass
{
    [Inject]
    public ILogger Logger { get; set; } // Property injection

    [Inject]
    public MyClass([Inject("db")] IDatabaseConnection connection) { } // Constructor and parameter injection
}
```
The attribute can be used with or without a Tag parameter. The Tag is an optional value that can be used to further distinguish injection points and customize injection behavior using Tuners.

# Customizing Injection with Tuners
Armature's Tuner API allows you to define precise rules for how dependencies are injected into members marked with the InjectAttribute. Here are a few examples:

## Filtering by Tag
```
builder
  .Treat<MyClass>()
  .UsingArguments(ForParameter.WithInjectPoint("db").UseValue(new SqlConnection("...")));
```
This tuner targets the constructor parameter of `MyClass` that is marked with the InjectAttribute and has the tag `db`. It instructs Armature to inject a new SqlConnection instance into this parameter.

## Injecting into Specific Properties

```
builder
  .Treat<MyClass>()
  .UsingInjectionPoints(new InjectIntoPropertyByInjectPointId());
```
This tuner adds the rule to inject a dependency into all properties of MyClass marked with `InjectAttribute`.

# Architectural Significance: Isolation and Encapsulation

The `InjectAttribute` is declared in a separate assembly, Armature.Interface. This design decision has important architectural implications.

By separating the attribute into a distinct assembly, Armature ensures that client code using the attribute does not have direct access to the full capabilities of the framework. This promotes a clean separation of concerns and prevents accidental misuse of internal Armature features.