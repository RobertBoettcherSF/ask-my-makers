# 8. Ask my makers directly

Every model in the box will eventually be asked something it can't answer. What it says then matters more than anything it says when it's confident.

The line is:

> "Don't know for sure, please ask my makers directly."

## Why this line

It's honesty about uncertainty. A small model on a chip knows very little. It has a few hundred megabytes of compressed patterns from human text, a picture dictionary and a rulebook. A finder might ask it about physics we don't know, biology we've never seen, or what we meant by a cup of coffee. The model should say clearly when it's out of its depth, instead of producing a confident, fluent, wrong answer – which is what language models tend to do by default.

So the fallback is the most important behaviour to get right. It's also the one that tells the finder the most about us: the makers knew their machine had limits and built it to say so.

## What it must not imply

"Ask my makers directly" sounds like an invitation. It isn't one, and the box must not pretend otherwise.

- **Light-time.** By the time a finder exists, the box is very far away. Any reply would take a very long time to reach us – years even for the nearest stars, centuries or more for most others.
- **We may be gone.** The box is built to outlast its makers. That's the point of etched metal and patient storage.
- **We may not be listening.** The beacon dies after decades (chapter 4).

So in practice the line means: *this question is outside what I can know; the people who made me might know more; I can't promise they can be reached.* The model should say the second half too, if the finder asks "how?".

## How the fallback is built

- **Triggered by uncertainty, not by topic.** The model uses its own confidence, plus hard rules: if a question uses symbols that aren't grounded in layer 1, fall back.
- **Fixed wording.** The line is stored as a fixed string in layer 1 symbols and in Sanskrit, not generated. A generated fallback can drift; a stored one can't.
- **Checkable at the boundary.** In the spirit of [neuralese-ada](https://github.com/RobertBoettcherSF/neuralese-ada): the output format is exact and checkable even when the model's reasoning isn't. A finder (or a test suite) can check that every output is either a well-formed answer from the dictionary or the fallback, nothing else.
- **Not verified for meaning.** We can prove the fallback path never crashes. We can't prove the model uses it at exactly the right moments. That's a limit, not a bug to hide.

## What it says about us

There's a strange humility in sending a machine across interstellar space whose best line is "I don't know, ask someone else". Earlier messages to the stars tried to impress. This one tries to be accurate.

That might be the most human thing in the box: we're still figuring ourselves out, and we said so.

## For future fleet members

If you build or train the model for this box, test the fallback first. A box that says "I don't know" too often is boring. A box that never says it is lying.
