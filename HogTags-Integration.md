Et Futurum makes use of the [HogUtils](https://github.com/Roadhog360/HogUtils) [HogTags](https://github.com/Roadhog360/HogUtils/wiki/HogTags) system to determine how certain backported features shall function.

## Backported Tags
### Item Tags
- `minecraft:brewing_fuel`
  - Used by new brewing stands to determine what fuels can be placed in the fuel slot. See [BrewingFuelRegistry](https://github.com/Roadhog360/Et-Futurum-Requiem/blob/master/src/main/java/ganymedes01/etfuturum/api/BrewingFuelRegistry.java) in the api for specifying a custom amount of potions the fuel can brew.
  - If this tag is empty, brewing stands will not have a fuel slot or fuel gauge, and can brew potions for free.
- `minecraft:bee_foods`
  - Used by bees to determine which items will trigger "love mode" in them, allowing the user to define custom flowers if they are not picked up automatically.
### Block Tags
- `minecraft:bee_attractive`
  - Used by bees to determine what blocks they may seek out and attempt to derive pollen from, allowing the user to define custom flowers if they are not picked up automatically.
  - If an oak, birch or cherry sapling is within a 2x1x2 range of any block with this tag, the sapling has a small chance to grow with a bee nest containing 2-3 bees.
- `minecraft:bee_growables`
  - Used by bees to determine what blocks they will attempt to apply their pollen to.
  - Blocks in this tag must implement the `IGrowable` or `IBeeGrowable` interface. Bees will ignore tagged blocks that do not implement either interface.
  - The bees only use `IGrowable` to check if the crop is fully grown. They don't use the growing function to advance the crops' state as that is for bone meal, and often advanced multiple stages when bees only advance a crop by one stage, so they just add 1 meta to the block.
  - If the block implements `IBeeGrowable`, the bee will use the provided functions to determine how to grow the crop, instead of always adding 1 to the metadata.
  - If the block implements `IGrowable` and `IBeeGrowable`, `IBeeGrowable` will take priority. `IBeeGrowable` should be used if adding 1 to the meta introduces incorrect behavior, or simply untag your crop.
  - In vanilla Minecraft, this tag exists but isn't actually used by bees or anything else.
- `minecraft:mineable/hoe`
  - Blocks in this tag are mined faster by hoes.
- `minecraft:campfires`
  - Used by campfires.
- `minecraft:deepslate_ore_replaceables`
  - Overworld ores can generate in blocks in this tag, and if they do, they become their deepslate variant.
- `minecraft:crystal_sound_blocks`
  - Blocks in this tag will play a chiming sound when walked over, in addition to the block's normal stepping sound.
- `minecraft:moss_replaceable`
  - Blocks in this tag can be replaced with moss blocks when a nearby moss block has bone meal applied to it.

## Custom Tags
### Item Tags
- `etfuturum:enchantment_fuel`
  - Used by enchantment tables to determine what items are valid to place into the fuel slot of an enchantment table.
  - If this tag is empty, enchantment tables will not have a fuel slot and can enchant items for free.
- `etfuturum:dirt_path_tools`
  - Items in this tag are able to turn blocks in the `etfuturum:pathables` into dirt path blocks. Items that have durability will be damaged.
- `etfuturum:stripped_log_tools`
  - Items in this tag are able to turn compatible logs into stripped logs.
### Block Tags
- `etfuturum:bee_hive_fumigator`
  - Blocks in this tag will cause bees to not become aggressive when taking honey from them, if it is 3 or less blocks below the nest, and has no solid block obstructing it.
  - Inherits the `minecraft:campfires` tag.
- `etfuturum:deepslate_ore_base`
  - Blocks in this tag will cause ores that generate over/under it to become their deepslate variants, using the DeepslateOreRegistry API to choose what the block becomes.
- `etfuturum:piston_slime_blocks`
  - Blocks in this tag stick to other blocks when pushed/pulled by pistons, except for blocks in `etfuturum:piston_honey_blocks`.
  - They also will cause entities to bounce when pushing up against them.
- `etfuturum:piston_honey_blocks`
  - Blocks in this tag stick to other blocks when pushed/pulled by pistons, except for blocks in `etfuturum:piston_slime_blocks`.
  - They also will cause entities standing on them to be dragged along with it.
- `etfuturum:piston_slick_blocks`
  - Blocks in this tag won't stick to sticky pistons or either of the above tagged blocks when pulled.
- `etfuturum:spectators_cannot_interact`
  - Blocks in this tag are blacklisted from spectator interactions. This tag only does anything if the spectator could interact with the block in the first place.
- `etfuturum:downward_bubble_column_supports`
  - Blocks in this tag can create downwards bubble columns, also known as whirlpools
- `etfuturum:upward_bubble_column_supports`
  - Blocks in this tag can create upwards bubble columns, also known as bubble elevators
- `etfuturum:pathables`
  - Blocks in this tag can be turned into a dirt path, when clicked on with an item that is in the `etfuturum:dirt_path_tools` tag.
### Biome Tags
- `etfuturum:has_feature/fossil`
  - Biomes in this tag can have fossils generate in them.
- `etfuturum:has_decorator/sweet_berry_bushes`
  - Biomes in this tag can have sweet berry bush patches generate in them.
- `etfuturum:has_decorator/lilies_of_the_valley`
  - Biomes in this tag can have lilies of the valley generate in them.
  - Note that lilies of the valley cannot appear anywhere via bonemeal, thus this tag does not affect that.
- `etfuturum:has_decorator/cornflowers`
  - Biomes in this tag can have lilies of the valley generate in them.
  - Currently, adding and removing biomes from this tag does not change that biome's ability to yield cornflowers from bone meal.
- `etfuturum:has_decorator/sparse_bamboo`
  - Biomes in this tag can have sparse patches of bamboo generate in them.
- `etfuturum:has_decorator/dense_bamboo`
  - Biomes in this tag can have dense patches of bamboo generate in them.
  - If this biome has both this tag and `etfuturum:has_decorator/sparse_bamboo`, this one takes priority and the former tag does nothing.
- `etfuturum:has_decorator/cherry_tree`
  - Biomes in this tag can have cherry trees generate in them.
- `etfuturum:has_decorator/mud_blob`
  - Biomes in this tag can have mud blobs generate in them.