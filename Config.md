![](https://drive.google.com/uc?export=view&id=1US-vv6IEssHXeCk-B7E6fMpX7zWYdMPY)
## Defaults
* Max homes: 3
* Max rented days: 14
* Max Jobs: 2
* Max joined towns: 1
* Max playershops per player: 3
* Start amount: 0.0
* allow quickshop: false
* homes: true (enabled)
## Admin Commands
>### **`/ue-config maxHomes <number>`** 
> e.x. /ue-config maxHomes 5
> * number: >= 0
>### **`/ue-config maxRentedDays <number>`**
> e.x. /ue-config maxRentedDays 5
> * number: > 0
>### **`/ue-config maxJobs <number>`**
> e.x. /ue-config maxJobs 5
> * number: >= 0
>### **`/ue-config maxJoinedTowns <number>`**
> e.x. /ue-config maxJoinedTowns 5
> * number: >= 0
>### **`/ue-config homes <true/false>`**
> e.x. /ue-config homes true
> * number: >= 0 <p>
> Requires a restart.
>### **`/ue-config language <language> <country>`**
> e.x. /ue-config language en US <p>
> Requires a restart.
> * available languages: de DE, en US, cs CZ, fr FR, zh CN, ru RU, es ES, lt LT, it IT, pl PL
>### **`/ue-config maxPlayershops <number>`**
> e.x. /ue-config maxPlayershops 5
> * number: >= 0
>### **`/ue-config extendedInteraction <true/false>`** 
> e.x. /ue-config extendedInteraction true <p>
> Enable/Disable extended town interaction. Allows interaction with doors and gates for every player in every town.
>### **`/ue-config wildernessInteraction <true/false>`**
> e.x. /ue-config wildernessInteraction true <p>
> Enable/disable the interaction with the wilderness in a townworld.
>### **`/ue-config currency <singular> <plural>`**
> e.x. /ue-config currency Coin Coins
>### **`/ue-config allowQuickshop <true/false>`**
> e.x. /ue-config allowQuickshop true
> * true: /shop can be used without restrictions for any adminshop
> * false: /shop is restricted to players with a job with the same name as a shop
>### **`/ue-config startAmount <value>`**
> e.x. /ue-config startAmount 100
> * value: >= 0 <p>
> Set the amount a player gets with the first login.