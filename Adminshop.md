![](https://drive.google.com/uc?export=view&id=1aDjKrPpoz-jGhpZSqbSHwBAtqjuJcy1B)
## Player Commands

> ### **`/shopList`**
>Returns a list of all adminshops on the server.
***
> ### **`/shop <shopname>`**
> e.x. /shop miner <p>
> * (default) allowQuickshop config false: a player have to join a job with the same name as a shop, then he can use the quickshop <p>
> e.x. Shopname: Miner | Jobname: Miner
> * allowQuickshop config true: available without restructions for every player


***

## Admin Commands

> ### **`/adminshop create <shopname> <size>`**
>e.x. /adminshop create myshop 18
>* size: multiple of 9, max is 54
>* shopname: invalid char is _
***
> ###  **`/adminshop delete <shopname>`**
> e.x. /adminshop delete myshop
***
> ### **`/adminshop move <shopname>`**
> e.x. /adminshop move myshop
***
> ### **`/adminshop rename <oldname> <newname>`**
> e.x. /adminshop move myshop myshopNew
>* newname: invalid char is _
***
> ### **`/adminshop resize <shopname> <newsize>`** 
> e.x. /adminshop resize myshop 9
>* size: multiple of 9, max is 54
***
> ### **`/adminshop changeProfession <shopname> <profession>`**
> e.x. /adminshop changeProfession myshop farmer
>* profession: valid villager profession, use tabcomplete to see all valid values
***
> ### **`/adminshop editShop <shopname>`** 
>e.x. /adminshop editShop myshop <p>
>Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI). <p>
>To add spawners, use the addSpawner command.
***
> ### **`/adminshop addSpawner <shopname> <entityType> <slot> <buyPrice>`**
> e.x. /adminshop addSpawner myshop cow 1 100
>* entityType: valid entity type, use tabcomplete to see all valid values
>* buyPrice: > 0
