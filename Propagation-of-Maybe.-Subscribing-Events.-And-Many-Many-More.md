# Extending Armature: The Power of Custom Build Actions and Tuners
Armature's extensibility shines when dealing with specialized scenarios or integrating with external libraries. The framework's core design allows developers to seamlessly incorporate custom build actions and tuners, effectively expanding Armature's capabilities without modifying its core codebase. This opens up a world of possibilities, from handling specific data types (like the Maybe monad in the provided example) to integrating with event systems or implementing complex conditional logic.


## Maybe Monad Integration: A Case Study

Below you find the code example showcases how to extend Armature to work with the Maybe monad, a construct used to represent optional values. This is achieved by introducing two custom build actions (`BuildMaybe`, `BuildMaybeAction<T>`) and a custom tuner extension method (`TreatMaybeValue`).

* **`BuildMaybe`:** This build action handles the construction of `Maybe<T>` instances by attempting to build the underlying value of type `T`. If the value can be built, it's wrapped in a `Maybe`; otherwise, a `Maybe.Nothing` instance is returned.

* **`BuildMaybeAction<T>`:**  This build action specifically targets `Maybe<T>` dependencies. It attempts to build the underlying `T` value and wraps it in a `Maybe`. If the build fails, a `MaybeIsNothingException` is thrown, which is then caught and handled by returning `Maybe<T>.Nothing`.

* **`TreatMaybeValue<T>`:** This extension method simplifies the configuration process by creating a build stack pattern that specifically matches `Maybe<T>` units and applies the appropriate `BuildMaybeAction<T>`.

## Seamless Integration with Armature.Core

The elegance of this approach lies in its seamless integration with Armature.Core's existing mechanisms. The custom build actions and tuners adhere to Armature's established interfaces and conventions, making them feel like natural extensions of the framework. This allows you to leverage Armature's powerful build stack patterns, build stages, and other features when working with specialized types like the Maybe monad.

## Beyond Maybe: Unlocking Unlimited Possibilities

The same principles used for Maybe integration can be applied to countless other scenarios. You could create custom build actions and tuners to:

*   **Integrate with event systems:** Automate event subscription during dependency injection.
*   **Implement conditional logic:** Build different objects based on runtime conditions or configuration settings.
*   **And much more:** The possibilities are limited only by your imagination and the needs of your projects.

Armature's extensibility empowers you to adapt the framework to your specific requirements, making it a versatile and powerful tool for managing dependencies in your .NET applications.


```
#nullable enable
using BeatyBit.Armature.Core;
using BeatyBit.Armature.Sdk;

namespace Tests.Extensibility.MaybePropagation.Implementation;

public class BuildMaybe : IBuildAction
{
  private object? _tag;

  public BuildMaybe(object? tag) => _tag = tag;

  public void Process(IBuildSession buildSession)
  {
    var maybeType = buildSession.Stack.TargetUnit.GetUnitType();
    var valueType = maybeType.GenericTypeArguments[0];

    var buildResult = buildSession.BuildUnit(Unit.Of(valueType, _tag));

    if(buildResult.HasValue)
    {
      var constructor = maybeType.GetConstructor(new[] {valueType})!;
      var maybe       = constructor.Invoke(new[] {buildResult.Value});
      buildSession.BuildResult = new BuildResult(maybe);
    }
  }

  public void PostProcess(IBuildSession buildSession) { }
}

/// <summary>
/// Builds <typeparamref name="T" /> and wraps it into <see cref="Maybe{T}" />
/// </summary>
internal class BuildMaybeAction<T> : IBuildAction
{
  private readonly Guid _uniqueTag;

  public BuildMaybeAction(Guid uniqueTag) => _uniqueTag = uniqueTag;

  public void Process(IBuildSession buildSession)
  {
    try
    {
      var result = buildSession.BuildUnit(Unit.Of(typeof(T), _uniqueTag));

      if(!result.HasValue) throw new InvalidOperationException();

      buildSession.BuildResult = new BuildResult(((T) result.Value).ToMaybe());
    }
    catch(MaybeIsNothingException)
    {
      buildSession.BuildResult = new BuildResult(Maybe<T>.Nothing);
    }
  }

  public void PostProcess(IBuildSession buildSession) { }

  public override string ToString() => GetType().GetShortName();
}

public static class Extension
{
  /// <summary>
  /// Specifies what unit should be built to fill <see cref="Maybe{T}" /> value.
  /// </summary>
  public static IBuildingTuner<T> TreatMaybeValue<T>(this IBuildingTuner<Maybe<T>> buildingTuner)
  {
    var tuner = (ITuner) buildingTuner;

    var uniqueTag = Guid.NewGuid();
    tuner.Apply().UseBuildAction(new BuildMaybeAction<T>(uniqueTag), BuildStage.Create);

    var unitPattern = new UnitPattern(typeof(T), uniqueTag);

    IBuildStackPattern CreateNode() => new IfFirstUnit(unitPattern, WeightOf.UnitPattern.ExactTypePattern + WeightOf.BuildStackPattern.IfFirstUnit);

    return new BuildingTuner<T>(tuner, CreateNode, unitPattern);
  }

  /// <summary>
  /// Specifies that value from built <see cref="Maybe{T}" /> should be used as a unit.
  /// </summary>
  public static IBuildingTuner<T> AsMaybeValueOf<T>(this IBuildingTuner<T> buildingTuner)
  {
    var tuner = (ITuner) buildingTuner;
    tuner.Apply().UseBuildAction(new GetMaybeValueBuildAction<T>(), BuildStage.Initialize);
    return buildingTuner;
  }
}

/// <summary>
/// Uses <see cref="Maybe{T}.Value" /> as a build unit
/// </summary>
public class GetMaybeValueBuildAction<T> : IBuildAction
{
  public void Process(IBuildSession buildSession) { }

  public void PostProcess(IBuildSession buildSession)
  {
    var result = buildSession.BuildResult;

    if(!result.HasValue)
      throw new ArmatureException(string.Format("Can't build value of {0}", typeof(Maybe<T>)));

    var maybe = (Maybe<T>) result.Value;

    if(maybe.HasValue)
      buildSession.BuildResult = new BuildResult(maybe.Value);
    else
      throw new MaybeIsNothingException();
  }

  public override string ToString() => GetType().GetShortName();
}

public class Maybe<T>
{
  public static readonly Maybe<T> Nothing = new();

  private Maybe() { }

  public Maybe(T value)
  {
    Value    = value;
    HasValue = true;
  }

  public bool HasValue { get; }
  public T    Value    { get; }
}

public static class Maybe
{
  public static Maybe<T> ToMaybe<T>(this T value) => new(value);
}

/// <summary>
/// Is used by <see cref="GetMaybeValueBuildAction{T}" /> and <see cref="Extension.AsMaybeValueOf{T}" /> to indicate that there is no value in created
/// <see cref="Maybe{T}" />.
/// </summary>
public class MaybeIsNothingException : Exception { }

namespace Tests.Extensibility.MaybePropagation.TestData
{
  internal class Section { }

  internal interface IReader
  {
    Section Section { get; }
  }

  internal class Reader : IReader
  {
    public Reader(Section section) => Section = section;
    public Section Section { get; }
  }

  internal class Reader1 : IReader
  {
    public const string InjectPointId = "SectionType";

    public Reader1([Inject(InjectPointId)] Section section) => Section = section;
    public Section Section { get; }
  }
}

namespace Tests.Extensibility.MaybePropagation
{
  public class AsMaybeValueOfTest
  {
    [Test]
    public void should_build_maybe()
    {
      var builder = CreateTarget();

      builder.Treat<Maybe<Section>>().AsInstance(new Section().ToMaybe());

      builder
       .Treat<Maybe<IReader>>() // IfFirst<Maybe<IReader>> -> BuildAction build IReader.ToMaybe
       .TreatMaybeValue()       //   IfFirst<IReader>
       .AsCreated<Reader>();    //                     -> BuildAction new Reader

      builder
       .Building<Reader>() // IfFirst<Section>
       .Treat<Section>()   //   SkipTill<Reader>   -> Redirect<Maybe<Section>>
       .AsMaybeValueOf()   //                       -> BuildResult.Value as Maybe .Value | throw
       .As<Maybe<Section>>();

      var actual = builder.Build<Maybe<IReader>>()!;

      // --assert
      actual.Should().NotBeNull();
      actual.HasValue.Should().BeTrue();
      actual.Value.Section.Should().NotBeNull();
    }

    [Test]
    public void should_build_maybe_nothing_if_dependency_is_nothing()
    {
      var builder = CreateTarget();

      builder.Treat<Maybe<Section>>().AsInstance(Maybe<Section>.Nothing);

      builder
       .Treat<Maybe<IReader>>()
       .TreatMaybeValue()
       .AsCreated<Reader>();

      builder.Building<Reader>().Treat<Section>().AsMaybeValueOf().As<Maybe<Section>>();

      var actual = builder.Build<Maybe<IReader>>()!;

      // --assert
      actual.Should().NotBeNull();
      actual.HasValue.Should().BeFalse();
    }

    [Test]
    public void should_not_build_maybe_if_dependency_cant_be_built()
    {
      var builder = CreateTarget();

      builder
       .Treat<Maybe<IReader>>()
       .TreatMaybeValue()
       .AsCreated<Reader>();

      builder.Building<Reader>().Treat<Section>().AsMaybeValueOf().As<Maybe<Section>>();

      Action actual = () => builder.Build<Maybe<IReader>>();

      // --assert
      actual.Should().ThrowExactly<ArmatureException>();
    }

    [Test]
    public void should_build_maybe_use_tag_for_dependency()
    {
      var builder = CreateTarget();

      const string tag = "tag";
      builder.Treat<Maybe<Section>>(tag).AsInstance(new Section().ToMaybe());

      builder
       .Treat<Maybe<IReader>>()
       .TreatMaybeValue()
       .AsCreated<Reader>();

      builder.Building<Reader>().Treat<Section>().AsMaybeValueOf().As<Maybe<Section>>(tag);

      var actual = builder.Build<Maybe<IReader>>()!;

      // --assert
      actual.HasValue.Should().BeTrue();
      actual.Value.Section.Should().NotBeNull();
    }

    [Test]
    public void should_build_maybe_use_inject_point_id_as_tag_for_dependency()
    {
      var builder = CreateTarget();

      const string tag = Reader1.InjectPointId;
      builder.Treat<Maybe<Section>>(tag).AsInstance(new Section().ToMaybe());

      builder
       .Treat<Maybe<IReader>>()
       .TreatMaybeValue()
       .AsCreated<Reader1>()
       .UsingArguments(ForParameter.OfType<Section>().UseInjectPointTag());

      builder
       .Building<Reader1>()
       .Treat<Section>(ServiceTag.Any)
       .AsMaybeValueOf()
       .As<Maybe<Section>>(ServiceTag.Propagate);

      var actual = builder.Build<Maybe<IReader>>()!;

      // --assert
      actual.HasValue.Should().BeTrue();
      actual.Value.Section.Should().NotBeNull();
    }

    private static Builder CreateTarget()
      => new("test", BuildStage.Cache, BuildStage.Initialize, BuildStage.Create)
         {
           // inject into constructor
           new IfFirstUnit(new IsConstructor())
            .UseBuildAction(Static.Of<GetConstructorWithMaxParametersCount>(), BuildStage.Create),
           new IfFirstUnit(new IsParameterInfoArray())
            .UseBuildAction(new BuildMethodArgumentsInDirectOrder(), BuildStage.Create),
           new IfFirstUnit(new IsParameterInfo())
            .UseBuildAction(Static.Of<BuildArgumentByParameterType>(), BuildStage.Create)
         };
  }
}

namespace Tests.Extensibility.MaybePropagation
{
  public class TreatMaybeValueTest
  {
    [Test]
    public void new_test()
    {
      var builder = CreateTarget();

      builder.AddNode(
        new IfFirstUnit(new IsGenericOfDefinition(typeof(Maybe<>), ServiceTag.Any), WeightOf.BuildStackPattern.IfFirstUnit)
         .UseBuildAction(new BuildMaybe(null), BuildStage.Create));

      builder.Treat<Section>().AsInstance(new Section());

      builder
       .Treat<IReader>()
       .AsCreated<Reader>();


      var actual = builder.Build<Maybe<IReader>>()!;

      // --assert
      actual.HasValue.Should().BeTrue();
      actual.Value.Should().BeOfType<Reader>();
    }

    [Test]
    public void should_build_maybe()
    {
      var builder = CreateTarget();

      builder.Treat<Section>().AsInstance(new Section());

      // Maybe<IReader> -> Create(IReader, guid)
      // IReader, guid -> Redirect(Reader, null)
      // Reader, null
      //   Maybe<IReader> -> Create

      builder
       .Treat<Maybe<IReader>>()
       .TreatMaybeValue()
       .AsCreated<Reader>();

      var actual = builder.Build<Maybe<IReader>>();

      // --assert
      actual.HasValue.Should().BeTrue();
    }

    [Test]
    public void should_not_build_maybe_if_dependency_cant_be_built()
    {
      var builder = CreateTarget();

      // --act
      builder
       .Treat<Maybe<IReader>>()
       .TreatMaybeValue()
       .AsCreated<Reader>();

      Action actual = () => builder.Build<Maybe<IReader>>();

      // --assert
      actual.Should().ThrowExactly<ArmatureException>();
    }

    private static Builder CreateTarget()
      => new("test", BuildStage.Cache, BuildStage.Create)
         {
           new IfFirstUnit(new IsConstructor())
            .UseBuildAction(Static.Of<GetConstructorWithMaxParametersCount>(), BuildStage.Create),
           new IfFirstUnit(new IsParameterInfoArray())
            .UseBuildAction(new BuildMethodArgumentsInDirectOrder(), BuildStage.Create),
           new IfFirstUnit(new IsParameterInfo())
            .UseBuildAction(Static.Of<BuildArgumentByParameterType>(), BuildStage.Create)
         };
  }
}
```
