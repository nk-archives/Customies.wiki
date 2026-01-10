> It is important to note that permutations are a very complex system, at least compared to the rest of the Customies API. For support with the Customies API, you can [join our Discord](https://discord.gg/Tm6wGxWqgh).

# Block Permutations and States Guide

This guide explains how to use Customies' block permutations and states system to create dynamic custom blocks with multiple visual states (e.g., directional blocks, blocks with different textures based on state, etc.).

---

## Table of Contents

1. [Overview](#overview)
2. [Key Concepts](#key-concepts)
3. [Block States](#block-states)
4. [Block Permutations](#block-permutations)
5. [Built-in State Templates](#built-in-state-templates)
6. [Creating Custom State Blocks](#creating-custom-state-blocks)
7. [Complete Examples](#complete-examples)
8. [Best Practices](#best-practices)

---

## Overview

Customies provides a powerful system for creating blocks that can have multiple visual appearances based on their **state**. This is achieved through two interconnected systems:

- **Block States**: Define the possible values a block property can have (e.g., facing direction, on/off state)
- **Block Permutations**: Define what components (like rotation, geometry, textures) apply when certain state conditions are met

---

## Key Concepts

### Block State
A property that defines possible values for a block characteristic. For example, a block that can face 4 directions would have a state with values `["north", "south", "east", "west"]`.

### Block Permutation
A conditional rule that applies specific components when a Molang condition evaluates to true. For example, "when facing south, rotate the model 180 degrees."

### Molang Conditions
Permutations use Molang query syntax to check block states:
```
q.block_state('minecraft:cardinal_direction') == 'south'
```

---

## Block States

### The BlockState Class

```php
use customiesdevs\customies\block\states\BlockState;

// Create a state with possible values
$facingState = new BlockState(
    "minecraft:cardinal_direction",  // State name
    ["north", "south", "west", "east"]  // Possible values
);
```

The state name follows the format `namespace:state_name`. Common Minecraft states include:
- `minecraft:cardinal_direction` - 4 horizontal directions
- `minecraft:block_face` - 6 faces (up, down, north, south, east, west)
- `minecraft:facing_direction` - 6 directions for dispensers/observers

You can also create custom states:
```php
$customState = new BlockState(
    "mymod:power_level",
    [0, 1, 2, 3]  // Integer values
);

$boolState = new BlockState(
    "mymod:activated",
    [false, true]  // Boolean values
);
```

### Implementing BlockStates Interface

Your block class must implement the `BlockStates` interface or extend a template that does:

```php
use customiesdevs\customies\block\states\BlockStates;
use customiesdevs\customies\block\states\BlockStatesTrait;

class MyCustomBlock extends Block implements BlockStates {
    use BlockStatesTrait;
    
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
    }
    
    protected function initStates(): void {
        $this->addState(new BlockState("mymod:variant", ["red", "green", "blue"]));
    }
    
    public function getCurrentStates(): array {
        return [$this->currentVariant]; // Must match order of addState calls
    }
    
    public function serializeState(BlockStateWriter $out): void {
        $out->writeString("mymod:variant", $this->currentVariant);
    }
    
    public function deserializeState(BlockStateReader $in): void {
        $this->currentVariant = $in->readString("mymod:variant");
    }
}
```

---

## Block Permutations

### The BlockPermutation Class

A permutation defines what components apply when a condition is true:

```php
use customiesdevs\customies\block\permutations\BlockPermutation;
use customiesdevs\customies\block\component\TransformationComponent;
use pocketmine\math\Vector3;

// Rotate the block 180° when facing south
$permutation = new BlockPermutation(
    "q.block_state('minecraft:cardinal_direction') == 'south'",  // Molang condition
    new TransformationComponent(new Vector3(0, 180, 0))  // Component to apply
);
```

### Implementing BlockPermutations Interface

For blocks with permutations, implement `BlockPermutations` (which extends `BlockStates`):

```php
use customiesdevs\customies\block\permutations\BlockPermutations;
use customiesdevs\customies\block\permutations\BlockPermutationsTrait;

class MyRotatableBlock extends Block implements BlockPermutations {
    use BlockPermutationsTrait; // Includes BlockStatesTrait
    
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
    }
    
    protected function initStates(): void {
        $this->addState(new BlockState("minecraft:cardinal_direction", 
            ["north", "south", "west", "east"]
        ));
    }
    
    protected function initPermutations(): void {
        $this->addPermutations([
            new BlockPermutation(
                "q.block_state('minecraft:cardinal_direction') == 'north'",
                new TransformationComponent(new Vector3(0, 0, 0))
            ),
            new BlockPermutation(
                "q.block_state('minecraft:cardinal_direction') == 'south'",
                new TransformationComponent(new Vector3(0, 180, 0))
            ),
            new BlockPermutation(
                "q.block_state('minecraft:cardinal_direction') == 'west'",
                new TransformationComponent(new Vector3(0, 90, 0))
            ),
            new BlockPermutation(
                "q.block_state('minecraft:cardinal_direction') == 'east'",
                new TransformationComponent(new Vector3(0, -90, 0))
            ),
        ]);
    }
}
```

---

## Built-in State Templates

Customies provides several ready-to-use abstract classes for common rotation patterns.

### HorizontalFacingState
For blocks that face horizontally (4 directions), like carved pumpkins or furnaces.

```php
use customiesdevs\customies\block\states\templates\HorizontalFacingState;

class MyFurnace extends HorizontalFacingState {
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
    }
}
```

**State**: `minecraft:cardinal_direction` with values `["north", "south", "west", "east"]`

**Included Traits**: `HorizontalFacingTrait`, `FacesOppositePlacingPlayerTrait`

---

### BlockFaceState
For blocks that attach to surfaces (6 faces), like ladders or item frames.

```php
use customiesdevs\customies\block\states\templates\BlockFaceState;

class MyWallDecoration extends BlockFaceState {
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
    }
}
```

**State**: `minecraft:block_face` with values `["down", "up", "north", "south", "east", "west"]`

**Behavior**: Block faces the direction of the block face clicked during placement.

---

### AnyFacingState
For blocks that face any direction (6 faces), like dispensers or observers.

```php
use customiesdevs\customies\block\states\templates\AnyFacingState;

class MyDispenser extends AnyFacingState {
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
    }
}
```

**State**: `minecraft:facing_direction` with values `["down", "up", "north", "south", "east", "west"]`

**Behavior**: Block faces opposite to the face clicked during placement.

---

### PillarRotationState
For blocks that rotate on axes like logs or pillars.

```php
use customiesdevs\customies\block\states\templates\PillarRotationState;

class MyLog extends PillarRotationState {
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
    }
}
```

**State**: `minecraft:block_face` with values `["down", "up", "north", "south", "east", "west"]`

**Behavior**: Axis rotation based on which face was clicked (X, Y, or Z axis).

---

## Creating Custom State Blocks

### Example: Multi-Color Lamp

A block with 4 color variants and an on/off state:

```php
<?php
declare(strict_types=1);

use customiesdevs\customies\block\component\BlockComponents;
use customiesdevs\customies\block\component\BlockComponentsTrait;
use customiesdevs\customies\block\component\LightEmissionComponent;
use customiesdevs\customies\block\permutations\BlockPermutation;
use customiesdevs\customies\block\permutations\BlockPermutations;
use customiesdevs\customies\block\permutations\BlockPermutationsTrait;
use customiesdevs\customies\block\states\BlockState;
use pocketmine\block\Block;
use pocketmine\data\bedrock\block\convert\BlockStateReader;
use pocketmine\data\bedrock\block\convert\BlockStateWriter;
use pocketmine\item\Item;
use pocketmine\player\Player;

class ColorLamp extends Block implements BlockPermutations, BlockComponents {
    use BlockPermutationsTrait;
    use BlockComponentsTrait;
    
    private string $color = "white";
    private bool $lit = false;
    
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
    }
    
    protected function initStates(): void {
        $this->addState(new BlockState("mymod:color", ["white", "red", "green", "blue"]));
        $this->addState(new BlockState("mymod:lit", [false, true]));
    }
    
    protected function initPermutations(): void {
        // Emit light only when lit
        $this->addPermutation(new BlockPermutation(
            "q.block_state('mymod:lit') == true",
            new LightEmissionComponent(15)
        ));
        $this->addPermutation(new BlockPermutation(
            "q.block_state('mymod:lit') == false",
            new LightEmissionComponent(0)
        ));
    }
    
    public function getCurrentStates(): array {
        return [$this->color, $this->lit];
    }
    
    public function serializeState(BlockStateWriter $out): void {
        $out->writeString("mymod:color", $this->color);
        $out->writeBool("mymod:lit", $this->lit);
    }
    
    public function deserializeState(BlockStateReader $in): void {
        $this->color = $in->readString("mymod:color");
        $this->lit = $in->readBool("mymod:lit");
    }
    
    public function onInteract(Item $item, int $face, Vector3 $clickVector, ?Player $player = null): bool {
        $this->lit = !$this->lit;
        $this->getPosition()->getWorld()->setBlock($this->getPosition(), $this);
        return true;
    }
}
```

---

### Example: Rotatable Chair with Custom Model

```php
<?php
declare(strict_types=1);

use customiesdevs\customies\block\component\BlockComponents;
use customiesdevs\customies\block\component\BlockComponentsTrait;
use customiesdevs\customies\block\component\CollisionBoxComponent;
use customiesdevs\customies\block\component\GeometryComponent;
use customiesdevs\customies\block\component\SelectionBoxComponent;
use customiesdevs\customies\block\component\TransformationComponent;
use customiesdevs\customies\block\permutations\BlockPermutation;
use customiesdevs\customies\block\states\templates\HorizontalFacingState;
use customiesdevs\customies\block\properties\Box;
use pocketmine\math\Vector3;

class ChairBlock extends HorizontalFacingState implements BlockComponents {
    use BlockComponentsTrait;
    
    public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo) {
        parent::__construct($idInfo, $name, $typeInfo);
        $this->initStates();
        $this->initPermutations();
        $this->initComponents();
    }
    
    protected function initComponents(): void {
        // Custom geometry from resource pack
        $this->addComponent(new GeometryComponent("geometry.mymod.chair"));
        
        // Custom collision and selection boxes
        $this->addComponent(new CollisionBoxComponent(
            new Box(new Vector3(-6, 0, -6), new Vector3(12, 12, 12))
        ));
        $this->addComponent(new SelectionBoxComponent(
            new Box(new Vector3(-6, 0, -6), new Vector3(12, 12, 12))
        ));
    }
    
    // HorizontalFacingState provides:
    // - initStates() with minecraft:cardinal_direction
    // - initPermutations() with TransformationComponent rotations
    // - serializeState/deserializeState for facing
    // - FacesOppositePlacingPlayerTrait for correct placement
}
```

---

## Complete Examples

### Registering a Block with Permutations

```php
use customiesdevs\customies\block\CustomiesBlockFactory;
use customiesdevs\customies\item\CreativeInventoryInfo;

// In your plugin's onEnable()
CustomiesBlockFactory::getInstance()->registerBlock(
    static fn() => new ChairBlock(
        new BlockIdentifier(BlockTypeIds::newId()),
        "Chair",
        new BlockTypeInfo(BlockBreakInfo::instant())
    ),
    "mymod:chair",
    new CreativeInventoryInfo(CreativeInventoryInfo::CATEGORY_CONSTRUCTION)
);
```

---

## Best Practices

### 1. State Order Matters
The order you call `addState()` must match the order of values in `getCurrentStates()`:

```php
protected function initStates(): void {
    $this->addState($colorState);  // First
    $this->addState($litState);    // Second
}

public function getCurrentStates(): array {
    return [$this->color, $this->lit];  // Same order!
}
```

### 2. Use Built-in Templates When Possible
The template classes handle all the complexity of serialization, deserialization, and placement logic. Only create custom implementations when you need non-standard behavior.

### 3. Minimize State Count
Each additional state exponentially increases the number of block permutation combinations. For example:
- 4 directions = 4 states
- 4 directions × 2 (on/off) = 8 states
- 4 directions × 4 colors × 2 (on/off) = 32 states

### 4. Use Proper Molang Syntax
Permutation conditions use Molang. Common patterns:
```
q.block_state('namespace:state') == 'value'       // String comparison
q.block_state('namespace:state') == true          // Boolean
q.block_state('namespace:state') == 1             // Integer
q.block_state('namespace:a') == 'x' && q.block_state('namespace:b') == 'y'  // AND
q.block_state('namespace:a') == 'x' || q.block_state('namespace:a') == 'y'  // OR
```

### 5. TransformationComponent Rotation Values
Rotation values are in degrees and must be multiples of 90:
- `0` = No rotation (North)
- `90` = Rotated West
- `180` = Rotated South  
- `270` or `-90` = Rotated East

```php
new TransformationComponent(
    rotation: new Vector3(0, 90, 0),      // Y-axis rotation (horizontal)
    rotationPivot: new Vector3(0, 0, 0),  // Center of rotation
    scale: new Vector3(1, 1, 1),          // Uniform scale
    scalePivot: new Vector3(0, 0, 0),     // Center of scale
    translation: new Vector3(0, 0, 0)     // Offset position
)
```

### 6. Resource Pack Requirements
For custom geometry blocks, you need:
1. A geometry file in `models/blocks/` defining your model
2. Textures in `textures/blocks/`
3. A terrain texture definition if using custom textures

---

## API Reference Summary

| Class | Purpose |
|-------|---------|
| `BlockState` | Defines a single state property with possible values |
| `BlockStates` | Interface for blocks with states |
| `BlockStatesTrait` | Trait implementing `BlockStates` methods |
| `BlockPermutation` | Defines a condition → component mapping |
| `BlockPermutations` | Interface for blocks with permutations (extends `BlockStates`) |
| `BlockPermutationsTrait` | Trait implementing `BlockPermutations` methods |
| `Permutations` | Utility class for meta ↔ state calculations |
| `HorizontalFacingState` | Template for 4-direction blocks |
| `BlockFaceState` | Template for 6-face attachment blocks |
| `AnyFacingState` | Template for 6-direction facing blocks |
| `PillarRotationState` | Template for axis-based rotation blocks |

---

## Troubleshooting

### Block Doesn't Rotate
- Ensure `initStates()` and `initPermutations()` are called in the constructor
- Verify your resource pack geometry is set up correctly
- Check that the Molang condition matches your state name exactly

### Block States Not Saving
- Make sure `serializeState()` and `deserializeState()` are properly implemented
- Verify state names match between serialization and state definitions

### Wrong Block Placed
- Check that `getCurrentStates()` returns values in the same order as `addState()` calls
- Verify your placement logic updates the correct property

