# Sequencer

<img src="https://app.fantasy-calendar.com/resources/computerworks-logo-full.png" alt="Fantasy Computerworks Logo" width="400"/>

A module made by [Fantasy Computerworks](http://fantasycomputer.works/).

Like what we've done? Buy us a coffee!

<a href='https://ko-fi.com/H2H2LCCQ' target='_blank'><img height='60' style='border:0px;height:36px;' src='https://cdn.ko-fi.com/cdn/kofi1.png?v=3' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

<hr>

![Firebolt missing and then hitting](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/firebolt-tutorial/firebolt.gif)

# If you are new to the Sequencer, please read this guide:
- [Sequencer Basics](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Basics)

## Basic Macro Tutorials
- [Token Transformation Macro](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Token-Transformation-Macro)
- [Linked Effect Between Two Tokens](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Linked-Effect-Between-Two-Tokens)

## Advanced Macro Tutorials
- [Traps with effects & optional damage](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Traps-with-effects-and-optional-damage-with-MidiQOL)
- [MidiQOL & JB2A Fire Bolt](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/MidiQOL-&-JB2A-Fire-Bolt)
- [Dynamic Active Effects & JB2A Shield](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Dynamic-Active-Effects-&-JB2A-Shield)

## Sequencer Related Classes:
- [Player](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Player)
- [Effect Manager](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Effect-Manager)
- [Preloader](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Preloader)
- [Section Manager](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Section-Manager)
- [Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database)
- [How To Use The Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/How-to:-Sequencer-Database)
- [Hooks](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Hooks)
- [Helper Functions](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Helper-Functions)

## Sequencer Core Methods
- [New Sequence](#new-sequence)
- [Play](#play)
- [Add Sequence](#add-sequence)
- [Then do](#then-do)
- [Macro](#macro)
- [Wait](#wait)
- [Animation](#animation)
- [Effect](#effect)
- [Sound](#sound)

## Core Methods

### New Sequence

You can start a new Sequence by simply calling:
```js
new Sequence()
```
Any other methods you call on this will continue to work on the same sequence, like so:
```js
new Sequence()
     .thenDo(function(){
          console.log("I'm in here.")
     })
     .thenDo(function(){
          console.log("But now, I'm in here!")
     })
```

For module developers, by putting your module name in the Sequence like this:
```js
new Sequence("myModuleName")
```
Means that any errors will show up like this:

![Sequencer module error example](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/error-example.jpg)

This will help you and your module's users to get to the bottom of the issue.

### Play

`.play()`

Returns `Promise`

Causes the Sequence to play through all of its sections. Returns a `Promise` which resolves when all sections have played.

### Add Sequence

`.addSequence(inSequence)`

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

If you have [Advanced Macros](https://foundryvtt.com/packages/advanced-macros) installed, you may also pass any number of parameters to the method that will then be passed through to the macro:

`.macro("New Macro", true, "fire-bolt", token.id)`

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