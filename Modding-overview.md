## Introduction

Welcome to the MapsExtended wiki!

Here you will find information about the project's architecture and how to write your own extensions for MapsExtended.

## Note from the author

You might find these guides a bit dense and difficult to follow. I recommend looking at the source code to get your bearings faster without all the abstract mumbo-jumbo I'm sometimes forced to write in these guides.

You can use this page as a cheat sheet for all the terminology used in the code (and these guides). This page also contains links to relevant parts in the source code to help you navigate faster.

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
- See [MapsExtended.Core/src/MapObjects](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjects) for built-in map objects. See [MapsExtended.Editor/src/MapObjects/EditorMapObjects.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/MapObjects/EditorMapObjects.cs) for their editor counterparts.

### Object

Sometimes in the source code (especially in [MapEditor.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Editor/src/MapEditor.cs)) you can see references to "objects" instead of "map objects", for example `MapEditor.SelectedObjects` vs `MapEditor.SelectedMapObjects`. Here "object" refers to an actionable part of a map object. For example a rope is a map object, but it's convenient to be able to select and modify the rope's two endpoints separately. In this case the map object consists of two "objects".

### Map object data

A serializable representation of a map object. It contains all the relevant information of a map object so that it can be written to and read from a file, and translated to/from a Unity `GameObject` instance.

- See [Map objects: Data](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-data) for further info. The page also has important notes on serialization I don't want to repeat on this page.
- See [`MapsExtended.Core/src/MapObjects`](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjects) for built-in map objects. The map object and its map object data classes are always in the same file. You might find [MapsExtended.Core/src/MapObjects/SpatialMapObjectData.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/SpatialMapObjectData.cs) especially useful: if your map object can simply be defined by position, size, and rotation, you can inherit from `SpatialMapObjectData` and your data class is done.

### Map object property

Reusable building blocks of map object data classes. Instead of writing logic for each map object data class on how it should be translated to/from a Unity `GameObject` instance, you write logic on how a specific property should be translated to/from a Unity `GameObject` instance. These properties can then be reused by multiple map objects without the need to rewrite the same logic over and over again.

As an example, almost all the built-in map objects use the `PositionProperty` map object property.

- See [Map objects: Properties](https://github.com/olavim/RoundsMapsExtended/wiki/Map-objects%3A-properties) for further info.
- See [SpatialMapObjectData.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/SpatialMapObjectData.cs), [Rope.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/Rope.cs), and [Spawn.cs](https://github.com/olavim/RoundsMapsExtended/blob/master/MapsExtended.Core/src/MapObjects/Spawn.cs) on how map object properties are used in map object data classes.
- See [MapsExtended.Core/src/MapObjectProperties](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Core/src/MapObjectProperties) for all the available map object properties. See [MapsExtended.Editor/src/MapObjectProperties](https://github.com/olavim/RoundsMapsExtended/tree/master/MapsExtended.Editor/src/MapObjectProperties) for their editor counterparts.