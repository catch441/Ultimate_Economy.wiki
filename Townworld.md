![](https://drive.google.com/uc?export=view&id=1OGA415FSmz3lLX86v9JGWJLRzS3Ttsux)
### Config
* **`/ue-config extendedInteraction <true/false>`** Enable/Disable extended town interaction. Allows interaction with doors and gates for evenr player in every town.
* **`/ue-config wildernessInteraction <true/false>`** Enable/Disable the interaction in the wilderness of a townworld
### TownWorld:
- **`/townworld enable <worldname>`** Set a world as townworld. Now players can found towns and players cannot interact outside a town with the world.
- **`/townworld disable <worldname>`** Disables the townworld feature of the world. All towns and ownerships get deleted.
- **`/townworld setFoundationPrice <worldname> <price>`** Set the price a player has to pay if he found a town in the specific townworld.
- **`/townworld setExpandPrice <worldname> <price>`** Set the price a player has to pay if he expand his town by a plot.
### Town:
### Only town mayor
- **`/town delete <townname>`**
The player deletes his town. The command can only executed in a active townworld.
- **`/town addDeputy <townname> <playername>`**
This command adds a player as deputy to the town. The deputy has all permissions in the town like the owner except the permission to add other deputiesand to delete the town.
- **`/town  removeDeputy <townname> <playername>`**
Removes a player from the deputy list.
- **`/town rename <old name> <new name>`** **!!!BROKEN!!!**
Can only be executed by the town owner.
### town mayor and deputies
- **`/town expand <townname>`**
The player expands his town with a new plot. A plot is a chunk. The command can only executed in a active townworld and on a chunk that is connected to your town.
The price for the expanding gets payed from the town bank.
- **`/town setTownSpawn <townname>`**
The player sets the townspawn a town. Have to be executed in a townworld inside a town.
- **`/town bank <townname>`**
Returns the bank account amount of a town. Only the town owner can see this amount.
- **`/town moveTownManager`**
Moves the townmanager villager to the location you are standing on. Can only be executed inside a town by the townowner.
- **`/town withdraw <townname> <amount>`**
Withdraws money from a town back to you.
### all joined players
- **`/town plot setForSale <price>`**
Can be executed by a owner of the plot you are standing on. This commands sets the chunk/plot you are standing on for sale. The command spawns a sale villager on your position where other players can buy this plot from you.
### all players
- **`/town create <townname>`**
Creates a new town. The command can only executed in a active townworld.
At the location you are standing on the townmanager villager will spawn. In the townmanager villager players can join and leave the town.
- **`/town tp <townname>`** 
Teleports you to the townspawn of the specific town.
- **`/town pay <townname> <amount>`**
You can pay money from your account to the account of a town.
