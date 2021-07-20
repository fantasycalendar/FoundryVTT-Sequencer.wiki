# Table of Contents

* [Method Definitions](#method-definitions)
* [Why does the sequencer need a database?](#why-does-the-sequencer-need-a-database)
* [How to register your files](#how-to-register-your-files)

## Method Definitions
All of the methods are listed in the [Sequencer Database methods wiki article](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database-Methods).

## Opening the Database Viewer

The database viewer is in alpha, so it doesn't have a lot of features, but you can open it by calling:
```js
Hooks.call('sequencer.database.view');
```

## Why does the Sequencer need a database?

While the Sequencer is powerful, it's not _particularly_ user friendly, which means it's important to make it easier for users who want to utilize your effects and sounds.

You can register your files on the Sequencer database, and users can then easily access your effects and sounds without having to go digging through your module's folders to find them.

This also means that if you rename your files or move them to a different directory but keep the data structure the same, all of the users' macros and scripts will still work!

## How to register your files

Registering files is as easy as shown below:

```js
let data = {
    effects: {
        generic: {
            explosions: "modules/your_module_name/Library/VFX/Generic/Explosion/explosion_01.webm"
        }
    },
    sounds: {
        generic: {
            explosions: [
                "modules/your_module_name/Library/SFX/Generic/Explosion/explosion_01.ogg",
                "modules/your_module_name/Library/SFX/Generic/Explosion/explosion_02.ogg",
                "modules/your_module_name/Library/SFX/Generic/Explosion/explosion_03.ogg"
            ]
        }
    }
}

Hooks.on("sequencer.ready", () => {
    SequencerDatabase.registerEntries("your_module_name", data);
});
```

The `data` variable is your structure, which can be set up in any way you want, as long as it eventually ends up at a file path, or an array (a list) of file paths.

In the above example, I registered one explosion effect and three sounds, which means that if users has both the Sequencer and your module installed, they can use your files like this:

```js
new Sequence()
    .effect()
        .file("your_module_name.effects.generic.explosions")
        .atLocation(token)
    .sound()
        .file("your_module_name.sounds.generic.explosions")
    .play()
```

This will play the explosion effect on the selected token, and play one of the sounds in the list, which is picked randomly. If `sounds.generic.explosions` was just one file, it would play just that one sound.

In addition, if you were to add multiple file paths like this:
```js
let data = {
    effects: {
        generic: {
            explosions: {
                red: "modules/your_module_name/Library/VFX/Generic/Explosion/explosion_red_01.webm",
                blue: "modules/your_module_name/Library/VFX/Generic/Explosion/explosion_blue_01.webm",
                green: "modules/your_module_name/Library/VFX/Generic/Explosion/explosion_green_01.webm",
                purple: "modules/your_module_name/Library/VFX/Generic/Explosion/explosion_purple_01.webm"
            }
        }
    }
}
```
A user could put this into the effect: `your_module_name.effects.generic.explosions` and the Sequencer would pick one random explosion from your colors.