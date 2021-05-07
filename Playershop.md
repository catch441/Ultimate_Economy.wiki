![](https://drive.google.com/uc?export=view&id=1RRgL1zUR0hVvMYVWSANIfuzsIUi5aI1n)
## What is a playershop?
A playershop can be used to sell items from a player. Each playershop is owned by the player who created the shop. Outside a townworld a playershop can be created everywhere. Inside a townworld a playershop can only be created inside a town and on a plot, where the player has permissions. By default each player can create 3 playershops. To change the max pßlayershops per player use the config command [maxplayershops](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-maxplayershops-number).

To fill items into the stock of a playershop (as shop owner) just sell the items to shop. To take items out just buy the item. You don't have to pay for it. If other players sell or buy items, the bank account of the shop owner will be charged.

## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
* [deleteOther](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-deleteOther-shopname)
> ### **`/playershop deleteOther <shopname>`**
> #### example:
> /playershop deleteOther myshop_catch441
> #### parameters:
>* shopname: string, the exact name of a shop (shopname_username), use tabcomplete to see all valid values
***
## Player Commands
**By default player commands can be performed by every player.**
* [create](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-create-shopname-size)
* [delete](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-delete-shopname)
* [move](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-move-shopname)
* [rename](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-rename-oldname-newname)
* [resize](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-resize-shopname-newsize)
* [changeProfession](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-changeProfession-shopname-profession)
* [changeOwner](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-changeOwner-shopname-new-owner)
* [editShop](https://github.com/catch441/Ultimate_Economy/wiki/Playershop#playershop-editShop-shopname)

> ### **`/playershop create <shopname> <size>`**
> #### example:
> /playershop create myshop 9
> #### parameters:
>* size: integer, multiple of 9, max is 54
>* shopname: string, a free shopname, invalid char is _

> ### **`/playershop delete <shopname>`**
> #### info:
>* All stored items will be **lost**!!!
> #### example:
> /playershop delete myshop 9 <p>
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner

> ### **`/playershop move <shopname>`**
> #### info:
>* Can only be performed by the shop owner.
> #### example:
> /playershop move myshop
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner

> ### **`/playershop rename <oldname> <newname>`**
> #### info:
>* Can only be performed by the shop owner.
> #### example:
> /playershop rename myshop myshopNew
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner
>* newname: string, a free shopname, invalid char is _

> ### **`/playershop resize <shopname> <newsize>`**
> #### info:
>* Can only be performed by the shop owner.
> #### example:
> /playershop resize myshop 9
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner
>* newsize: integer, multiple of 9, max is 54

> ### **`/playershop changeProfession <shopname> <profession>`**
> #### info:
>* Can only be performed by the shop owner.
> #### example:
> /playershop changeProfession myshop farmer
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner
>* profession: string, valid villager profession, use tabcomplete to see all valid values

> ### **`/playershop changeOwner <shopname> <new owner>`**
> #### info:
>* Can only be performed by the shop owner.
>* The new owner is not allowed to already own a shop with this shop name.
> #### example:
> /playershop changeOwner myshop catch441
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner
>* new owner: string, the name of a other player

> ### **`/playershop editShop <shopname>`**
> #### info:
>* Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI)
> #### example:
> /playershop editShop myshop
> #### parameters:
>* shopname: string, the name of an existing playershop with the player as owner