Before starting don't forget to put `#loader preinit` at the start of your script

# Importing the package
Importing will make things easier for you

`import contentcreator.item.Item;`

# Creating an 'Item'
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
SubItem#setUnlocalizedName(String unlocalizedName); // Sets the unlocalized name (for example: using "example_item" as 'unlocalizedName' will sets unlocalized name as "item.contentcreator.example_item". If it's not set it'll set it to the items unlocalized name [which is "item.contentcreator.<name>"] and if it's metadata is higher than 0 it'll set as "item.contentcreator.<name>.<metadata>")

SubItem#setModelLocation(String model); // Like <model_name#inventory>

SubItem#setDestroySpeed(float value); // Sets block break speed

SubItem#setXpRepair(float value); // Sets experience increase ratio every time you repair it in anvil

SubItem#setContainerItem(IItemStack stack); // Sets itemstack it should give when it's used in a crafting recipe

SubItem#setEntityLifeSpan(int time); // The time before item despawns

SubItem#setTool(String tool, int harvestLevel, int durability, float breakSpeed, @Optional enchantability, @Optional double attackDamage, @Optional double attackSpeed); // A buggy way to set this itemstack as tool. It can have metadata too. Allowed values for "tool": axe, pickaxe, shovel, hoe

SubItem#setMelee(int durability, double attackDamage, @Optional double attackSpeed, @Optional int enchantability); // Like swords

SubItem#setAttackDamage(double value); // Items attack damage

SubItem#setAttackSpeed(double value); // Items charging speed

SubItem#disableCreativeBlockDestroy(); // Item cannot break blocks, like swords

SubItem#setMaxStackSize(int stackSize); // Items stack size

SubItem#addToolClass(String toolClass, int toolLevel); // Adding a class to tool.

SubItem#setContinueUsing();

SubItem#setEnchantability(int enchantability); // How many enchantment does item can take (i think)

SubItem#setBeaconPayment(); // Like iron ingots or gold ingots etc.

SubItem#setBurnTime(int burnTime); // Furnace fuel value

SubItem#canDisableShield(); // Can break through shields like axes

SubItem#setTooltip(String... tooltips); // Additional tooltips for item

SubItem#setOres(String... ores); // Ore dictionaries of item

SubItem#setRarity(String rarity); // Color change in name. Allowed values: common, uncommon, rare, epic

SubItem#setEffect(); // Will have enchantment effect like golden apples

SubItem#setUseAction(String action); // Animation that will happen when item is used, like eating, drinking or bow animations. Allowed values: NONE, EAT, DRINK, BLOCK, BOW.

SubItem#setMaxUseDuration(int duration); // Items use time before it ends (like how eating food takes time)

SubItem.setHealAmount(int heal); // Food value

SubItem.setSaturation(int value); // Invisible food value
```