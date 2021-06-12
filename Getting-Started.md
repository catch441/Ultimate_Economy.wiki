![](https://drive.google.com/uc?export=view&id=13jHPZGr4QHwBnuEntJZBdXcrIWEVQqaL)

This guide is intended to help OPs and Admins determining the correct order of steps and options for their servers, and answer questions like "where do I start" and "which kind of shop should I use." For more details on each command group, see the related section(s) of the wiki.

* [Getting started with Jobs](https://github.com/catch441/Ultimate_Economy/wiki/Getting-Started#getting-started-with-jobs)
* [Getting started with Towns](https://github.com/catch441/Ultimate_Economy/wiki/Getting-Started#getting-started-with-towns)
* [Getting started with Shops](https://github.com/catch441/Ultimate_Economy/wiki/Getting-Started#getting-started-with-shops)

***

## Getting started with jobs:
Detailed informations about jobcenters can be found [here](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter) and about jobs [here](https://github.com/catch441/Ultimate_Economy/wiki/Job). You can use tabcomplete on every command.

1. Create a jobcenter using the [create](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-create-jobcentername-size) command. The jobcenter is represented by a villager. The size must be a multiple of 9 up to a maximum of 54, and represents the number of job slots in the jobcenter. <p>
**Command:** `/jobcenter create <jobcenter name> <size>`  <p>
**Example:** `/jobcenter create myJobcenter 9`  <p>

2. Create a job with the [job create](https://github.com/catch441/Ultimate_Economy/wiki/Job#jobcenter-job-create-jobname) command. There are no default jobs available. You have to create your own jobs. <p>
**Command:** `/jobcenter job create <jobname>`  <p>
**Example:** `/jobcenter job create miner`  <p>

3. Add all blocks, mobs and fishing loottypes to the job you want. Players will earn money by breaking blocks, killing mobs, breeding mobs and fishing. Players only earn money in survival mode and from generated blocks. There are no default jobs. You can find price examples [here](https://docs.google.com/spreadsheets/d/1q4eLde5mPDv5m598wXP0sQ2RuQ5k5HpIUlUN8M9dX5k). <p>
**Commands:**
* `/jobcenter job addItem <jobname> <material> <price>` (for breaking block jobs) <p>
* `/jobcenter job addMob <jobname> <entity> <killprice>` (for killing mobs jobs)<p>
* `/jobcenter job addBreedable <jobname> <entity> <breedprice>` (for breading mobs jobs) <p>
* `/jobcenter job addFisher <jobname> <fish/treasure/junk> <price>` (for fishing jobs) <p>
**Examples:** 
* `/jobcenter job addItem miner stone 1.5` <p>
* `/jobcenter job addMob hunter creeper 1.5`<p>
* `/jobcenter job addBreedable breeder cow 1.5`<p>
* `/jobcenter job addFisher fisher treasure 2.5` <p>

4. Add the job to a jobcenter using the [addJob](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter#jobcenter-addjob-jobcentername-jobname-material-slot) command. The material will set the display icon for the job, and the slot will correspond to which slot in the jobcenter it occupies. <p>
**Command:** `/jobcenter addJob <jobcentername> <jobname> <material> <slot>` <p>
**Example:** `/jobcenter addJob myJobcenter miner diamond_pickaxe 1` <p>

5. Click on the jobcenter villager and then left-click on the job you would like to join.

***

## Getting started with towns:
Detailed information about townworlds can be found [here](https://github.com/catch441/Ultimate_Economy/wiki/Townworld) and about towns [here](https://github.com/catch441/Ultimate_Economy/wiki/Town).
**WORK IN PROGRESS** <p>

1. Enable the townworld in one or more of your worlds using the [enable](https://github.com/catch441/Ultimate_Economy/wiki/Townworld#townworld-enable-worldname) command. You can use tabcomplete to see all available worlds. <p>
**Command:** `/townworld enable <worldname>` <p>
**Example:** `/townworld enable world` <p>

2. Set the town [foundation](https://github.com/catch441/Ultimate_Economy/wiki/Townworld#townworld-setfoundationprice-worldname-price) and [exand](https://github.com/catch441/Ultimate_Economy/wiki/Townworld#townworld-setexpandprice-worldname-price) prices. You can define how much it cost to create a new town an expand a town. <p>
**Commands:** 
* `/townworld setFoundationPrice <worldname> <price>`
* `/townworld setExpandPrice <worldname> <price>` <p>
**Examples:**
* `/townworld setFoundationPrice world 100`
* `/townworld setExpandPrice world 50`

3. Make sure you are in a townworld in the wilderness. Create a town using the [create](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-create-townname) command. The player who creates the town is the mayor of the town. The town has at beginning the size of one plot (plot = chunk). The own can be expanded using the [expand](https://github.com/catch441/Ultimate_Economy/wiki/Town#town-expand-townname) command. The mayor can define deputies with less permissions. At the player location a town manager villager will spawn. Any player can join or leave the town via the town manager. For more details look into the [towns](https://github.com/catch441/Ultimate_Economy/wiki/Town) section of this wiki.
**Commands:** 
* `/town create <town name>` <p>
* `/town expand <town name>` <p>
**Examples:**
* `/town create myTown`
* `/town expand myTown`

***

## Getting started with shops:
Shops can be used to buy and sell items. More details aboud shops can be found [here](https://github.com/catch441/Ultimate_Economy/wiki/Shops). There are three different shop types available. All shop villagers are invulnerable and can only be killed in creative mode. You can use tabcomplete on all commands.

1. **Choose the shop type you want to create**
   * [Adminshops](https://github.com/catch441/Ultimate_Economy/wiki/Adminshop) require no stock or money to operate.  They always have unlimited items in stock and are not connected to any bank account. They're owned by nobody and are just there to provide a neutral place to buy and / or sell items. Only admins and players with the correct permissions can use the [editShop GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) to setup items and prices. This is the only shop type that can sell spawners.
   * [Playershops](https://github.com/catch441/Ultimate_Economy/wiki/Playershop) are created and owned by players for the purposes of buying and selling thier items. They have to be filled with player items and are connected to the bank account of the shop owner. Players can use the [editShop GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) to setup items and prices. Note that the **buy price** is the price players will pay to buy the item. Money earned by the shop will go to the bank account of the shop owner.
   * [Rentshops](https://github.com/catch441/Ultimate_Economy/wiki/Rentshop) are rented by players for a fee per real life day. The time is measured by ingame time so if the server is offline the timer stops. Players can use the [editShop GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) to setup items and prices.

2. **Only Rentshop:** Rent the shop by clicking on the shop villager, selecting the time period and click on rent.

3. Add items to the shop. Use the [ShopEditor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) to add, edit and remove items from the job. You can open the gui with the edit shop command.
**Commands:**
* `/adminshop editShop <shopname>` <p>
* `/playershop editShop <shopname>` <p>
* `/rentshop editShop <shopname>` <p>
**Examples:**
* `/adminshop editShop myshop` <p>
* `/playershop editShop myshop` (use only the name without your username like _myshop_ instead of _myshop_catch441_) <p>
* `/rentshop editShop Shop#R0` <p>

4. **Only rentshop and playershop:** Add items to the stock of your shop by selling them to the shop. You will not be charged for this action. You can take items out of stock with "buying" the item from your shop. You will not be charged for this too.