# SIDECAR

Created by Jeremy Nicks.

SIDECAR stands for Solar-Conjunction Independent Deep-Space Companion And Relay. It is a relay design that keeps spacecraft at Mars in contact with Earth through solar conjunction, the roughly two week window in every 26 month synodic cycle when the Sun sits between Earth and Mars and the direct radio link collapses into the solar corona. Today, missions answer that window with a command moratorium: no new commands, the spacecraft flies on stored instructions, and if anything goes wrong nobody on Earth knows until the planets drift apart.

Status: Invention record. Provisional patent filing in preparation.

## The problem

Near conjunction, the radio path from Earth to a Mars spacecraft passes through the Sun's corona, and coronal plasma bends, delays, and jitters the signal. The measure is the Sun Earth Probe angle, the angle at Earth between the Sun and the spacecraft. Degradation builds inside about 5 degrees, turns severe inside about 3 degrees, and below roughly 2 to 3 degrees no practical direct link closes at useful rates. The window inside plus or minus 3 degrees is about 13 days wide, which is why the practical outage is about two weeks, every cycle, for every Mars mission. For a crewed mission it is a standing gap in the architecture: two weeks with no ground support in a contingency, at the moment the crew is farthest from help.

The standing answers each fail a different way. Bigger radios and higher frequencies fight the corona head on and physics still caps the link at beacon class inside about 3 degrees. Moratoriums surrender for two weeks. A relay at the Sun Earth Lagrange points is a true geometry fix costed as permanent flagship infrastructure, which is why it has never been built. All three assume the blackout is a wall across the whole sky. It is a cone a few degrees wide. SIDECAR is built on that fact.

## The design: an offset companion

Place a small companion relay spacecraft in the same heliocentric orbit as the host mission, offset by 8 to 10 degrees of orbital longitude. At the host's deepest conjunction, the companion's own line to Earth passes 4.8 to 6.0 degrees from the Sun, outside the zone where links collapse, while the host's line passes through the middle of it. The pair is never inside the shadow at the same time, because the shadow is only a few degrees wide and the offset is two to three times that width. Traffic routes host to companion to Earth on a two hop path: about 0.21 to 0.27 AU on the first hop, about 2 minutes at light speed, and an ordinary deep space hop from the companion to Earth.

The companion is a MarCO class craft, in the 25 to 60 kg range, with a Ka band transponder, a coherent X band channel, a modest propulsion module, and delay tolerant networking as its routing layer. Every element is flight proven hardware. Three rules define it. Total non-interference: it draws nothing from the host after separation, and if it fails the host is exactly as well off as if it had never flown. The product claim is continuous contact, not full rate: relayed rates fall toward the deepest point and recover symmetrically. And graceful failure: every failure mode returns the host to precisely today's practice, never below it.

Routing is governed by a handover rule keyed to the host's measured Sun Earth Probe angle, with pre set thresholds at which traffic migrates from the direct link to the relay in priority order, beginning before the direct link fails, and returns as the angle opens. The offset itself costs little: it can be targeted directly at injection, or built with a burn of a few hundred meters per second applied a year or more ahead, letting differential orbital drift do the rest.

## The permanent fix: the Sentry Pair

The companion fixes one mission for one conjunction. The permanent form fixes the route. Park two relay sentries indefinitely in Mars's own orbit, one leading the planet by 8 to 10 degrees of orbital longitude and one trailing it by the same amount, like lighthouses bracketing a harbor. They belong to no single mission. Every spacecraft at Mars routes through whichever sentry stands outside the shadow when conjunction comes, and conjunction returns every 779.9 days, forever. When one sentry later crosses its own conjunction, the other is on the far side of the planet, fully in the clear. Replacement sentries are introduced on the synodic cycle so the bracket never has a gap. If traffic outgrows a pair, sentries spaced along the orbit grow the pair into a ring on the same design.

## The figures

- sidecar-diagram.svg and sidecar-diagram.png: Panel A, the conjunction geometry, the host inside the shadow and the companion outside it. Panel B, the coverage timeline, about 14 blackout days for the host alone against zero for the pair.
- sidecar-permanent.svg and sidecar-permanent.png: the permanent Sentry Pair architecture.

## Honest limits, in short

Hop one still crosses the corona, so the claim is continuous contact, not full science rate at the deepest point. One companion is one point of failure for the conjunction link; its failure returns the host to today's practice, and a leading and trailing pair removes that mode. The bottom of the offset band, 8 degrees, is marginal, and 9 to 10 degrees is the honest design point. Solar weather can degrade links the averages say should hold, which is why the store and forward layer is carried as a real backup. A sentry is a small relay satellite of a few hundred kilograms, not a companion class craft, and no honest cost figure for the Sentry Pair exists yet. Nothing here has flown as a system. The components have, and the flight demonstration criterion is binary: one companion, one host, one conjunction, and the moratorium does not happen.

## At light year scale

Nothing known to physics carries a usable message faster than light, and entanglement cannot transmit information by itself. At interstellar distance the sentry idea becomes a ladder of relay probes carrying messages by store and forward, where what can be engineered is bandwidth, reliability, and autonomy, never speed. The principle survives the scaling because it was never about the Sun. It is about placing a patient machine where the direct path fails, and letting it carry the message the rest of the way.


## More from Second Desk

- Data catalog and marketplace, 203,545 listings across 32 families: https://seconddesk.onrender.com
- US business filings API, 5.8 million plus records, plans and keys on the site: https://seconddesk.onrender.com
- Everything I publish, in one place: https://github.com/second-desk-data
