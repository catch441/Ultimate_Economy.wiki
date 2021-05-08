![](https://drive.google.com/uc?export=view&id=1ooHz8Muz_Fw93_4ksz3gOOqyyrlosBxA)
## What is a jobcenter?

## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
* [create](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-create-jobcentername-size)
* [create](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-create-jobcentername-size)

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