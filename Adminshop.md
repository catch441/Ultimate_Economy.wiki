![](https://drive.google.com/uc?export=view&id=1aDjKrPpoz-jGhpZSqbSHwBAtqjuJcy1B)
## What is a adminshop?
An admin shop can be used to sell and buy unlimited items. It is created by players with OP rights. When creating a new shop, a villager is always spawned to represent the shop. The shop gui opens with a click on the villager. The villager can only be killed in creative mode. If the villager disappears for any reason, a server restart is recommended. When restarting, a new villager will spawn. The /reload command should not be used.
***
## Quickshop
The quickshop is a shortcut command to access a adminshop. By default you have to have a job with the same name as the adminshop and you must have joined the job. 
**Example:** Shopname: Miner | Jobname: Miner -> /shop Miner

You can disable this restriction with the config [allowQuickshop](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-allowquickshop-truefalse).

> ### **`/shop <shopname>`**
> #### example:
> /shop miner
> #### parameters:
>* shopname: string, the name of a adminshop
***

## Player Commands
**By default player commands can be performed by every player.**
* [shopList](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#shoplist)
> ### **`/shopList`**
> #### info:
>* Returns a list of all adminshops on the server
***
## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
* [create](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-create-shopname-size)
* [delete](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-delete-shopname)
* [move](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-move-shopname)
* [rename](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-rename-oldname-newname)
* [resize](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-rename-shopname-newsize)
* [changeProfession](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-changeProfession-shopname-profession)
* [editShop](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-editShop-shopname)
* [addSpawner](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#adminshop-addSpawner-shopname-entityType-slot-buyPrice)

> ### **`/adminshop create <shopname> <size>`**
> #### example:
> /adminshop create myshop 18
> #### parameters:
>* shopname: string, a free shopname, invalid char is _
>* size: integer, multiple of 9, max is 54

> ###  **`/adminshop delete <shopname>`**
> #### example:
> /adminshop delete myshop
> #### parameters:
>* shopname: string, the name of an existing adminshop

> ### **`/adminshop move <shopname>`**
> #### example:
> /adminshop move myshop
> #### parameters:
>* shopname: string, the name of an existing adminshop

> ### **`/adminshop rename <oldname> <newname>`**
> #### example:
> /adminshop move myshop myshopNew
> #### parameters:
>* oldname: the name of an existing adminshop
>* newname: string, invalid char is _

> ### **`/adminshop resize <shopname> <newsize>`** 
> #### example:
> /adminshop resize myshop 9
> #### parameters:
>* shopname: string, the name of an existing adminshop
>* newsize: integer, multiple of 9, max is 54

> ### **`/adminshop changeProfession <shopname> <profession>`**
> #### example:
> /adminshop changeProfession myshop farmer
> #### parameters:
>* shopname: string, the name of an existing adminshop
>* profession: string, valid villager profession, use tabcomplete to see all valid values

> ### **`/adminshop editShop <shopname>`**
> #### info:
>* Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI)
>* To add spawners, use the addSpawner command
> #### example:
> /adminshop editShop myshop
> #### parameters:
>* shopname: string, the name of an existing adminshop

> ### **`/adminshop addSpawner <shopname> <entityType> <slot> <buyPrice>`**
> #### example:
> /adminshop addSpawner myshop cow 1 100
> #### parameters:
>* shopname: string, the name of an existing adminshop
>* entityType: string, valid entity type, use tabcomplete to see all valid values
>* slot: integer, valid values are 1-8 (inventory size 9), 1-17 (inventory size 18), ... 
>* buyPrice: integer, > 0