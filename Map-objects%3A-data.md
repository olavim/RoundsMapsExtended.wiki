A class inheriting from `MapObjectData` represents a map object in its pure data format. When a map is saved to file, all map objects are first converted to their data formats from which they can be written to and read from a file.

Classes inheriting from `MapObjectData` consist of reusable map object properties, which are classes implementing the `IProperty` interface (not to be confused with C# class properties). Map object properties are composable pieces that define their own rules on how they should be written to and read from Unity GameObjects. For example `PositionProperty` translates its value to and from `someGameObject.transform.position`.

Map object data classes are themselves very simple, and there is little to talk about. Here is an example of a simple map object data class that represents an object with a position, scale, and rotation:

```csharp
// The class must have a default constructor
public class MyObjectData : MapObjectData
{
	public PositionProperty position = new PositionProperty();
	public ScaleProperty scale = new ScaleProperty();
	public RotationProperty rotation = new RotationProperty();
}
```

If position, scale, and rotation is all you need to represent your map object, then your data class can simply inherit the `SpatialMapObjectData` class, which also makes the map object animatable.

## Two properties of the same type are not allowed

A map object data class **cannot** have two map object properties of the same type.

```csharp
public class MyObjectData : MapObjectData
{
	// Not allowed: two properties of the same type
	public PositionProperty position1 = new PositionProperty();
	public PositionProperty position2 = new PositionProperty();
}

public class MyPositionProperty : PositionProperty { }

public class MyObjectData2 : MapObjectData
{
	// Allowed.
	// Note that the serializers of `PositionProperty` are not inherited on `MyPositionProperty`!!
	public PositionProperty position1 = new PositionProperty();
	public MyPositionProperty position2 = new MyPositionProperty();
}
```

The property type should signify the exact property you are referring to. If your data class should have a "position1" and "position2" that are conceptually independent of each other, then you should also make your custom properties `Position1Property` and `Position2Property`. Implementation isn't difficult in practice since you can just inherit from the existing classes that `PositionProperty` uses.

If, in this example, "position1" and "position2" are somehow related to each other, then you should might consider creating just a single property containing the two positions. The advantage of this technique is the ability to have just a single inspector element controlling the two positions.

## Notes on serialization

The project uses the [Odin serializer](https://odininspector.com/odin-serializer) to serialize map objects to/from files. Your data classes do not need the `[Serializable]` attribute, but you should assume Unity's serialization rules are otherwise followed.

### What is or isn't serialized

Here's a quick cheat sheet:

```csharp
public class MyObjectData : MapObjectData
{
	// Serialized
	public int publicField;

	// Non-public fields are not serialized by default
	private int privateField;
	internal int internalField;
	protected int protectedField;

	// Non-public fields are serialized if they have [SerializeField]
	[SerializeField] private int privateFieldWithAttribute;
	[SerializeField] internal int internalFieldWithAttribute;
	[SerializeField] protected int protectedFieldWithAttribute;

	// Properties are never serialized
	public int PublicProperty { get; set; }
	private int PrivateProperty { get; set; }
}
```

### Notes on constructor and field initializers

When Odin reads your data class from file, it does not call the class's constructor or field initializers. These _are_ called when you, for example, spawn a new map object in the editor. If your data class needs to initialize unserialized data on creation, duplicate your initialization logic in `MapObjectData.OnAfterDeserialize`:


```csharp
public class MyObjectData : MapObjectData
{
	// ...
	
	private int randomId;

	public MyObjectData()
	{
		this.Init();
	}

	protected override void OnAfterDeserialize()
	{
		this.Init();
	}

	private void Init()
	{
		this.randomId = Random.Range(0, 100);
	}
}
```