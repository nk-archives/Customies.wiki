# Registering an Block
Registering a custom block can be done using the `CustomiesBlockFactory` class. All you need to do is register the block by providing a `Closure` and the identifier of the block. The closure must be of the type `Closure(): Block`.

```php
use customiesdevs\customies\block\CustomiesBlockFactory;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeIds;
use pocketmine\block\BlockTypeInfo;

// ...

public function onEnable(): void {
	try{
		CustomiesBlockFactory::getInstance()->registerBlock(
			blockFunc: static fn() => new ExampleBlock(
					new BlockIdentifier(BlockTypeIds::newId()), // assigns a block id to it, you can also use the same method from item regi
					"Example Block", // Name of the block eg: "Grass Block"
					new BlockTypeInfo(new BlockBreakInfo(8.0))
			),
			identifier:"customies:example_block" // Name/Identifier of the block eg: "minecraft:grass_block"
		);
	}catch(\Throwable $e){
		$this->getLogger()->info("Custom Block Reg: ".$e->getMessage());
	}
}

// ...
```

> It is important to note that the provided closure is shared across threads, meaning you cannot use any variables that are not serializable types defined outside the scope of the closure.

# Getting a Block
To get a custom block you need to use the `CustomiesBlockFactory` instead of the regular block factory so you can get the block from the custom identifier instead of a numeric id.
```php
$block = CustomiesBlockFactory::getInstance()->get("customies:example_block");
// If you want to get the block as a item then use "Block->asItem()"
```
# Block Components
Custom blocks can also have components which are used to change the behavior of blocks client side, such as making it flammable or giving it a model etc. To get started with components, you need to implement the `BlockComponents` interface, use the `BlockComponentsTrait` and call the `initComponent` method in the constructor of your class.

```php
use customiesdevs\customies\block\BlockComponents;
use customiesdevs\customies\block\BlockComponentsTrait;
use pocketmine\block\Block;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeInfo;

class ExampleBlock extends Block implements BlockComponents {
	use BlockComponentsTrait;

	public function __construct(BlockIdentifier $idInfo, string $name = "Unknown", BlockTypeInfo $typeInfo){
		parent::__construct($idInfo, $name, $typeInfo);
		// or add the code from closure to here from regi
		// parent::__construct(
		// 	new BlockIdentifier(BlockTypeIds::newId()),
		// 	"ExampleBlock",
		// 	new BlockTypeInfo(BlockBreakInfo::indestructible())
		// );
        $this->initComponent("example_block", false); // false if no custom geo or remove this line and use the below stuff
        $this->addComponent(new CollisionBoxComponent(true));
        $this->addComponent(new SelectionBoxComponent(true));
        $this->addComponent(new GeometryComponent("geometry.example_block"));
        $this->addComponent(new MaterialInstancesComponent([
                new Material(
                Material::TARGET_ALL,
                "example_block",
                Material::RENDER_METHOD_ALPHA_TEST,
            )
        ]));
    }
}
```
Now that you have an block with components, you can add components using the `addComponent` methods.

```php

$this->addComponent(new GeometryComponent("geometry.example_block"));
$this->addComponent(new DestructibleByMiningComponent(0.5));

```

# Creative Inventory
If you want add the block to the creative inventory, you can provide a `CreativeInventoryInfo` as the 3rd argument. This contains the following:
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
		blockFunc: static fn() => new ExampleBlock(
				new BlockIdentifier(BlockTypeIds::newId()),
				"Example Block",
				new BlockTypeInfo(new BlockBreakInfo(8.0))
		),
		identifier:"customies:example_block",
		creativeInfo: new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_NATURE, CreativeInventoryInfo::GROUP_NONE)
	);
}

// ...
```

> More information about creative categories and groups can be found on [docs.microsoft.com](https://docs.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockcomponents/minecraftblock_creative_category).
