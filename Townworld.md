![](https://drive.google.com/uc?export=view&id=1OGA415FSmz3lLX86v9JGWJLRzS3Ttsux)
### Config
* **`/ue-config extendedInteraction <true/false>`** Enable/Disable extended town interaction. Allows interaction with doors and gates for evenr player in every town.
### TownWorld:
- **`/townworld enable <worldname>`** Set a world as townworld. Now players can found towns and players cannot interact outside a town with the world.
- **`/townworld disable <worldname>`** Disables the townworld feature of the world. All towns and ownerships get deleted.
- **`/townworld setFoundationPrice <worldname> <price>`** Set the price a player has to pay if he found a town in the specific townworld.
- **`/townworld setExpandPrice <worldname> <price>`** Set the price a player has to pay if he expand his town by a plot.
### Town:
- **`/town create <townname>`**
The player found a new town. The command can only executed in a active townworld.
At the location you are standing on the townmanager villager will spawn. In the townmanager villager players can join and leave the town.
- **`/town delete <townname>`**
The player deletes his town. The command can only executed in a active townworld.
- **`/town expand <townname>`**
The player expands his town with a new plot. A plot is a chunk. The command can only executed in a active townworld and on a chunk that is connected to your town.
The price for the expanding gets payed from the town bank.
- **`/town addCoOwner <townname> <playername>`**
This command adds a player as coowner to the town. The coowner has all permissions in the town like the owner except the permission to add other coowners and to delete the town.
- **`/town setTownSpawn <townname>`**
The player sets the townspawn a town. Only the townowner can execute this command in a townworld inside his town.
- **`/town bank <townname>`**
Returns the bank account amount of a town. Only the town owner can see this amount.
- **`/town moveTownManager`**
Moves the townmanager villager to the location you are standing on. Can only be executed inside a town by the townowner.
- **`/town plot setForSale <price>`**
Can be executed by the town owner or by a owner of the plot you are standing on. This commands sets the chunk/plot you are standing on for sale. The command spawns a sale villager on your position where other players can buy this plot from you.
- **`/town tp <townname>`** 
Can be executed by everyone. Teleports you to the townspawn of the specific town.
- **`/town pay <townname> <amount>`**
Can be executed by every player. You can pay money from your account to the account of a town.
- **`/town withdraw <townname> <amount>`**
Can only be executed from the townowner and all coowners. Withdraws money from a town back to you.
- **`/town changeName <old name> <new name>`**
Can only be executed by the town owner.