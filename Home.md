# Table of Contents

## Tutorials
- [How To Use The Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database)
- [Basic Macro](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Basic-Macro)

![Firebolt missing and then hitting](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/firebolt.gif)

## [Sequencer Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database-Methods)
- [Global Reference](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database-Methods#global-reference)
- [Register Entries](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database-Methods#register-entries)

## Sequencer Core Methods
- [Play](#play)
- [Then do](#then-do)
- [Macro](#macro)
- [Wait](#wait)
- [Animation](#animation)
- [Effect](#effect)
- [Sound](#sound)
- [Sequence](#sequence)

## Generic Functions (animations, effects, and sounds)
- [Wait Until Finished](#wait-until-finished)
- [Async](#async)
- [Repeats](#repeats)
- [Play if](#play-if)
- [Delay](#delay)
- [Fade in](#fade-in)
- [Fade out](#fade-out)
- [Duration](#duration)
- [Opacity](#opacity)
- [Audio Volume](#audio-volume)
- [Fade In Audio](#fade-in-audio) (Effects & Animations - Sounds use [fade in](#fade-in))
- [Audio Out Audio](#fade-out-audio) (Effects & Animations - Sounds use [fade out](#fade-out))

## [Animation Methods](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#animation-methods)
- [On](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#on)
- [Move Towards](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#move-towards)
- [Rotate Towards](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#rotate-towards)
- [Teleport To](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#teleport-to)
- [Offset](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#offset)
- [Closest Square](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#closest-square)
- [Snap To Square](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#snap-to-square)
- [Rotate](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#rotate)
- [Rotate In](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#rotate-in)
- [Rotate Out](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations#rotate-out)

## [Effect Methods](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#effect-methods)
- [Base folder](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#base-folder)
- [File](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#file)
- [At location](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#at-location)
- [Rotate Towards](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#rotate-towards)
- [Reach Towards](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#reach-towards)
- [Move Towards](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#move-towards)
- [Move speed](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#move-speed)
- [Offset](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#offset)
- [Name](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#name)
- [Missed](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#missed)
- [Add override](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#add-override)
- [Add post override](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#add-post-override)
- [JB2A](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#jb2a)
- [Start point](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#start-point)
- [End point](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#end-point)
- [Set mustache](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#set-mustache)
- [Grid Size](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#grid-size)
- [Scale](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#scale)
- [Scale In](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#scale-in)
- [Scale Out](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#scale-out)
- [Anchor](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#anchor)
- [Center](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#center)
- [Random offset](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#random-offset)
- [Rotation](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#rotation)
- [Random rotation](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#random-rotation)
- [Mirror](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#mirror)
- [Randomize mirror](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#randomize-mirror)
- [Rotate](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#rotate)
- [Rotate In](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#rotate-in)
- [Rotate Out](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#rotate-out)
- [Playback rate](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#playback-rate)
- [Below tokens](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#below-tokens)
- [Below tiles](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#below-tiles)
- [Z-Index](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects#z-index)

## [Sound Methods](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sounds#sound-methods)
- [File](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sounds#file)
- [Volume](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sounds#volume)



## Core Methods

### Play

`.play()`

Returns `Promise`

Causes the Sequence to play through all of its sections. Returns a `Promise` which resolves when all sections have played.

The promise might resolve before all effects and sounds have finished playing, as you might need to force those sections to [`.waitUntilFinished()`](#wait-until-finished)

### Then do

```js
.thenDo(function(){
    //do Stuff
})
```

Creates a section that will run a function. Remember that if you want your function to be asynchronous, and you want it to properly wait, you'll want to make the function into an `async` function:

```js
.thenDo(async function(){
    //do Stuff
})
```

### Macro

`.macro("MacroName")` or `.macro(macroReference)`

Creates a section that will run a macro based on a name or a direct reference to a macro. If the macro is not found, Sequencer will complain. Loudly.

It's expected that you pass a boolean as a second parameter if you wish the Sequencer to wait for the macro to finish.

`.macro("New Macro", true)`

### Wait

`.wait(1000)` or `.wait(500, 1000)`

Causes the sequence to wait after the last section for as many milliseconds as you pass to this method. If given a second number, a random wait time between the two given numbers will be generated.

### Animation

`.animation()` or `.animation(inToken)` or `.animation(inTile)`

Creates an animation section. Until you call `.thenDo()`, `.effect()`, `.sound()`, `.macro()` or `.wait()`, you'll be working on the Animation section.

### Effect

`.effect()` or `.effect(inFile)`

Creates an effect section. Until you call `.thenDo()`, `.effect()`, `.sound()`, `.macro()` or `.wait()`, you'll be working on the Effect section.

### Sound

`.sound()` or `.sound(inFile)`

Creates a sound section. Until you call `.thenDo()`, `.effect()`, `.sound()`, `.macro()` or `.wait()`, you'll be working on the Sound section.

### Sequence

`.sequence(inSequence)`

Adds the sections from a given Sequence to this Sequence. This is useful if you have sequences you wish to combine at runtime.

## Generic Methods

These methods can be called on animation, effect, and sound sections.

### Wait Until Finished

`.waitUntilFinished()` or `.waitUntilFinished(-500)` 

Calling this method will cause the section to finish running before starting the next section.

Passing a number as a parameter will cause the effect or sound to wait for the given number (in ms) after finishing playing before continuing to the next section.

If given a negative number, the Sequencer will continue to the next section early but continue playing the effect or sound.

### Async

`.async()`

Calling this will make each part of a section finish playing before the next one starts playing.

This differs from `.waitUntilFinished()` in the sense that `.async()` is for each repetition, whilst `.waitUntilFinished()` is for the entire section.

### Repeats

`.repeats(inRepetitions, inRepeatDelayMin, inRepeatDelayMax)`

Causes the effect or sound to be repeated `inRepetitions` times, with an optional delay.

As an option, you can give it `inRepeatDelayMin` for a static delay between repetitions, or `inRepeatDelayMin` and `inRepeatDelayMax` for a random delay between each call.

It is highly recommended that you do not load too many files at the same time, as Foundry might not be able to load all of them.

### Play if

`.playIf(inBool)` or `.playIf(inFunction)`

Causes the section not play, and skip all delays, repetitions, waits, etc. If you pass a function, the function should return something false-y if you do not want the effect or sound to play.

Below is an example of a function used in this method, which would cause this effect or sound to only be played about 50% of the time.
```js
.playIf(() => {
    return Math.random() < 0.5;
})
```

### Delay

`.delay(1000)` or `.delay(500, 1000)`

This will delay the section from being played for a set amount of milliseconds. If given a second number, a random delay between the two numbers will be generated.

### Fade in

`.fadeIn(duration, options)`

`.fadeIn(500)` or `.fadeIn(250, {ease: "easeOutQuint"})` or `.fadeIn(400, {ease: "easeOutCirc", delay: 100})`

Causes the animation target, effect, or sound to fade in its opacity/alpha when played.

A second options parameter can set the ease of the fade, and the delay before it starts.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/

### Fade out

`.fadeOut(duration, options)`

`.fadeOut(500)` or `.fadeOut(250, {ease: "easeOutQuint"})` or `.fadeOut(400, {ease: "easeOutCirc", delay: -100})`

Causes the animation target, effect, or sound to fade out its opacity/alpha when it has finished playing.

A second options parameter can set the ease of the fade, and a delay before it ends. E.g. a delay of -500 means the fade will finish 500ms before the end.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/

### Duration

`.duration(500)`

Sets the duration of the animation, effect, or sound.

If called on an animation, it sets how long the animation will take to complete.

If called on an effect or sound, it overrides its original duration, potentially causing it to loop.

### Opacity

`.opacity(0.5)`

Sets the opacity of the animation target or effect. If used with `.fadeIn()` and/or `.fadeOut()`, this defines what it will fade to/from.

### Audio Volume

`.volume(0.5)`

A normalized value between `0.0` and `1.0` which determines the volume of the sound. Defaults to `0.0`.

### Fade In Audio

`.fadeInAudio(duration, options)`

`.fadeInAudio(500)` or `.fadeInAudio(250, {ease: "easeOutQuint"})` or `.fadeInAudio(400, {ease: "easeOutCirc", delay: 100})`

Causes the audio on the given section fade in when played.

A second options parameter can set the ease of the fade, and the delay before it starts.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/

### Fade Out Audio

`.fadeOutAudio(duration, options)`

`.fadeOutAudio(500)` or `.fadeOutAudio(250, {ease: "easeOutQuint"})` or `.fadeOutAudio(400, {ease: "easeOutCirc", delay: -100})`

Causes the section to fade out its audio as it finishes playing.

A second options parameter can set the ease of the fade, and a delay before it ends. E.g. a delay of -500 means the fade will finish 500ms before the end.

Default parameters: `{ ease: "linear", delay: 0 }`

Check out what easings are available here: https://easings.net/

