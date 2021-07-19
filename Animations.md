# Table of Contents
## Core Methods
- [Wait Until Finished](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#wait-until-finished)
- [Async](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#async)
- [Repeats](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#repeats)
- [Play if](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#play-if)
- [Delay](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#delay)
- [Fade In](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#fade-in)
- [Fade Out](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#fade-out)
- [Duration](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#duration)
- [Opacity](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#opacity)
- [Audio Volume](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#audio-volume)
- [Fade In Audio](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#audio-volume)
- [Audio Out Audio](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#audio-volume)

## Animation Methods
- [On](#on)
- [Move Towards](#move-towards)
- [Move Speed](#move-speed)
- [Rotate Towards](#rotate-towards)
- [Teleport To](#teleport-to)
- [Offset](#offset)
- [Closest Square](#closest-square)
- [Snap to Square](#snap-to-square)
- [Rotate](#rotate)
- [Rotate In](#rotate-in)
- [Rotate Out](#rotate-out)

### On

`.on(inToken)` or `.on(inTile)`

Sets the target object to be animated. Accepts a token or a tile.

### Move Towards

`.moveTowards(target, options)`

`.moveTowards(inToken)` or `.moveTowards(inTile)` or `.moveTowards({ x: 0, y: 0 })`

Sets the location to move the target object to over the course of the duration.

If no duration has been set, the target object will move towards the location at the default foundry speed.

A second options parameter can set the ease of the rotation, and the delay before it starts.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/

### Move Speed

`.moveSpeed(500)`

Sets the speed of the animation if `.moveTowards()` has been called

### Rotate Towards

`.rotateTowards(target, options)`

`.rotateTowards(inToken)` or `.rotateTowards(inTile)` or `.rotateTowards({ x: 0, y: 0 })`

Causes the target object to rotate towards a given target.

A second options parameter can set the duration of the rotation (0 is instant), the ease, the delay before it starts, and any given offset.

Default parameters: `{ duration: 0, ease: "linear", delay: 0, offset: 0 }`

Check out what easings are available here: https://easings.net/

### Teleport To

`.teleportTo(target, options = { delay: 0 })`

`.teleportTo(inToken)` or `.teleportTo(inTile)` or `.teleportTo({ x: 0, y: 0 })`

Sets the location to teleport the target object to

A second options parameter can set the delay before it starts.

Default parameters: `{ delay: 0 }`

### Offset

`.offset({ x: 0, y: 0 })`

Causes the movement or teleportation to be offset in the X and/or Y axis

### Closest Square

`.closestSquare()` or `.closestSquare(boolean)`

Causes the movement or teleportation to pick the closest non-intersecting square as the target location

### Snap to Square

`.snapToSquare()` or `.snapToSquare(boolean)`

Causes the final location to be snapped to its square

### Rotate

`.rotate(90)`

Sets the rotation of the animation, which is added on top of the calculated rotation after `.rotateTowards()`

### Rotate In

`.rotateIn(degrees, duration, options)`

`.rotateIn(90, 250)` or `.rotateIn(-90, 500, {ease: "easeOutCubic"})` or `.rotateIn(-90, 500, {ease: "easeOutCubic", delay: 100})`

Causes the target object to rotate when it starts playing.

The first parameter is the degrees from which to start the rotation.

The second parameter is how many milliseconds the rotation will take.

A third options parameter can set the ease of the rotation, and the delay before it starts.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/

### Rotate Out

`.rotateOut(degrees, duration, options)`

`.rotateOut(90, 250)` or `.rotateOut(-90, 500, {ease: "easeOutCubic"})` or `.rotateOut(-90, 500, {ease: "easeOutCubic", delay: -100})`

Causes the target object to rotate when it finishes playing.

The first parameter is how many degrees the animation will do.

The second parameter is how many milliseconds the rotation will take.

A third options parameter can set the ease of the rotation, and a delay before it ends. E.g. a delay of -500 means the rotation will finish 500ms before the end.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/