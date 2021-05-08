![](https://drive.google.com/uc?export=view&id=11C1ZcqmiqcKxz2FNc_ZrPV3nJR8ToaB2)
## What are towns?
Towns can only be created inside an active townworld. A town is a area where only town members can interact with the environment. By default no player who is not a town member, can interact with doors and gates. You can enable interactions with doors and gates for every player with the config  [extendedInteraction](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-extendedInteraction-value).
Every chunk is called a plot. When you create a new town, the towns owns one plot. You can expand the town with more plots.

> ### Mayor
> The mayor is the owner of the town. The player who creates the town is automatically the mayor of the town. The mayor can build on every town plot.
>
>* [delete](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-delete-townname)
>* [addDeputy](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-adddeputy-townname-playername)
>* [removeDeputy](https://github.com/catch441/Ultimate_Economy/wiki/Town#town--removedeputy-townname-playername)
>* [rename](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-rename-old-name-new-name)
>* all deputy commands
>* all member commands
>* all every player commands

> ### Deputy
> The deputy is nominated by the mayor. A town can have multiple deputies. A deputy can build on every town plot.
>
>* [expand](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-expand-townname)
>* [setTownSpawn](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-settownspawn-townname)
>* [bank](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-bank-townname)
>* [moveTownManager](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-movetownmanager)
>* [withdraw](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-withdraw-townname-amount)
>* all member commands
>* all every player commands

> ### Member
> Players can become a member by joining a town via the town manager villager of a certain town. By default a player can only join one town. You can change this with the config [maxJoinedTowns](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-maxJoinedTowns-number). The member cannot build or interact with the town. A Member have to buy a plot from the town. A ploc can be set for sale by a deputy or a mayor. If a member bought a plot then he can set his plot for sale too. 
>
>* [setForSale](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-plot-setforsale-price)
>* all every player commands

> ### every Player
>* [create](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-create-townname)
>* [tp](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-tp-townname)
>* [pay](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-pay-townname-amount)

## Commands

>### **`/town delete <townname>`**
> #### example:
> /town delete mytown
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values

>### **`/town addDeputy <townname> <playername>`**
> #### example:
> /town addDeputy mytown catch441
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values
>* playername: string, then name of an online player

>### **`/town  removeDeputy <townname> <playername>`**
> #### example:
> /town removeDeputy mytown catch441
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values
>* playername: string, then name of a deputy

>### **`/town rename <old name> <new name>`**
> #### example:
> /town rename mytown newtown
> #### parameters:
>* old name: string, the name of an existing town
>* new name: string, a free town name

>### **`/town expand <townname>`**
> #### infos:
>* Can only be executed in a active townworld and on a chunk connected to the town
>* The chunk you are standing on will be added to your town.
>* The expanding price will be payed from the town bank.
> #### example:
> /town expand mytown
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values

>### **`/town setTownSpawn <townname>`**
> #### infos:
>* Can only be executed in a townworld inside the town.
> #### example:
> /town setTownSpawn mytown
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values

>### **`/town bank <townname>`**
> #### infos:
>* Shows the money amount of a town.
> #### example:
> /town bank mytown
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values

>### **`/town moveTownManager`**
> #### infos:
>* Can only be executed inside a town.
> #### example:
> /town moveTownManager

>### **`/town withdraw <townname> <amount>`**
> #### example:
> /town withdraw mytown 100
> #### parameters:
>* townname: string, the name of an existing town
>* amount: double, the money amount to withdraw from the town bank, use tabcomplete to see all valid values

>### **`/town plot setForSale <price>`**
> #### infos:
>* Can only be executed by the owner of the plot you are standing on.
>* Sets the plot you are standing on for sale
>* Spawns a sale villager on your position where other players can buy this plot from you.
> #### example:
> /town plot setForSale 10
> #### parameters:
>* price: double, the sell price of the plot

>### **`/town create <townname>`**
> #### infos:
>* Can only executed in a active townworld and on a free chunk.
>* Spawns a town manager villager on your position.
>* You will be charged the town foundation price of the townworld.
> #### example:
> /town create mytown
> #### parameters:
>* townname: string, a free town name

>### **`/town tp <townname>`**
> #### example:
> /town tp mytown
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values

>### **`/town pay <townname> <amount>`**
> #### example:
> /town pay mytown 10
> #### parameters:
>* townname: string, the name of an existing town, use tabcomplete to see all valid values
>* amount: double, the amount you want to pay to the town bank