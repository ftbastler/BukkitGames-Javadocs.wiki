# Intro
As you know, BukkitGames shuts down your server. With the following scripts you can make your server perform a restart.

# Windows
The line `java -jar craftbukkit.jar` makes your server start, read about that [here](http://wiki.bukkit.org/Setting_up_a_server).

```
@echo off
:START
  @echo on
  java -jar craftbukkit.jar
  @echo off
  echo .
  echo RESTARTING SERVER
  echo .
GOTO START
```

# Mac
The line `java -jar craftbukkit.jar` makes your server start, read about that [here](http://wiki.bukkit.org/Setting_up_a_server).

```
#!/bin/bash
while true; do
  java -jar craftbukkit.jar
  sleep 2
done
```