# Custom worlds
## Intro
So you don't want these random generated worlds anymore? You want to use your custom ones? No problem!

## Adding your worlds
Ok, so what you need to do is create a folder called `worlds` in the folder `/plugins/BukkitGames/`. In there you can then put all your world files. Make sure they all have a different name.

## Per-world-settings
You added your worlds but you also want to customize the world border radius and stuff like that for each world? Well, we got you covered!
Create a new file called `bg-settings.yml` in your world folder. In my case (my world name is `DeathMatchWorld`) this would be `/plugins/BukkitGames/worlds/DeathMatchWorld/`. In this configuration file you can set the **following things**. Note that you don't have to have all configuration options in here, just use the ones you want to change for this world.

```yaml
# Radius of the world border around spawn.
WORLD_BORDER_RADIUS: 350

# Set the radius for the circle around spawn the players will be spawned on.
PLAYER_SPAWN_RADIUS: 10

# If set to true, feast and cornucopia will be protected.
PROTECT_STRUCTURES: true
```

Also remember, **every configuration option in here will override the default configuration options** in your `config.yml`.