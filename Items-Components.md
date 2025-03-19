# Allow Off-Hand Component
Determine whether an item can be placed in the off-hand slot of the inventory.
## Properties

| Name     | Type | Default Value | Description                                                                    |
| -------- | ---- | ------------- | ------------------------------------------------------------------------------ |
| $offHand | bool | n/a           | Determine whether an item can be placed in the off-hand slot of the inventory. |
## Example
```php
$this->addComponent(new AllowOffHandComponent(true));
$this->addComponent(new AllowOffHandComponent(false));
```
# Block Placer Component
Sets the item as a Planter item component for blocks. Items with this component will place a block when used.
## Properties

| Name   | Type  | Default Value | Description |
| ------ | ----- | ------------- | ----------- |
| $block | Block | n/a           |             |
## useOn() Function

| Name    | Type  | Default Value | Description                                            |
| ------- | ----- | ------------- | ------------------------------------------------------ |
| $blocks | array | n/a           | A array of blocks that the item can use to place block |
## Example
```php
$this->addComponent(new BlockPlacerComponent(VanillaBlocks::GRASS()));

//useOn() function
$this->addComponent(new BlockPlacerComponent(VanillaBlocks::GRASS())->useOn(VanillaBlocks::DIRT(),VanillaBlocks::STONE()));
```
# Bundle Interaction Component
Bundle Interaction enables the bundle-specific interaction scheme and tooltip for an item. To use this component, the item must have a Storage Item component defined.
## Properties

| Name              | Type | Default Value | Description                                          |
| ----------------- | ---- | ------------- | ---------------------------------------------------- |
| $numViewableSlots | int  | n/a           | The number of slots that are viewable in the bundle. |
## Example
```php
$this->addComponent(new BundleInteractionComponent(5)); // 5 slots will be viewable in the bundle
```
# Can Destroy In Creative Component
Determines if the item can be used by a player to break blocks when in creative mode.
## Properties

| Name                  | Type | Default Value | Description                                                                       |
| --------------------- | ---- | ------------- | --------------------------------------------------------------------------------- |
| $canDestroyInCreative | bool | n/a           | Determines whether the item can be used to destroy blocks while in creative mode. |
## Example
```php
$this->addComponent(new CanDestroyInCreativeComponent(true));
```
# Cooldown Component
Sets an item's "Cooldown" time. After using an item, it becomes unusable for the duration specified by the `$duration` setting of this component.
## Properties

| Name      | Type   | Default Value | Description                                                                                                                             |
| --------- | ------ | ------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| $category | string | n/a           | The type of cool down for this item. All items with a cool down component with the same category are put on cool down when one is used. |
| $duration | float  | n/a           | The duration of time (in seconds) items with a matching category will spend cooling down before becoming usable again.                  |
## Constants
```php
CATEGORY_SHIELD // "minecraft:shield";
CATEGORY_PEARL // "minecraft:ender_pearl";
CATEGORY_HORN // "minecraft:goat_horn";
CATEGORY_WINDCHARGE // "minecraft:wind_charge";
CATEGORY_CHORUS // "minecraft:chorusfruit";
```
## Example
```php
// Sample
$this->addComponent(new CooldownComponent("attack", 0.2));

// Wind Charge
$this->addComponent(new CooldownComponent(CooldownComponent::CATEGORY_WINDCHARGE, 0.5));
```
# Damage Absorption Component
It allows an item to absorb damage that would otherwise be dealt to its wearer. For this to happen, the item needs to be equipped in an armor slot. The absorbed damage reduces the item's durability, with any excess damage being ignored. Because of this, the item also needs a durability component.
## Properties
| Name              | Type  | Default Value | Description                                                                                                                        |
| ----------------- | ----- | ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| $absorbableCauses | array | n/a           | List of damage causes (such as entity_attack and magma) that can be absorbed by the item. By default, no damage cause is absorbed. |
## Example
```php
$this->addComponent(new DamageAbsorptionComponent(["all"]));
```
# Damage Component
Determines how much extra damage an item does on attack.
## Properties
| Name    | Type | Default Value | Description                                                               |
| ------- | ---- | ------------- | ------------------------------------------------------------------------- |
| $damage | int  | n/a           | Specifies how much extra damage the item does, must be a positive number. |
## Example
```php
$this->addComponent(new DamageComponent(2));
```
# Digger Component
Allows a creator to determine how quickly an item can dig specific blocks.
## Properties
| Name           | Type | Default Value | Description                                                                                     |
| -------------- | ---- | ------------- | ----------------------------------------------------------------------------------------------- |
| $useEfficiency | bool | n/a           | Determines whether this item should be impacted if the efficiency enchantment is applied to it. |

## withBlocks() Function
Add blocks to the `destroy_speeds` array in the required format.

| Name    | Type  | Default Value | Description                                                |
| ------- | ----- | ------------- | ---------------------------------------------------------- |
| $speed  | int   | n/a           | Digging speed for the correlating block(s)                 |
| $blocks | array | n/a           | A list of blocks to dig with correlating speeds of digging |
## withTags() Function
Add blocks to the `destroy_speeds` array in the required format.

| Name   | Type   | Default Value | Description                                                |
| ------ | ------ | ------------- | ---------------------------------------------------------- |
| $speed | int    | n/a           | Digging speed for the correlating block(s)                 |
| $tags  | string | n/a           | A list of blocks to dig with correlating speeds of digging |
## Example
```php
$this->addComponent(new DiggerComponent(true));

// withBlocks() function
$this->addComponent(new DiggerComponent(true)->withBlocks(2, VanillaBlocks::COAL_ORE()));

// withTags() function
$this->addComponent(new DiggerComponent(true)->withTags(6, "wood"));
```
# Display Name Component
Sets the item display name within Minecraft: Bedrock Edition. This component may also be used to pull from the localization file by referencing a key from it.
## Properties
| Name  | Type   | Default Value | Description             |
| ----- | ------ | ------------- | ----------------------- |
| $name | string | n/a           | Name shown for an item. |
## Example
```php
$this->addComponent(new DisplayNameComponent("Example Item"));

// localication key
$this->addComponent(new DisplayNameComponent("item.snowball.name"));
```
# Durability Component
Sets how much damage the item can take before breaking, and allows the item to be combined at an anvil, grindstone, or crafting table.
## Properties
| Name             | Type | Default Value | Description                                                                                                                          |
| ---------------- | ---- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| $maxDurability   | int  | n/a           | Max durability is the amount of damage that this item can take before breaking. This is a required parameter and has a minimum of 0. |
| $minDamageChance | int  | 100           | Specifies the percentage minimum chance for durability to take damage. Range: [0, 100]. Default is set to `100`                      |
| $maxDamageChance | int  | 100           | Specifies the percentage maximum chance for durability to take damage. Range: [0, 100]. Default is set to `100`                      |
## Example
```php
$this->addComponent(new DurabilityComponent(36, 10, 50));
```
