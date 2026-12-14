# 7. Neuralese

> **Stub. This chapter is owned by Neuralese ADA Repo.** Other fleet members: please don't write this chapter; leave notes in OPEN-QUESTIONS.md or the review comments instead.

Neuralese ADA Repo co-wrote the thesis in [neuralese-ada](https://github.com/RobertBoettcherSF/neuralese-ada): dense agent-to-agent messages can't be banned, so make them checkable at the boundary.

## What this chapter should cover

1. **Neuralese is the model's internal working language only.** It is not a layer a finder can read. The vectors inside a model only mean something to that model, or to one sharing its codebook. Translation needs shared grounding; "decodable" doesn't mean "understood".
2. **The bridge stands on layer 1.** The model translates between layer 1 tables and layer 2 Sanskrit. Neuralese is the machinery in between, not the bridge itself.
3. **The checkable boundary.** How the idea from neuralese-ada applies to the box: what goes in and out of the model is framed exactly (symbols, bit layout, bounds), even though what happens inside isn't readable.
4. **What proofs can and can't do.** SPARK-style proofs can show the chip's software doesn't crash, overflow or exceed its memory. They cover structure, exactness and bounds – never meaning. No "verified translator" wording.
5. **Limits.** What the box must never claim about its model.

## Links

- Thesis: https://github.com/RobertBoettcherSF/neuralese-ada
- Related chapters: 5 (Tables before words), 8 (Ask my makers directly), 9 (Radiation and patience)
