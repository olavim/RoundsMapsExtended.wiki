Action handlers are classes that implement `IActionHandler`. They receive various events that the editor emits, such as select, click, key down, etc.

A typical use-case for an action handler is to draw widgets for a selected map object. For example, the `ScaleProperty` map object property adds a `SizeHandler` component, which draws widgets around the selected map object that lets you resize the map object in the editor.

Here's an example action handler that does nothing useful:

```csharp
public class UselessActionHandler : ActionHandler
{
	public override void OnSelect(bool inGroup)
	{
		UnityEngine.Debug.Log("I got selected!");
	}
}
```

Here the class inherits from the abstract `ActionHandler` class, which is just a convenience class that implements `IActionHandler`. This way you don't need to implement the methods you don't need.

## Best practices

The editor keeps a history of states to implement undo/redo functionality. When it comes to action handlers, it is the developer's responsibility to tell the editor to save the current state to history if you make changes to map objects. If your action handler inherits from `ActionHandler`, this is as simple as calling `this.Editor.TakeSnapshot()` when you want to save the current state. Otherwise you can probably do something like `this.GetComponentInParent<MapEditor>().TakeSnapshot()`.