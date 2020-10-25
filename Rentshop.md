![](https://drive.google.com/uc?export=view&id=1Xu85AJv2zYJH_p3QxIogF_IW_xkf3RfW) <p>
A rentshop is a rentable playershop. A player can rent the shop for a period of time. <p>
Remove all items from the rented shop, because all items will be **gone** after the shop resets!!!
### Player Commands (rented)
>### **`/rentshop changeProfession <shopname> <profession>`**
> e.x. /rentshop changeProfession myshop farmer
>* profession: valid villager profession, use tabcomplete to see all valid values
>### **`/rentshop rename <shopname> <new name>`**
> e.x. /rentshop move myshop myshopNew
>* newname: invalid char is _
>### **`/rentshop editShop <shopname>`**
> e.x. /playershop editShop myshop <p>
> Opens the shop [editor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI). 
***
### Admin Commands
>### **`/rentshop create <size> <rentalFee/24h>`**
> e.x. /rentshop create 9 20
>* size: multiple of 9, max is 54
>* rentalFee: > 0
>### **`/rentshop delete <shopname>`**
> e.x. /rentshop delete myshop <p>
> All stored items are **gone**!!!
>### **`/rentshop move <shopname>`**
> e.x. /rentshop move myshop
>### **`/rentshop resize <shopname> <new size>`**
> e.x. /playershop resize myshop 9
>* size: multiple of 9, max is 54