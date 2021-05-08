![](https://drive.google.com/uc?export=view&id=1wGv-nine8nuuCA-FZIXQwVksOyTON5pr)
### What is a job?
A job is a way to earn money. A job can be added to a [jobcenter](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter). Players can join the job via the jobcenter. You can add a job to multiple jobcenters. By default a player can join 2 jobs. This can be changed with the config [maxJobs](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-maxJobs-number).  
There are no default jobs. You have to create your own jobs. I created some job price examples I use on my server [here](https://docs.google.com/spreadsheets/d/1q4eLde5mPDv5m598wXP0sQ2RuQ5k5HpIUlUN8M9dX5k). Feel free to use them. Currently there are four ways to earn money:

> ### breaking blocks
> Players can only earn money in survival mode and from generated blocks. Make sure you use the correct material if you want to add crops (potatoes, carrots, wheat, nether_wart_block, beetroots, cocoa, sugar_cane)
>* [addItem](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-additem-jobname-material-price)
>* [removeItem](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removeitem-jobname-material)

> ### killing mobs
> Players can only earn money in survival mode.
>* [addMob](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-addmob-jobname-entitytype-killprice)
>* [removeItem](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removemob-jobname-entity)

> ### breeding mobs
> Players can only earn money in survival mode.
>* [addBreedable](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-addbreedable-jobname-breedable-mob)
>* [removeBreedable](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removebreedable-jobname-breedable-mob)

> ### fishing
> Players can only earn money in survival mode. You can earn money for fishing a specific loot type. You can find detailed information about the loot types [here](https://minecraft.fandom.com/wiki/Fishing)  
> **Fish:** all sorts of fish  
> **Junk:** all sorts of junk  
> **Treasure:** all sorts of treasure
>* [addFisher](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-addfisher-jobname-loottype-price)
>* [removeFisher](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removefisher-jobname-fishtreasurejunk)

## Player Commands
**By default player commands can be performed by every player.**
* [jobList](https://github.com/catch441/Ultimate_Economy/wiki/Job#joblist)
* [jobInfo](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobInfo-jobname)
* [myJobs](https://github.com/catch441/Ultimate_Economy/wiki/Job#myJobs)

>### **`/jobList`**
> #### infos:
>* Lists all available jobs on the server.
> #### example:
> /jobList

>### **`/jobInfo <jobname>`**
> #### infos:
>* Lists all blocks/plants/mobs with the incomings of the job
> #### infos:
> /jobInfo miner
> #### parameters:
>* jobname: string, the name of an existing job

>### **`/myJobs`**
> #### infos:
>* Lists all jobs you joined.
> #### example:
> /myJobs

***

## Admin Commands
**By default admin commands can only be performed by a player with op permissions.**
>* [create](https://github.com/catch441/Ultimate_Economy/wiki/Job/_edit#jobcenter-job-create-jobname)
>* [delete](https://github.com/catch441/Ultimate_Economy/wiki/Job/_edit#jobcenter-job-delete-jobname)
>* [addItem](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-additem-jobname-material-price)
>* [removeItem](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removeitem-jobname-material)
>* [addMob](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-addmob-jobname-entitytype-killprice)
>* [removeItem](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removemob-jobname-entity)
>* [addBreedable](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-addbreedable-jobname-breedable-mob)
>* [removeBreedable](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removebreedable-jobname-breedable-mob)
>* [addFisher](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-addfisher-jobname-loottype-price)
>* [removeFisher](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-removefisher-jobname-fishtreasurejunk)

>### **`/jobcenter job create <jobname>`**
> #### example:
> /jobcenter job create myjob
> #### parameters:
>* jobname: string, a free job name

>### **`/jobcenter job delete <jobname>`**
> #### infos:
>* Kicks all player out of the job, who joined this job.
>* Removes this job from every jobcenter.
>* You cannot restore the job if deleted. Please make backups.
> #### example:
> /jobcenter job delete myjob
> #### parameters:
>* jobname: string, the name of an existing job

>### **`/jobcenter job addItem <jobname> <material> <price>`**
> #### infos:
>* For crops use: potatoes, carrots, wheat, nether_wart_block, beetroots, cocoa, sugar_cane
> #### example:
> /jobcenter job addItem myjob stone 1.5
> #### parameters:
>* jobname: string, the name of an existing job
>* material: string, a valid material, use tabcomplete to get all valid values
>* price: double, the amount of money a player gets for breaking the block

>### **`/jobcenter job removeItem <jobname> <material>`**
> #### example:
> /jobcenter job removeItem myjob stone
> #### parameters:
>* jobname: string, the name of an existing job
>* material: string, a valid material which was added to the job, use tabcomplete to see all valid values

>### **`/jobcenter job addMob <jobname> <entityType> <killprice>`**
> #### example:
> /jobcenter job addMob myjob cow 1.5
> #### parameters:
>* jobname: string, the name of an existing job
>* entityType: string, a valid entity type, use tabcomplete to see all valid values
>* price: double, the amount of money a player gets for killing the mob

>### **`/jobcenter job removeMob <jobname> <entity>`**
> #### example:
> /jobcenter job removeMob myjob cow
> #### parameters:
>* jobname: string, the name of an existing job
>* entityType: string, a valid entity type which was added to the job, use tabcomplete to see all valid values

>### **`/jobcenter job addFisher <jobname> <lootType> <price>`**
> #### example:
> /jobcenter job addFisher myjob junk 1.5
> #### parameters:
>* jobname: string, the name of an existing job
>* lootType: fish/treasure/junk
>* price: double, the amount of money a player gets for fishing a item of the fishing loottype

>### **`/jobcenter job removeFisher <jobname> <lootType>`**
> #### example:
> /jobcenter job removeFisher myjob junk
> #### parameters:
>* jobname: string, the name of an existing job
>* lootType: fish/treasure/junk, a valid loottype added to the job

>### **`/jobcenter job addBreedable <jobname> <breedable mob>`**
> #### example:
> /jobcenter job addBreedable myjob cow
> #### parameters:
>* jobname: string, the name of an existing job
>* breedable mob: string, a valid breedable mob, use tabcomplete to see al valid values

>### **`/jobcenter job removeBreedable <jobname> <breedable mob>`**
> #### example:
> /jobcenter job removeBreedable myjob cow
> #### parameters:
>* jobname: string, the name of an existing job
>* breedable mob: string, a valid breedable mob which was added to the job, use tabcomplete to see al valid values