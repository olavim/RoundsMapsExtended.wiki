```csharp
namespace MapsExt.Editor.Events
{
	public class KeyDownEvent : IEditorEvent
	{
		public KeyCode Key { get; }
	}
}
```

## Description

Sent when a key is pressed in the editor.