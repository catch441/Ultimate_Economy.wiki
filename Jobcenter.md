![](https://drive.google.com/uc?export=view&id=1ooHz8Muz_Fw93_4ksz3gOOqyyrlosBxA)
## Player Commands
>### **`/jobList`** 
> Lists all available jobs on the server.
>### **`/jobInfo <jobname>`** 
> e.x. /jobInfo miner <p>
> Lists all blocks/plants/mobs with the incomings.
>### **`/myJobs`**
> Lists all jobs you joined.
***
## Admin Commands
>### **`/jobcenter create <name> <size>`**
> e.x. /jobcenter create myCenter 9
>* size: multiple of 9, max is 54
>### **`/jobcenter delete <name>`**
> e.x. /jobcenter delete myCenter
>### * **`/jobcenter move <name>`**
> e.x. /jobcenter move myCenter
>### *`/jobcenter addJob <jobcentername> <jobname> <material> <slot>`**
> e.x. /jobcenter addJob myvencter myJob stone 1
> * jobname: The name of a job. You have to create a job first
> * material: A valid material. Use tabcomplete to get a list of valid values.
> * slot: > 0, < size-1 (e.x. size 9, slots: 1-8)
>### **`/jobcenter removeJob <jobcentername> <jobname>`** 
> e.x. /jobcenter removeJob <jobcentername> <jobname> <p>
> If no other jobcenter has this job, then all players who joined this job will be kicked out.