Map objects are defined by their serializable data representation, and an in-game (or editor) representation.

```csharp
public class MyObjectData : MapObjectData
{
	public PositionProperty position = new PositionProperty();
}

[MapObject(typeof(MyObjectData))]
public class MyObject : IMapObject
{
	public GameObject Prefab
	{
		get
		{
			// Load a prefab from assets, for example
		}
	}

	public void OnInstantiate(GameObject instance)
	{
		// Do something after this map object is spawned
	}
}
```

In the data representation you define the map object's properties, such as position, size and rotation. Each of the map object's properties must be translateable to and from Unity GameObjects. For example, in the above example the data class has a `PositionProperty` field representing the map object's position. The `PositionProperty` class defines how its value should be translated to a given Unity GameObject, and how a `PositionProperty` should be read from a given GameObject.

How each property is translated might differ substantially between the in-game and editor environments. For example if a map object has a "rotation" property, we might also want to attach some kind of widget to the map object that lets us rotate the map object with our mouse in the editor. For this reason, you must define separate protocols for translating map object properties to/from Unity GameObjects in the in-game and editor environments.

The map object's in-game representation defines a Unity GameObject that should be instantiated for the map object, and what should be done to it right after instantiation.

## Next steps

The above section describes the setup in a very high level. We will delve down to specifics in the following pages.