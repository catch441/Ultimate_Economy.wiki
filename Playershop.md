![](https://drive.google.com/uc?export=view&id=1RRgL1zUR0hVvMYVWSANIfuzsIUi5aI1n)
## Admin Commands
> ### **`/playershop deleteOther <shopname>`**
> e.x. /playershop deleteOther myshop_catch441
***
## Player Commands
A playershop can be created from every player everywhere. In a Ultimate_Economy Townworld the shop can only be created inside plot of a town, where the player has permissions. A player can sell his items own ithems with a playershop.
> ### **`/playershop create <shopname> <size>`** 
> e.x. /playershop create myshop 9
>* size: multiple of 9, max is 54
>* shopname: invalid char is _
>* (default) maxPlayershops config 3: By default a player can only create 3 playershops
> ### **`/playershop delete <shopname>`**
> e.x. /playershop delete myshop 9 <p>
> All stored items are **gone**!!!
> ### **`/playershop move <shopname>`**
> e.x. /playershop move myshop
> ### **`/playershop rename <oldname> <newname>`**
> e.x. /playershop rename myshop myshopNew
>* newname: invalid char is _
> ### **`/playershop resize <shopname> <newsize>`**
> e.x. /playershop resize myshop 9
>* size: multiple of 9, max is 54
> ### **`/playershop changeProfession <shopname> <profession>`**
> e.x. /playershop changeProfession myshop farmer
>* profession: valid villager profession, use tabcomplete to see all valid values
> ### **`/playershop changeOwner <shopname> <new owner>`**
> e.x. /playershop changeOwner myshop catch441
> ### **`/playershop editShop <shopname>`**
> e.x. /playershop editShop myshop <p>
> Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI). 

### Fill/Refill player shop:
To fill items in your player shop sell the items to your shop. You don't have to pay for it. To see the stored items press the middle mouse button. To get back to the normal shop view press it again.