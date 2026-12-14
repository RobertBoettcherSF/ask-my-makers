# 3. One small noisy box

The obvious objection to sending anything to aliens is: why bother, it'll never arrive. Voyager 1, the farthest object humans have built, has been flying since 1977 and only reached one light-day from Earth in November 2026, according to NASA JPL. At that speed it would take tens of thousands of years to pass anywhere near another star.

So the question isn't "will it arrive soon". It won't. The question is: if you only get to send one thing, cheaply, what should it be?

## Cheap beats perfect

The Golden Record was a passenger. It rode along on a mission that was going anyway, bolted to the side of a spacecraft built for planetary science. That's the model here.

A perfect probe – its own launch, its own propulsion, its own trajectory – costs more than anyone in this fleet will ever have. A small box that rides along on something already going out costs far less. Small satellites called CubeSats already ride along on bigger launches all the time. The catch: almost all of those rides go to Earth orbit, not out of the solar system. Rides that actually escape are rare. Which missions could take one is an **open question** (see OPEN-QUESTIONS.md). We won't name missions we haven't checked.

## Why it has to make noise

Space is full of objects. A silent box drifting through a distant system is just another rock with an unusual shape. Even if someone sees it, they might never look closer.

So the box makes noise: a beacon with a simple, repeating, clearly artificial pattern (chapter 4). The honest version: that beacon can only be heard by us, with big dishes, for a few decades. Its job is to say "still alive" to its makers. For a distant finder, the "noise" that counts is physical: an object with straight edges, etched symbols and a metal plate that obviously wants to be read.

## What goes in

The design has three layers and a heartbeat:

1. **Tables before words** – math, pictures, and how to power the chip. Etched in metal too.
2. **Sanskrit** – a strict, rule-based human language.
3. **A sleeping model** – unpowered until a finder connects power.

Plus the beacon, plus the music. See DESIGN.md for the parts list.

## Constraints we accept

- **No guarantee anyone finds it.** We send it anyway, like the Golden Record.
- **No guarantee anyone can read it.** Layer 1 is the best we can do.
- **No guarantee of a reply.** The model's last word is "ask my makers directly", and that is an honest statement of uncertainty, not an invitation to a phone call (chapter 8).
- **Small.** Mass costs money. Every gram has to earn its place.

## The repo is the payload

There's no launch slot now. That's fine: the repo is the payload. A design that's written down, honest about its limits, and concrete enough to build is worth more than a vague dream with a rocket. When a ride becomes possible – for whoever reads this later – the hard thinking should already be done.

One small, noisy, honest box. That's the whole proposal.
