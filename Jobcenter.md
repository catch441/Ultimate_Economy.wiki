![](https://drive.google.com/uc?export=view&id=1ooHz8Muz_Fw93_4ksz3gOOqyyrlosBxA)
## What is a jobcenter?
A jobcenter is represented by a villager. The villager always spawns if a new jobcenter is created. You can add jobs to the jobcenter. Players can then join a job via the jobcenter by clicking on the item in the inventory gui, which represents the job.  
More information to jobs can be found [here](https://github.com/catch441/Ultimate_Economy/wiki/Jobs).

## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
* [create](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-create-jobcentername-size)
* [delete](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-delete-jobcentername)
* [move](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-move-jobcentername)
* [addJob](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-addjob-jobcentername-jobname-material-slot)
* [removeJob](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-removeJob-jobcentername-jobname)

>### **`/jobcenter create <jobcentername> <size>`**
> #### infos:
>* Spawns a villager at the players position.
> #### example:
> /jobcenter create myCenter 9
> #### parameters:
>* jobcentername: string, a free jobcenter name
>* size: integer, multiple of 9, max is 54

>### **`/jobcenter delete <jobcentername>`**
> #### example:
> /jobcenter delete myCenter
> #### parameters:
>* jobcentername: string, the name of an existing jobcenter

>### **`/jobcenter move <jobcentername>`**
> #### example:
> /jobcenter move myCenter
> #### parameters:
>* jobcentername: string, the name of an existing jobcenter

>### **`/jobcenter addJob <jobcentername> <jobname> <material> <slot>`**
> #### example:
> /jobcenter addJob myvencter myJob stone 1
> #### parameters:
>* jobcentername: string, the name of an existing jobcenter
>* jobname: string, the name of an existing job
>* material: string, a valid material, use tabcomplete to see all valid values
>* slot: integer, valid values are 1-8 (inventory size 9), 1-17 (inventory size 18), ...

>### **`/jobcenter removeJob <jobcentername> <jobname>`**
> #### infos:
>* If no other jobcenter has this job, then all players who joined this job will be kicked from the job.
> #### example:
> /jobcenter removeJob <jobcentername> <jobname>
> #### parameters:
>* jobcentername: string, the name of an existing jobcenter
>* jobname: string, the name of an existing job