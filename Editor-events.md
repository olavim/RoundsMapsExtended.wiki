You can subscribe to the `MapEditor.EditorEvent` event to receive notifications about various editor events, such as when a map object is selected/deselected or copied, etc.

A typical technique used in MapsExtended is to use event handlers to draw widgets for a selected map object. For example, the `ScaleProperty` property adds a `SizeHandler` component, which draws widgets around the map object when it's selected that lets you resize it in the editor.

## List of events

* [CopyEvent](Editor-events%3A-CopyEvent)
* [PasteEvent](Editor-events%3A-PasteEvent)
* [SelectEvent](Editor-events%3A-SelectEvent)
* [DeselectEvent](Editor-events%3A-DeselectEvent)
* [KeyDownEvent](Editor-events%3A-KeyDownEvent)
* [KeyUpEvent](Editor-events%3A-KeyUpEvent)
* [PointerDownEvent](Editor-events%3A-PointerDownEvent)
* [PointerUpEvent](Editor-events%3A-PointerUpEvent)