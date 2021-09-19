# Table of Contents
## Core Methods
- [Global Reference](#global-reference)
- [Register Entries](#register-entries)
- [Get all file entries](#get-all-entries)

### Global Reference

You can access the global Sequencer database through:

```js
Sequencer.Database
```

### Register Entries

`Sequencer.Database.registerEntries(moduleName, entries)`

It is recommended this is called in the `ready` hook:
```js
Hooks.on("sequencer.ready", () => {
    Sequencer.Database.registerEntries("your_module_name", data);
});
```

This registers a set of entries to the database on the given module name.

The `entries` parameter is expected to be an object in a structure like this:

```js
const database = {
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

Read more on the [How To Use The Database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/How-to:-Sequencer-Database) article.

### Get all file entries

`Sequencer.Database.getAllFileEntries(inModule)`

Gets all of the files based on the module that registered it.

Returns a list of strings.