## Version 1.2.8 (not released yet)
### New features
* changeable villager biome type
* GUI to change profession, biome type, inventory size of shops
    * /\<shoptype\> editShop \<shopname\> and then click on the crafting table
* portuguese language pack
    * /ue-config language pt BR
* swabian language pack (accent from south germany)
    * /ue-config language sw DE

### Changes
* removed /\<shoptype\> changeProfession -> use the customize GUI instead
* removed /\<shoptype\> resize -> use the customize GUI instead
* /rentshop editShop can now only be used with the permission _ultimate_economy.rentshop.admin_
### Bugfixes
* rentshops now uses a RL day (24h) as day reference not the ingame day
* the sale villager on /town plot setForSale is now spawning correctly

***

## Version 1.2.7b
### Bugfixes
* fixed wrong bank scoreboard money amount
#### For everyone getting a NoSuchMethodError (in the serverlog) with the rentshops:<p>
For development I always use the newest patch of bukkit/spigot/paper. It seems that some server providers use older versions (e.x. nitrado with my server). Most providers offer the option to upload a custom server version. You only need one of the versions below, if you want to use rentshops.

* Paper: 1.16.5 Build 475 or newer, newest is 649 (https://papermc.io/downloads), you can find the build version in the serverlog on startup
* Spigot: not working with the version on (https://getbukkit.org/download/spigot) from 17.01. , any version newer should work if released
* Bukkit: not working with the version on (https://getbukkit.org/download/craftbukkit) from 17.01. , any version newer should work if released

I'm unable to create a patch, because there is no method to return the actual time since a world is generated, that is independent to the normal ingame time, which players can change (sleeping, commands etc) in older versions. And therefore ingametime and rentshops are not working.

***

## Version 1.2.7
### changes
* rentshops now using the ingame time
* playershop stock view is now merged with the shop view
* allow the same item in a shop
* removed support for UE 1.2.4 and older
### Bugfixes
* money scoreboard no longer overrides other scoreboards
* fixed several language issues
* fixed custom items
* fixed adminshop create tabcomplete
* fixed an updater error, if spigot does not answer the plugin request

***

## Version 1.2.6b
### Bugfixes
* fixed the jobs

***

## Version 1.2.6
### New language
* polish language pack
### New features
* added breeder job <p>
`/jobcenter job addBreedable <job> <entity> <price>` <p>
`/jobcenter job removeBreedable <job> <entity>`
* added quickshop without restrictrions to jobs as config <p>
`/ue-config allowQuickshop <true/false>`
* added startamount as config <p>
`/ue-config startAmount <amount>`
### Changes
* added /removemoney <player> <amount> instead of /givemoney with a negative amount
* removed <p>
`adminshop <addPotion>` <p>
`adminshop <addEnchantedItem>` <p>
`adminshop <removeItem>` <p>
`adminshop <removeSpawner>` <p>
use 
`adminshop <editShop>`
instead
* added TabComplete to the material list of /jobcenter addJob
* removed support for plugin version 1.1.9 and below. If you use such a version, then first update to 1.2.5f and then to a 1.2.6.
* renamed `/jobcenter job delFisher` to `/jobcenter job removeFisher`
### Bug fixes
* renaming a town no longer corrupts the savefile
* fixed inconsistent translations
* added JUnit tests to the plugin (~1700 test cases) to reduce returning bugs
* and many bugfixes more, at some point I stopped counting

***

## Version 1.2.5f
### New language
* italian language pack
### Bug fixes
* fixed a bug, where players are unable to fin a rented shop with /rentshop editShop
* fixed a bug, where selling items to a playershop with shift right click adds the wrong amount to the stock
* fixed a bug, where /rentshop cannot find any rented shop

***

## Version 1.2.5e
### Bug fixes
* fixed a bug, where renaming a town corrupts the save file
* fixed a bug, where leaving a job corrupts the save file

***

## Version 1.2.5d
### Bug fixes
* fixed a bug, where the reset of a rentshops throws a exception
* fixed a bug, where the change price in the editor gui does not save
***

## Version 1.2.5c
### Bug fixes
* fixed a bug, where the plus minus switch in the shop editor is not working
* fixed a bug, where renaming a shop throws the wrong error message
***

## Version 1.2.5b
### Bug Fixes
* fixed a bug, where all town commands are throwing an error message: this townworld does not exist
*  fixed a bug with lists in the chat message
***

## Version 1.2.5
### New features
* added command to enable/disable the interaction in the wilderness of a townworld

`/ue-config wildernessInteraction <true/false>`
* added a config to set the max number of playershops per player (default 3)

`/ue-config maxPlayershops <number>`
* added config command to change the currency text

`/ue-config currency <singular> <plural>`
* added support for Towny and Residence (and maybe more, but I tested only these plugins)
## Changes
* players in creative mode are able to interact with the entire townworld (all towns ans wilderness)
* change names: 

Town: owner -> mayor

Town: coOwner -> deputy

/town addCoOwner -> /town addDeputy

/town removeCoOwner -> /town removeDeputy
Plot: coOwner -> resident
## Bug Fixes
* fixed tab complete validation of config commands
* fixed bug, where players can only interact with a town manager villager inventory when the player is inside the town (not joined, just inside the plots)
* fixed internal error on /rentshop create
* fixed shop location save coords. The coors were saved as integers, not as doubles
* fixed a bug, where players are able to open chests in every town
* deleted world don't throw an error on startup anymore

***

##  Version 1.2.4
### New features
* added command to change town name, only allowed as town owner

`/town changeName <old name> <new name>`
* added lithuanian language translation

`/ue-config language lt LT`
* added max playershop configuration, default 3 playershops per player

`/ue-config maxPlayershops <value>`
* added config to allow extended interaction for non citizens in every town. If true, all players can open doors and gates in every town

`/ue-config extendedInteraction <true/false>`
### Changes
* all config commands refactored to

`/ue-config <language/maxHomes/homes/maxRentedDays/maxJobs/maxJoinedTowns/extendedInteraction>`
* player in cheative mode are now able to break spawners
* changed job commands:

`/jobcenter job createJob -> /jobcenter job create` 
`/jobcenter job delJob -> /jobcenter job delete`
* changed commands to lower case

`/giveMoney -> /givemoney`
`/jobList -> /joblist`
`/jobInfo -> /jobinfo`
`/myJobs -> /myjobs`
### Fixes
* fixed exception on /rentshop
* round money to two decimals on /money command
* fixed spawner bug: all spawners are pig spawners
* fixed rentshop loading bug

***

***
