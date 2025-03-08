# Block Components
# Breathability Component
Determines whether the block is breathable by defining if the block is treated as a `solid` or as `air`. The default is `solid` if this component is omitted.
## Values
```php
BreathabilityComponent::SOLID
BreathabilityComponent::AIR
```
## Example
```php
$this->addComponent(new BreathabilityComponent(BreathabilityComponent::AIR));
```
# Collision Box Component
Defines the area of the block that collides with entities. If set to true, default values are used. If set to false, the block's collision with entities is disabled. If this component is omitted, default values are used.
## Values

|                  | Type    | Default Value         | Description                                                                                                                                                  |
| ---------------- | ------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| $useCollisionBox | bool    | true                  |                                                                                                                                                              |
| $origin          | Vector3 | `Vector3(-8, 0, -8)`  | Minimal position of the bounds of the collision box. "origin" is specified as `[x, y, z]` and must be in the range `[-8, 0, -8]` to `[8, 16, 8]`, inclusive. |
| $size            | Vector3 | `Vector3(16, 16, 16)` | Size of each side of the collision box. Size is specified as `[x, y, z]`. "origin" + "size" must be in the range `[-8, 0, -8]` to `[8, 16, 8]`, inclusive.   |

## Examples
```php
// Default Values
$this->addComponent(new CollisionBoxComponent()); // OR
$this->addComponent(new CollisionBoxComponent(true));

// Changed Values
$this->addComponent(new CollisionBoxComponent(true, new Vector3(-6, 1, -6), new Vector3(16, 16, 16)));

// Disable Collision
$this->addComponent(new CollisionBoxComponent(false));
```
# Destructible By Explosion Component
Describes the destructible by explosion properties for this block. If set to true, the block will have the default explosion resistance. If set to false, this block is indestructible by explosion. If the component is omitted, the block will have the default explosion resistance.
## Values

|                      | Type  | Default Value | Description                                                                                                                                                                                                                                                                |
| -------------------- | ----- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $explosionResistance | float | 0.0           | Sets the explosion resistance for the block. Greater values result in greater resistance to explosions. The scale will be different for different explosion power levels. A negative value or 0 means it will easily explode; larger numbers increase level of resistance. |
## Examples
```php
$this->addComponent(new DestructibleByExplosionComponent(0.5));
```
# Destructible By Mining Component
Describes the destructible by mining properties for this block. If set to true, the block will take the default number of seconds to destroy. If set to false, this block is indestructible by mining. If the component is omitted, the block will take the default number of seconds to destroy.
## Values

|                   | Type  | Default Value | Description                                                                                                                   |
| ----------------- | ----- | ------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| $secondsToDestroy | float | 0.0           | Sets the number of seconds it takes to destroy the block with base equipment. Greater numbers result in greater mining times. |
## Examples
```php
$this->addComponent(new DestructibleByMiningComponent(0.5));
```
# 