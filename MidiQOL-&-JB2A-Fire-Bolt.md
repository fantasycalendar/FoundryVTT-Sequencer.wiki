## End Result

With this guide, we'll be creating the following effect:

![Firebolt missing and then hitting](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/firebolt.gif)

For this guide to work, you'll need the following modules installed:
* [Midi Quality of Life Improvements](https://foundryvtt.com/packages/midi-qol/)
* [Advanced Macros](https://foundryvtt.com/packages/advanced-macros)
* [JB2A - Jules & Ben's Animated Assets](https://foundryvtt.com/packages/JB2A_DnD5e)

## Initial setup

### Enable: `Midi QOL` ➜` Workflow Settings` ➜ `Workflow` ➜ `Add macro to call on use ☑️`️
   
![MidiQOL workflow settings 1](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img.png)

![MidiQOL workflow settings 2](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img_1.png)

# Macro Setup

## On Use Macro

When you've set this up, you'll see that each item will have a `On Use Macro` section at the bottom of the item.

The item has to have an **Action Type** for this to visible.

![On use macro](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img_3.png)

When you insert the name of a macro (case-sensitive), it will be called when the item finishes its action. Let's set up a Fire Bolt.

## Fire Bolt Item

Let's set up the Fire Bolt item itself. Just fill in these details, like you would with a normal spell:

![Firebolt Item](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img_4.png)

As you can see at the bottom, I've already put in the name of a macro called `Firebolt`, even though it doesn't exist yet.

Let's create that now!

## Fire Bolt Macro

Click on an empty space in the hotbar and create a new macro. First, let's start off by setting it to be a `Script`, and then add `console.log(args)` to the content.

![Firebolt Macro](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img_5.png)

When an item/spell/ability calls a macro through MidiQOL and Advanced Macros, it will send a bunch of useful information to the macro in the form of a variable called `args`.

With `args`, we can determine things like who called the macro, which item it was, what targets it had, and stuff like that. With the Sequencer, we can use all of that.

If you press F12, you'll open the console - this is where the `console` will `log` the message into, so we can see what MidiQOL has given us to work with.

## Deciphering the console

If you set up a quick test scene with the token who has the Firebolt spell and place another random token and target it, once you attack the target and damage/miss it, you can look in the console for something like this:

![Console.log(args)](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img_6.png)

If you open it up, you'll see a whole lot more stuff:

![Args contents](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/img_7.png)

As you can see, all of these are very useful to help us determine the who, what, when, and where!

## Creating The Macro

**Steps:**
1. [Determine the caster](#1-determine-the-caster)
2. [Start on the Sequence](#2-start-on-the-sequence)
3. [Add the Effect](#3-add-the-effect)
4. [Add the file path](#4-add-the-file-path)
5. [Choose the location](#5-choose-the-location)
6. [Determine the target](#6-determine-the-target)
7. [Setting up the effect to be able to miss](#7-setting-up-the-effect-to-be-able-to-miss)
8. [Play the effect](#8-play-the-effect)

<hr/>

### 1. Determine the caster

To get the token who used the item, you just need to:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);
```

`args[0].tokenId` is the ID of the token that used the item, and we can get it from the canvas with `canvas.tokens.get`.

<hr/>

### 2. Start on the Sequence

So, we've got the two parts to our macro that we need to play an effect between them, so let's make that happen.

First, start by creating a new sequence:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
```

<hr/>

### 3. Add the Effect

Then add an effect to it:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
```

<hr/>

### 4. Add the file path

Let's add the Fire Bolt path to the effect - your effect might be located somewhere else, so make sure the file exists:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
        .file("modules/JB2A_DnD5e-0.2.1/Library/Cantrip/Fire_Bolt/FireBolt_01_Regular_Orange_30ft_1600x400.webm")
```

However, if you want to get fancy you can instead use the **Sequencer Database path** instead. You can get the Database Path to the firebolt by simply clicking on this button:

![Sequencer Database button](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/database-viewer-button.jpg)

If you search for `fire_bolt` in that, you'll see this:

![Sequencer Database UI](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/tutorial-database-viewer-ui.jpg)

Simply click on the `Database` button, and you'll have copied the **Sequencer Database path** to the effect.

Paste that into the `.file()` section, so it looks like this:

`.file("jb2a.fire_bolt.orange.05ft")`

But, remove the `.xxft` ending to the path, and **Sequencer will automagically find the best range!** So, after this, your macro will look like this:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
        .file("jb2a.fire_bolt.orange")
```

<hr/>

### 5. Choose the location

Now, let's make it play from the token who used the item:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
        .file("jb2a.fire_bolt.orange")
        .atLocation(tokenD)
```

<hr/>

### 6. Determine the target

The target can be found in the `args` structure again, under `args[0].targets[0]`.

Then, let's make the effect **reach** towards the target:

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
        .file("jb2a.fire_bolt.orange")
        .atLocation(tokenD)
        .reachTowards(args[0].targets[0])
```

(*Note:* the reason why we're using reach towards here is because JB2A's projectiles already move towards the target inside the animation itself)

<hr/>

### 7. Setting up the effect to be able to miss

But what if the attack missed?! No worries, the Sequencer can handle that. Just add `.missed(args[0].hitTargets.length === 0)` to it.

What this means is that if there are tokens inside of `hitTargets` (as in, the attack DID hit something), it's false, meaning the effect *should* hit the target.

But if there are no tokens in `hitTargets`, that means that the attack missed, so it will be true, meaning the effect will target a random square around the target.

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
        .file("jb2a.fire_bolt.orange")
        .atLocation(tokenD)
        .reachTowards(args[0].targets[0])
        .missed(args[0].hitTargets.length === 0)
```

<hr/>

### 8. Play the effect

Now, you just need to finish off with `.play()`!

```js
let tokenD = canvas.tokens.get(args[0].tokenId);

new Sequence()
    .effect()
        .file("jb2a.fire_bolt.orange")
        .atLocation(tokenD)
        .reachTowards(args[0].targets[0])
        .missed(args[0].hitTargets.length === 0)
    .play()
```

## Now target a token, cast the spell (DO NOT CLICK THE MACRO), and ta-da! You have a Fire Bolt!

![Firebolt missing and then hitting](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/firebolt.gif)
