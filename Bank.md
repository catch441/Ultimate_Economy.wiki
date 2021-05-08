![](https://drive.google.com/uc?export=view&id=19CA37VFAtw1o3LQ1CAEzewMmpfzoCpwi)
## Something about money and so
Every player and town has a bank account. You can change the name of the currency with the config [currency](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-currency-singular-plural). You can display your bank balance on a scoreboard with the [bank](https://github.com/catch441/Ultimate_Economy/wiki/Bank/#bank-value) command. This scoreboard overrides all other scoreboards.

## Player Commands
**By default player commands can be performed by every player.**
* [money](https://github.com/catch441/Ultimate_Economy/wiki/Bank#money)
* [bank](https://github.com/catch441/Ultimate_Economy/wiki/Bank/#bank-value)
* [pay](https://github.com/catch441/Ultimate_Economy/wiki/Bank/_edit#pay-playername-amount)

>### **`/money`**
> #### infos:
>* Shows the money of the player executing the command.
> #### example:
> /money

>### **`/bank <value>`**
> #### infos:
>* Shows/hides a scoreboard with your money. The scoreboard will override other scoreboards.
> #### example:
> /bank on
> #### parameters:
> value: on/off

>### **`/pay <player> <amount>`**
> #### example:
> /pay catch441 10
> #### parameters:
>* player: string, the name of a player
> amount: double, the amount you pay from your bank account to the bank account of the other player, > 0

***
## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
* [money (other player)](https://github.com/catch441/Ultimate_Economy/wiki/Bank#money-player)
* [giveMoney](https://github.com/catch441/Ultimate_Economy/wiki/Bank#givemoney-player-amount)
* [removeMoney](https://github.com/catch441/Ultimate_Economy/wiki/Bank#removemoney-player-amount)

>### **`/money <player>`**
> #### infos:
>* Shows the money of any player.
> #### example:
> /money catch44
> #### parameters:

>### **`/givemoney <player> <amount>`**
> #### infos:
>* Adding money to a player without taking it from other players.
>* Can be performed by the console too.
> #### example:
> /givemoney catch441 10
> #### parameters:
>* player: string, the name of a player
> amount: double, the amount that will be added to the players bank account, > 0

>### **`/removemoney <player> <amount>`**
> #### infos:
>* Removes money from a player without giving it to other players.
>* Can be performed by the console too.
> #### example:
> /removemoney catch441 10
> #### parameters:
>* player: string, the name of a player
> amount: double, the amount you take from the bank account a player, > 0