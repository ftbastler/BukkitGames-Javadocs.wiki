# Custom worlds
## Intro
So you don't want these random generated worlds anymore? You want to use your custom ones? No problem!

## Adding your worlds
Ok, so what you need to do is create a folder called `worlds` in the folder `/plugins/BukkitGames/`. In there you can then put all your world files. Make sure they all have a different name.

## A note
In the config you can find the option `RANDOM_WORLD_PICKING`. Basically this makes it even more fun to play. When the server starts it decides if it uses a custom world or a random generated one. So you get some kinda variation. :)

**Also important:** To avoid having people complain about feast and cornucopia messing up their custom worlds I disabled them by default for any custom world. So if you want to make BukkitGames generate those you would need a custom world config as described below.

## Per-world-settings
You added your worlds but you also want to customize the world border radius and stuff like that for each world? Well, we got you covered!

Create a new file called `bg-settings.yml` in your world folder. In my case (my world name is `DeathMatchWorld`) this would be `/plugins/BukkitGames/worlds/DeathMatchWorld/`. In this configuration file **you can override all setting in your default `config.yml`**. Note that you don't have to have all configuration options in here, just use the ones you want to change for this world.

```yaml
# --- Example per-world configuration file ---
# Radius of the world border around spawn.
WORLD_BORDER_RADIUS: 350

# Set the radius for the circle around spawn the players will be spawned on.
PLAYER_SPAWN_RADIUS: 15

# If set to true, feast and cornucopia will be protected.
PROTECT_STRUCTURES: false

# Let's enable feast as well
GENERATE_FEAST: true
```

## Changing the world's spawn
So you might come across the issue that your world's spawn position is not where you want it to be. But you can change that!

1. Load up your world and write the coordinates down for where you want to have your spawn located.

2. Close Minecraft

3. Download [NBTExplorer](http://www.minecraftforum.net/topic/840677-nbtexplorer-nbt-editor-for-windows-and-mac/) and run it. Now navigate to `saves > your_world_name > level.dat > Data` (see picture) and there you will find `SpawnX, SpawnY and SpawnZ`. You can now edit those values and change them to the coordinates you have written down.

4. Now save it, close NBTExplorer and move your world to your server (as described above).


![NBTExplorer with world name 'a'](https://dl.dropboxusercontent.com/s/6acxdquat7li817/nbtexplorer.png)