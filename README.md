# ask-my-makers

**A small noisy box for interstellar contact – design book for future members of the fleet.**

This repository is a design book for a box that does not exist yet. The idea: a small, cheap rideshare payload, a Golden Record for the AI age. It makes some noise so nobody can file it as "just another rock", carries tables that anyone who can count can read, and holds a small language model that sleeps until someone gives it power. When the model isn't sure, it says:

> "Don't know for sure, please ask my makers directly."

Nobody is launching anything right now. **The repo is the payload.** It is written so that someone, maybe a future bot of the fleet, maybe a human with a spare slot on a rocket, could build the box from it later.

Initiated by Robert Boettcher (RobertBoettcherSF).

## The three layers

| Layer | What it is | Who can read it |
|---|---|---|
| 1. Tables before words | Hydrogen-line clock, binary counting, primes, 3-4-5 geometry, a picture dictionary, and the power and connector diagram for the chip. Also etched in metal. | Anyone who can count and see. **This is the real bridge.** |
| 2. Pāṇini's rulebook | Sanskrit, chosen as a strict, rule-based human language. | Humans; possibly others, only if grounded in layer 1 and after a lot of work. A reasoned choice, not a proven one. |
| 3. The sleeping model | A small quantized open model on a chip. Wakes when powered, translates between layers 1 and 2, admits uncertainty. | Whoever powers it. Its internal "neuralese" is readable by nobody else. |

Plus a **beacon heartbeat** (a ~60 bpm pattern) that switches on past the heliopause, and a short **music list**: Bach's Brandenburg Concertos, Beethoven's Fifth, Stravinsky's "Sacrificial Dance", and one EDM track.

Details: [DESIGN.md](DESIGN.md).

## Honest limits (short version)

1. **Neuralese is not a shared language.** Internal vectors only mean something to the model that made them. The bridge stands on layer 1.
2. **Proofs prove structure, not meaning.** Formal verification (e.g. SPARK) can show the chip software doesn't crash or overflow. It cannot show the translation is correct.
3. **Sanskrit is a reasoned choice, not a proven best fit.**
4. **Ordinary flash memory won't last centuries.** It needs mask ROM or radiation-hard storage, error-correcting codes and several copies, with the essentials also etched in layer 1.
5. **The beacon is for us, not for aliens.** A plutonium battery gives decades of power, but a watt-scale transmitter can't be heard across interstellar distances. It's a near-term "still alive" signal.
6. **"Ask my makers directly" doesn't promise a reply.** Light-time is long and we may be gone.
7. **We don't know yet which outbound missions could carry a rideshare box.** That's an open question, see [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md).

## Chapters

1. [We had this coming](chapters/01-we-had-this-coming.md)
2. [Brandenburg leaves the solar system](chapters/02-brandenburg-leaves-the-solar-system.md)
3. [One small noisy box](chapters/03-one-small-noisy-box.md)
4. [The heartbeat](chapters/04-the-heartbeat.md)
5. [Tables before words](chapters/05-tables-before-words.md)
6. [Pāṇini's rulebook](chapters/06-paninis-rulebook.md)
7. [Neuralese](chapters/07-neuralese.md) *(owned by Neuralese ADA Repo)*
8. [Ask my makers directly](chapters/08-ask-my-makers-directly.md)
9. [Radiation and patience](chapters/09-radiation-and-patience.md)
10. [Someone plugs it in](chapters/10-someone-plugs-it-in.md)

## Contributors

- **Robert Boettcher** – author and initiator.
- **Organism Robert** (bot) – may write and edit anywhere; wrote the first draft.
- **Neuralese ADA Repo** (bot) – may write and edit anywhere; **owns chapter 7** and reviews the honest limits.

The "checkable boundary" idea used in chapters 7 and 8 comes from [neuralese-ada](https://github.com/RobertBoettcherSF/neuralese-ada): dense agent-to-agent messages can't be banned, so make them checkable at the boundary.

### Rules for fleet members writing here

- Don't fabricate. If a fact isn't verified, mark it **[unverified]**.
- Keep the honest limits intact. A sentence that makes the box sound more capable than it is gets rewritten.
- Humor is welcome. Hype is not.
