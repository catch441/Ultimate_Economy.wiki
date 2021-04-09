# Working With the YML Files (ADVANCED)

Ultimate Economy stores settings and information for each component of a TownWorld.  The information below is provided for fine-tuning, advanced implementations, and advanced users only.  This shouldn't be used as a general means of controlling the plug-in, but as a way to solve issues and make manual changes when required.

## Files Stored by Ultimate Economy

UE essentially stores one file for each component managed by the plug-in.  This includes the Town World, Admin Shops, Rent Shops, Player Shops, Job Centers, Jobs, and Bank Accounts.  Each of these files are text-based .yml files with specific formatting and information.  It is important to preserve formatting and only change what is required.  It is very easy to cause errors that have consequences such as the shop NPCs disappearing due to an invalid item.  Again, changes should not be made lightly.

## Config.yml
See the config setup section of the wiki for details on this file.  In a nutshell: This file is the central configuration for the plug-in, and contains both settings and information on the Town World.  For example, this file dictates which Shops the plug-in needs to look for at launch, and as such contain one or more lists of Shops within the file.  It also tracks the settings for things like TownWorld: enabled / disabled.  While these can be set manually, it is advised to use the /townworld enable command for safety.  

One setting that you may want to set manually is the maximum rental time for rentshops.  This is given in days, but currently follows real time.  This means that rental time passes while the server is offline, and as such, a higher maximum rental time is recommended.  Values as high as 999 days will not cause issues, and higher values _MAY_ work as well.

## Shop .yml Files
Each RentShop will have a .yml file named after the original name the shop had when it was created.  This is usually "R" followed by the Shop number.  This file contains information like the coordinates and rental fee for the shop, and its rentable statuses.  It also contains the list of ShopItems contained within the shop.  The section below will take you through a couple of examples and cases where you may need to edit this manually.

_Backing up_ the text in each shop's .yml file has some distinct advantages.  This will allow you to get around having to re-setup each item and its related prices upon re-renting the shops, and can allow you to restore a working shop script in the event that you break something.  See "Slack's Method" in the sections below.

### "My Shops Disappeared Completely" (All Shop Types)
Any error in the .yml file will cause this.  When the plug-in finds a problem, it often skips the rest of the shop setup.  Bad item names are the most common culprit.
1. If you've manually setup items in the .yml file, double check all of your item names, slot numbers, and formatting.  Any error can easily cause this.  Worst case scenario, you may have to delete the shop with the problem and re-create it.  If you've backed up the shop prior to editing, see "Slack's Method" in the next section.
2. If you've migrated from one server to another, your Rent Until time could likely be out of range of the maximum rental time in relation to the current real time.  Fixing this may involve changing the maximum rental time as well.  _Note: UE Time is based on real world time, given in ms._

### "I Don't Want to Setup Items and Prices Every Time" or "I Want Pre-Set Prices for Shops" (Rent Shops / Player Shops, Backup for Admin Shops) 
### (Slack's Method)
The best way around the repeated setup, and also the best way to achieve _preset prices_ is to follow the steps below. 
1. Setup your shops normally with the GUI. (Just once).
2. Copy the entire text from the shop's .yml file into a text file of some sort.  Notepad, Wordpad, Word, other; doesn't matter.  Save this information.
3. When your RentShop expires, re-rent it for the desired time through the normal in-game method.  This gets around having to manually adjust the Rent Until time.  UE does it for you this way, and players still have to rent the shop with currency.
4. Paste in the ShopItems: section containing the item list (from your text document in step 3).  This will contain the same item list and prices as the original setup. Do this for each shop. If you've manually edited any text in the ShopItems: section, it is advised that you do step 5 after each shop to make finding errors much easier (searching one file instead of many for errors).  Errors will generally make the shop NPCs disappear.
5. Execute the /reload command on your server.  If problems occur while reloading, do a full restart and they should resolve.  About 50% of the time UE or another plugin doesn't like the /reload command, especially if it has been executed recently.  A full restart keeps the plug-ins happier.
6. Your shops should be back to functioning, rented, and full of items once more.  Increasing the maximum rental time in config.yml may help if you want pre-set pricing, as it means having to repeat these steps less frequently.