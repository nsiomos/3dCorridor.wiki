# Logic

## Control
* Acc/Deceleration is started by holding pressed the "accelerate" key.
* Similarly, deceleration is started by holding pressed the "decelerate" key.
* Accelerating and decelerating at the same time is not possible.
* Releasing the keys stops acc/deceleration and starts reversion back to initial state.
* Pressing opposite direction key (i.e. decelerate key when accelerating) stops acc/deceleration and starts reversion back to initial state.
* Accelerate and decelerate keys are computed as axes, they softly increase intensity while being pressed.
* The axis value increase is considered quick.

## Accelerometer
* An accelerometer automatically fills over time up to 100% while not acc/decelerating. At game start it is full.
* The accelerometer decreases while acc/decelerating down to 0%.
* Acc/Deceleration can only be started when the accelerometer is at max (100%).
* Acc/Deceleration is stopped when the accelerometer reaches min (0%).

# Definitions
* Acceleration state: Current acceleration state of the starfighter. One of "None", "Accelerating", "AccelerateReset".
* Accelerate factor: Scale of base speed (throttle) when acceleration is at max.
* Accelerate reset factor: Scale of the accelerate factor representing how much faster the reset to base position happens compared to the acceleration. 

# Acc/Deceleration computation
* Acc/Deceleration computation happens the translate vector computation phase of the starfighter motion logic.
* Differing computation depending on acceleration direction:
  * For acceleration the current acceleration factor is accelerate factor.
  * For deceleration the current acceleration factor is inverted, 1 / accelerate factor.
* The accelerate key axis is interpreted as 0 being no and 1 being max acceleration.
  * Current accelerate factor is Lerp-ed by accelerate key axis: 0 => accelerate factor = 1, 1 => accelerate factor = max.
* The forward direction of the translation vector (which is by default scaled by throttle) is scaled by current acceleration factor. I.e. on a current acceleration factor of 2, the forward direction of the translation vector will be for acceleration: 2 * throttle, for deceleration 1/2 * throttle.

# Acceleration Reset computation

# Applying acceleration to / on top of the standard motion