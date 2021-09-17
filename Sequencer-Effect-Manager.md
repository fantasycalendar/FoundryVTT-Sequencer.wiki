## Table of Contents 
- [Global Reference](#global-reference)
- [Get Effects](#get-effects)
- [End Effects](#end-effects)
- [End All Effects](#end-all-effects)

### Global Reference

You can access the global Sequencer Effect Manager through:

```js
Sequencer.EffectManager
```

### Get Effects

`Sequencer.EffectManager.getEffects(inFilters)`

```js
inFilters = {
    name: [String],
    object: [PlaceableObject|String],  // Token, Tile, etc, or its id
    sceneId: [String] // Default to current scene ID
}
```

This will return any effect(s) that match the given filters. If an object is given, it will return all effects on the object (on the current scene). If given a name and an object, it will return all effects that match that name (see [`.name()`](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#name)) on that object.

### End Effects

`Sequencer.EffectManager.endEffects(inFilters)`

```js
inFilters = {
    name: [String],
    object: [PlaceableObject|String], // Token, Tile, etc, or its id
    sceneId: [String] // Default to current scene ID
}
```

Functionally the same as `getEffects`, except this instead ends any effect(s) that match the given filters.


### End All Effects

`Sequencer.EffectManager.endEffects(inSceneId)`

This will end _all_ effects on the current scene (if no scene ID is provided), or on the given scene.