```csharp
namespace MapsExt.Properties
{
	public class AnimationProperty : IProperty
	{
		public AnimationKeyframe[] Keyframes { get; }
	}
}
```

## Description

Makes a map object animatable.

Only properties that implement the `ILinearProperty` interface can be animated.
