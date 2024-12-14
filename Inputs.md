# Detailed Inputs & Influence on Occupancy Calculations

This article breaks down the various sensor inputs, configuration options, and parameters of the Area Occupancy Detection integration. Understanding how each input contributes will help you fine-tune and leverage the system for more accurate and responsive occupancy detection.

## Overview of the Bayesian Approach

The integration uses a Bayesian approach to combine probabilities from multiple sources. Rather than relying on a single sensor (e.g., a motion detector), it considers several inputs to refine the estimate of whether a space is occupied. Each sensor type and configuration parameter affects the "prior probability" and updates that probability based on current readings, historical data, and learned behavior.

## Key Inputs and Parameters

### 1. Motion Sensors

**Role**: Primary drivers of occupancy detection.  
**Expected States**: On/Off, typically representing motion detected vs. no motion.

**Influence**:
- **When Motion is Detected**: Motion sensors strongly increase the occupancy probability. For example, a single motion sensor turning `on` might raise the probability close to a high baseline (e.g., ~90%), reflecting that motion is a strong direct indicator of presence.
- **When No Motion is Detected**: Over time, if no motion is detected, the probability will decay or remain low, depending on other inputs.
- **Number of Sensors**: Multiple motion sensors in the same area can provide more coverage and confidence. If motion is detected in any one of them, the likelihood of true occupancy goes up.

**Tuning Tips**:
- Place motion sensors strategically to cover main entry and usage points.
- Add more motion sensors if the area has corners or segments not consistently covered by a single sensor.

### 2. Media Devices (e.g., TV, Media Players)

**Role**: Activity indicators suggesting ongoing presence (e.g., TV turned on likely means someone is present).

**Expected States**: Playing, paused, idle, off.

**Influence**:
- **Active States (Playing/Paused)**: Increase the occupancy probability, although often less strongly than motion sensors. A TV on and playing content suggests ongoing activity, thus raising the probability.
- **Inactive States (Off/Idle)**: Has little to no upward pressure on occupancy probability. If media devices are off, they neither confirm nor strongly refute occupancy.  
 
**Tuning Tips**:
- Only consider devices frequently used when the area is occupied. A TV that’s often left on might skew results.
- Disable or remove devices that run autonomously (like always-on screens) if they don’t correlate well with human presence.

### 3. Appliances (e.g., Fans, PCs, Coffee Machines)

**Role**: Indirect indicators of presence; if an appliance is on, it may mean someone is using or recently used the space.

**Expected States**: On/Off, or active vs. standby.

**Influence**:
- **On or Active**: Slightly boosts occupancy probability, assuming that appliances are not usually left running without someone around.
- **Off or Inactive**: Provides neutral evidence, not decreasing probability but not raising it either.

**Tuning Tips**:
- Include appliances that typically run only when people are present. Avoid appliances that run on timers or schedules without human intervention.

### 4. Illuminance Sensors (Light Level)

**Role**: Environmental feedback indicating room conditions (e.g., changes in brightness when someone turns on lights or opens blinds).

**Expected States**: Numeric light level (e.g., lux).

**Influence**:
- **Increasing Light Level Above Baseline**: May slightly increase probability if it historically correlates with occupancy (e.g., lights turned on by a person).
- **No Significant Change**: If the illuminance remains at a baseline level, the sensor’s influence is minimal.

**Tuning Tips**:
- Ensure the sensor’s light reading is stable. Large random fluctuations reduce its usefulness.
- Pair illuminance sensors with consistent occupant behavior—like always turning on a lamp when entering—to make them more predictive.

### 5. Humidity & Temperature Sensors

**Role**: Subtle environmental changes that can correlate with human presence (e.g., rising CO₂, humidity, or slight temperature changes).

**Expected States**: Numeric readings for humidity or temperature.

**Influence**:
- **Above-Normal Baseline**: If historical analysis shows humidity or temperature spikes correlate with presence, the integration uses these deviations to nudge probability upward.
- **Stable/No Change**: Without significant variation, these sensors exert minimal influence. They serve as refinements rather than core triggers.

**Tuning Tips**:
- Only useful if environmental changes are indeed influenced by occupants.  
- Not all areas benefit from these inputs—consider disabling if they add noise without meaningful correlation.

### 6. Door & Window Sensors

**Role**: Suggest entry/exit events, ventilation actions.

**Expected States**: On (open) / Off (closed).

**Influence**:
- **Doors/Windows Opening**: Can slightly increase occupancy probability if historically correlated (e.g., door opening often precedes or accompanies presence).
- **Doors/Windows Closed**: Neutral or slightly less indicative—closed doors alone don’t strongly confirm absence, but a recently opened door might hint that someone has entered.

**Tuning Tips**:
- Best used when an area is only accessible through a monitored door.
- Not as strong as motion but can help refine or confirm occupancy patterns.

### 7. Lights

**Role**: Man-made lighting changes indicating occupant intervention (e.g., turning lights on/off).

**Expected States**: On/Off.

**Influence**:
- **Lights On**: Often raises probability if correlated with occupancy (people usually turn on lights when present).
- **Lights Off**: Not necessarily indicating absence—someone might be sitting quietly in daylight—but can reduce certainty if it deviates from normal occupied patterns.

**Tuning Tips**:
- Integrate lights that humans directly control. Automated lights triggered by motion sensors outside the system may create loops or false positives.

## Configuration Parameters

### Threshold

**Definition**: The occupancy probability at which the binary sensor turns `on`.

**Influence**:
- **High Threshold (e.g., 70%)**: Requires stronger evidence. The binary sensor stays off until multiple strong signals confirm presence.
- **Low Threshold (e.g., 30%)**: More sensitive, turning on with slight evidence. Can lead to more false positives if set too low.

**Tuning Tips**:
- Start around 50% and adjust based on your comfort level.  
- Use the `number` entity to adjust threshold dynamically without reconfiguring.

### History Period

**Definition**: The number of days the integration analyzes to learn priors and sensor correlations.

**Influence**:
- **Longer History (14-30 days)**: More stable, accurate priors but slower to adapt to new patterns.
- **Shorter History (1-7 days)**: More responsive to recent behavior changes but may be noisier.

**Tuning Tips**:
- Adjust based on the consistency of occupant behavior. Seasonal variations might warrant a slightly longer history.

### Decay Settings

**Parameters**: `decay_enabled`, `decay_window`, and `decay_min_delay`.

**Influence**:
- **Decay Enabled**: When no active triggers are detected for a certain period, the probability gradually decreases.
- **Decay Window**: How quickly the probability returns toward a baseline if no triggers appear.
- **Decay Min Delay**: How long after the last positive trigger before decay starts.

**Tuning Tips**:
- A shorter decay window = occupancy probability falls quickly when no new evidence appears.
- A longer decay window = more persistent occupancy indication, suitable for rooms where occupants remain still for extended periods.

### Historical Analysis Enabled

**Definition**: Controls whether the integration learns from past data.

**Influence**:
- **Enabled**: The system refines probabilities using prior calculations, making it smarter over time.
- **Disabled**: The system relies on default probabilities without adaptive improvements.

**Tuning Tips**:
- Keep this enabled for more accurate long-term results unless you’re troubleshooting or just setting up.

## Example Scenario

**Scenario**:  
- Motion sensor triggered → Probability jumps from 20% to 90%.  
- Media device turned on → Probability might edge from 90% to 95%.  
- Over time with no motion or device activity, decay reduces probability: after 10 minutes, from 95% down to 60%, after 20 minutes maybe 35%, and so on.  
- A light level increase or door opening might add a slight bump, say from 35% back to 40%, if historically correlated.

Combining these factors, you get a nuanced, continuously updated picture of occupancy rather than a simple on/off state.

## Conclusion

Each input’s value and state feed into a complex probability calculation. Motion provides strong direct evidence, while environmental sensors, door/window states, and media devices fine-tune that estimate. Configuration parameters—threshold, history, decay—further shape how these inputs affect the final occupancy probability.

By understanding and adjusting these inputs, you can customize the Area Occupancy Detection integration to accurately reflect real-life occupancy patterns in your space.