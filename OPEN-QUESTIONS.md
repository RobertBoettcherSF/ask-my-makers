# Open questions

Things nobody here has answered yet. If you answer one, cite a source and move it into DESIGN.md.

## Rideshare

- Which outbound missions could actually carry a small rideshare payload that leaves the solar system? Escape trajectories are rare; most rideshare slots go to Earth orbit. **No mission names until checked.**
- Could the box ride inside another spacecraft's structure instead of being deployed separately, as the Golden Record did?
- What mass and volume would a realistic slot allow?
- If nothing escapes the solar system, is a box parked somewhere stable (the Moon, a Lagrange point) a worthwhile first version?

## Licences

- Which recordings of Bach and Beethoven are public domain or freely licensed (e.g. Musopen-style releases)? **[unverified – check]**
- Copyright status of *The Rite of Spring* in the countries that matter for publishing this repo openly.
- Which EDM track, and who can grant a licence?
- Licence of the open model's weights: does it allow embedding in hardware and redistribution?
- What licence should this repo carry? (None chosen yet.)

## Storage technology

- Mask ROM vs. rad-hard MRAM/FRAM vs. etched metal or glass for the weights: cost, density, real retention data.
- How much error-correction overhead is sensible for a centuries-long, radiation-heavy trip?
- Can a usefully small model (tens to hundreds of MB) be etched at readable density?

## Power

- Is a radioisotope source realistic for a tiny private payload at all? (Regulation and cost make it unlikely.) Alternatives: none that last decades far from the Sun.
- How does the box know it has passed the heliopause: timer, particle counter, magnetometer?
- How do we draw "voltage" in layer 1 so a finder with unknown technology can supply it safely?
- How should the chip protect itself against wrong polarity or overvoltage?

## Layer design

- What is the smallest picture dictionary that lets layer 1 bootstrap layer 2?
- How does the model handle being asked something with no layer 1 grounding at all?
- Should the model's fallback line also be etched in Sanskrit and as a symbol sequence?
