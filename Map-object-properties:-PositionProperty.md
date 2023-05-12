```csharp
namespace MapsExt.Properties
{
	public class PositionProperty : ValueProperty<Vector2>, ILinearProperty<PositionProperty>
	{
		public override Vector2 Value { get; }
	}
}
```

## Description

Represents a 2D position of a map object.

## Features

- [x] Supports animation
- [x] Makes the map object movable with mouse and keyboard (arrow keys) in the editor.
