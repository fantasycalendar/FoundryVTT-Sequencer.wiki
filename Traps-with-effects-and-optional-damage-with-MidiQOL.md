This guide will have two parts, one simple trap, and one more complex. The complex part will assume you know a bit more about macros, but you should still be able to follow along.

We're going to rely primarily on Monk's Active Tiles to trigger macros, which will use Sequencer to play effects from JB2A's asset pack on specific locations and tokens.

In the advanced macro, we'll add more complex behavior such as arrows shooting from a different location and dealing damage to the token. We'll achieve this with Tagger's powerful functions alongside MidiQOL.

_[Click here to go to the advanced macro](#advanced-macro)_

# Simple Macro

## Simple macro end result

![Token walking over the triggering tile, which stops it and then explodes](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/trap-triggered-explosion-final.gif)

### Required modules
* [Monk's Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles)
* [JB2A - Jules & Ben's Animated Assets](https://foundryvtt.com/packages/JB2A_DnD5e) (or the patreon version)

**Steps:**
1. [Create a new macro](#1-create-a-new-macro)
2. [Add test line to Macro](#2-add-test-line-to-Macro)
3. [Add a new tile and hide it](#3-add-a-new-tile-and-hide-it)
4. [Configure the trap trigger](#4-configure-the-trap-trigger)
5. [Try it out!](#5-try-it-out!)
6. [Adding effects](#6-adding-effects)
7. [Tweaking the trigger](#7-tweaking-the-trigger)
8. [Final result](#8-final-result)

### 1. Create a new macro

Create a new macro and call it something specific and unique, like `Callback-Fire-Trap`. This means that there's little chance you'll confuse what macro it is.

### 2. Add test line to Macro

Set the macro type to "script", and add this line to the macro:

```js
ui.notifications.notify(token.name + " stepped on the trap!");
```

This means that when you run this macro, it will push a notification in Foundry with the token's name.

### 3. Add a new tile and hide it

Use the tile tool to create a new empty tile on a square, then right click on it and hide it by clicking on the `Toggle Visibility State`. It's still visible for you as a GM, but for players it will be invisible.

![Hidden tile](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/invisible-tile.jpg)

### 4. Configure the trap trigger

In the "Triggers" menu, set the trigger to **active**, and then add a new action with the "Run Macro" action, using the macro "Callback-Fire-Trap" macro.

![Active tile configuration](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/tile-trigger.jpg)

### 5. Try it out!

Now when you move a token over the tile, the tile will react to the token entering its space, and run the macro!

![Token walking over the triggering tile](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/trap-triggered-notify.gif)

### 6. Adding effects

Now that we've made a macro trigger when a token steps into the tile's space, let's add an explosion to play on its space.

```js
new Sequence()
    .effect()
        .file("modules/jb2a_patreon/Library/Generic/Explosion/Explosion_01_Orange_400x400.webm")
        .atLocation(token)
    .play()
```

As you can see, the macro will start a `new Sequence()`, which will play an `.effect()` with a `.file()`, but `.atLocation()` determined by who triggered it, the **token**, and then we immediately `.play()` it!

![Token walking over the triggering tile](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/trap-triggered-explosion.gif)

But, as you can see. Because the tile triggers as soon as the token **enters** the tile, the token hasn't finished moving before the macro runs. That's easily tweaked!

### 7. Tweaking the trigger

Edit the tile and go to its triggers again, delete the action you created before. Add a new one, and set it to `Stop Token Movement`, and turn on `Snap To Grid`. Then, create the same trigger as you had before, but set the `After 0 seconds` field to `0.1` seconds instead.

![Active tile configuration](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/final-tile-trap.jpg)

### 8. Final result

Now, as you can see, when the tile is triggered, the tile stops the token from moving any further, then it waits for 0.1 seconds (100ms) before triggering the macro. The macro then runs a Sequence that creates an effect on the token's location.

![Token walking over the triggering tile, which stops it and then explodes](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/trap-triggered-explosion-final.gif)

# Advanced Macro

## Advanced macro end result

![Token walking over the triggering tile, which stops it and then explodes](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/trap-triggered-explosion-final.gif)

### Required Modules
* [Monk's Active Tile Triggers](https://foundryvtt.com/packages/monks-active-tiles)
* [JB2A - Jules & Ben's Animated Assets](https://foundryvtt.com/packages/JB2A_DnD5e) (or the patreon version)
* [Tagger](https://foundryvtt.com/packages/tagger)
* [Midi Quality of Life Improvements](https://foundryvtt.com/packages/midi-qol)

**Steps:**


### 1. Create three invisible tiles and tag them

I've switched maps in this tutorial to make something a bit more complex. With Tagger, you can add tags to objects on the canvas, and quite easily get those with a few simple commands. Create three tiles, make them invisible like before, and add these tags to your tiles:

- `trap-source, left`
- `trap`
- `trap-source, right`

Like this:

![Active tile configuration](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/trap-tutorial/dungeon-trap-setup.jpg)

### 2. Set up the triggers

Set up your trap tile's triggers the same way as the previous tutorial, but only do it on the one you tagged with `trap` and nothing else. We're going to use the other two to create effects on them.

### 3. Set up your macro

In the callback macro, we're going t
