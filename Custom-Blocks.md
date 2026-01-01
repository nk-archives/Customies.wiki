# Creating Custom Blocks

This guide shows you how to create custom blocks with components using Customies.

## Quick Start

Creating a custom block takes three steps:

### 1. Create Your Block Class

```php
use customiesdevs\customies\block\component\BlockComponents;
use customiesdevs\customies\block\component\BlockComponentsTrait;
use pocketmine\block\Block;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeInfo;

class ExampleBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo){
        parent::__construct($idInfo, $name, $typeInfo);
        // Add components in constructor
    }
}
```

### 2. Register in onEnable()

```php
use customiesdevs\customies\block\CustomiesBlockFactory;
use pocketmine\block\BlockBreakInfo;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeIds;
use pocketmine\block\BlockTypeInfo;

public function onEnable(): void {
	$id = BlockTypeIds::newId();
    CustomiesBlockFactory::getInstance()->registerBlock(
        blockFunc: static fn() => new ExampleBlock(
            new BlockIdentifier(BlockTypeIds::newId()),
            "Example Block",
            new BlockTypeInfo(new BlockBreakInfo(8.0))
        ),
        identifier: "customies:example_block"
    );
}
```

> **Thread Safety**: The closure is shared across threads. Only use serializable types inside it.

### 3. Get Your Block In-Game

```php
$block = CustomiesBlockFactory::getInstance()->get("customies:example_block");
$item = $block->asItem(); // Convert to item for inventory
```

---

## Understanding Components

Blocks use **components** to define client-side behavior:
- Geometry (custom models)
- Collision and selection boxes
- Materials and textures
- Destructibility
- Light emission
- And more...

To add components, implement `BlockComponents` and use `BlockComponentsTrait`:

```php
class MyBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->addComponent(new GeometryComponent("geometry.my_block"));
		// Default 16 x 16 x 16 collision box
        $this->addComponent(new CollisionBoxComponent(true));
    }
}
```

---

## Registration Options

### Basic Registration

```php
$id = BlockTypeIds::newId()
CustomiesBlockFactory::getInstance()->registerBlock(
    blockFunc: static fn() => new ExampleBlock(
        new BlockIdentifier($id),
        "Example Block",
        new BlockTypeInfo(new BlockBreakInfo(8.0))
    ),
    identifier: "customies:example_block"
);
```

### Creative Inventory Registration

Add your block to the creative menu with category and group:

```php
use customiesdevs\customies\item\CreativeInventoryInfo;

$id = BlockTypeIds::newId()
CustomiesBlockFactory::getInstance()->registerBlock(
    blockFunc: static fn() => new ExampleBlock(
        new BlockIdentifier($id),
        "Example Block",
        new BlockTypeInfo(new BlockBreakInfo(8.0))
    ),
    identifier: "customies:example_block",
    creativeInfo: new CreativeInventoryInfo(
        CreativeInventoryInfo::CATEGORY_NATURE,  // Category tab
        CreativeInventoryInfo::GROUP_WOOD         // Group within tab
    )
);
```

**Available Categories**: `CATEGORY_CONSTRUCTION`, `CATEGORY_NATURE`, `CATEGORY_EQUIPMENT`, `CATEGORY_ITEMS`

**Available Groups**: `GROUP_WOOD`, `GROUP_STONE`, `GROUP_ORES`, `GROUP_NONE`, etc.
for full list, see `CreativeInventoryInfo` class.

---

## Block Examples

### Simple Solid Block

Basic block with default collision:

```php
use customiesdevs\customies\block\component\BlockComponents;
use customiesdevs\customies\block\component\BlockComponentsTrait;
use customiesdevs\customies\block\component\MaterialInstancesComponent;
use customiesdevs\customies\block\properties\Material;
use customiesdevs\customies\block\properties\RenderMethod;
use pocketmine\block\Block;
use pocketmine\block\BlockIdentifier;
use pocketmine\block\BlockTypeInfo;

class StoneBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        
        $this->addComponent(new MaterialInstancesComponent([
            new Material(
                Material::TARGET_ALL,    // Apply to all faces
                "custom_stone",          // Texture name
                RenderMethod::OPAQUE     // Solid, no transparency
            )
        ]));
    }
}
```

### Transparent Block (Glass)

Block with smooth transparency:

```php
use customiesdevs\customies\block\component\MaterialInstancesComponent;
use customiesdevs\customies\block\properties\Material;
use customiesdevs\customies\block\properties\RenderMethod;

class GlassBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        
        $this->addComponent(new MaterialInstancesComponent([
            new Material(
                Material::TARGET_ALL,
                "custom_glass",
                RenderMethod::BLEND      // Smooth transparency
            )
        ]));
    }
}
```

### Block with Custom Model

Block using custom geometry and texture:

```php
use customiesdevs\customies\block\component\GeometryComponent;
use customiesdevs\customies\block\component\MaterialInstancesComponent;
use customiesdevs\customies\block\component\CollisionBoxComponent;
use customiesdevs\customies\block\component\SelectionBoxComponent;
use customiesdevs\customies\block\properties\Material;
use customiesdevs\customies\block\properties\RenderMethod;
use customiesdevs\customies\block\properties\Box;
use pocketmine\math\Vector3;

class CustomModelBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        
        // Set custom model
        $this->addComponent(new GeometryComponent("geometry.custom_block"));
        
        // Define collision box (0.25 to 0.75 on all axes)
        $this->addComponent(new CollisionBoxComponent(
            new Box(new Vector3(0.25, 0, 0.25), new Vector3(0.5, 1, 0.5))
        ));
        
        // Define selection box (same as collision)
        $this->addComponent(new SelectionBoxComponent(
			true,
			new Vector3(0.25, 0, 0.25),
			new Vector3(0.5, 1, 0.5)
        ));
        
        // Apply texture with alpha test (cut-out transparency)
        $this->addComponent(new MaterialInstancesComponent([
            new Material(
                Material::TARGET_ALL,
                "custom_model_texture",
                RenderMethod::ALPHA_TEST
            )
        ]));
    }
}
```

### Leaves Block (Alpha Test)

Block with cut-out transparency:

```php
use customiesdevs\customies\block\component\MaterialInstancesComponent;
use customiesdevs\customies\block\properties\Material;
use customiesdevs\customies\block\properties\RenderMethod;

class LeavesBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        
        $this->addComponent(new MaterialInstancesComponent([
            new Material(
                Material::TARGET_ALL,
                "custom_leaves",
                RenderMethod::ALPHA_TEST  // Cut-out transparency (like vanilla leaves)
            )
        ]));
    }
}
```

### Light-Emitting Block

Block that emits light:

```php
use customiesdevs\customies\block\component\LightEmissionComponent;
use customiesdevs\customies\block\component\MaterialInstancesComponent;
use customiesdevs\customies\block\properties\Material;
use customiesdevs\customies\block\properties\RenderMethod;

class LampBlock extends Block implements BlockComponents {
    use BlockComponentsTrait;

    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        
        $this->addComponent(new LightEmissionComponent(15));  // Light level 0-15
        
        $this->addComponent(new MaterialInstancesComponent([
            new Material(
                Material::TARGET_ALL,
                "lamp_texture",
                RenderMethod::OPAQUE
            )
        ]));
    }
}
```

---

## Render Methods

Choose the appropriate render method for your block's appearance:

```php
use customiesdevs\customies\block\properties\RenderMethod;

RenderMethod::OPAQUE                              // Solid blocks (stone, wood)
RenderMethod::ALPHA_TEST                          // Cut-out transparency (leaves)
RenderMethod::ALPHA_TEST_SINGLE_SIDED             // Single-sided cut-out
RenderMethod::BLEND                               // Smooth transparency (glass, water)
RenderMethod::DOUBLE_SIDED                        // Renders both sides
RenderMethod::ALPHA_TEST_TO_OPAQUE                // Distance-based: alpha test → opaque
RenderMethod::ALPHA_TEST_SINGLE_SIDED_TO_OPAQUE   // Distance-based: single-sided → opaque
RenderMethod::BLEND_TO_OPAQUE                     // Distance-based: blend → opaque
```

---

## Common Components

### Appearance
- `GeometryComponent` - Custom 3D model
- `MaterialInstancesComponent` - Textures and render method
- `LightEmissionComponent` - Light level (0-15)

### Physics
- `CollisionBoxComponent` - Collision boundaries
- `SelectionBoxComponent` - Selection outline
- `FrictionComponent` - Surface friction (0.0-1.0)

### Behavior
- `DestructibleByMiningComponent` - Mining time
- `FlammableComponent` - Fire spread behavior
- `PlacementFilterComponent` - Placement rules

### Advanced
- `TransformationComponent` - Rotation/placement rules

---

## Best Practices

### ✅ Do
- Use `static fn()` closures for thread safety
- Define collision/selection boxes for custom models
- Choose appropriate render methods for your visuals
- Use namespaced identifiers (`yourplugin:block_name`)
- Set proper break times in `BlockBreakInfo`

### ❌ Don't
- Use non-serializable variables in registration closures
- Forget to add MaterialInstancesComponent for textures
- Use `BLEND` when `ALPHA_TEST` would work (performance)
- Register blocks after server has started

### Organization
```
YourPlugin/
  src/
    blocks/           # Block classes
      CustomBlock.php
      AnotherBlock.php
```

---

## Additional Resources

- [Bedrock Dev Wiki](https://wiki.bedrock.dev/blocks/blocks-intro)
- [Microsoft Official Block Documentation](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/blockreference/examples/blockjsonfilestructure?view=minecraft-bedrock-stable)
