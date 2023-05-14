A class that implements `IProperty` represents a map object property. Map object properties are the building blocks of a map object's data representation. Each map object property links a serializable value (or set of values) to some property on the map object's in-game representation.

While a map object property itself is just a set of serializable values, they are accompanied by serializers that define how a given map object property links to a property on some Unity GameObject. The serializers are decoupled from the properties they act on so that you can define separate logic for in-game and editor environments.

Let's create an example property that controls the map object's rigidbody mass:

```csharp
// The class must have a default constructor
public class MassProperty : IProperty
{
	public float mass = 100;
}

[PropertySerializer(typeof(MassProperty))]
public class MassPropertySerializer : IPropertyWriter<MassProperty>
{
	public void WriteProperty(MassProperty property, GameObject target)
	{
		target.GetComponent<Rigidbody2D>().mass = property.mass;
	}
}

[EditorPropertySerializer(typeof(MassProperty))]
public class EditorMassPropertySerializer : MassPropertySerializer, IPropertyReader<MassProperty>
{
	public MassProperty ReadProperty(GameObject instance)
	{
		var property = new MassProperty();
		property.mass = target.GetComponent<Rigidbody2D>().mass;
		return property;
	}
}
```

We created a map object property `MassProperty`, and defined its serializers in the in-game and editor environments.

To link an in-game serializer to the property, we give the serializer the `[PropertySerializer(typeof(MassProperty))]` attribute, and have it implement `IPropertyWriter<MassProperty>`. The in-game serializer doesn't need to know how to read the property from a GameObject.

To also link an editor serializer to the property, we give the serializer the `[EditorPropertySerializer(typeof(MassProperty))]` attribute, and have it implement `IPropertyWriter<MassProperty>` and `IPropertyReader<MassProperty>`. The editor serializer needs to know how to both read and write the property to/from a GameObject.

Classes with these attributes will be automatically registered when MapsExtended is loaded.

This is all you need to create your own map object property in its bare minimum. You can now add this property to your map object's data representation and it will control the map object's rigidbody mass. However, as you might have wondered, the property isn't currently particularly useful. Basically if you add the property to your map object, the map object's mass gets set to `100`, but you have no way of changing the value.

## Next steps
- [Available properties](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjectProperties)
- [Inspector elements](Inspector-elements) will allow you to modify your properties within the editor.
- [Editor events](Editor-events) can be leveraged to create all kinds of custom behaviours in the editor.