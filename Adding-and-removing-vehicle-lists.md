# Adding and removing vehicle lists
### This works for both adding new tones, as well as replacing default tones

***
1. Open the top level folder (`resources/[local]/[inferno-collection]/inferno-vehicle-whitelist`)
2. Open the `client.lua` file
3. Find the config, then the list of vehicles, near the top
4. Copy and paste an existing list. For example:
```lua
-- Custom list of vehicle names to be whitelisted
Config.Whitelisted.custom = {
    "Insurgent",
    "Insurgent2",
    "Dump",
    "Blimp",
    "Blimp2"
}

Config.Whitelisted.custom = {
    "Insurgent",
    "Insurgent2",
    "Dump",
    "Blimp",
    "Blimp2"
}
```
5. Change the name after `Whitelisted.`, making sure it is lower case. For example:
```lua
Config.Whitelisted.mynewlist = {
    "MyCarsSpawnName"
}
```
6. Open the `server.lua` file, find the config, then the list of passwords, near the top
7. Copy and paste an existing password. For example:
```lua
-- Password for custom vehicles
Config.Passwords.custom = "c"

Config.Passwords.custom = "c"
```
8. Change the name after `Passwords.`, making sure it is lower case and matches what you put in the `client.lua` file. For example:
```lua
Config.Passwords.mynewlist = "mynewcustompassword"
```
9. Scroll down just below the `Nothing past this point needs to be edited` section, and Copy and paste an existing `Allowed.` list. For example:
```lua
Allowed.custom = {}
Allowed.custom = {}
```
10. Change the name after `Allowed.`, making sure it is lower case and matches what you put in the `client.lua` file, and above. For example:
```lua
Allowed.mynewlist = {}
```
11. Scroll down till you see this line:
```lua
if Class == "police" or Class == "fireems" or Class == "military" or Class == "custom" then
```
12. Add your new list one the end. For example:
```lua
if Class == "police" or Class == "fireems" or Class == "military" or Class == "custom" or Class == "mynewlist" then
```
12. Enjoy!
***

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Vehicle-Whitelist/wiki), [create a new issue](https://github.com/inferno-collection/Vehicle-Whitelist/issues/new), and/or [contact us on Discord](https://discord.gg/5GZ3Jzt).