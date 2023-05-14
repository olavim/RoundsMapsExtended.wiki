## Introduction

Welcome to the MapsExtended wiki!

Here you will find information about the project's architecture and how to write your own extensions for MapsExtended.

You might find these guides a bit dense and difficult to follow. I recommend looking at the source code to get your bearings faster without all the abstract mumbo-jumbo I'm sometimes forced to write.

You can use this page as a cheat sheet for all the terminology used in the code (and these guides). This page also contains links to relevant parts in the source code to help you navigate faster.

## Recommended reading order

1. [Map objects: Overview](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-overview)
1. [Map objects: Data](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-data)
1. [Map objects: Properties](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-properties)
1. [Inspector elements](https://github.com/olavim/RoundsMapsExtended/wiki/Inspector-elements)
1. [Editor events](https://github.com/olavim/RoundsMapsExtended/wiki/Editor-events)

Use this page as supplementary material.

## Terminology

### Map object

Conceptually a map object is largely what you think it is: an independent object in a map, such as a box, a spawn point, or a rope. In the editor you can create, modify, and delete map objects, among other things.

In code you define a map object like this:

```csharp
[MapObject(typeof(MyObjectData))]
public class MyObject : IMapObject
{
  // ...
}

// Map objects should be registered separately for the editor
[EditorMapObject(typeof(MyObjectData))]
public class EditorMyObject : IMapObject
{
  // ...
}
```

- See [Map objects: Overview](Map-objects%3A-overview) for further info.
- See [MapsExtended.Core/src/MapObjects](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjects) for the built-in map objects. See [MapsExtended.Editor/src/MapObjects/EditorMapObjects.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/MapObjects/EditorMapObjects.cs) for their editor counterparts.

### Object

Sometimes in the source code (especially in [MapEditor.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/MapEditor.cs)) you can see references to "objects" instead of "map objects", for example `MapEditor.SelectedObjects` vs `MapEditor.SelectedMapObjects`. Here "object" refers to an actionable part of a map object. For example a rope is a map object, but it's convenient to be able to select and modify the rope's two endpoints separately. In this case the map object consists of two "objects".

### Map object data

A serializable representation of a map object. It contains all the relevant information of a map object so that it can be written to and read from a file, and translated to/from a Unity `GameObject` instance.

- See [Map objects: Data](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-data) for further info. The page also has important notes on serialization I don't want to repeat on this page.
- See [`MapsExtended.Core/src/MapObjects`](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjects) for the built-in map objects. The map object and its map object data classes are always in the same file. You might find [MapsExtended.Core/src/MapObjects/SpatialMapObjectData.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/SpatialMapObjectData.cs) especially useful: if your map object can simply be defined by position, size, and rotation, you can inherit from `SpatialMapObjectData` and your data class is done.

### Map object property

Reusable building blocks of map object data classes. By itself, a map object property is simply a named class for some property of a map object. Examples of map object properties include position, size, color, rigid body mass, etc. At its core, you can view the [`RotationProperty`](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjectProperties/RotationProperty.cs) as just a wrapper for a `float`, for example.

To make map object properties useful, you attach logic to translate a property to/from a Unity `GameObject`. Instead of writing logic for each map object data class on how it should be translated to/from a Unity `GameObject` instance, you write logic on how a specific property should be translated. These properties can then be reused by multiple map objects without the need to rewrite the same logic over and over again.

As an example, almost all the built-in map objects use the [`PositionProperty`](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjectProperties/PositionProperty.cs) map object property.

- See [Map objects: Properties](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-properties) for further info.
- See [SpatialMapObjectData.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/SpatialMapObjectData.cs), [Rope.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/Rope.cs), and [Spawn.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/Spawn.cs) on how map object properties are used in map object data classes. Note that defining the map object properties as class properties instead of fields is just my coding style. Map object properties work fine as fields as well, whichever you prefer. If you choose to define them as class properties, please read the notes on serialization in [Map objects: Data](Map-objects%3A-data).
- See [MapsExtended.Core/src/MapObjectProperties](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjectProperties) for all the built-in map object properties. See [MapsExtended.Editor/src/MapObjectProperties](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/MapObjectProperties) for their editor counterparts.

### Map object property serializer

A class containing logic to translate a map object property to/from a Unity `GameObject` instance.

- See [Map objects: Properties](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-properties) for further info.

### Inspector

The editor contains an inspector window that allows modifying the values of a selected map object's map object properties.

### Inspector element

You can define how your custom map object property should be drawn in the inspector. Defining inspector elements for map object properties is highly recommended if you want them to be directly modifiable by users, but not mandatory.

- See [Inspector elements](https://github.com/olavim/RoundsMapsExtended/wiki/Inspector-elements) for further info.
- See [MapsExtended.Editor/src/MapObjectProperties](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/MapObjectProperties) on how inspector elements are defined for the built-in map object properties. The inspector elements and map object properties are always defined in the same file.
- See [MapsExtended.Editor/src/UI/Inspector](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/UI/Inspector) for the built-in inspector element bases (files ending in "Element").

### Editor event

The editor emits various events via `MapEditor.EditorEvent` when stuff happens. For example, when you select a map object, the `SelectEvent` is emitted. These events provide a flexible way to add custom logic into the editor. For example, a common technique used in MapsExtended is to draw widgets around the selected map object that allow, for example, resizing the map object in the editor.

- See [Editor events](https://github.com/olavim/RoundsMapsExtended/wiki/Editor-events) for further info.
- See [MapsExtended.Editor/src/EditorEvents](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/EditorEvents) for the built-in events.

### Editor event handler

Conceptually an editor event handler is anything registered as a listener to the `MapEditor.EditorEvent` event. A common technique in MapsExtended is to attach event handlers as components to map objects to add map object -specific logic to them. These components inherit from the [`EditorEventHandler`](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/EditorEventHandlers/EditorEventHandler.cs) class and are added as components to the map object's `GameObject` instance.

- See [Editor events](https://github.com/olavim/RoundsMapsExtended/wiki/Editor-events) for further info.
- See [MapsExtended.Editor/src/EditorEventHandlers](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/EditorEventHandlers) for the built-in event handlers.