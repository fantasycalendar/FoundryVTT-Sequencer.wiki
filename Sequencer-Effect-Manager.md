# Table of Contents 
## Core Methods
- [Global Reference](#global-reference)
- [End Effects](#end-effects)
- [End All Effects](#end-all-effects)
- [Get Effects](#get-effects)

### Global Reference

You can access the global Sequencer Effect Manager through:

```js
Sequencer.Effectmanager
```

### End Effects

`Sequencer.EffectManager.endEffects(inFilters)`

```js
inFilters = {
    name: String,
    object: PlaceableObject, // Token, Tile, etc,
    sceneId: String // Default to current scene ID
}
```

This ends any effect(s) that match the given filters. If an object is given, all effects on the object ends (on the current scene). If given a name and an object, all effects on that object that match that name (see [`.name()`](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#name)) will end.