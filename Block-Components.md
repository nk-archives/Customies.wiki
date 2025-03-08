# Breathability Component
Determines whether the block is breathable by defining if the block is treated as a `solid` or as `air`. The default is `solid` if this component is omitted.
## Values

|                | Type   | Default Value                           | Description        |
| -------------- | ------ | --------------------------------------- | ------------------ |
| $breathability | string | "solid" OR BreathablityComponent::SOLID | State of the block |

These are the available values you can use:

| SOLID | "solid" |
| ----- | ------- |
| AIR   | "air"   |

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
# Display Name Component
Specifies the language file key that maps to what text will be displayed when you hover over the block in your inventory and hotbar. If the string given can not be resolved as a loc string, the raw string given will be displayed. If this component is omitted, the name of the block will be used as the display name.
## Values

|              | Type   | Default Value | Description                        |
| ------------ | ------ | ------------- | ---------------------------------- |
| $displayName | string |               | The name that your block will have |
## Examples
```php
// Using String
$this->addComponent(new DisplayNameComponent("Example Name"));
// Using Localization String
$this->addComponent(new DisplayNameComponent("block.customies:custom_block.name"));
```
# Flammable Component
Describes the flammable properties for this block. If set to true, default values are used. If set to false, or if this component is omitted, the block will not be able to catch on fire naturally from neighbors, but it can still be directly ignited.
## Values

|                        | Type | Default Value | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ---------------------- | ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| $catchChanceModifier   | int  | 5             | A modifier affecting the chance that this block will catch flame when next to a fire. Values are greater than or equal to 0, with a higher number meaning more likely to catch on fire. For a `$catchChanceModifier` greater than 0, the fire will continue to burn until the block is destroyed (or it will burn forever if the `$destroyChanceModifier` is 0). If the `$catchChanceModifier` is 0, and the block is directly ignited, the fire will eventually burn out without destroying the block (or it will have a chance to be destroyed if `$destroyChanceModifier` is greater than 0). The default value of 5 is the same as that of Planks. |
| $destroyChanceModifier | int  | 20            | A modifier affecting the chance that this block will be destroyed by flames when on fire. Values are greater than or equal to 0, with a higher number meaning more likely to be destroyed by fire. For a `$destroyChanceModifier` of 0, the block will never be destroyed by fire, and the fire will burn forever if the `$catchChanceModifier` is greater than 0. The default value of 20 is the same as that of Planks.                                                                                                                                                                                                                              |
## Examples
```php
$this->addComponent(new FlammableComponent(5, 20));
```
# Friction Component
Describes the friction for this block in a range of `0.0` to `0.9`. Friction affects an entity's movement speed when it travels on the block. Greater value results in more friction. For context, wood and dirt are set to a friction of `0.4` while ice is set to `0.02`.
## Values

|           | Type  | Default Value | Description |
| --------- | ----- | ------------- | ----------- |
| $friction | float |               |             |
## Examples
```php
$this->addComponent(new FrictionComponent(0.4));
```
# Geometry Component