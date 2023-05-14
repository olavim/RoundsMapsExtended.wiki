You can subscribe to the `MapEditor.EditorEvent` event to receive notifications about various editor events, such as when a map object is selected/deselected or copied, etc.

A typical technique used in MapsExtended is to use event handlers to draw widgets for a selected map object. For example, the [`ScaleProperty`](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/MapObjectProperties/EditorScaleProperty.cs) property adds a [`SizeHandler`](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/EditorEventHandlers/SizeHandler.cs) event handler component, which draws widgets around the map object when it's selected that lets you resize it in the editor.

- [Available event handlers](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/EditorEventHandlers)
- [Available events](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/EditorEvents)
