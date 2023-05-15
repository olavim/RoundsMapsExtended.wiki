Map objects are defined by their serializable data representation, and an in-game or editor representation.

```csharp
public class MyObjectData : MapObjectData
{
	public PositionProperty position = new PositionProperty();
}

[MapObject(typeof(MyObjectData))]
public class MyObject : IMapObject
{
	public GameObject Prefab => // Load a prefab from assets, for example

	public void OnInstantiate(GameObject instance)
	{
		// Do something after this map object is spawned
	}
}

// Map objects should be registered separately for the editor
[EditorMapObject(typeof(MyObjectData))]
public class EditorMyObject : MyObject
{
	public override void OnInstantiate(GameObject instance)
	{
		base.OnInstantiate(instance);

		// You probably want your dynamic map objects to stay in place in the editor
		GameObjectUtils.DisableRigidbody(instance);
	}
}
```

In the data representation you define the map object's properties, such as position, size and rotation. Each of the map object's properties must be translateable to and from Unity GameObjects. For example, in the above example the data class has a `PositionProperty` field representing the map object's position. The `PositionProperty` class defines how its value should be translated to a given Unity GameObject, and how a `PositionProperty` should be read from a given GameObject.

How each property is translated might differ substantially between the in-game and editor environments. For example if a map object has a "rotation" property, we might also want to attach some kind of widget to the map object that lets us rotate the map object with our mouse in the editor. For this reason, you must define separate protocols for translating map object properties to/from Unity GameObjects in the in-game and editor environments. Map object properties will be explained in more depth separately.

The map object's in-game and editor representations define a Unity GameObject that should be instantiated for the map object (`IMapObject.Prefab`), and what should be done to it right after instantiation (`IMapObject.OnInstantiate(GameObject instance)`).

The map object's in-game and editor representations are registered with the `MapObject` and `EditorMapObject` attributes. The attributes should be given the data representation class's type as an argument. Classes registered this way must also implement the `IMapObject` interface. MapsExtended will go through all of the loaded assemblies and automatically loads classes with these attributes.

## Map object parts

A map object part is a game object component that defines a selectable part of a map object. Every map object has at least one map object part. An example of a _multipart map object_ (a map object with multiple map object parts) is the rope, which has two map object parts: the start and end anchors.

You must add the [`MapObjectPart`](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/MapObjects/MapObjectPart.cs) component to your map object manually when
- You are creating a multipart map object. You must add the `MapObjectPart` component to each part manually.
- The selectable part of the map object should be some child game object within the map object.

You don't need to add the `MapObjectPart` component manually if your map object's root game object should be the only selectable part.

Good places to add the `MapObjectPart` component are directly in the map object's prefab, or in `IMapObject.OnInstantiate`.

When you click somewhere in the editor, a map object part becomes selected if you click on a collider and the collider's game object has a `MapObjectPart` component. When you add a `MapObjectPart` on a game object, a `BoxCollider2D` is automatically added on the game object if it doesn't already have some `Collider2D` component.

## Next steps

The above section describes the setup in a very high level. We'll delve down to specifics in the following pages:
- [Map object data](Map-objects%3A-data)
- [Map object properties](Map-objects%3A-properties)