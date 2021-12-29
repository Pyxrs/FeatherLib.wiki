**Blocks** and **items** can be registered easily with a simple system that is contained in FeatherLib. Blocks can be registered with block items **in the same line**, and generate a simple block state, loot table, and held item model without needing to touch the assets folder.

## Usage

The first step is to declare your blocks and/or items.
```java
  public static SimpleItem exampleItem1; exampleItem2; exampleItem3;
  public static SimpleBlock exampleBlock1; exampleBlock2; exampleBlock3;
```
Then, initialize them in your `ModInitializer` or in their own function called when you want them to be registered.
```java
  exampleItem = new SimpleItem(ID("example_item"), new FabricItemSettings().group(ItemGroup.MISC));
  exampleBlock = new SimpleBlock(ID("featherlib_block"), FabricBlockSettings.of(Material.STONE), new FabricItemSettings().group(ItemGroup.BUILDING_BLOCKS));
```
The `SimpleItem` class has an alternate constructor to add a tooltip. You can use this instead of having to create an item class.

The `SimpleBlock` has additional parameters that can be called similarly to `FabricBlockSettings`. The current parameters are:
- `.defaultBlockstate()` generates a default block state that points to your block model.
- `.defaultLootTable()` generates a default loot table that makes the block drop itself.
- `.blockItemModel();` generates a block item model that displays the block model.
- `.textureItemModel();` generates a block item model that displays a texture.

Keep in mind these parameters use your block's id to work.

## Examples

This is a simple item registry that adds an item to the game.
```java
public class ExampleItemRegistry {
    public static SimpleItem exampleItem;

    public static void register() {
        exampleItem = new SimpleItem(ID("example_item"), new FabricItemSettings().group(ItemGroup.MISC));
    }

    private static ID ID(String id) {
        // Your mod ID here
        return new ID(FeatherLib.MOD_ID, id);
    }
}
```
---
...and this is a simple block registry that adds three blocks to the game.
```java
public class ExampleBlockRegistry {
    public static SimpleBlock firstBlock, secondBlock, thirdBlock;

    public static void register() {
        // Creates a block WITHOUT a block item
        firstBlock = new SimpleBlock(ID("first_block"))

        // Creates a block WITH a block item
        secondBlock = new SimpleBlock(ID("second_block"), FabricBlockSettings.of(Material.STONE), new FabricItemSettings().group(ItemGroup.BUILDING_BLOCKS));

        // Creates a block that has some default assets generated (and a block item)
        thirdBlock = new SimpleBlock(ID("third_block"), FabricBlockSettings.of(Material.STONE), new FabricItemSettings().group(ItemGroup.BUILDING_BLOCKS))
            .defaultBlockstate()
            .defaultLootTable()
            .blockItemModel();
    }

    private static ID ID(String id) {
        // Your mod ID here
        return new ID(FeatherLib.MOD_ID, id);
    }
}
```