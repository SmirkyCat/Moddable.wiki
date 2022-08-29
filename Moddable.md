# Moddable
```lua
[Library] Moddable = {...}
```
| The core of Moddable is contained in this internal table. Moddable is a Library that enables the use of core ingame features in a less obfuscated way. Methods are clearly laid out in a fashion that is modular and moddable. |
| --- |
| **Internal**: Used internally, but will not break if used normally.<br>**Aliases**: [Library] Mod<br>**Inputs**: None<br>**Returns**: [Library] Moddable |
# Config

The core contents of Moddable's config are as follows:
* OldDraw = function | decides what is referred to when extending the draw functionality.
* OldUpdate = function | decides what is referred to when extending the update functionality.
* OldMPress, OldKPress, OldMRelease = function | decides what is referred to when extending the peripheral input functionality.
* OldWMove = function | decides what is referred to when extending the window moving functionality.
* ModdedTextures [INTERNAL] = table | a table containing the modded textures. this is automatically referred to with mods.
* ModdedCells [INTERNAL] = table | a table containing mod's cell IDs, for backwards programming.
* LoadQueue [INTERNAL] = table | a separate thread gets this table to decide what is loading still.
* Mods [INTERNAL] = string | a pointer to the mods' directory (where zip files are read from.)
* Active [INTERNAL] = boolean | [Not Yet Implemented]
* ModdableMenuId [INTERNAL] = string | how the menu is referred to in code. this is the string for the pointer to it.
<!--
# 
```lua
[Library] Moddable = {...}
```
| The core of Moddable is contained in this internal table. |
| --- |
| **Internal**: Used internally, but will not break if used normally.<br>**Aliases**: [Library] Mod<br>**Inputs**: None<br>**Returns**: [Library] Moddable| -->