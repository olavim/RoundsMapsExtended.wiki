Inspector elements define how a property should be drawn in the editor inspector window. An inspector element is a class that implements the `IInspectorElement` interface.

Defining an inspector element for your map object property is heavily recommended, but not mandatory. While you can draw convenient widgets using action handlers, they are very situational and it usually doesn't make sense to add needless clutter in the editor, especially if same level of convenience can be attained with an inspector element.

Let's continue with our previous example map object property `MassProperty` and implement an inspector element for it from the ground up:

```csharp
// An inspector element is created when a map object is selected, and destroyed when it's deselected
[InspectorElement(typeof(MassProperty))]
public class MassElement : IInspectorElement
{
	private InspectorContext context;
	private InputField input;

	// Called once when a map object is selected. Prefer initialization here instead of constructor.
	public GameObject Instantiate(InspectorContext context)
	{
		/* The context includes references to the current inspector target (the selected map object)
		 * and the map editor.
		 */
		this.context = context;

		var prefab = // Load your prefab from assets or something
		var instance = GameObject.Instantiate(prefab);

		// Let's assume the prefab has an InputField component
		this.input = instance.GetComponent<InputField>();
		this.input.onValueChanged.AddListener(this.OnInputChanged);

		return instance;
	}

	// Called on every Update
	public void OnUpdate()
	{
		this.input.onValueChanged.RemoveListener(this.OnInputChanged);

		// Set input text to current mass value without invoking the change event.
		// In our example this isn't really needed since the mass cannot be changed outside the inspector.
		float newMass = this.context.InspectorTarget.GetProperty<MassProperty>().mass;
		this.input.text = newMass.ToString();

		this.input.onValueChanged.AddListener(this.OnInputChanged);
	}

	private void OnInputChanged(string str)
	{
		if (float.TryParse(str, out float mass))
		{
			var property = new MassProperty();
			property.mass = mass;
			this.context.InspectorTarget.SetProperty(property);

			this.context.Editor.TakeSnaphot();
		}
	}
}
```

Now if we select our map object in the editor, we can see our property in the inspector window!

I realize the "Load your prefab from assets or something" comment is a bit of a "draw the rest of the owl" remark. In practice you would create the prefab in Unity and then add it as an assetbundle to your mod, and load it here. I can't really _code_ a good example. To test your element in Unity, add it as a child to a GameObject with:

* `VerticalLayoutGroup` component
  * No padding
  * No spacing
  * Child alignment: Upper Left
  * Child Controls Size: Width and Height
  * Child Force Expand: Width

In the example we used weird methods: `GameObject.SetProperty<TProp>(TProp property)` and `GameObject.GetProperty<TProp>()`. These are extension methods added by MapsExtended for convenience when working with map object properties. Utility methods etc. will be explained in a separate page, but to put it simply: `SetProperty` takes a property and writes it onto the GameObject as defined by the property's serializer, and similarly `GetProperty` reads the property. As mentioned previously, a map object's data representation cannot have two members with the same map object property type, which makes the `SetProperty` and `GetProperty` methods unambiguous.

We also called `this.Context.Editor.TakeSnapshot()`. See **Best practices** below for an explanation.

## A more practical implementation using built-in helper classes

Since our property is basically a glorified `float` value, it would make sense to just draw a slider or something in the inspector window. Most of the heavy lifting is done by the included `FloatElement`, so our implementation can be simplified to

```csharp
[InspectorElement(typeof(MassProperty))]
public class MassElement : FloatElement
{
	public MassElement() : base("Mass", 0, 100) { }

	protected override void OnChange(float mass, ChangeType changeType)
	{
		if (changeType == ChangeType.Change || changeType == ChangeType.ChangeEnd)
		{
			var property = new MassProperty();
			property.mass = mass;
			this.Context.InspectorTarget.WriteProperty(property);
		}

		if (changeType == ChangeType.ChangeEnd)
		{
			this.Context.Editor.TakeSnaphot();
		}
	}

	protected override float GetValue() => this.Context.InspectorTarget.ReadProperty<MassProperty>().mass;
}
```

The available built-in inspector element bases will be listed separately.

## Best practices

The editor keeps a history of states to implement undo/redo functionality. When it comes to inspector elements, it is the developer's responsibility to tell the editor to save the current state to history if you make changes to map objects. If your inspector element inherits from `InspectorElement`, this is as simple as calling `this.Context.Editor.TakeSnapshot()` when you want to save the current state.