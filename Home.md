# If you are new to the Sequencer, please read this guide:
- [Sequencer Basics](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Basics)

## Tutorials
- [How To Use The Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/How-to:-Sequencer-Database)
- [Basic Macro](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Basic-Macro)

![Firebolt missing and then hitting](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/firebolt.gif)

## [Sequencer Effect Manager](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager)
- [Global Reference](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager#global-reference)
- [Show Effect Manager](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager#show-effect-manager)
- [Get Effects](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager#get-effects)
- [End Effects](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager#end-effects)
- [End All Effects](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager#end-all-effects)

## [Sequencer Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database)
- [Global Reference](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database#global-reference)
- [Register Entries](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database#register-entries)
- [Get all file entries](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database#get-all-entries)

## [Sequencer Preloader](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Preloader)
- [Global Reference](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Preloader#global-reference)
- [Preload For Clients](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Preloader#preload-for-clients)
- [Preload](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Preloader#preload)

## [Sequencer Section Manager](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager)
- [Global Reference](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager#global-reference)
- [Register Section](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager#register-section)
- [Key Concepts](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager#key-concepts)
- [Required Methods](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager#required-methods)
- [Example Implementation](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager#example-implementation)

## Sequencer Core Methods
- [Play](#play)
- [Sequence](#sequence)
- [Then do](#then-do)
- [Macro](#macro)
- [Wait](#wait)
- [Animation](#animation)
- [Effect](#effect)
- [Sound](#sound)

## Core Methods

### Play

`.play()`

Returns `Promise`

Causes the Sequence to play through all of its sections. Returns a `Promise` which resolves when all sections have played, and returns the Sequence.

### Sequence

`.sequence(inSequence)`

Adds the sections from a given Sequence to this Sequence. This is useful if you have sequences you wish to combine at runtime.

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

### [Animation](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Animations)

`.animation()` or `.animation(inToken)` or `.animation(inTile)`

Creates an animation section. Until you call any of the [core methods](#sequencer-core-methods), you'll be working on the Animation section.

### [Effect](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Effects)

`.effect()` or `.effect(inFile)`

Creates an effect section. Until you call any of the [core methods](#sequencer-core-methods), you'll be working on the Effect section.

### [Sound](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sounds)

`.sound()` or `.sound(inFile)`

Creates a sound section. Until you call any of the [core methods](#sequencer-core-methods), you'll be working on the Sound section.