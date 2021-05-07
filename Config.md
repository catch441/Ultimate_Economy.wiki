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
* [maxHomes](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-maxhomes-number)
* [maxRentedDays](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-maxRentedDays-number)
* [maxJobs](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-maxJobs-number)
* [maxJoinedTowns](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-maxJoinedTowns-number)
* [homes](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-homes-value)
* [language](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-language-language-country)
* [maxPlayershops](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-maxPlayershops-number)
* [extendedInteraction](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-extendedInteraction-value)
* [wildernessInteraction](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-wildernessInteraction-value)
* [currency](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-currency-singular-plural)
* [allowQuickshop](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-allowQuickshop-value)
* [startAmount](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-startAmount-number)

>### **`/ue-config maxHomes <number>`**
> #### example:
> /ue-config maxHomes 5
> #### parameters:
> * number: integer, >= 0

>### **`/ue-config maxRentedDays <number>`**
> #### example:
> /ue-config maxRentedDays 5
> #### parameters:
> * number: integer, >= 0

>### **`/ue-config maxJobs <number>`**
> #### example:
> /ue-config maxJobs 5
> #### parameters:
> * number: integer, >= 0

>### **`/ue-config maxJoinedTowns <number>`**
> #### example:
> /ue-config maxJoinedTowns 5
> #### parameters:
> * number: integer, >= 0

>### **`/ue-config homes <value>`**
> #### infos:
>* Requires a restart. Don't use /restart.
> #### example:
> /ue-config homes true
> #### parameters:
> * value: boolean, true/false

>### **`/ue-config language <language> <country>`**
> #### infos:
>* Requires a restart. Don't use /restart.
> #### example:
> /ue-config language en US
> #### parameters:
>* language: string, de|en|cs|fr|zh|ru|es|lt|it|pl
>* country: string, DE|US|CZ|FR|CN|RU|ES|LT|IT|PL

>### **`/ue-config maxPlayershops <number>`**
> #### example:
> /ue-config maxPlayershops 5
> #### parameters:
> * number: integer, >= 0

>### **`/ue-config extendedInteraction <value>`**
> #### infos:
>* allows interaction with doors and gates for every player in every town
> #### example:
> /ue-config extendedInteraction true
> #### parameters:
> * value: boolean, true/false

>### **`/ue-config wildernessInteraction <true/false>`**
> #### infos:
>* allows the interaction with the wilderness of all townworlds
> #### example:
> /ue-config wildernessInteraction true
> #### parameters:
> * value: boolean, true/false

>### **`/ue-config currency <singular> <plural>`**
> #### example:
> /ue-config currency Coin Coins
> #### parameters:
>* singular: string, the singular name of the currency
>* plural: string, the plural name of the currency

>### **`/ue-config allowQuickshop <value>`**
> #### infos:
> * for more information see [Quickshop](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop#quickshop)
> #### example:
> /ue-config allowQuickshop true
> #### parameters:
> * value: boolean, true/false

>### **`/ue-config startAmount <number>`**
> #### infos:
>* Set the amount a player gets with the first login.
> #### example:
> /ue-config startAmount 100
> #### parameters:
> * number: double, >= 0