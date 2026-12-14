# 4. The heartbeat

The beacon's pattern is a heartbeat: about 60 beats per minute, the resting pulse of a calm human. It's the most human sound we could think of, and no star produces it.

## When it switches on

Not at launch. The box stays quiet while it's near the planets, partly to save power and partly to avoid interfering with the mission carrying it. It switches on once it's past the heliopause, the boundary where the Sun's wind gives way to interstellar space. Voyager 1 crossed it in 2012 and Voyager 2 in 2018, at roughly 120 astronomical units from the Sun.

How the box knows it's there is an **open question**. A timer is simplest but only as good as the trajectory estimate. A small particle counter or magnetometer could detect the change, as Voyager's instruments did, but adds mass and power. See OPEN-QUESTIONS.md.

## What the beat looks like

On a radio link a heartbeat is just a timing pattern: a short pulse, a slightly weaker second pulse, then a pause, repeating about once a second. That double-pulse rhythm is what makes it read as a heartbeat rather than a clock tick. Encoding details – carrier frequency, pulse width – are left for whoever builds it.

One tempting idea is to tie the beat to the hydrogen clock from layer 1, so the beacon's timing is expressed in the same unit as everything else. That's elegant, but it doesn't change the main limit below.

## Who can hear it

Be honest about this part.

A watt-scale transmitter far from Earth is very faint. Voyager's own transmitter (about 20 watts into a 3.7 m dish) can only be heard because NASA's Deep Space Network points 70-metre antennas at it. Across the distance to another star, a signal like that disappears into noise for any receiver we can imagine.

So the heartbeat is **a near-term "still alive" signal for us**, the makers, while it's still in range. It tells us the box survived and crossed the boundary. It is not a call to aliens.

## How long it beats

The only practical power source this far from the Sun is a radioisotope one, like Voyager's radioisotope thermoelectric generators (RTGs). Plutonium-238 has a half-life of about 87.7 years, and the thermocouples age too; Voyager's power output drops by roughly 4 watts per year. So a beacon could beat for decades, not centuries.

For a tiny private payload, even that is a big ask: plutonium sources are expensive and tightly regulated. A realistic first version may not have a beacon at all. That's fine. The heartbeat is a nice feature, not the foundation.

## When it stops

Eventually the beat slows, weakens and stops. After that the box is silent, and only the passive parts remain: the etched plate, the storage, the sleeping chip. That's the part designed for centuries.

There's something fitting about it. The box beats like a heart while its makers can still listen, and goes quiet around the time they can't anymore.
