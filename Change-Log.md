<p><b>Player Shop's V2 Release V1.2</b><br />
Saturday, May 28th, 2023</p>

<p>Small changes to datapack changes for upcoming 1.20 update in June 7th.</p>

##  Technical Changes
> Quality of life changes and updating code 1.20
<ul>
<li>Updated datapack version, <b>15</b></li>
<li><b>Player's Shop Name Hanging Sign</b> - Displays player's name on hanging sign.</li>
<li><b>Floor Entity Spam</b> - Removes any Entities from shop having issues with floor entities example, seeing "minecraft:paper" unpickable.</li>
<li><b>[Right Click] Sign Purchases</b> - Player, right clicks chests selects page [1-9] and right clicks sign once to do a 1x purchase or you can do via command: <b>/trigger ps_buy set [amount]</b></li>
<li>Updated block/item list to support 1.20 blocks and items.</li>
</ul>

***

<p><b>Player Shop's V2 Release V1.1</b><br />
Saturday, May 13th, 2023</p>

## Credit To Bug Testing Players
<p>I would like to also credit players that helped with bug reports!<br>
Thank you, "<b>fluffykitty99</b>", & "<b>oldmantimer</b>"!

<br>You've been added to datapacks description for bug testing. :)</p>

##  Technical Changes
> Small Tweaks and changes
<ul>
<li><b>Shop Distance</b> - Added more distance for shop owners if there's not another shop near by for survival mode.</li>
</ul>

##  Bug Fixes
> Current version V1.0 bug fixes patched in V1.1
<ul>
<li><b>Commands</b> - When "1" player was near shop only "1" player could trigger a command.</li>
<li><b>Commands menu</b> - Did some small changes in background making it better.</li>
<li><b>Teleportation Bug</b> - When a guest tries enter a closed shop they were teleported somewhere far into the world.</li>
<li><b>Paper/Spigot Servers</b> - When a player teleports away from shop it will place them back into survival mode.</li>
</ul>

***

<p><b>Player Shop's V2 Release V1.0</b><br />
May 8th, 2023</p>

* Finished Developing the revision player shop ready for player use!

***

<p><b>Player Shop's V2 Remastered Changelog v2.1</b><br />
May 6th, 2023</p>

* Todays change long provides new commands, more technical changes, and bug fixes!
##  Admin Commands,
> To enable "<b>administrator mode</b>" server operator must toggle following command: <b>/team join ps_admin [username]</b>
<p> Example, below is a list of <b>Admin Commands</b>:</p>
<ul>
<li><b>/trigger ps_unlimited</b> - Admin selects a "page" from players shop and makes <b>sell item unlimited</b>!</li>
<li><b>/trigger ps_limited</b> - Admin selects a "page" from players shop and makes <b>sell item limited back way was originally</b>!</li>
<li><b>/trigger ps_unlock</b> - Allows Admins to override other players shops closing them.</li>
<li><b>/trigger ps_lock</b> - Allows Admins to override other players shops opening them.</li>
<li><b>/trigger ps_remove</b> - Allows Admins to override other players shops and remove them.</li>
<li><b>ps_sell_remainer_1-9</b> - Just keeps track of the orginals items count when reverted back normal with command, "ps_limited".</li>
</ul>

##  Technical Changes
> Polishing stages, Final Features, & Bug Fixes:
<ul>
<li>Removed extra commands from previous versions and condensed them into 1 command line!</li>
<li>Added some new admin commands such as, <b>"ps_unlimited"</b>, <b>"ps_limited"</b>, <b>"ps_sell_remainer_1-9"</b></li>
<li>Shops can now sell items, with <b>"NBT"</b> data. For example, "<b>Renamed Items</b>", "<b>Shulker boxes full of items", "<b>Enchantment Books</b>", etc.</li>
<li><b>Nbt Items</b> such as "shulkers", "potions", "renamed items", and "Enchantments" display in chat.</li>
<li><b>Nbt Items</b> such as shulker boxes can display if they're filled or not.</li>
<li>Updated the <b>/trigger ps_help</b> Command. Admin commands will only display on page <b>3</b> If you're chest shop admin.</li>
</ul>

##  Bug Fixes
> Most requested bugs from previous versions & bug tracker by user submitted have been patched and fully removed!
<ul>
<li><b>NBT</b> Items / Duplication have been removed and patched.</li>
<li><b>Bedrock breaking</b> Since everything now a single chest! Breaking bedrock can no, longer happen!</li>
<li><b>Item Payments</b> Are now saved inside the chest and players can collect when do the following command: <b>/trigger ps_unlock</b></li>
<li><b>Trading</b> Can now be done more than once since it's chat related GUI!</li>
</ul>

***

<p><b>Player Shop's V2 Remastered Changelog v2.0</b><br />
April 16th - May 4th, 2023</p>

* Remastering entire Datapack into a better revision from commands, bug fixes, and customization feats.
##  Shortening Commands such as,
> Getting rid of same commands and shortening to one command example below,
<ul>
<li>/trigger ps_buy_0, /trigger ps_buy_1, /trigger ps_buy_2 </li>
<li>/trigger ps_icon</li>
<li>/trigger ps_job</li>
<li>/trigger ps_type </li>
</ul>

##  New Commands
> Since it's a revision why not add a bunch new fancy commands!
<ul>
<li>/trigger ps_buy set [amount]</li>
<li>/trigger ps_edit</li>
<li>/trigger ps_lock</li>
<li>/trigger ps_unlock</li>
</ul>

##  Technical Changes
> Features that were highly requested from past added to remastered version!
<ul>
<li><b>No, Longer require a villager</b> to interact with trading.</li>
<li><b>No, Longer require "2" Chests</b>! Payments are stored into chests NBT data.</li>
<li>Right clicking "Chest" will toggle shopping GUI in chat & player's can toggle different pages to shop in and type in buy command when ready to purchase.</li>
<li>When <b>Guest's</b> visit another players shop and [buy] items <b>payments stay stored in chest!</b></li>
<li>When purchasing everything is linked to player's UUID</li>
<li>Wrote a generator separate from datapack to update trading / counting system. To provide easy updating for future updates.</li>
</ul>

***

<p><b>Player Shop's V1</b><br />
December 8th, 2020</p>

* First time, releasing shops datapack as a "villager" and "chest" GUI method.
##  Creating a bunch commands such as,
> Past Version of datapack commands when first, created.
<li>/trigger ps_help</li>
<li>/trigger ps_create</li>
<li>/trigger ps_remove</li>
<li>/trigger ps_icon</li>
<li>/trigger ps_job set [job number]</li>
<li>/trigger ps_type set [number]</li>
<li>/trigger ps_buy_0 set [Amount]</li>
<li>/trigger ps_buy_1 set [Amount]</li>
<li>/trigger ps_buy_2 set [Amount]</li>