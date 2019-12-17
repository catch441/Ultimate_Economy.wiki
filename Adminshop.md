![](https://drive.google.com/uc?export=view&id=1aDjKrPpoz-jGhpZSqbSHwBAtqjuJcy1B)

Make sure that the name does not contains a "_".

*  **`/adminshop create <shopname> <size (9,18,27...)>`** The size have to be a multible of 9.
* 
* 

 /adminshop delete <shopname>
 /adminshop move <shopname>
- /adminshop editShop <shopname>
Opens the shop editor GUI.
- /adminshop rename <oldname> <newname>
Renames a shop
- /adminshop resize <shopname> <newsize>
Change the size of a shop. The size has to be a multible of 9!
- /adminshop changeProfession <shopname> <profession>
Change the profession of a shopvillager
- /adminshop addItem <shopname> <material> <slot> <amount> <sellPrice> <buyPrice>
If you only want to set your item for offer, set buyPrice = 0 and vice versa.
For materialname see below.

- /adminshop removeItem <shopname> <slot>
- /adminshop addSpawner <shopname> <entity type> <slot> <buyPrice>
- /adminshop removeSpawner <shopname> <slot>
- /adminshop editItem <shopname> <slot> <amount> <sellPrice> <buyPrice>
If you didn't want to change one of these values set value = none

- /adminshop addEnchantedItem <shopname> <material> <slot> <amount> <sellPrice> <buyPrice> [<enchantment> <lvl>]
You can use every material and every enchantment, but the plugin enchants only enchantable materials with all possible enchantments.

Available enchantments:
You can use all avaiable vanilla enchantments. If the enchantment includes a space like "aqua_affinity" write aqua_affinity.

- /adminshop addPotion <shopname> <potionType> <potionEffect> <extended/upgraded/none> <slot> <amount> <sellprice> <buyprice>
Extended means short or long duration.
Upgraded means potion effect lvl like regeneration/regeneration II.
Just write extended, upgraded or none in this parameter.

All PotionEffects are available:
night_vision, invisibility, jump, fire_resistance, speed, slowness, water_breathing, turtle_master (slowness & resistance), instant_heal,
instant_damage, poison, regen, strength, weakness, luck, slow_falling
