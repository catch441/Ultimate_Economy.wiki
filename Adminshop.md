![](https://drive.google.com/uc?export=view&id=1aDjKrPpoz-jGhpZSqbSHwBAtqjuJcy1B)
### Player Commands
* **`/shopList`** This command lists all available adminshops.
* **`/shop <shopname>`** You can only open a shop if the shop has the same name then a job and you joined this job. 

e.x. Shopname: Miner | Jobname: Miner

***

### Admin Commands
Make sure that the name does not contain a "_".

*  **`/adminshop create <shopname> <size (9,18,27...)>`** The size have to be a multible of 9.
*  **`/adminshop delete <shopname>`** Deletes a shop.
* **`/adminshop move <shopname>`** Moves a shop to the player position.
* **`/adminshop rename <oldname> <newname>`** Renames a shop.
* **`/adminshop resize <shopname> <newsize>`** Change the size of a shop. The size has to be a multible of 9!
* **`/adminshop changeProfession <shopname> <profession>`** Changes the profession of a shopvillager.
### Shop editor
A gui with which you can add the items without commands. You only have to use the addSpawner command for spawners.
* **`/adminshop editShop <shopname>`** Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI).
### Editor commands
Or you can use this commands to edit the shop
* **`/adminshop addItem <shopname> <material> <slot> <amount> <sellPrice> <buyPrice>`** Adds a item to the shop. If you only want to set your item for offer, set buyPrice = 0 and vice versa.
* **`/adminshop removeItem <shopname> <slot>`** Removes a item from the shop.
* **`/adminshop addSpawner <shopname> <entity type> <slot> <buyPrice>`** Adds a spawner to the shop.
* **`/adminshop removeSpawner <shopname> <slot>`** Removes a spawner from the shop.
* **`/adminshop editItem <shopname> <slot> <amount> <sellPrice> <buyPrice>`** Edits a shop item. If you didn't want to change one of these values set value = none
* **`/adminshop addEnchantedItem <shopname> <material> <slot> <amount> <sellPrice> <buyPrice> [<enchantment> <lvl>]`**
You can use every material and every enchantment, but the plugin enchants only enchantable materials with all possible enchantments. You can use all available vanilla enchantments. If the enchantment includes a space like "aqua_affinity" write aqua_affinity.
* **`/adminshop addPotion <shopname> <potionType> <potionEffect> <extended/upgraded/none> <slot> <amount> <sellprice> <buyprice>`**
Extended means short or long duration.
Upgraded means potion effect lvl like regeneration/regeneration II.
Just write extended, upgraded or none in this parameter. If the effect includes a space like "fireresistance" write fire_resistance.
