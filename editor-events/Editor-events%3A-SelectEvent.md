```csharp
namespace MapsExt.Editor.Events
{
	public class SelectEvent : IEditorEvent { }
}
```

## Description

Sent after objects are selected in the editor. The objects that were selected can be found in `MapEditor.SelectedObjects`. Map objects that are at least partially selected can be found in `MapEditor.SelectedMapObjects`.