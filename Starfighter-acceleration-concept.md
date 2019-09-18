# Logic

## Control
* Acc/Deceleration is started by holding pressed the "accelerate" key.
* Similarly, deceleration is started by holding pressed the "decelerate" key.
* Accelerating and decelerating at the same time is not possible.
* Releasing the keys stops acc/deceleration and starts reversion back to initial state.
* Pressing opposite direction key (i.e. decelerate key when accelerating) stops acc/deceleration and starts reversion back to initial state.

## Accelerometer
* An accelerometer automatically fills over time up to 100% while not acc/decelerating. At game start it is full.
* The accelerometer decreases while acc/decelerating down to 0%.
* Acc/Deceleration can only be started when the accelerometer is at max (100%).
* Acc/Deceleration is stopped when the accelerometer reaches min (0%).

# Definitions
* Acceleration state: Current acceleration state of the starfighter. One of "None", "Accelerating", "AccelerateReset".
* Accelerate factor: Scale of base speed (throttle) when acceleration is at max.
* Accelerate reset factor: Scale of the accelerate factor representing how much faster the reset to base position happens compared to the acceleration. 

# Acceleration state computation

# Acc/Deceleration computation

* 

# Acceleration Reset computation
