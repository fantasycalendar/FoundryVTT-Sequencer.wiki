# Table of Contents 
## Core Methods
- [Global Reference](#global-reference)
- [Register Entries](#register-entries)

### Global Reference

You can access the global Sequencer database model with:

```js
window.SequencerDatabase
```

### Register Entries

`window.SequencerDatabase.registerEntries(moduleName, entries)`

It is recommended this is called in the `ready` hook:
```js
Hooks.on("sequencer.ready", () => {
    SequencerDatabase.registerEntries("your_module_name", data);
});
```

This registers a set of entries to the database on the given module name.

The `entries` parameter is expected to be an object in a structure like this:

```js
{
    effects: {
        generic: {
            explosions: "modules/your_module_name/Library/VFX/Generic/Explosion/explosion_01.webm"
        },
        lasershot: {
            red: [
                "modules/your_module_name/Library/VFX/LaserShots/lasershot_red_01.webm",
                "modules/your_module_name/Library/VFX/LaserShots/lasershot_red_02.webm",
                "modules/your_module_name/Library/VFX/LaserShots/lasershot_red_03.webm",
            ],
            blue: [
                "modules/your_module_name/Library/VFX/LaserShots/lasershot_red_01.webm",
                "modules/your_module_name/Library/VFX/LaserShots/lasershot_red_02.webm",
                "modules/your_module_name/Library/VFX/LaserShots/lasershot_red_03.webm",
            ]
        }
    }
}
```

The structure can be in any form you want, as long as it eventually ends up at a file path, or an array of file paths (shown above).

In addition, if you define your structure like this:
```js
{
    fire_bolt: {
        dark_red: {
            "30ft": "modules/jb2a_patreon/Library/Cantrip/Fire_Bolt/FireBolt_01_Dark_Red_30ft_1600x400.webm",
            "60ft": "modules/jb2a_patreon/Library/Cantrip/Fire_Bolt/FireBolt_01_Dark_Red_60ft_2800x400.webm",
            "90ft": "modules/jb2a_patreon/Library/Cantrip/Fire_Bolt/FireBolt_01_Dark_Red_90ft_4000x400.webm"
        }
    }
}
```
This will make it so that if you pass `your_module_name.fire_bolt.dark_red` to an effect in the Sequencer, and the effect has a source and a target, the Sequencer will determine the best one to use for the distance between the source and the target.