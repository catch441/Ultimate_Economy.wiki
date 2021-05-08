![](https://drive.google.com/uc?export=view&id=1mCWossR8fFbEt_90dxbV5YTMh_dq7_V2)
## What are homes?
You can set a home point to teleport you from anywhere back to the home location. By default you are allowed to create 3 homes. You can change the max homes with the config [maxHomes](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-maxhomes-number). <p>
If you want to use the home system from a other plugin like Essentials, then you can disable the Ultimate_Economy homes with the config [homes](https://github.com/catch441/Ultimate_Economy/wiki/Config/_edit#ue-config-homes-value). This will remove all home commands and avoids command conflicts.

## Player Commands
**By default player commands can be performed by every player.**
* [sethome](https://github.com/catch441/Ultimate_Economy/wiki/Homes/_edit#sethome-homename)
* [delhome](https://github.com/catch441/Ultimate_Economy/wiki/Homes/_edit#delhome-homename)
* [home (tp)](https://github.com/catch441/Ultimate_Economy/wiki/Homes/_edit#home-homename)
* [home (list)](https://github.com/catch441/Ultimate_Economy/wiki/Homes/_edit#home)

>### **`/sethome <homename>`** 
> #### example:
> /sethome myhome
>* homename: string, a free home name
> (default) maxHomes config: By default a player can set up to 3 homepoints.

>### **`/delhome <homename>`**
> #### example:
> /delhome myhome
>* homename: string, the name of an existing home point, use tabcomplete to see all valid values

>### **`/home <homename>`**
> #### infos:
>* Teleports you to the home point.
> #### example:
> /home myhome
> #### parameters:
>* homename: string, the name of an existing home point, use tabcomplete to see all valid values

>### **`/home`**
> #### infos:
>*  Returns a list of all your homes.
> #### example:
> /home