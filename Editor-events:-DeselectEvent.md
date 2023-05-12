```csharp
namespace MapsExt.Editor.Events
{
	public class DeselectEvent : IEditorEvent { }
}
```

## Description

Sent before objects are deselected in the editor. The objects about to be deselected can be found in `MapEditor.SelectedObjects`. Any at least partially selected map objects that are about to be deselected can be found in `MapEditor.SelectedMapObjects`.