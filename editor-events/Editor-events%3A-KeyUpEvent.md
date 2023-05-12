```csharp
namespace MapsExt.Editor.Events
{
	public class KeyUpEvent : IEditorEvent
	{
		public KeyCode Key { get; }
	}
}
```

## Description

Sent when a key is released in the editor.