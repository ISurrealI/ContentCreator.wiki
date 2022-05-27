# Items
Before starting don't forget to put `#loader preinit` at the start of your script

## Importing the package
Importing will make things easier for you

`import contentcreator.item.Item;`

## Creating an 'Item'
To create an item you need to do:

`contentcreator.item.Item.create(String name);` [Static Method]

This will create a basic item and returns it. But it won't register the item. To register it you should put `.register()` at the end of it.

Example: 
```
Item.create("example_item").register();
```

This will register a basic item, with no speciality whatsoever.

**BUT** it's not limited to only creating items! You can add more specialities to items

***

# Sub Items
Sub items are where the details start.

## Importing the package
Importing will make things easier for you

`import contentcreator.item.SubItem;`

## Creating and adding a 'Sub Item'
To create a sub item you need to do:

`contentcreator.item.Item.sub(int meta);` [Static Method]

This will create a sub item and return it.

To add a sub item to your item you need to do: 

`Item.add(SubItem subItem);` [Non-Static Method, returns the item]

Example:
```
import contentcreator.item.Item;

var item as Item = Item.create("example_item");
item.add(Item.sub(0));
item.register();
```

## Sub Item Methods
### Basic Methods
None of these methods are static, and will return the respective Sub Item.
```
# Item methods
setUnlocalizedName(String unlocalizedName); // Sets the unlocalized name (for example: using "example_item" as 'unlocalizedName' will sets unlocalized name as "item.contentcreator.example_item". If it's not set it'll set it to the items unlocalized name [which is "item.contentcreator.<name>"] and if it's metadata is higher than 0 it'll set as "item.contentcreator.<name>.<metadata>")

setModelLocation(String modelName); // Sets model location, syntax: "<name>#<variant>". Adding "#<variant>" is optional and it will set it default as "#inventory".

setDestroySpeed(float speed); // Sets block destroy speed of the item

setXpRepair(float ratio); // Increment of xp needed to repair the item in anvil

setContainerItem(IItemStack stack); // Sets container item. When it's crafted it'll return this item (e.g how buckets return empty buckets when you craft with them)

setEntityLifespan(int lifeTime); // Sets the time it'll take the item to despawn in world (based on tick, a second is 20 ticks)

setNoDestroyInCreative(); // Item can't destroy blocks in creative (like sword)

setDamage(int damage); // Sets the max damage of the item and will set it as tool. It'll store damages inside it's nbt.

setMaxStackSize(int size); // Sets item max stack size

addToolClass(String tool, int level); // Adds a tool class to item. (Vanilla ones are "pickaxe", "axe", "shovel")

setContinueUsing(); // Block breaking won't get cancelled when item gets changed.

setEnchantability(int enchantability); // How many enchants does this item can get (for example gold tools can get more enchants than diamond tools)

setBeaconPayment(); // Item can be used in beacon

setBurnTime(int burnTime); // Items burn time in furnace

setTooltip(String... tooltip); // Items tool tip

setOres(String... ores); // Ore Dict Entries of the item

setRarity(String rarity); // Sets rarity, which changes item display name color (Allowed values: "common", "uncommon", "rare", "epic")

setEffect(); // Will add enchantment effect for item (like golden apples)

setMaxUseDuration(int duration); // Items use duration, most basic use will be for food items

# Food Stuff
setHealAmount(int amount); // Sets items replenish value. For example apples value is 4 (replenishes 2 "meats")

setSaturation(float amount); // Saturation is invisible value that slows down hunger (It's the yellow overlay in appleskin basically)

setWolfsFavorite(); // Wolf can eat the item (like meats). Needs to have heal amount bigger than 0

setAlwaysEdible(); // Like golden apples
```