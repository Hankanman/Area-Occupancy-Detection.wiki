# An Introduction to the Area Occupancy Detection Integration

The Area Occupancy Detection integration uses probability and Bayesian logic to determine how likely it is that a room is currently occupied. Instead of relying on a single sensor (like a motion sensor) to make a yes-or-no decision, it combines multiple pieces of evidence to arrive at a more nuanced probability score. This guide walks you through the reasoning process behind these calculations, helping you understand what’s happening under the hood.

## The Core Idea: Bayesian Probability

At the heart of the calculation is the concept of *Bayesian probability.* In simple terms, Bayesian probability is a way of continuously updating your belief about something (in this case, whether a room is occupied) as you gather new evidence.

- **Prior Belief**: Imagine you start with a baseline assumption about occupancy—maybe you guess there’s a 20% chance the room is occupied at any given moment with no extra information.
- **New Evidence**: As sensors provide updates—such as motion being detected, a TV turning on, or a door opening—you adjust your probability. Each piece of evidence influences your belief, making the occupancy likelihood go up or down.

The result is a probability that changes in real-time, reflecting both current sensor readings and what the system has learned from past trends.

## Combining Multiple Sensors

The integration can work with a variety of sensor types: motion detectors, media devices, appliances, doors, windows, lights, and even environmental measurements like light levels, temperature, and humidity. Each sensor type provides clues:

- **Motion Sensors**: Typically the strongest indicators. If motion is detected, the probability of occupancy increases significantly.
- **Media & Appliances**: If a TV is on or a computer is active, that adds to the likelihood that someone is present.
- **Doors, Windows, Lights**: Changes in doors, windows, or lights can mean someone just entered, opened a window, or turned on a lamp, nudging the probability upward.
- **Environmental Sensors**: Subtle changes—like a slight increase in room temperature or humidity—can indicate recent human presence. These are usually weaker signals, but they help refine the estimate.

The system treats each sensor as a piece of a puzzle. One sensor alone might not give you the complete picture, but combined, they create a rich tapestry of evidence that supports (or refutes) the presence of people in the space.

## Historical Learning

Over time, the integration learns from what it observes. This historical learning helps it understand which sensors are more reliable indicators of occupancy. For example:

- If it notices that whenever the TV is on, there’s usually motion soon afterward, it might learn to trust the TV as a strong signal.
- If it sees that the temperature sensor rarely correlates with actual occupancy, it might treat temperature readings as weaker signals going forward.

This learning happens automatically. As days pass, the system refines its internal understanding of how each type of sensor reading should influence the final occupancy probability. The longer it runs, the more nuanced its calculations can become.

## Adjusting Probability With Evidence

When a sensor sends new data, the system asks: “If the room is occupied, how likely am I to see this sensor state? If the room is not occupied, how likely am I to see this sensor state?” By comparing these two ideas, it adjusts the existing probability accordingly.

- **Strong Evidence**: A sudden motion detection might push the probability from something low (like 20%) to something much higher (like 80% or 90%), because motion strongly suggests someone is there.
- **Subtle Evidence**: A door opening might only nudge the probability a little bit, say from 60% to 65%, since a door’s state might not always mean someone is inside—maybe it was opened earlier and nobody entered.
- **Conflicting Evidence**: If all sensors are quiet (no motion, no devices on), the probability will slowly decrease over time, reflecting that absence of evidence is evidence of absence, at least eventually.

This continuous, gentle updating keeps the calculation fluid and always based on the latest situation.

## Decay Over Time

An important part of the logic involves what happens after evidence stops coming in. If sensors remain inactive for a while, the probability doesn’t stay high forever. Instead, the system applies a concept called *decay.*

- **Decay Mechanism**: Think of decay as the system’s memory fading over time. If nobody triggers any sensors for a certain period, the system becomes less confident that the room is still occupied. The probability slowly drifts downward.
- **Why Decay?**: This prevents outdated evidence from keeping the occupancy probability stuck at a high level. For instance, if someone triggered a motion sensor an hour ago but nothing has happened since, it’s more likely they left.

The decay speed and rules can be tuned based on your preferences, ensuring the system feels natural for your specific environment.

## Choosing a Threshold

The system provides a probability (e.g., “There’s currently an 85% chance the room is occupied”). Since probabilities are numbers, you might wonder how to turn them into a definitive yes-or-no answer for automations or alerts. This is where the threshold comes into play.

- **Threshold**: You set a threshold percentage (say 50%) to determine when the binary occupancy sensor turns “on.”  
- **Above Threshold**: If the calculated probability is higher than the threshold, the system considers the room “occupied.”
- **Below Threshold**: If the probability drops below the threshold, it considers the room “not occupied.”

Adjusting this threshold lets you decide how sensitive or strict the system should be.

## Example: A Changing Scene

Let’s walk through a short scenario to illustrate the calculations:

1. **Start**: It’s morning, and with no recent evidence, the probability is at 10%.
2. **Motion Detected**: Someone enters, triggering the motion sensor. The system updates the probability, maybe jumping to 85%.
3. **TV On**: The TV turns on, adding more evidence of presence. This might raise the probability to 90%.
4. **No Activity for a While**: After some time, no further motion or changes occur. The system begins to gradually reduce the probability—maybe it drifts down from 90% to 70% over ten minutes.
5. **Door Opens**: Suddenly, a door opens again. If historically this correlates with entry, it might bump the probability back up to 75%.
6. **Extended Quiet**: Eventually, if the room remains quiet for a long period, the probability decays further down, say to 30%, and then below your threshold. Now the system regards the room as likely empty.

At each step, new evidence nudges the probability up or down. Over many such cycles, the system learns which patterns matter and which don’t, becoming more reliable with time.

## Conclusion

The occupancy calculation is like a conversation between sensors and statistics. Instead of rigid rules, it’s more like a balanced negotiation: each piece of evidence has its say, and the system listens carefully, always updating its stance on occupancy. By combining various sensor inputs, applying historical learning, and managing probability decay, it offers a flexible and adaptive way to estimate whether a space is occupied.

This dynamic process makes the Area Occupancy Detection integration a powerful tool—one that can adapt to your environment, grow smarter with experience, and provide you with a more human-like sense of when a room is truly in use.