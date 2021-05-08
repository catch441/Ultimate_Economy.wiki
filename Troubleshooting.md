![](https://drive.google.com/uc?export=view&id=1C_niq4k8pcrf5hxt54fzF_bHGB-VhDdV)

## Create and restore a backup
**Work in Progress**

***
## Common problems
* [Disappearing / not appearing villagers](https://github.com/catch441/Ultimate_Economy/wiki/Troubleshooting#disappearing--not-appearing-villagers)
* [Multiple plugins using the same commands](https://github.com/catch441/Ultimate_Economy/wiki/Troubleshooting#multiple-plugins-using-the-same-commands)

### Disappearing / not appearing villagers
This could be a few things...

1. Mob respawn is off. The villagers follow the same respawn rules as mobs.

2. You killed them in creative or through some sorcery you shouldn't have. Restart your server fully with mob respawn on and they'll come back.

3. You've been editing your YML files, and you've got a typo, formatting error or inconsistent data. Search in the server log for warnings or errors. Compare the YML file with similar files (like with a other shop) and use a [yaml validator](http://www.yamllint.com/) to check for a correct YML formatting. If nothing works, return to a backup (I'm sure you made one ;D)

4) You've used the /reload command and it has caused issues. A full server restart will fix this.

### Multiple plugins using the same commands
Sometimes multiple plugins use the same command. Here is a list of known plugin command conflicts
* **Towny:** Both plug-ins use "/town" for commands which makes it impossible to use town commands for both.
* **EssentialsX:** Both plug-ins use "/home" commands. EssentialsX can be used for /home commands without conflict if homes are disabled in UE's [config](https://github.com/catch441/Ultimate_Economy/wiki/Config#ue-config-homes-value).
