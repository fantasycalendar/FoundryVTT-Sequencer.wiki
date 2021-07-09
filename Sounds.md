# Table of Contents
## Core Methods
- [Wait Until Finished](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#wait-until-finished)
- [Async](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#async)
- [Repeats](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#repeats)
- [Play if](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#play-if)
- [Delay](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#delay)
- [Duration](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#duration)
- [Volume](#volume)
- [Fade In Audio](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#fade-in-audio)
- [Fade Out Audio](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#fade-out-audio)

## Sound methods
- [File](#file)

### File

`.file(string)` or `.file(array)`

This declares which sound to be played, but you can also do that when first initializing the sound.

This may also be an array of paths, which will be randomly picked from each time the effect is played.

In addition, if the sounds has been registered on the [Sequencer database](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki/Sequencer-Database), you can reference database files with a dot-notation like so: `your_module_name.sounds.generic.explosions`

We recommend users and creators alike read the documentation on the Sequencer database.
