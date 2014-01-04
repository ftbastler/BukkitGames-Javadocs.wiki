# Intro
Just to get this straight: I don't recommend to change stuff in the `kit.yml`. You can run into errors pretty fast.
For creating new kits follow the tutorial below. For tweak kits you can still edit the `kit.yml` file, just be careful.

# Using the BukkitGames Helper
## Before doing anything
1 - **Run the BukkitGames plugin at least once** if you haven't done this already. (It needs to create the configuration files)

2 -  Now **temporarily disable** the BukkitGames plugin (by f.e. moving it somewhere else or renaming it) before using the helper plugin. After you are done creating kits, remove the helper plugin and enable the BukkitGames plugin again. 

You can now download the helper [here](https://www.dropbox.com/s/qwg6n48pntgtsm5/BukkitGamesHelper.jar), put in on your server and restart your server.

## Let's create a new kit
### Before we start
3 - Empty your inventory (f.e. using /clear)

### Setting up items
4 - You can now add items to your inventory the kit should contain.

5 - After you are done, select an item you want to use as icon for the kit.

6 - Put this item in the far upper right corner of your opened inventory **(see image)**.

![Image](https://dl-web.dropbox.com/get/BukkitGames/inv_show.png?w=AACjc7AdU4pbm3Ff9Hox32IlkIcyXadFeadRZQSJig4IqA)


### Creating the kit
Ok, so you are happy with your kit? Then let's add it to the BukkitGames!

7 - Switch to survival mode (if you aren't already)

8 - Execute the command `/bghelper kit <kitname> <cost> <abilityIDs>`

9 - Want to create another kit? Start again from step 3.

### **Some examples for commands**

`/bghelper kit Archer 5 7,8,9` 

This would create a new kit called **Archer** with the **items of your inventory**, a **cost of 5 credits** and the **abilities 7, 8 and 9**.

***

`/bghelper kit King -1 0` 

This would create a new kit called **King** with the **items of your inventory**, a **cost of -1 credits** (which means you can only access this kit using permissions) and **no abilities**.

***

`/bghelper kit Barbarian 0 8` 

This would create a new kit called **Barbarian** with the **items of your inventory**, a **cost of 0 credits** (which means this kit is free to use) and the **ability 8**.