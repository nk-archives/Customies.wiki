# Creating Custom Items

Learn how to create custom items with components in PocketMine-MP using Customies.

## Quick Start

### 1. Create Your Item Class

```php
use customiesdevs\customies\item\ItemComponents;
use customiesdevs\customies\item\traits\ItemComponentsTrait;
use customiesdevs\customies\item\component\MaxStackSizeComponent;
use customiesdevs\customies\item\component\IconComponent;
use pocketmine\item\Item;
use pocketmine\item\ItemIdentifier;

class Ruby extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        
        $this->addComponent(new MaxStackSizeComponent(64));
        $this->addComponent(new IconComponent("ruby"));
    }
}
```

### 2. Register Your Item

```php
use customiesdevs\customies\item\CustomiesItemFactory;
use pocketmine\item\ItemTypeIds;

public function onEnable(): void {
    CustomiesItemFactory::getInstance()->registerItem(
        itemFunc: static fn() => new Ruby(
            new ItemIdentifier(ItemTypeIds::newId()),
            "Ruby"
        ),
        identifier: "myplugin:ruby"
    );
}
```

### 3. Get Your Item In-Game

```php
$item = CustomiesItemFactory::getInstance()->get("myplugin:ruby");
$player->getInventory()->addItem($item);
```

---

## Understanding Components

Components define how your item behaves on the client side. To use components:

1. **Implement** the `ItemComponents` interface
2. **Use** the `ItemComponentsTrait` trait
3. **Add** components in your constructor using `addComponent()`

### Available Component Methods

```php
// Add a component
$this->addComponent(new MaxStackSizeComponent(64));

// Check if item has a component
$hasIcon = $this->hasComponent("minecraft:icon");

// Get a specific component
$icon = $this->getComponent("minecraft:icon");

// Get all components
$components = $this->getComponents();
```

---

## Registration Options

### Basic Registration

```php
CustomiesItemFactory::getInstance()->registerItem(
    itemFunc: static fn() => new MyItem(new ItemIdentifier(ItemTypeIds::newId()), "My Item"),
    identifier: "myplugin:my_item"
);
```

### With Creative Inventory

Add your item to the creative menu:

```php
use customiesdevs\customies\item\CreativeInventoryInfo;

CustomiesItemFactory::getInstance()->registerItem(
    itemFunc: static fn() => new CustomSword(
        new ItemIdentifier(ItemTypeIds::newId()),
        "Custom Sword"
    ),
    identifier: "myplugin:custom_sword",
    creativeInfo: new CreativeInventoryInfo(
        CreativeInventoryInfo::CATEGORY_EQUIPMENT,
        CreativeInventoryInfo::GROUP_SWORD
    )
);
```

**Creative Categories:**
- `CATEGORY_CONSTRUCTION` - Building blocks
- `CATEGORY_NATURE` - Natural items
- `CATEGORY_EQUIPMENT` - Tools, weapons, armor
- `CATEGORY_ITEMS` - Miscellaneous items

> **Note:** The closure must return a serializable Item instance. Don't use external variables inside the closure as it's shared across threads.

---

## Item Examples

### Simple Item (Material)

Basic collectible item with just texture and stack size.

```php
use customiesdevs\customies\item\component\MaxStackSizeComponent;
use customiesdevs\customies\item\component\IconComponent;

class Emerald extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        $this->addComponent(new MaxStackSizeComponent(64));
        $this->addComponent(new IconComponent("emerald"));
    }
}
```

### Food Item

```php
use customiesdevs\customies\item\component\FoodComponent;
use customiesdevs\customies\item\component\UseAnimationComponent;

class MagicApple extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        
        $this->addComponent(new MaxStackSizeComponent(64));
        $this->addComponent(new IconComponent("magic_apple"));
        $this->addComponent(new FoodComponent(8, 12.8));
        $this->addComponent(new UseAnimationComponent(UseAnimationComponent::ANIMATION_EAT));
    }
}
```

### Tool Item

```php
use customiesdevs\customies\item\component\DiggerComponent;
use customiesdevs\customies\item\component\EnchantableComponent;

class SuperPickaxe extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        
        $this->addComponent(new MaxStackSizeComponent(1));
        $this->addComponent(new IconComponent("super_pickaxe"));
        $this->addComponent(new DurabilityComponent(2000));
        $this->addComponent(new HandEquippedComponent(true));
        
        $this->addComponent(new DiggerComponent([
            "minecraft:stone" => 10.0,
            "minecraft:iron_ore" => 15.0,
        ], true));
        
        $this->addComponent(new EnchantableComponent(
            EnchantableComponent::SLOT_PICKAXE,
            10
        ));
    }
}
```

### Armor Item

```php
use customiesdevs\customies\item\component\WearableComponent;
use customiesdevs\customies\item\component\DamageAbsorptionComponent;

class CustomHelmet extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        
        $this->addComponent(new MaxStackSizeComponent(1));
        $this->addComponent(new IconComponent("custom_helmet"));
        $this->addComponent(new DurabilityComponent(500));
        
        $this->addComponent(new WearableComponent(WearableComponent::SLOT_HELMET));
        $this->addComponent(new DamageAbsorptionComponent(4));
    }
}
```

### Weapon (Sword)

Combat item with damage and durability.

```php
use customiesdevs\customies\item\component\DamageComponent;
use customiesdevs\customies\item\component\DurabilityComponent;
use customiesdevs\customies\item\component\HandEquippedComponent;

class CustomSword extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        $this->addComponent(new MaxStackSizeComponent(1));
        $this->addComponent(new IconComponent("custom_sword"));
        $this->addComponent(new DamageComponent(8));
        $this->addComponent(new DurabilityComponent(1500));
        $this->addComponent(new HandEquippedComponent(true));
    }
}
```

### Tool (Pickaxe)

Mining tool with block breaking speeds.

```php
use customiesdevs\customies\item\component\DiggerComponent;
use customiesdevs\customies\item\component\EnchantableComponent;

class SuperPickaxe extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        $this->addComponent(new MaxStackSizeComponent(1));
        $this->addComponent(new IconComponent("super_pickaxe"));
        $this->addComponent(new DurabilityComponent(2000));
        $this->addComponent(new HandEquippedComponent(true));
        $this->addComponent(new DiggerComponent([
            "minecraft:stone" => 10.0,
            "minecraft:iron_ore" => 15.0,
            "minecraft:diamond_ore" => 20.0
        ], true)); // true = use efficiency enchantment
        $this->addComponent(new EnchantableComponent(
            EnchantableComponent::SLOT_PICKAXE,
            10
        ));
    }
}
```

### Food Item

Edible item with nutrition and eating animation.

```php
use customiesdevs\customies\item\component\FoodComponent;
use customiesdevs\customies\item\component\UseAnimationComponent;

class MagicApple extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        $this->addComponent(new MaxStackSizeComponent(64));
        $this->addComponent(new IconComponent("magic_apple"));
        $this->addComponent(new FoodComponent(
            nutrition: 8,        // Half hunger bars (20 = full bar)
            saturationModifier: 12.8
        ));
        $this->addComponent(new UseAnimationComponent(
            UseAnimationComponent::ANIMATION_EAT
        ));
    }
}
```

### Armor (Helmet)

Wearable armor piece with defense.

```php
use customiesdevs\customies\item\component\WearableComponent;
use customiesdevs\customies\item\component\DamageAbsorptionComponent;

class CustomHelmet extends Item implements ItemComponents {
    use ItemComponentsTrait;
    
    public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
        parent::__construct($idInfo, $name);
        $this->addComponent(new MaxStackSizeComponent(1));
        $this->addComponent(new IconComponent("custom_helmet"));
        $this->addComponent(new DurabilityComponent(500));
        $this->addComponent(new WearableComponent(
            WearableComponent::SLOT_HELMET
        ));
        $this->addComponent(new DamageAbsorptionComponent(4)); // Defense points
        $this->addComponent(new EnchantableComponent(
            EnchantableComponent::SLOT_HELMET,
            10
        ));
    }
}
```

---

## Common Components

### Basic Components
- `MaxStackSizeComponent` - Maximum stack size (1-64)
- `IconComponent` - Texture identifier
- `DisplayNameComponent` - Custom display name

### Durability & Damage
- `DurabilityComponent` - Item durability and damage chance
- `DamageComponent` - Attack damage value
- `DamageAbsorptionComponent` - Armor defense points

### Visual & Behavior
- `HandEquippedComponent` - Show item held in hand
- `GlintComponent` - Enchantment glowing effect
- `UseAnimationComponent` - Use animation (eat, drink, bow, etc.)
- `AllowOffHandComponent` - Allow in off-hand slot

### Functionality
- `FoodComponent` - Nutrition and saturation values
- `DiggerComponent` - Block breaking speeds
- `EnchantableComponent` - Enchantment table compatibility
- `WearableComponent` - Armor slot (helmet, chestplate, etc.)
- `CooldownComponent` - Use cooldown (like ender pearls)

> **Full Component List:** Check `src/item/component/` for all available components.

---

## Best Practices

### Thread Safety
The closure passed to `registerItem()` is shared across threads. Keep it simple:

```php
// ✅ Good - uses only serializable data
CustomiesItemFactory::getInstance()->registerItem(
    itemFunc: static fn() => new MyItem(new ItemIdentifier(ItemTypeIds::newId()), "My Item"),
    identifier: "myplugin:my_item"
);

// ❌ Bad - uses external variables
$damage = 10;
CustomiesItemFactory::getInstance()->registerItem(
    itemFunc: fn() => new MySword($damage), // Don't do this!
    identifier: "myplugin:my_sword"
);
```

### Component Organization
Add components in logical order for better readability:

```php
public function __construct(ItemIdentifier $idInfo, string $name = "Unknown") {
    parent::__construct($idInfo, $name);
    
    // 1. Basic properties
    $this->addComponent(new MaxStackSizeComponent(1));
    $this->addComponent(new IconComponent("texture"));
    
    // 2. Durability & damage
    $this->addComponent(new DurabilityComponent(1000));
    $this->addComponent(new DamageComponent(8));
    
    // 3. Behavior
    $this->addComponent(new HandEquippedComponent(true));
    $this->addComponent(new EnchantableComponent(...));
}
```

---

## Additional Resources
- **Bedrock Devs:** [Bedrock Dev Wiki](https://wiki.bedrock.dev/items/items-intro)
- **Microsoft Docs:** [Microsoft Official Item Documentation](https://learn.microsoft.com/en-us/minecraft/creator/reference/content/itemreference/examples/itemdefinition?view=minecraft-bedrock-stable)