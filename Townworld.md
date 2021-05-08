![](https://drive.google.com/uc?export=view&id=1OGA415FSmz3lLX86v9JGWJLRzS3Ttsux)
## What is a townworld?
Every minecraft world can be defined as a townworld. All chunks in a townworld are flagged as **wilderness**. No player can interact with the wilderness. You can change it with the config [wildernessInteraction](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-wildernessInteraction-value). Every townworld can have a different foundation price (the price you have to pay to create a new town) and a expand price (the price the town has to pay to expand by a plot). Every chunk is called a plot.
You can find all detailed information about towns [here](https://github.com/catch441/Ultimate_Economy/wiki/Town)

## Admin Commands:
**By default admin commands can only be performed by a player with op permissions.**
* [enable](https://github.com/catch441/Ultimate_Economy/wiki/Townworld#townworld-enable-worldname)
* [disable](https://github.com/catch441/Ultimate_Economy/wiki/Townworld#townworld-disable-worldname)
* [setFoundationPrice](https://github.com/catch441/Ultimate_Economy/wiki/Townworld/_edit#townworld-setfoundationprice-worldname-price)
* [setExpandPrice](https://github.com/catch441/Ultimate_Economy/wiki/Townworld/_edit#townworld-setexpandprice-worldname-price)

>### **`/townworld enable <worldname>`**
> #### example:
> /townworld enable world
> #### parameters:
>* worldname: string, the name of a existing minecraft world, use tabcomplete to see all valid values

>### **`/townworld disable <worldname>`**
> #### infos:
>* The entire townworld savefile will be deleted and cannot be restored. Make sure you make backups.
> #### example:
> /townworld disable world
> #### parameters:
>* worldname: string, the name of a active townworld, use tabcomplete to see all valid values

>### **`/townworld setFoundationPrice <worldname> <price>`**
> #### example:
> /townworld setFoundationPrice world 1000
> #### parameters:
>* worldname: string, the name of a active townworld, use tabcomplete to see all valid values
>* price: double, a player will be charged by this price if he creates a new town, >= 0

>### **`/townworld setExpandPrice <worldname> <price>`**
> #### example:
> /townworld setExpandPrice world 1000
> #### parameters:
>* worldname: string, the name of a active townworld, use tabcomplete to see all valid values
>* price: double, a town will be charged by this price if someone expands the town by a new plot
