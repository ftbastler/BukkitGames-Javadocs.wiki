# Intro
So you are just a normal server owner? You have no idea of Java (or just hate it) but you still want to create new abilities for the BukkitGames? Well then here is the solution: [Skript](http://dev.bukkit.org/bukkit-plugins/skript/) Skript by Njolbrim is a plugin that allows you to customize Minecraft's mechanics with simple scripts written in plain English sentences. That's it.

# Let's start
Ok, so if you aren't familiar with Skript I think you should first get an idea of how Skript works. This [tutorial](http://njol.ch/projects/skript/tutorial/) should help you with that. (If you want to know even more check [this](http://dev.bukkit.org/bukkit-plugins/skript/pages/general-tutorial/) out, too.)

# Write your first ability
## Let's think of an ability
So you now know how Skript works and what it can do. Well then let's start creating our first ability.
Let's say we want to create an ability called **LuckyFarmer**. What it should do is, whenever a player with this ability destroys a leave, there should be a chance to drop a golden apple.

## Register your new ability
Let's register the ability right when our skript is being loaded. We will give it the id 9.
`on load:
	register new ability 9 name LuckyFarmer description "Leaves have a chance to drop a golden apple."`

## Let's create an event
We need an event when a player breaks a leave. (You can find all events and more documentation [here](http://njol.ch/projects/skript/doc/).)
`[%player%] (can use|might use) ability [%integer%]`