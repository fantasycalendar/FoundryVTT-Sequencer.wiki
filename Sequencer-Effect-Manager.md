## Table of Contents 
- [Global Reference](#global-reference)
- [Show Effect Manager](#show-effect-manager)
- [Get Effects](#get-effects)
- [End Effects](#end-effects)
- [End All Effects](#end-all-effects)

### Global Reference

You can access the global Sequencer Effect Manager through:

```js
Sequencer.EffectManager
```

### Show Effect Manager

You can either call this method:
```js
Sequencer.EffectManager.show()
```
Or press this button

![Image showing the button to open the Effect Manager](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/effect-viewer-button.jpg)

This will open this UI, where you can end any of your own effects currently playing on the canvas. If you are a GM, you can end any effects:

![Image showing Effect Manager UI ](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/effect-viewer-ui.jpg)

### Get Effects

`Sequencer.EffectManager.getEffects(inFilters)`

```js
inFilters = {
    name: String, // From the .name() method on effects
    object: PlaceableObject|String,  // Token, Tile, etc, or its id
    sceneId: String, // Default to current scene ID
    origin: String // From the .origin() method on effects
}
```

This will return any effect(s) that match the given filters. If an object is given, it will return all effects on the object (on the current scene). If given a name and an object, it will return all effects that match that name (see [`.name()`](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#name)) on that object.

Examples:
* `Sequencer.EffectManager.getEffects({ name: "test_effect" })` - Retrieves every effect named "test_effect"
* `Sequencer.EffectManager.getEffects({ name: "test_effect", object: token })` - Retrieves effects named "test_effect" on a specific token

### End Effects

`Sequencer.EffectManager.endEffects(inFilters)`

```js
inFilters = {
    name: String, // From the .name() method on effects
    object: PlaceableObject|String,  // Token, Tile, etc, or its id
    sceneId: String, // Default to current scene ID
    origin: String // From the .origin() method on effects
}
```

Functionally the same as `getEffects`, except this instead ends any effect(s) that match the given filters.

You can only end effects you created, unless you are a GM.

Examples:
* `Sequencer.EffectManager.endEffects({ name: "test_effect" })` - Ends every effect named "test_effect"
* `Sequencer.EffectManager.endEffects({ name: "test_effect", object: token })` - Ends effects named "test_effect" on a specific token

### End All Effects

`Sequencer.EffectManager.endAllEffects(inSceneId)`

This will end _all_ effects on the current scene (if no scene ID is provided), or on the given scene.

This is a GM only method.