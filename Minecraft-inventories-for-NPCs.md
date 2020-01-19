Related Files:

1. [Inventory.js](https://github.com/edwardg117/ADV-Project/blob/master/EMCA_Scripts/Inventory.js)

Required Dependencies

None.

# About
This script adds the ability for an NPC to have an inventory like the player. It saves between open/close and reloading of the world.

Main features:
- Minecraft like inventories for NPCs
- Saves between open/close of world/minecraft
- Automatically makes the folders/files and names the container the same as the NPC's name and UUID

New in this version:
- Now uses NPC's name and UUID to store inventory on file
- All globals are static now (sort of, they just don't get changed)
- Inventory size can be set in the fill range now, 1-6 rather than only 3
- init and interact functions removed, replaced with:
    - initInventory(npc, invSize, invContents)
    - showInventory(event, player)
  So now it will play nice with other scripts
- Left clicking on an item that is identical with the one that is held will now stack them

Planned:
- Have the inventory follow the NPC across names
- Function to see if an item is in the NPC's inventory, rather than returning a list of items
- Function to remove and item from an NPC
- Properly implement a way to have a default or random inventory on init, it's bare bones atm
- More error checking if I can be bothered

# Installation
Load Inventory.js into a tab to get started ([How to do that](https://github.com/edwardg117/ADV-Project/wiki/How-to-use-scripting-GUI#adding-scripts-and-writing-code)).

Done!

# Usage
## Initialize Inventory
To initialize the NPC's inventory, call `initInventory(npc, invSize, invContents)`.
1. npc - the NPC that you want to open the inventory of.
2. invSize - (1-6) The number of rows the NPC's inventory should be. Defaults to 3.
3. invContents - Not finished yet but will accept a string of a saved inventory. Defaults to null (no items).

initInventory will be called if the NPC has not run it before `showInventory(event, player)` is called.

To show the NPC's inventory to the player, call `showInventory(event, player)`
1. event - The event where you called this, the API is needed and this is the only way I know how to find it.
2. player - The player to show the inventory to.

![Script tab](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Inventory/Usage%201.png)
![Opened inventory](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Inventory/Usage%202.png)