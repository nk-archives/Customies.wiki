> It is important to note that permutations are a very complex system, at least compared to the rest of the Customies API. For support with the Customies API, you can [join our Discord](https://discord.gg/Tm6wGxWqgh).

# What are permutations?
In Minecraft, permutations are a way for a single block to behave different based on server-side data. Without permutations, a block can only have one possible state and behave similar to a dirt block. With permutations however, you can change the model or rotation of the same block to emulate the behaviour of a crop or a door etc.

# How do they work?
When creating a block with permutations, there are two important sets of data that you must provide. The first is an array of block properties. Each block can have multiple block properties, and each one has a name and an array of all its possible values. The second set of data is an array of permutations which uses the block properties in molang queries to provide different block components for each different state. Both of these are sent to the client so it knows how to render every possible combination of the block.

# State Templates
To help make it easier to implement common permutations,
the Customies API provides several state templates which implement common block properties and permutations. These templates can be used as a base class for your custom block, and you can then add your own block properties and permutations on top of the existing ones. Here is an example of how to use the `HorizontalFacingState` template to create a block that can face different horizontal directions:
```php
use customiesdevs\customies\block\states\templates\HorizontalFacingState;
use customiesdevs\customies\block\components\BlockComponents;
use customiesdevs\customies\block\components\BlockComponentsTrait;

class ExampleBlock extends HorizontalFacingState implements BlockComponents {
	use BlockComponentsTrait;

	public function __construct(BlockIdentifier $idInfo, string $name, BlockTypeInfo $typeInfo){
        parent::__construct($idInfo, $name, $typeInfo);
		$this->initStates(); // Initialize the horizontal facing state
		$this->initPermutations(); // Initialize the horizontal facing permutations
	}
}
```

### TODO
