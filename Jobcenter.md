![](https://drive.google.com/uc?export=view&id=1ooHz8Muz_Fw93_4ksz3gOOqyyrlosBxA)
### Player Commands
* **`/jobList`** Lists all available jobs.
* **`/jobInfo <jobname>`** Lists all blocks/plants/mobs with the incomings.
* **`/myJobs`** Lists all jobs you joined.

***

### Jobcenter
* **`/jobcenter create <name> <size (9,18,27...)>`** Creates a new jobcenter. The size have to be a multible of 9.
* **`/jobcenter delete <name>`** Deletes a jobcenter.
* **`/jobcenter move <name>`** Moves a jobcenter to the player position.
* **`/jobcenter addJob <jobcentername> <jobname> <material> <slot>`**
Adds your created job to a JobCenterVillager. The material is for the icon in the slot. This allows you to add the same job to several jobcenters.
* **`/jobcenter removeJob <jobcentername> <jobname>`** Removes a job from the jobcenter. If no other jobcenter has this job, then all players who joined this job will be kicked out.
### Jobs
* **`/jobcenter job createJob <jobname>`** Creates a new job.
* **`/jobcenter job delJob <jobname>`** Deletes a job and kicks all player out of the job, who joined this job.
* **`/jobcenter job addItem <jobname> <material> <price>`**
Adds a block(or a plant like potatoes, don't confuse with the item potato) to a job. When you break this block, you earn money (price parameter).

Working plants:
> potatoes <p>
> carrots <p>
> wheat <p>
> nether_wart_block <p>
> beetroots <p>
> cocoa <p>
> (for sugar cane use sugar_cane)

* **`/jobcenter job removeItem <jobname> <material>`** Removes a block or a plant from a job.
* **`/jobcenter job addMob <jobname> <entity> <killprice>`** You earn money by killing these mobs.
* **`/jobcenter job removeMob <jobname> <entity>`** Removes a mob from a job.
* **`/jobcenter job addFisher <jobname> <fish/treasure/junk> <price>`** Adds fishing to a job.
* **`/jobcenter job delFisher <jobname> <fish/treasure/junk>`** Removes fishing from a job.
