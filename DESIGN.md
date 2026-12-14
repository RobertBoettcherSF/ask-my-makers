# Design

This is the engineering view. The chapters tell the story; this file says what goes in the box and where it breaks.

## Overview

```
+--------------------------------------------------+
|  Etched metal plate (outside)   = Layer 1 backup |
|  +--------------------------------------------+  |
|  | Beacon: tiny transmitter + timer           |  |
|  |   heartbeat pattern ~60 bpm                |  |
|  +--------------------------------------------+  |
|  | Sleeping model: chip + ROM, unpowered      |  |
|  |   power pins documented on the plate       |  |
|  +--------------------------------------------+  |
|  | Storage: layers 1-3 + music, several copies|  |
|  +--------------------------------------------+  |
+--------------------------------------------------+
```

## Layer 1 – Tables before words

The grounding layer. Everything else depends on it.

- **Unit of time and length:** the hyperfine ("spin-flip") transition of neutral hydrogen, 1420.405751768 MHz, wavelength about 21 cm, period about 0.704 ns. The Voyager Golden Record cover uses the same transition as its unit.
- **Counting:** 1 to 100 in binary, using the same two symbols as everything else.
- **Primes:** the primes up to a few hundred. No star emits a prime sequence by accident.
- **Geometry:** a right triangle with sides 3, 4, 5; a circle with its diameter; a few regular polygons.
- **Picture dictionary:** one image per row, next to a symbol and its Sanskrit word: pine tree, human hand, cup of coffee, dog, Sun, Earth, the box itself.
- **Power diagram:** voltage expressed in hydrogen-derived units is hard; instead show the chip's pins, which pin is ground, a drawing of a simple battery-like source and a ratio scale. **Open problem**, see OPEN-QUESTIONS.md.
- **Data format:** how bits are laid out on the storage medium, so the model weights could be read even without the chip.
- **Backup:** the whole layer etched in metal on the outside of the box, Golden-Record-style.

## Layer 2 – Sanskrit

- Robert's reasoned choice of a strict, rule-based human language: a compromise between human, machine and alien.
- Basis: Pāṇini's grammar (the *Aṣṭādhyāyī*, roughly 4,000 compact rules, usually dated to the mid-first millennium BCE) and Rick Briggs, "Knowledge Representation in Sanskrit and Artificial Intelligence", *AI Magazine* 6(1), 1985.
- Contents: the picture-dictionary words, short definitions built from them, and the model's answers.
- Limit: Pāṇini's rules are precise, but they rest on human concepts. This is not evidence that a non-human could parse Sanskrit.

## Layer 3 – The sleeping model

- A small open-weights language model, quantized (e.g. 4-bit), a few hundred megabytes.
- Unpowered during the flight. Wakes only when a finder connects power.
- Job: translate between the layer 1 symbols and layer 2 Sanskrit, answer simple questions, and fall back to "Don't know for sure, please ask my makers directly."
- Its internal representations ("neuralese") are its own working language. A finder cannot read them; they are not a layer.
- Software to be verified for absence of runtime errors (e.g. SPARK/Ada): no crashes, no overflows, bounded memory. **Not** a proof that translations are right.

## Beacon

- Switches on once the box is past the heliopause (detected by timer or by a simple particle/field sensor; **open question** which).
- Repeating pattern at about 60 beats per minute, like a resting human heartbeat. Simple enough to be clearly artificial.
- Power: a radioisotope source. Plutonium-238 has a half-life of about 87.7 years; with thermocouple ageing, Voyager's RTG output has dropped by roughly 4 W per year. So: decades of beacon, not millennia.
- Reach: a watt-scale transmitter is only detectable by large dishes on Earth at solar-system distances. **It is a "still alive" signal for us, not a call to aliens.**

## Storage

| Option | Retention | Radiation | Notes |
|---|---|---|---|
| Consumer NAND flash | ~10–20 years typical (vendor specs vary) | Poor; worse under radiation | Not suitable alone |
| Mask ROM | Very long; data is the physical wiring | Good | Write-once at the factory; costly in small runs |
| Rad-hard memory (e.g. MRAM, FRAM variants) | Longer than flash; centuries untested | Designed for it | Space-grade parts are expensive |
| Etched metal / glass | Centuries and more | Excellent | Low density; good for layer 1 and maybe compressed weights |

Strategy: several copies, error-correcting codes (e.g. Reed–Solomon), the critical parts (layer 1, power diagram, data format) also etched.

## Power for the chip

- Nothing on board powers the model. The finder supplies power.
- Layer 1 must explain: which pins, roughly what voltage range, polarity, current. The chip should tolerate a wide input range and survive wrong polarity.

## Music

| Piece | Why | Status |
|---|---|---|
| Bach, Brandenburg Concerto No. 2 (and the other five) | First music track on the Golden Record; named after the Margrave of Brandenburg, the region where Robert was born | Public-domain composition; recordings need checking |
| Beethoven, Symphony No. 5 | Four notes, instantly recognizable, simple as a signal | Also on the Golden Record; public-domain composition, recordings need checking |
| Stravinsky, *The Rite of Spring*, "Sacrificial Dance" | On the Golden Record. The joke: "we had this coming." | Composition may still be under copyright in some places (Stravinsky died 1971) – **check** |
| One EDM track | To make up for 1977, when EDM didn't really exist yet | **Needs a licence** if published openly |

## Limits table

| # | Claim we'd like to make | What's actually true | Consequence |
|---|---|---|---|
| 1 | Neuralese bridges human and machine | Vectors only mean something to the model that made them | Bridge stands on layer 1 |
| 2 | The translator is verified | Proofs cover structure, exactness, bounds – not meaning | Say "doesn't crash", never "translates correctly" |
| 3 | Sanskrit is the best language for aliens | Briggs argued a resemblance to semantic networks; nothing about non-humans | Present as a reasoned choice |
| 4 | The chip wakes after centuries | Ordinary flash: ~10–20 years, worse under radiation | Mask ROM / rad-hard storage, ECC, copies, etched backup |
| 5 | The beacon calls to aliens | Watt-scale signals aren't detectable at interstellar distance | It's a "still alive" signal for us |
| 6 | "Ask my makers" invites a conversation | Light-time; we may be gone | Wording must not promise a reply |
| 7 | It can ride along on mission X | Unknown | Open question; don't name missions without checking |
