# Registering an Item
Registering a custom item is as simple as registering a normal item, but the ID is calculated for you. All you need to
do is use the `CustomiesItemFactory` class to register the item, and fetch it as you would with a vanilla item.

```php
use customiesdevs\customies\item\CustomiesItemFactory;
use ExamplePlugin\CustomItem;
// ...

public function onEnable(): void {
	CustomiesItemFactory::getInstance()->registerItem(ExampleItem::class, "customies:example_item", "Example Item");
}
// ...
```
```php
use pocketmine\item\Item;
// ...

class ExampleItem extends Item{
	public function __construct(ItemIdentifier $itemIdentifier, string $name) {
			parent::__construct($itemIdentifier, $name);
	}
	// ...
}
```

# Getting an Item
To get a custom item you need to use the `CustomiesItemFactory` instead of the regular item factory so you can get the item from the custom identifier instead of needing a numeric id.
```php
$item = CustomiesItemFactory::getInstance()->get("customies:example_item"); // item identifier
```

# Item Components
Custom items can also have components which are used to change the behaviour of items client side, such as making it edible or have durability etc. To get started with components, you need to implement the `ItemComponents` interface, use the `ItemComponentsTrait` and call the `initComponent` method in the constructor of your class.

```php
use customiesdevs\customies\item\CreativeInventoryInfo;
use customiesdevs\customies\item\ItemComponents;
use customiesdevs\customies\item\ItemComponentsTrait;
use pocketmine\item\Item;

class ExampleItem extends Item implements ItemComponents {
	use ItemComponentsTrait;

	public function __construct(ItemIdentifier $identifier, string $name = "Unknown") {
		parent::__construct($identifier, $name);
		$creativeInfo = new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_ALL, CreativeInventoryInfo::NONE);
		$this->initComponent("example_item", $creativeInfo); // item texture, creativeinfo
	}
}
```

Now that you have an item with components, you can add components using the `addComponent` method & using `customiesdevs\customies\item\component` or `customiesdevs\customies\item\component\properties`.

```php
// ...
use customiesdevs\customies\item\component\properties\AllowOffHandProperty;
use customiesdevs\customies\item\component\properties\GlintProperty;
use customiesdevs\customies\item\component\properties\DamageProperty;
use customiesdevs\customies\item\component\properties\MaxStackSizeProperty;
use customiesdevs\customies\item\component\DisplayNameComponent;
// ...
public function __construct(ItemIdentifier $identifier, string $name = "Unknown") {
		parent::__construct($identifier, $name);
		$creativeInfo = new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_ALL, CreativeInventoryInfo::NONE);
		$this->initComponent("example_item", $creativeInfo); // item texture, creativeinfo
		$this->addComponent(new AllowOffHandProperty(true)); // Allows the item to be in off-hand
		$this->addComponent(new GlintProperty(true)); // Adds a Enchantment Glint
		$this->addComponent(new DamageProperty(5)); // Attack Damage 5
		$this->addComponent(new MaxStackSizeProperty(64)); // Item stack of 64
		$this->addComponent(new DisplayNameComponent("Cool Example Item")); // Shows the Item Name as This
}
// ...
```

> More information about all the different item components can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/itemreference) or [wiki.bedrock.dev](https://wiki.bedrock.dev/items/item-components.html).

# Creative Inventory
If you want add the item to the creative inventory, you can provide a `CreativeInventoryInfo` as the 2nd argument to `initComponent`. This contains the following:
 - Category: The base category to show the item in, for example `CreativeInventoryInfo::CATEGORY_EQUIPMENT` will put the item in the equipment category
 - Group: The group to put the item in inside of the category, for example `CreativeInventoryInfo::GROUP_SWORD` will put the item at the end of the sword group

```php
use customiesdevs\customies\item\CreativeInventoryInfo;
// ...
$creativeInfo = new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_EQUIPMENT, CreativeInventoryInfo::GROUP_SWORD);
$this->initComponent("example_item", $creativeInfo);
// ...
```

> More information about creative categories and groups can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockcomponents/minecraftblock_creative_category).