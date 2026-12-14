# 9. Radiation and patience

The box is a patience machine. It has to stay readable for longer than anything we normally build. This chapter is about the physics that works against that.

## Flash memory won't do

Ordinary consumer flash memory (USB sticks, SSDs, SD cards) stores bits as trapped electric charge. That charge leaks. Typical retention for unpowered consumer flash is on the order of 10–20 years under good conditions; specifications vary by vendor and wear, and worn cells hold data for much less. Radiation makes it worse: energetic particles can flip bits and damage the cells.

A model that should wake after centuries can't live on flash alone.

## What lasts longer

- **Mask ROM.** The data is built into the chip's wiring at the factory. There's no charge to leak. It's write-once and expensive in small runs, but it's the most natural fit for frozen model weights.
- **Radiation-hardened memory.** Space-grade parts (including some MRAM and FRAM types) are designed to tolerate radiation. They're expensive, and their real lifetime over centuries is not something anyone has tested for that long.
- **Etched metal or glass.** Low density, but practically permanent at these timescales. Good for layer 1, the power diagram and the data format. Maybe also for heavily compressed weights, if they can be made small enough. **[open question]**

## Error correction and copies

Whatever the medium, some bits will be lost. So:

- **Error-correcting codes.** Codes like Reed–Solomon (used on CDs and in deep-space communication) add redundancy so lost or flipped bits can be reconstructed, up to a limit.
- **Several copies.** On different media, in different places in the box. If one is damaged, another may survive.
- **Checksums everywhere,** so the chip can tell which copy is still good before it loads the weights.

The tradeoff is space. Every layer of redundancy takes room that could hold a bigger model. A smaller model that survives beats a bigger model that doesn't.

## The essentials go in layer 1

If everything electronic fails, the etched plate should still carry:

- the tables (chapter 5),
- the power and connector diagram,
- the data format, so the weights could be read from any surviving copy,
- the fallback line in symbols and Sanskrit.

## Power and time

The beacon's power source decays (chapter 4): decades, not centuries. The model has no power of its own; it waits. That's deliberate. Something that isn't running can't wear out from running.

## Proofs

Software for the chip can be written so that tools like SPARK/Ada prove it has no runtime errors: no crashes, no buffer overflows, bounded memory use. That matters on a chip nobody can debug. It doesn't prove the model translates well, and it doesn't protect against bit flips in the weights – that's what error correction is for.

## Patience as a design value

Most technology is built for upgrade cycles of a few years. This box is built for the opposite: to stay the same while everything around it changes. That means choosing old, simple, boring technology wherever possible. Boring survives.
