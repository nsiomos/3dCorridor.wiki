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

## Applying acceleration motion
### During acc/deceleration
![](https://media.githubusercontent.com/media/nsiomos/3dCorridor/master/Resources/wiki/images/Starfighter%20acceleration.drawio-Applying%20acceleration.png)
* In standard forward motion, level mover applies the forward translation and starfighter applies the sideward translation. In acceleration, the accelerate portion of the forward motion is being applied at the beginning to a configurable extent by both.
* The division of accelerate portion applying gradually shifts, till at the end (accelerometer is at min) all acceleration motion is being applied by the level mover and none by the starfighter.

### During acceleration reset
* The accelerate vector is gradually being diminished from being 
* The accelerate portion division is gradually being rewinded from being fully applied by the level mover at accelerometer min up to being applied near completely by the starfighter.
  * NOTE: Emphasis on [...] "near" completely by the starfighter, because we still need some motion, so starfighter can fall back to its initial state. So, the starfighter to level mover ratio should be at max 0.9f during acceleration reset.
* Since the starfighter actually needs to revert the motion done during acc/deceleration, it applies the starfighter portion of the acceleration in backwards direction and the levelmover compensates for that by applying starfighter portion of the acceleration twice in forward direction.

# Definitions
* Acceleration state: Current acceleration state of the starfighter. One of "None", "Accelerating", "AccelerateReset".
* Accelerate factor: Scale of base speed (throttle) when acceleration is at max.
* Accelerate reset factor: Scale of the accelerate factor representing how much faster the reset to base position happens compared to the acceleration. 
* Initial starfighter to level mover portion of acceleration: What portion of the acceleration portion of the forward translation is being done by the starfighter at the beginning of the acc/deceleration. (1 - this value is being applied by the level mover). Should be around 0.5f or higher for both directions, accelerating and decelerating, to deliver a kick-start feeling to the player.

# Acc/Deceleration computation
* Acc/Deceleration computation happens the translate vector computation phase of the starfighter motion logic.
* Differing computation depending on acceleration direction:
  * For acceleration the current acceleration factor is accelerate factor.
  * For deceleration the current acceleration factor is inverted, 1 / accelerate factor.
* The accelerate key axis is interpreted as 0 being no and 1 being max acceleration.
  * Current accelerate factor is Lerp-ed by accelerate key axis: 0 => accelerate factor = 1, 1 => accelerate factor = max.
* The forward direction of the translation vector (which is by default scaled by throttle) is scaled by current acceleration factor. I.e. on a current acceleration factor of 2, the forward direction of the translation vector will be for acceleration: 2 * throttle, for deceleration 1/2 * throttle.

# Acceleration Reset computation
* Acceleration reset computation happens the translate vector computation phase of the starfighter motion logic.
* 

# Applying acceleration to / on top of the standard motion
* Acc/Deceleration as well as acceleration reset are being applied by scaling the translate vector.
* 