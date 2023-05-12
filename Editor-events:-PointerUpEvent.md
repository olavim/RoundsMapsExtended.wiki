```csharp
namespace MapsExt.Editor.Events
{
	public class PointerUpEvent : IEditorEvent { }
}
```

## Description

Sent when the pointer (usually the left mouse button) is released anywhere in the editor. Unlike the `PointerDownEvent`, this event is fired even if the pointer is not on top of an object.