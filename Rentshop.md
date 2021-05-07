![](https://drive.google.com/uc?export=view&id=1Xu85AJv2zYJH_p3QxIogF_IW_xkf3RfW)
## What is a rentshop?
A rentshop is a rentable playershop. A player can rent the shop for a period of time. If you rent a shop, make sure you remove all stored items before the rent time is over. All stored items will be **gone** after the shop reset.

## Player Commands
**By default player commands can be performed by the owner of a rented shop.**
* [changeProfession](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-changeProfession-shopname-profession)
* [rename](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-rename-shopname-newname)
* [editShop](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-editShop-shopname)

>### **`/rentshop changeProfession <shopname> <profession>`**
> #### example:
> /rentshop changeProfession shop#R0 farmer
> #### parameters:
>* shopname: string, the name of an existing rentshop, use tabcomplete to find valid values
>* profession: valid villager profession, use tabcomplete to see all valid values

>### **`/rentshop rename <shopname> <newname>`**
> #### example:
> /rentshop move shop#R0
> #### parameters:
>* shopname: string, the name of an existing rentshop, use tabcomplete to find valid values
>* newname: string, invalid char is _

>### **`/rentshop editShop <shopname>`**
> #### info:
>* Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI)
> #### example:
> /playershop editShop shop#R0
> #### parameters:
>* shopname: string, the name of an existing rentshop, use tabcomplete to find valid values
***

## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
* [create](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-create-size-rentalfee24h)
* [delete](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-delete-shopname)
* [move](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-move-shopname)
* [resize](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop#rentshop-resize-shopname-newsize)

>### **`/rentshop create <size> <rentalFee/24h>`**
> #### example:
> /rentshop create 9 20
> #### parameters:
>* size: integer, multiple of 9, max is 54
>* rentalFee: double, the fee a player has to pay per 24h, > 0

>### **`/rentshop delete <shopname>`**
> #### info:
>* All stored items will be **lost**!!!
> #### example:
> /rentshop delete RentShop#R0
> #### parameters:
>* shopname: string, the name of an existing rentshop, use tabcomplete to find valid values

>### **`/rentshop move <shopname>`**
> #### example:
> /rentshop move myshop
> #### parameters:
>* shopname: string, the name of an existing rentshop, use tabcomplete to find valid values

>### **`/rentshop resize <shopname> <new size>`**
> #### info:
>* Only possible, if the shop is not rented.
> #### example:
> /playershop resize myshop 9
> #### parameters:
>* shopname: string, the name of an existing rentshop, use tabcomplete to find valid values
>* new size: integer, multiple of 9, max is 54