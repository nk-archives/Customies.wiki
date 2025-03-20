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
CATEGORY_SHIELD // "minecraft:shield"
CATEGORY_PEARL // "minecraft:ender_pearl"
CATEGORY_HORN // "minecraft:goat_horn"
CATEGORY_WINDCHARGE // "minecraft:wind_charge"
CATEGORY_CHORUS // "minecraft:chorusfruit"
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
# Dyeable Component
Allows the item to be dyed by cauldron water. Once dyed, the item will display the `dyed` texture defined in the Icon component rather than `default`.
## Properties
| Name | Type   | Default Value | Description                        |
| ---- | ------ | ------------- | ---------------------------------- |
| $hex | string | n/a           | The hex color code (e.g `#47ff5a)` |
## Example
```php
$this->addComponent(new DyeableComponent("#47ff5a")); // Green Color
```
# Enchantable Slot Component
What enchantments can be applied (ex. Using bow would allow this item to be enchanted as if it were a bow).
## Properties
| Name  | Type   | Default Value | Description                                                                                                                        |
| ----- | ------ | ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| $slot | string | n/a           | Specifies which types of enchantments can be applied. For example, `bow` would allow this item to be enchanted as if it were a bow |
## Constants
```php
SLOT_ALL // "all"
SLOT_BOOTS // "armor_feet"
SLOT_CHESTPLATE // "armor_torso"
SLOT_HELMET // "armor_head"
SLOT_LEGGINGS // "armor_legs"
SLOT_AXE // "axe"
SLOT_BOW // "bow"
SLOT_COSMETIC_HEAD // "cosmetic_head"
SLOT_CROSSBOW // "crossbow"
SLOT_ELYTRA // "elytra"
SLOT_FISHING_ROD // "fishing_rod"
SLOT_FLINT // "flintsteel"
SLOT_HOE // "hoe"
SLOT_PICKAXE // "pickaxe"
SLOT_SHEARS // "shears"
SLOT_SHIELD // "shield"
SLOT_SHOVEL // "shovel"
SLOT_SWORD // "sword"
```
## Example
```php
$this->addComponent(new EnchantableSlotComponent(EnchantableSlotComponent::SLOT_PICKAXE));
```
# Enchantable Value Component
The value of the enchantment (minimum of 0).
## Properties
| Name   | Type | Default Value | Description                                            |
| ------ | ---- | ------------- | ------------------------------------------------------ |
| $value | int  | n/a           | Specifies the value of the enchantment (minimum of 0). |
## Constants
```php
// Armor Enchantability
ARMOR_LEATHER // 15
ARMOR_CHAIN // 12
ARMOR_IRON // 9
ARMOR_GOLD // 25
ARMOR_DIAMOND // 10
ARMOR_TURTLE // 9
ARMOR_NETHERITE // 15
ARMOR_OTHER // 1

// Tool Enchantability
TOOL_WOOD // 15
TOOL_STONE // 5
TOOL_IRON // 14
TOOL_GOLD // 22
TOOL_DIAMOND // 10
TOOL_NETHERITE // 15
TOOL_OTHER // 1
```
## Example
```php
$this->addComponent(new EnchantableValueComponent(EnchantableValueComponent::TOOL_DIAMOND));
```
# Food Component
Sets the item as a food component, allowing it to be edible to the player.
## Properties
| Name                | Type   | Default Value | Description                                                                                                            |
| ------------------- | ------ | ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| $canAlwaysEat       | bool   | false         | If true you can always eat this item (even when not hungry).                                                           |
| $nutrition          | int    | 0             | Value that is added to the entity's nutrition when the item is used.                                                   |
| $saturationModifier | float  | 0.6           | Saturation modifier is used in this formula: ($nutrition * $saturationModifier * 2) when applying the saturation buff. |
| $usingConvertsTo    | string | ""            | When used, converts to the item specified by the string in this field.                                                 |
## Example
```php
$this->addComponent(new FoodComponent(false, 3, 0.6, "bowl"));
```
# Fuel Component
Allows this item to be used as fuel in a furnace to 'cook' other items.
## Properties

| Name      | Type  | Default Value | Description                                                             |
| --------- | ----- | ------------- | ----------------------------------------------------------------------- |
| $duration | float | n/a           | How long in seconds will this fuel cook items for. Minimum value: 0.05. |
## Example
```php
$this->addComponent(new FuelComponent(3));
```
# Glint Component
Determines whether the item has the enchanted glint render effect on it.
## Properties
| Name   | Type | Default Value | Description                                             |
| ------ | ---- | ------------- | ------------------------------------------------------- |
| $glint | bool | n/a           | Whether the item has the enchanted glint render effect. |
## Example
```php
$this->addComponent(new GlintComponent(true));
```
# Hand Equipped Component
Determines if an item is rendered like a tool while it is in a player's hand.
## Properties
| Name          | Type | Default Value | Description                                                                     |
| ------------- | ---- | ------------- | ------------------------------------------------------------------------------- |
| $handEquipped | bool | n/a           | Determines whether the item is rendered like a tool while in the player's hand. |
## Example
```php
$this->addComponent(new HandEquippedComponent(true));
```
# Hover Text Color Component
Determines the color of the item name when hovering over it.
[List of Color Code](https://minecraft.wiki/w/Formatting_codes#Color_codes)
## Properties
| Name            | Type   | Default Value | Description                       |
| --------------- | ------ | ------------- | --------------------------------- |
| $hoverTextColor | string | n/a           | The color of the item hover text. |
## Example
```php
$this->addComponent(new HoverTextColorComponent("minecoin_gold"));
```
# Icon Component
Determines the icon to represent the item in the UI and elsewhere.
## Properties
| Name             | Type   | Default Value | Description                                                                                                                   |
| ---------------- | ------ | ------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| $default_texture | string | n/a           | The actual icon texture. The texture name should be the same as the `resource_pack/textures/item_texture.json` `texture_data` |
| $dyed_texture    | string | ""            | The icon used after the item is dyed in a cauldron. This can only be displayed if the item has the dyeable component.         |
| $trim_texture    | string | ""            | The icon overlay for when your item has a trim on it.                                                                         |
## Example
```php
$this->addComponent(new IconComponent("example_item"));

// With Dye texture
$this->addComponent(new IconComponent("example_item", "example_item_dye"));

// With both Dye and Trim texture
$this->addComponent(new IconComponent("example_item", "example_item_dye", "example_item_trim"));
```
# Interact Button Component
Determines if the interact button is shown in touch controls, and what text is displayed on the button. When set to `true`, the default `Use Item` text will be used.
## Properties
| Name            | Type           | Default Value | Description                                                                                             |
| --------------- | -------------- | ------------- | ------------------------------------------------------------------------------------------------------- |
| $interactButton | bool \| string | n/a           | Determines if the interact button is shown in touch controls, and what text is displayed on the button. |
## Example
```php
// bool example
$this->addComponent(new InteractButtonComponent(true));

// string example
$this->addComponent(new InteractButtonComponent("Use This Item"));
```
# Liquid Clipped Component
Determines whether an item interacts with liquid blocks on use.
## Properties
| Name           | Type | Default Value | Description                                                     |
| -------------- | ---- | ------------- | --------------------------------------------------------------- |
| $liquidClipped | bool | n/a           | Deterines whether the item interacts with liquid blocks on use. |
## Example
```php
$this->addComponent(new LiquidClippedComponent(true));
```
# Max Stack Size Component
Determines how many of an item can be stacked together.
## Properties
| Name          | Type | Default Value | Description                                       |
| ------------- | ---- | ------------- | ------------------------------------------------- |
| $maxStackSize | int  | 64            | How many of an item that can be stacked together. |
## Example
```php
$this->addComponent(new MaxStackSizeComponent(1));
$this->addComponent(new MaxStackSizeComponent(16));
$this->addComponent(new MaxStackSizeComponent(32));
```
# Projectile Component
Compels the item to shoot, similarly to an arrow. Items with projectile component can be shot from dispensers or used as ammunition for items with the shooter item component. Additionally, this component sets the entity that is spawned for items that also contain the throwable component.
## Properties
| Name                  | Type   | Default Value | Description                                                                    |
| --------------------- | ------ | ------------- | ------------------------------------------------------------------------------ |
| $minimumCriticalPower | float  | n/a           | Specifies how long a player must charge a projectile for it to critically hit. |
| $projectileEntity     | string | n/a           | Which entity is to be fired as a projectile.                                   |
## Example
```php
$this->addComponent(new ProjectileComponent(1.25, "minecraft:snowball"));
```
# Rarity Component
Specifies the base rarity and subsequently color of the item name when the player hovers the cursor over the item.
## Properties
| Name    | Type   | Default Value | Description                                                                                                                                                                                      |
| ------- | ------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| $rarity | string | n/a           | Sets the base rarity of the item. The rarity of an item automatically increases when enchanted, either to Rare when the base rarity is Common or Uncommon, or Epic when the base rarity is Rare. |
## Constants
```php
COMMON // "common"
UNCOMMON // "uncommon"
RARE // "rare"
EPIC // "epic"
```
## Example
```php
$this->addComponent(new RarityComponent(RarityComponent::EPIC));
```
# Record Component
Used by record items to play music.
## Properties
| Name              | Type   | Default Value | Description                                                                                                                                              |
| ----------------- | ------ | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $comparatorSignal | int    | n/a           | Specifies signal strength for comparator blocks to use, from 1 - 13.                                                                                     |
| $duration         | float  | n/a           | Specifies duration of sound event in seconds, float value.                                                                                               |
| $soundEvent       | string | n/a           | Sound event type: `13`, `cat`,` blocks`, `chirp`, `far`, `mall`, `mellohi`,` stal`, `strad`, `ward`, `11`, `wait`, `pigstep`, `otherside`, `5`, `relic`. |
## Example
```php
$this->addComponent(new RecordComponent(1, 5, "pre_ram.screamer"));
```
# Shooter Component
Compels an item to shoot projectiles, similarly to a bow or crossbow. Must have the use modifiers component in order to function properly.
## Properties
| Name                      | Type   | Default Value | Description                                                                                                                                                                                                                     |
| ------------------------- | ------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $item                     | string | n/a           | Ammunition item                                                                                                                                                                                                                 |
| $useOffhand               | bool   | n/a           | Determines if it can be used in the off-hand slot                                                                                                                                                                               |
| $searchInventory          | bool   | n/a           | Determines whether the inventory can be searched for ammunition to use. Required to be `true` if used in Survival. In Creative, required to be true if `$useInCreative` is `false`. Will not consume ammunition if in Creative. |
| $useInCreative            | bool   | n/a           | Determines whether the ammunition can be used in Creative mode.                                                                                                                                                                 |
| $chargeOnDraw             | bool   | n/a           | Sets if the item is charged when drawn.                                                                                                                                                                                         |
| $maxDrawDuration          | float  | n/a           | Determines how long can the weapon can be drawn before releasing automatically.                                                                                                                                                 |
| $scalePowerByDrawDuration | bool   | n/a           | If set the longer the weapon is drawn, the more power it will have when released                                                                                                                                                |
## Example
```php
$this->addComponent(new ShooterComponent("minecraft:snowball", true, true, true, false, 1, true));
```
# Should Despawn Component
Determines if the item should eventually despawn while floating in the world.
## Properties
| Name           | Type | Default Value | Description                                                                        |
| -------------- | ---- | ------------- | ---------------------------------------------------------------------------------- |
| $shouldDespawn | bool | n/a           | Determines whether the item should eventually despawn while floating in the world. |
## Example
```php
$this->addComponent(new ShouldDespawnComponent(true));
```
# Stacked By Data Component
Determines whether the same items with different aux values can stack. Also defines whether the item entities can merge while floating in the world.
## Properties
| Name           | Type | Default Value | Description                                                                                                                                         |
| -------------- | ---- | ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| $stackedByData | bool | n/a           | Determines whether the same item with different aux values can stack. Also defines whether the item entities can merge while floating in the world. |
## Example
```php
$this->addComponent(new StackedByDataComponent(true));
```
# Throwable Component
Sets the throwable item component.
## Properties
| Name                      | Type  | Default Value | Description                                                             |
| ------------------------- | ----- | ------------- | ----------------------------------------------------------------------- |
| $doSwingAnimation         | bool  | false         | Determines whether the item should use the swing animation when thrown. |
| $launchPowerScale         | float | 1.0           | The scale at which the power of the throw increases.                    |
| $maxDrawDuration          | float | 0.0           | The maximum duration to draw a throwable item.                          |
| $maxLaunchPower           | float | 1.0           | The maximum power to launch the throwable item.                         |
| $minDrawDuration          | float | 0.0           | The minimum duration to draw a throwable item.                          |
| $scalePowerByDrawDuration | bool  | false         | Whether or not the power of the throw increases with duration charged.  |
## Example
```php
$this->addComponent(new ThrowableComponent(true, 1, 0, 1, 0, false));
```
# Use Animation Component
Specifies which animation is played when the player uses the item.
## Properties
| Name       | Type | Default Value | Description                                                  |
| ---------- | ---- | ------------- | ------------------------------------------------------------ |
| $animation | int  | n/a           | Specifies which animation to play when the the item is used. |
## Constants
```php
ANIMATION_NONE // 0 = none
ANIMATION_EAT // 1 = eat
ANIMATION_DRINK // 2 = drink
ANIMATION_BLOCK // 3 = block
ANIMATION_BOW // 4 = bow
ANIMATION_CAMERA // 5 = camera
ANIMATION_SPEAR // 6 = spear
ANIMATION_CROSSBOW // 9 = crossbow
ANIMATION_SPYGLASS // 10 = spyglass
ANIMATION_BRUSH // 12 = brush
```
## Example
```php
$this->addComponent(new UseAnimationComponent(UseAnimationComponent::ANIMATION_EAT));
```
# Use Duration Component
How long the item takes to use in seconds.
## Properties
| Name      | Type | Default Value | Description                                                                  |
| --------- | ---- | ------------- | ---------------------------------------------------------------------------- |
| $duration | int  | 20            | Default is set to `20` (`20` means `1` second) so (`32` means `1.6` seconds) |
## Example
```php
$this->addComponent(new UseDurationComponent(32));
```
# Use Modifiers Component
Determines how long an item takes to use in combination with components such as Shooter, Throwable, or Food.
## Properties
| Name              | Type  | Default Value | Description                                                             |
| ----------------- | ----- | ------------- | ----------------------------------------------------------------------- |
| $movementModifier | float | n/a           | Modifier value to scale the players movement speed when item is in use. |
| $useDuration      | float | n/a           | How long the item takes to use in seconds.                              |
## Example
```php
$this->addComponent(new UseModifiersComponent(0.35, 1.6));
```
# Wearable Component
Sets the wearable item component.
## Properties
| Name         | Type   | Default Value | Description                                                                                           |
| ------------ | ------ | ------------- | ----------------------------------------------------------------------------------------------------- |
| $slot        | string | n/a           | Specifies where the item can be worn. If any non-hand slot is chosen, the max stack size is set to 1. |
| $protection  | int    | 0             | How much protection the wearable item provides.                                                       |
| $dispensable | bool   | true          | Whether the wearable item can be dispensed                                                            |
## Constants
```php
SLOT_ARMOR // "slot.armor"
SLOT_ARMOR_CHEST // "slot.armor.chest"
SLOT_ARMOR_FEET // "slot.armor.feet"
SLOT_ARMOR_HEAD // "slot.armor.head"
SLOT_ARMOR_LEGS // "slot.armor.legs"
SLOT_CHEST // "slot.chest"
SLOT_ENDERCHEST // "slot.enderchest"
SLOT_EQUIPPABLE // "slot.equippable"
SLOT_HOTBAR // "slot.hotbar"
SLOT_INVENTORY // "slot.inventory"
SLOT_NONE // "none"
SLOT_SADDLE // "slot.saddle"
SLOT_WEAPON_MAIN_HAND // "slot.weapon.mainhand"
SLOT_WEAPON_OFF_HAND // "slot.weapon.offhand"
```
## Example
```php
$this->addComponent(new WearableComponent(WearableComponent::SLOT_ARMOR, 2));
```