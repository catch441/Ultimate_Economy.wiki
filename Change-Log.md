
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
