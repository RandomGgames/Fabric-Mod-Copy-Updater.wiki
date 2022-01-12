## Default Config
This python script will auto-generate a 'mod updater.ini' file which by default contains:

```ini
[1.18.1]
directories = []
disable_instead_of_delete = False
```

```[1.18.1]``` - This is the name of a section. It is mainly used to separate minecraft instance versions, though multiple can be made (just not with the exact same name) however you'd like to separate different types at your convenience.

```directories``` - A list of directories (given as strings) which point to the folder where mods are contained. (Relative folder paths compared to the script can be used, but I suggest exact paths. Also make sure not to use \ between directories, use / instead. See below for an example.)

```disable_instead_of_delete``` - Boolean option. When set to False, old mod versions will be moved to the recycling bin/trash. When set to True, a folder named 'DISABLED' will be generated as needed for each directory set above, and instead of old mods being deleted, they are moved into the generated folder. 


## Example Config:
```ini
[1.18.1]
directories = ["C:/Users/RandomGgames/AppData/Roaming/.minecraft/1.18/mods", "C:/Users/RandomGgames/AppData/Roaming/.minecraft/1.18 Modded/mods", "C:/Users/RandomGgames/Documents/Minecraft Servers/fabric/1.18/New Survival/mods", "C:/Users/RandomGgames/Documents/Minecraft Servers/fabric/1.18/Creative World/mods"]
disable_instead_of_delete = True

[1.17]
directories = ["C:/Users/RandomGgames/AppData/Roaming/.minecraft/1.17/mods", "C:/Users/RandomGgames/AppData/Roaming/.minecraft/1.17 mod testing/mods", "C:/Users/RandomGgames/Documents/Minecraft Servers/fabric/1.17/Creative with friends/mods", "C:/Users/RandomGgames/Documents/Minecraft Servers/fabric/1.17/Friends Survival/mods"]
disable_instead_of_delete = True
```
Note: Anywhere I use ... above for directories, I am just not sharing my folder structure info/my pc info, but it is necessary when you do it.