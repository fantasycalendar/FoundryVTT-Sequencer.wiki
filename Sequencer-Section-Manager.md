## Table of Contents 
- [Global Reference](#global-reference)
- [Register Section](#register-section)
- [How to use](#how-to-use)

### Global Reference

You can access the global Sequencer Effect Manager through:

```js
Sequencer.SectionManager
```

### Register Section

`Sequencer.SectionManager.registerSection(inName, inClass)`

This registers a class to the Sequencer so that it can be accessed within a `Sequence()` by the name you gave it. So if you register a class with the name of `myCustomSection`, inside of a Sequence you can then do this:

```js
new Sequence()
     .myCustomSection()
```

### How to use

Because the Sequencer relies on each of its sections to act similarly, all of your custom sections **_must_** extend `Sequencer.BaseSection`, which holds utility methods that the Sequencer uses to evaluate key flow steps.

Here's an example of a custom section definition:

```js
class NewSection extends Sequencer.BaseSection{

    constructor(inSequence){
        super(inSequence);
        this.string = "";
    }

    setString(inString){
        this.string = inString;
        return this;
    }

    run(){
        console.log(this.string)
    }
}

Sequencer.SectionManager.registerSection("testing", NewSection)

new Sequence()
    .testing()
        .setString("Let's do some damage!")
    .play()
```