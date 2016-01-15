## Infrastructure:
#### Pooling system
* Objects placed in pool for reuse rather than destroyed/reallocated
* Greatly reduces memory churn and GC
* Working version in tech demo, should review design

#### Gameplay Networking system
* Probably not worth adding in initial prototype

#### Split-Screen system
* Is this even a goal?

#### Unit Testing
* https://www.assetstore.unity3d.com/en/#!/content/13802

## Low Level systems:
#### Damage system
* Handles all objects which can receive damage
* Also handles objects which receive force from damaging events (explosions, bullets)
* Partial system in tech demo, needs design review
* Damage parameters:
  * damage amount
  * position (world position)
  * force applied (vector = direction + magnitude)
  * damage type (explosion, bullet, electrocution)
    * Do we have a use for this?
  * damage dealer (player, enemy)
    * Only required if we want to turn off or multiply friendly fire

#### Life/Killable system
* Handles all objects which have a health bar and can be killed.
* OnKilled hook for handling running out of health.

## Player Control:
#### 3rd person camera controls
* Ideally mouse and joystick controls
* Working version in tech demo

#### Ground movement
* Move direction based on camera alignment
* Working version in tech demo

#### Weapon Control
* Fire in direction of camera
* Switch weapons

#### Air movement
* Separate controls for movement when in air (allows jet pack, etc.)
* Probably not worth adding at the prototype stage.
