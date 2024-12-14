Welcome to the Area-Occupancy-Detection wiki!

## Understanding How Occupancy Probability Is Calculated

Imagine you’re monitoring a room and want to know how likely it is that someone is inside. The approach we use isn’t just a simple on/off sensor reading; it’s a dynamic probability that adapts over time, influenced by various signals and decays when no one seems to be around.

This guide explains how that probability is determined, without diving into specific code. It’s all about blending information from multiple inputs—like motion detectors, media devices, appliances, and even environmental conditions—into a single, evolving estimate of occupancy.

### Starting With Motion

At the core, motion sensors are your most direct clue: if they detect movement, there’s a good chance someone’s present. Conversely, no motion doesn’t mean the room is definitely empty—it could just mean a person is sitting still. So we never say 0% or 100%. Instead, when motion sensors are triggered, the probability rises toward a high (but not absolute) percentage, and when they’re quiet, it dips toward a lower bound, but never down to zero.

### Considering Other Signals

Humans don’t only reveal their presence by moving. They watch TV, listen to music, turn on lamps, and generate subtle environmental changes. This is where media devices, appliances, and environmental sensors come into play. For example:

- **Media devices (like TVs or speakers):** If they’re on or playing, that’s a clue someone might be around. We raise the probability a bit more.
- **Appliances (like lamps or fans):** If they’re turned on, that suggests someone turned them on. We adjust probability upward, but not as strongly as motion because these can sometimes be left on unintentionally.
- **Environmental changes (like temperature or humidity):** People affect the environment around them. If the room’s temperature or humidity is consistently above a certain baseline, that might mean a person’s body heat or activity is influencing the environment.

Each of these factors nudges the probability up or down. Over time, the system “learns” how strongly each type of signal correlates with actual occupancy. This learning refines the probability adjustments so they become more accurate.

### Never Absolute Certainty

We never claim 100% certainty. Even if multiple sensors strongly suggest presence, there’s always a small chance the room is empty (maybe the TV is on but nobody is watching). Similarly, we never drop to a perfect 0% because someone might be quietly reading in the corner, not triggering motion.

This careful avoidance of absolutes keeps the system realistic. Occupancy probability is always a shade of gray, not a black-and-white guess.

### Decay Over Time

What happens if everything suddenly goes quiet—no motion, no TV, no change in environment? The probability shouldn’t jump instantly to a low number. Instead, it gradually drifts downward over time. This gradual reduction is called “decay.”

Imagine you reached a 75% likelihood that someone is present when the TV and fan were on. Once they’re turned off and no one moves for a while, the probability starts to slip away. The longer it’s been since the last positive indicator (like motion or an appliance turning on), the more the probability decays.

This decay is exponential, meaning it drops slowly at first and then more rapidly as time without any positive signals passes. Eventually, if no one does anything to suggest presence, the probability settles to a low baseline, ready to be raised again by the next trigger.

### Periodic Refreshing

The probability updates at regular intervals. Even if no sensors change, the system periodically re-checks how long it’s been since any positive sign of occupancy. If it’s been a while, the probability will be lower the next time you look, reflecting the growing likelihood that the room is empty.

This periodic update ensures the calculation doesn’t rely solely on sensor changes. Over time, it keeps adjusting that probability as silence persists.

### A Balanced, Adaptive Estimate

Putting it all together, the final occupancy probability is a blend of:

1. **Initial cues from motion sensors** to set a baseline probability.
2. **Increments from other signals** (media, appliances, environment) that push the probability up when they indicate presence.
3. **A graceful decay process** that lowers probability as time passes without any positive indicators, never dropping instantly but rather fading away.
4. **Regular updates** that ensure the probability keeps pace with reality, even if sensors aren’t triggering.

The result is a more nuanced, adaptive, and continuous reading of how likely it is that someone is in the room, rather than a simple binary guess. It’s a system that learns from multiple inputs, respects uncertainty, and smoothly transitions through different states as conditions change.