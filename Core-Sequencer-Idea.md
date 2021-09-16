### Where did Sequencer come from?

Well, I wanted to see if I could! I wanted to create an interface that would easily readable, very flexible, but still deep enough for power users to be able to create some amazing things. The idea of the Sequencer came to life mainly due [JB2A's effects](https://www.jb2a.com/), which inspired me to create this in order to simplify my use of the effects in Foundry and quickly iterate on them.

After a few months, I realized just how powerful the system could be, and how fast I could work within the ecosystem I was building.

### How does the Sequencer work?

The Sequencer is built on an idea folks call a "fluid interface", which is the idea that a method called on a Sequence would return the Sequence itself, or another interface, such as an Effect Section. Calling methods on this interface would also return itself, so that you can continuously call methods, effectively chaining them together.

```js
new Sequence() <----------------------- Returns Sequence
    .effect() <------------------------ Returns Effect
        .file("file/path/here.webm") <- Returns Effect
        .atLocation(caster) <---------- Returns Effect
        .reachTowards(target) <-------- Returns Effect
```

You get the idea. However, the real magic comes to light when you then call a method that doesn't exist on the Effect, but exists on the Sequence, such as `.sound()`:

```js
new Sequence() <----------------------- Returns Sequence
    .effect() <------------------------ Returns Effect
        .file("file/path/here.webm") <- Returns Effect
        .atLocation(caster) <---------- Returns Effect
        .reachTowards(target) <-------- Returns Effect
    .sound() <------------------------- Returns Sound - Wait What?
        .file("file/path/here.wav") <-- Returns Sound
```

How could an Effect return the Sound? Doesn't each Section have to have each possible method defined in them?

Nope! The magic comes from **Proxy Wrappers**.

### Proxy Wrappers?

A Proxy is a JavaScript implementation that you wrap _around_ another object, like an Effect. Everything still works and acts as if it is the Effect, but the Proxy is like a layer that any method or property calls must go through in order to interact with the effect.

![Proxy Wrapper](https://raw.githubusercontent.com/fantasycalendar/FoundryVTT-Sequencer/master/images/proxy-wrapper.jpg)

When you call `.sound()` on an Effect, the Proxy Wrapper asks the Effect if it has a method called `sound`, which it does not. The Proxy Wrapper then asks the Sequence if it has a `sound` method, which it does! The Proxy then returns the proper method for the `sound` to then be created.

All Sections in the Sequencer follows this pattern, so that really complex Sequences can be chained together to create some crazy combinations.