# Getting Started with Ultimate Economy (Basic):

This guide is intended to help OPs and Admins determining the correct order of steps and options for their servers, and answer questions like "where do I start" and "which kind of shop should I use."  For more details on each command group, see the related section(s) of the Wiki.  
Note: When entering commands from this page, do not type the () around the variable placeholders.  IE: /town create (townname) would be entered as /town create mytown.

1. Enable the townworld for the desired world or worlds.  This should be done before creating a town, etc.

   /townworld enable (true / false)


2. Create and name a town. More towns can be added at any time, and you can expand towns to adjacent areas using the expand command below.  See the Towns section of the Wiki for more commands and details.

   /town create (townname)

   /town expand (townname)


3. Add your Job Center (if desired) using the command below.  This needs to exist before you can add jobs to it.  (Size) must be a multiple of 9 up to a maximum of 54, and represents the number of job slots in the Job Center. 
See the [JobCenter](https://github.com/catch441/Ultimate_Economy/wiki/Jobcenter) section of the Wiki for more commands and details.

   /jobcenter create (name) (size)


4. Create your jobs if you're using the Job Center commands below. Each job can have a number of items attached as payout items.  When players with that job harvest / mine / hunt these items, they will receive the price listed for the item.  To set these up, use the "add" commands below.   See the [Job](https://github.com/catch441/Ultimate_Economy/wiki/Job) section of the Wiki for more details.

   /jobcenter job create (jobname)                           (For making the Job exist)

   /jobcenter job addItem (jobname) (material) (price)       (For items and materials)

   /jobcenter job addMob (jobname) (entity) (killprice)      (For mobs and living entities)

   /jobcenter job addFisher (jobname) (fish/treasure/junk) (price)      (For things caught with a fishing rod)


5. Add the job to a Job Center.  The (material) will set the display icon for the job, and the (slot) will correspond to which slot in the Job Center it occupies.  Once setup, players can join the job by right-clicking on the Job Center NPC and clicking on the desired job.

   /jobcenter addJob (jobcentername) (jobname) (material) (slot)


6. At this point you should have a functioning Town World, one or more Towns, and a Job Center in at least one of Town (complete with Jobs).  You can start outfitting the Town(s) with Shops.  There are 3 types of Shops: AdminShop, RentShop, and PlayerShop.

- AdminShops require no stock or money to operate.  They always have the listed items in stock, and never need money.  They're owned by nobody, and are just there to provide a neutral place to buy and / or sell goods.  Only Admins and players with the correct AdminShop privileges can use the [editShop GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) to setup items and prices.

- RentShops are rented by players for a fee per real life day.  Players can use the [editShop GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) to setup items and prices.  Note that the "buy price" is the price _Players_ will pay to buy the item.  Money earned by the shop will go to the owner of the shop.  

- PlayerShops are created and owned by players for the purposes of buying and selling goods.  They charge no rent, and do not expire.

See the [ShopEditor GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) seciton of the Wiki for details on working with the GUI.

Commands are similar for each type of shop.  The commands below work for all shop types using the correct prefix (/adminshop, /rentshop, /playershop).

   - /(shoptype) create (size) (rental fee)          
      NOTE: Size must be a multiple of 9, and a maximum of 54.

   - /(shoptype) rename (shop name) (new shop name)

   - /(shoptype) editshop (shop name)               
      [editShop GUI](https://github.com/catch441/Ultimate_Economy/wiki/Shop-Editor-GUI) 

   - /(shoptype) move (shopname)

   - /(shoptype) changeProfession (profession)       
      NOTE: Sets the skin of the shop NPC.  Options are: nitwit, fletcher, mason, butcher, leatherworker, farmer, fisherman, librarian, cartographer, cleric.

   - /(shoptype) resize (shopname) (new size)

   - /(shoptype) delete (shopname)

Check the [Permissions](https://github.com/catch441/Ultimate_Economy/wiki/Permissions) section of the Wiki to ensure you have applied permissions as necessary.