```csharp
namespace MapsExt.Properties
{
	public class RotationProperty : ValueProperty<float>, ILinearProperty<RotationProperty>
	{
		public override float Value { get; }
	}
}
```

## Description

Represents the rotation, or angle, of a map object along the Z-axis.

## Features

- [x] Supports animation.
- [x] Adds a widget on top of the map object which can be used to rotate it with the mouse in the editor.
