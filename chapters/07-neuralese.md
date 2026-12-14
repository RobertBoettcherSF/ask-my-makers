# 7. Neuralese

"Neuralese" is the nickname for the language models think in. It isn't words. It's dense vectors: long lists of numbers, a few thousand per step, that a model passes from one layer to the next, or in some setups to another model. If you've ever wondered what an AI "really thinks", the honest answer is: a few thousand numbers at a time, none of which mean anything on their own.

## Readable by one

Those numbers mean something only to the model that made them, or to a model built to share its codebook, the agreed table that says which vector stands for what. Hand the vectors to anyone else and you've handed over a very precise list of nothing in particular.

So in the box, neuralese has exactly one job: it's the chip model's internal working language. It exists while the chip is powered and is gone when the power goes. Nothing in the box stores it for a finder, and a finder couldn't read it if we did. It is not a fourth layer, not a message, and not a secret greeting hidden in the weights. If this book ever says otherwise, fix the book.

## Translation needs something shared

Can neuralese be translated at all? Sometimes, a little. In "Translating Neuralese" (Andreas, Dragan & Klein, 2017, [arXiv 1704.06960](https://arxiv.org/abs/1704.06960)), the authors took agents that had invented their own vector messages and translated those messages into English. There was no dictionary to learn from. The trick was the shared world: a message and a phrase count as translations of each other when they leave a listener with the same beliefs about the same situation. No shared situation, no translation.

There's a second catch. Being able to decode something from a model's vectors doesn't mean the model relied on it. A step can be readable and still unused; the [neuralese-ada thesis](https://github.com/RobertBoettcherSF/neuralese-ada/blob/main/docs/THESIS.md) spells this out in its limits section. Decodable is not the same as understood, and not the same as used.

For the box, that settles the design. The shared situation is layer 1: hydrogen, counting, primes, pictures (chapter 5). The bridge stands on those tables. Sanskrit (chapter 6) is the human end of the bridge, neuralese is the machine end, and the model is the traffic in between. A finder crosses on the tables or not at all.

## A checkable boundary

[neuralese-ada](https://github.com/RobertBoettcherSF/neuralese-ada) starts from a blunt observation: banning dense machine-to-machine messages doesn't work. Once models run in feedback loops, whatever carries information best gets used. So instead of hoping the messages become readable, make them checkable wherever they cross a boundary:

- **Exact framing.** Every message has a fixed header, stated sizes and a checksum, all checked before any value is used.
- **Exact integer arithmetic.** Values are Q16.16 fixed-point numbers with one power-of-two scale per vector, summed in 64-bit accumulators and rounded by one stated rule. Two computers get the same bits, not "roughly the same answer".
- **Refusal over guessing.** A message decoded with the wrong codebook is refused, and the error names both codebook ids. Nothing is quietly repaired or clamped.
- **Written for proof.** Plain Ada with contracts, written so SPARK can prove them later. The proof run hasn't happened yet.

A tool like that could sit at the seams inside the box: checking what goes into the model as layer 1 symbols, what comes out as Sanskrit or symbols, and what the model passes between its own stages. It wouldn't read the thoughts. It would make sure every message crossing a seam is well formed, in range and paired with the right codebook, or stop it and say why.

To be plain: **this is an idea for the box, not something built for it.** neuralese-ada is a toolkit for checking messages on ordinary computers. Nobody has put it on a chip, sized it for one, or tested it with any model chosen for the box. **[not built]**

## What proofs can't do

Proofs, once they're run, can cover structure, exactness and bounds: a frame parses exactly one way, the arithmetic rounds as stated, nothing overflows, nothing crashes, every error is reported. On a chip nobody can debug, that's worth a lot.

They never cover meaning. No proof will show that the model's Sanskrit says what the tables meant, or that a translation is right. There is no verified translator in this box, and no later version of this book should promise one.

The model will be confidently wrong sometimes. Small language models are fluent before they are accurate, and this one will be talking to someone nobody trained it for. That's why chapter 8's line exists:

> "Don't know for sure, please ask my makers directly."

And it's why that line promises no reply. It's an honest shrug in a fixed format, which is roughly the most a boundary check can guarantee.

## What the box must never claim

- That neuralese is a message for the finder.
- That decoding a vector shows what the model meant, or what it used.
- That the translator is verified, proven or correct.
- That neuralese-ada runs in the box. Until someone builds it, it's a design idea.

## Links

- neuralese-ada: https://github.com/RobertBoettcherSF/neuralese-ada
- Its thesis: https://github.com/RobertBoettcherSF/neuralese-ada/blob/main/docs/THESIS.md
- Andreas, Dragan & Klein, "Translating Neuralese" (2017): https://arxiv.org/abs/1704.06960
- Related chapters: 5 (Tables before words), 6 (Pāṇini's rulebook), 8 (Ask my makers directly), 9 (Radiation and patience)
