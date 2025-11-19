# Registering an Item
Registering a custom item is as simple as registering a normal item. All you need to
do is use the `CustomiesItemFactory` class to register the item, and fetch it as you would with a vanilla item.

```php
use customiesdevs\customies\item\CustomiesItemFactory;
use pocketmine\item\ItemTypeIds;
// ...

public function onEnable(): void {
    try{
		// Method 1:
		CustomiesItemFactory::getInstance()->registerItem(
			itemFunc: static fn() => new CustomItem(),
			identifier: "customies:custom_item"
		);
		// Or Method 2:
		// $id = ItemTypeIds::newId();
		// CustomiesItemFactory::getInstance()->registerItem(
		//	itemFunc: static fn($id) => new CustomItem($id, "Custom Item"),
		//	identifier: "customies:custom_item"
		// );
    }catch(\Throwable $e){
		$this->getLogger()->info("Custom Block Registration: ".$e->getMessage());
    }
}

// ...
```

# Getting an Item
To get a custom item you need to use the `CustomiesItemFactory` instead of the regular item factory so you can get the item from the custom identifier instead of needing a numeric id.
```php
$item = CustomiesItemFactory::getInstance()->get(identifier: "customies:custom_item", count: 1);
```

# Item Components
Custom items can also have components which are used to change the behaviour of items client side, such as making it edible or have durability etc. To get started with components, you need to implement the `ItemComponents` interface, use the `ItemComponentsTrait` and call the `initComponent` method in the constructor of your class.

```php
use customiesdevs\customies\item\ItemComponents;
use customiesdevs\customies\item\ItemComponentsTrait;
use pocketmine\item\Item;

class CustomItem extends Item implements ItemComponents {
	use ItemComponentsTrait;

	// Method 1 from Registration:
	public function __construct() {
		parent::__construct(new ItemIdentifier(ItemTypeIds::newId()), "Custom item");
		$this->initComponent("custom_item"); // texture file for the item icon
	}

	// Method 2 from Registration:
	// public function __construct(ItemIdentifier $id, string $name = "Unknown") {
	// 	parent::__construct($id, $name);
	// 	$this->initComponent("custom_item"); // texture file for the item icon
	// }
}
```

Now that you have an item with components, you can add components  using the `addComponent` method.

```php
$this->addComponent(new WearableComponent(
	slot: SLOT_ARMOR_CHEST,
	protection: $this->getDefensePoints(), 
	hideLocation: false
));
$this->addComponent(new MaxStackSizeComponent(1));
```

> More information about all the different item components can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/itemreference).

# Creative Inventory
If you want add the item to the creative inventory, you can provide a `CreativeInventoryInfo` as the 3th argument to `initComponent`. This contains the following:
 - Category: The base category to show the item in, for example `CreativeInventoryInfo::CATEGORY_EQUIPMENT` will put the item in the equipment category
 - Group: The group to put the item in inside of the category, for example `CreativeInventoryInfo::GROUP_SWORD` will put the item at the end of the sword group

```php
use customiesdevs\customies\item\CreativeInventoryInfo;

// ...

public function onEnable(): void {
    try{
		$creativeInfo = new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_EQUIPMENT, CreativeInventoryInfo::NONE);
		CustomiesItemFactory::getInstance()->registerItem(
			itemFunc: static fn() => new CustomItem(),
			identifier: "customies:custom_item",
			creativeInfo: $creativeInfo);
    }catch(\Throwable $e){
		$this->getLogger()->info("Custom Block Reg: ".$e->getMessage());
    }
}

// ...
```

> More information about creative categories and groups can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockcomponents/minecraftblock_creative_category).
