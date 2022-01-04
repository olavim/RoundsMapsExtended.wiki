## Overview

MapsExtended consists of two separate projects: the map loading core, and an in-game map editor. Due to this decoupling, map objects must be registered twice: once for the loader, and once for the editor. This also makes it possible for map objects to exhibit different behaviour in-game and in the editor, which has proven to be a useful feature.

Map objects and their behaviour in a given environment (game or editor) must be defined in two parts:
1. The serializable data format which is the same in both environments.
2. A "blueprint" defining how a map object should be created and how it should be transformed between its in-game format and data format.

As mentioned above, the data format must be the same for game and editor environments. However, a blueprint is environment specific, and may handle the same data differently.

## Data format

A map object in its data format is a serializable representation of a map object's state. All map objects must extend the `MapObject` class.

Example map object:

```csharp
using MapsExt.MapObjects;

class MyObject : MapObject
{
  Vector3 position;
  int someValue;
}
```

## Blueprints

A blueprint defines how a map object should be initialized, how it should be serialized from in-game format into data format, and how it should be deserialized from data format into in-game format. All blueprints must implement the `IMapObjectBlueprint<T>` interface, where `T` is your data format. The abstract class `BaseMapObjectBlueprint<T>`, which implements `IMapObjectBlueprint<T>`, is provided for some convenience.

You are expected to define two blueprints for a map object: one for the game, and one for the editor.

Example blueprints:

```csharp
using MapsExt.MapObjects;
using MapsExt.Editor.MapObjects;
using MapsExt.Editor.ActionHandlers;
using UnboundLib;

[MapObjectBlueprint]
class MyObjectBP : BaseMapObjectBlueprint<MyObject>
{
  // Prefab used to initialize the map object. Return from an asset bundle or create during runtime, doesn't matter.
  public override GameObject Prefab => new GameObject("Something useful");
  
  public override void Serialize(GameObject instance, MyObject target)
  {
    target.position = instance.transform.position;
    target.someValue = instance.GetComponent<MyObjectInstance>().someValue;
  }
  
  public override void Deserialize(MyObject data, GameObject target)
  {
    target.transform.position = data.position;

    // The deserialize method should be idempotent: calling it twice should have the same result as calling it once.
    var instance = target.GetOrAddComponent<MyObjectInstance>();
    instance.someValue = data.someValue;
  }
}

[EditorMapObjectBlueprint("My Object")]
class EditorMyObjectBP : BaseEditorMapObjectBlueprint<MyObject>
{
  // ActionHandlers define what should happen for some common editor interactions, such as moving, rotating and resizing
  class MyObjectActionHandler : EditorActionHandler
  {
    public override void Move(Vector3 positionDelta)
    {
      this.transform.position += positionDelta;
    }
  }

  // BaseEditorMapObjectBlueprint<T> uses the base blueprint's prefab by default.
  public override GameObject Prefab => new GameObject("Something else");
  
  public override void Serialize(GameObject instance, MyObject target)
  {
    target.someValue = instance.GetComponent<MyObjectInstance>().someValue;
  }
  
  public override void Deserialize(MyObject data, GameObject target)
  {
    // An ActionHandler must be added to the target for it to be interactable in the editor
    target.GetOrAddComponent<MyObjectActionHandler>();

    var instance = target.GetOrAddComponent<MyObjectInstance>();
    instance.someValue = data.someValue;
  }
}

class MyObjectInstance : MonoBehaviour
{
  int someValue;
}
```

The `[MapObjectBlueprint]` and `[EditorMapObjectBlueprint(string label, string category)]` attributes must be used for MapsExtended to find your blueprints. Note that the `EditorMapObjectBlueprint` attribute also allows you to give the map object a label and a category that are shown in the editor's map object menu.

### Convenience classes

In the above example, we created a simple map object with a position and an integer value. It was a bit annoying to define the editor blueprint due to the action handler though. What if we wanted a much more complicated map object that can be moved, resized and rotated? This is often all you want anyway, so a couple convenience classes have been included.

The `SpatialMapObjectBlueprint<T>` and `EditorSpatialMapObjectBlueprint<T>` classes make it easy to define blueprints for map objects that can be moved, resized, rotated, and animated. These blueprints require you to extend `SpatialMapObject` instead of `MapObject` though.

Example:

```csharp
using MapsExt.MapObjects;
using MapsExt.Editor.MapObjects;

// In this example we aren't adding any extra data to the map object, but we must still define a new class like this
class MySpatialObject : SpatialMapObject { }

[MapObjectBlueprint]
class MyObjectBP : SpatialMapObjectBlueprint<MySpatialObject>
{
  public override GameObject Prefab => new GameObject("Something useful");
}

[EditorMapObjectBlueprint("My Spatial Object")]
class EditorMyObjectBP : EditorSpatialMapObjectBlueprint<MySpatialObject> { }
```

Quite simple this time around, no?

## Registering custom blueprints in MapsExtended

MapsExtended will almost automatically find your blueprints that have the attributes `MapObjectBlueprint` and `EditorMapObjectBlueprint`. You just need to tell MapsExtended to look into your mod's assembly. This is quite simple: you just have to call `MapsExtended.instance.RegisterMapObjects` in your BepInEx plugin's `Awake` method. For example:

```csharp
void Awake()
{
  MapsExtended.instance.RegisterMapObjects();
}
```