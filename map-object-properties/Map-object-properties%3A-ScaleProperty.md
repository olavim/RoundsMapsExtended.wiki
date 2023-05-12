```csharp
namespace MapsExt.Properties
{
	public class ScaleProperty : ValueProperty<Vector2>, ILinearProperty<ScaleProperty>
	{
		public override Vector2 Value { get; }
	}
}
```

## Description

Represents a 2D scale of a map object.

## Features

- [x] Supports animation.
- [x] Adds widgets around the map object which can be used to resize it with the mouse in the editor.
