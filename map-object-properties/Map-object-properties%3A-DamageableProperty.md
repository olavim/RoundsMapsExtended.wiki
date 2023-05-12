```csharp
namespace MapsExt.Properties
{
	public class DamageableProperty : ValueProperty<bool>
	{
		public override bool Value { get; }
	}
}
```

## Description

Signifies if a damageable map object can be damaged by other map objects (such as saws).

If the property is set to `false`, disables collision with the map object and a `DamageBox`.

## Features

- [ ] Supports animation.
