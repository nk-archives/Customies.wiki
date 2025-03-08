# Basics
Registering a custom block can be done using the `CustomiesBlockFactory` class. All you need to do is register the block by providing a `Closure` and the identifier of the block. The closure must be of the type `Closure(): Block`.

```php
use customiesdevs\customies\block\CustomiesBlockFactory;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeIds;
use pocketmine\block\BlockTypeInfo;

// ...

public function onEnable(): void {
	CustomiesBlockFactory::getInstance()->registerBlock(
		static fn() => new Block(new BlockIdentifier(BlockTypeIds::newId()), "Example Block", new BlockTypeInfo(new BlockBreakInfo(1))), 
		"customies:example_block"
	);
}

// ...
```
> It is important to note that the provided closure is shared across threads, meaning you cannot use any variables that are not serializable types defined outside the scope of the closure.

# Getting a Block
To get a custom block you need to use the `CustomiesBlockFactory` instead of the regular block factory so you can get the block from the custom identifier instead of a numeric id.
```php
$block = CustomiesBlockFactory::getInstance()->get("customies:example_block");
```

# Using Custom Models
If your block contains a different model

> More information about materials and the different properties can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/blockreference).

# Creative Inventory
If you want add the block to the creative inventory, you can provide a `CreativeInventoryInfo` as the 6th argument. This contains the following:
 - Category: The base category to show the item in, for example `CreativeInventoryInfo::CATEGORY_NATURE` will put the item in the nature category
 - Group: The group to put the item in inside of the category, for example `CreativeInventoryInfo::GROUP_WOOD` will put the item at the end of the wood group

```php
use customiesdevs\customies\block\CustomiesBlockFactory;
use customiesdevs\customies\item\CreativeInventoryInfo;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeIds;
use pocketmine\block\BlockTypeInfo;

// ...

public function onEnable(): void {
	CustomiesBlockFactory::getInstance()->registerBlock(
		static fn() => new CustomBlock(new BlockIdentifier(BlockTypeIds::newId()), "Example Block", new BlockTypeInfo(new BlockBreakInfo(1))), 
		"customies:example_block",
		new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_NATURE, CreativeInventoryInfo::GROUP_WOOD)
	);
}

// ...
```

> More information about creative categories and groups can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockcomponents/minecraftblock_creative_category).