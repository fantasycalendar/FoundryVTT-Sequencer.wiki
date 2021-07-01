# Table of Contents
## Core Methods
- [Wait Until Finished](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#wait-until-finished)
- [Async](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#async)
- [Repeats](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#repeats)
- [Play if](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#play-if)
- [Delay](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#delay)
- [Fade in](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#fade-in)
- [Fade out](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#fade-out)
- [Duration](https://github.com/fantasycalendar/FoundryVTT-Sequencer/wiki#duration)

## Sound methods
- [File](#file)
- [Volume](#volume)

### File

`.file(string)` or `.file(array)`

This declares which sound to be played, but you can also do that when first initializing the sound.

This may also be an array of paths, which will be randomly picked from each time the effect is played.

### Volume

`.volume(0.5)`

A normalized value between `0.0` and `1.0` which determines the volume of the sound. Defaults to `0.8`.
