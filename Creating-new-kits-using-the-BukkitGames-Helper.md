# The BukkitGames Helper
## Before doing anything
1 - **Run the BukkitGames plugin at least once** if you haven't done this already. (It needs to create the configuration files)

2 -  Now **temporarily disable** the BukkitGames plugin (by f.e. moving it somewhere else or renaming it) before using the helper plugin. After you are done creating kits, remove the helper plugin and enable the BukkitGames plugin again. 

## Let's create a new kit
### Before we start
3 - Empty your inventory (f.e. using /clear)

### Setting up items
5 - You can now add items to your inventory the kit should contain.

6 - After you are done, select an item you want to use as icon for the kit.

7 - Put this item in the far upper right corner of your opened inventory **(see image)**.

![Image](https://dl-web.dropbox.com/get/BukkitGames/inv_show.png?w=AACjc7AdU4pbm3Ff9Hox32IlkIcyXadFeadRZQSJig4IqA)


### Creating the kit
Ok, so you are happy with your kit? Then let's add it to the BukkitGames!

4 - Switch to survival mode (if you aren't already)

8 - Execute the command `/bghelper kit <kitname> <cost> <abilityIDs>`

F.e. `/bghelper kit Archer 5 7,8,9 The Archer is a good kit for player who don't fight with a sword.` would create a new kit called **Archer** with the **items of your inventory**, a **cost of 5$** and the **abilities 7, 8 and 9**. If you don't want the kit to have any abilities, just put a 0.