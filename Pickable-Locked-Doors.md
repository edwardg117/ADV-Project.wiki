Related Files:

`1. Locked Doors.js`

Required Dependencies

None.

## About
Uses the CNPCs scripted door to create a lockable door that can be picked by a player.
Makes use of 2 scoreboard objectives that represent lockpick skill and luck. These must be made prior to using the door.

## Installation
### Step 1
Place a scripted door in the desired location
![Pretending this is the door to a house](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%201_1.png)
![Door Placed](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%201_2.png)

### Step 2
If the GUI doesn't automatically open, right click on the scripted door with the scripted door item in hand.
Make sure the language is ECMAScript, then change enable from No to Yes.
![Language:ECMAScript, Enabled: Yes](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%202_1.png)
### Step 3
In the top of the window, click the "+" button to add a new tab.
![Click the +](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_1.png)
To add the script to the tab, click "Load Scripts" on the right hand side.
![Load Scripts](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_2.png)
Select Locked Doors.js in the list and press the ">" button.
![locked doors.js](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_3.png)
Close the pop-up.
![Done](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_4.png)
Paste the following into the tab:
```js
var isLocked = 1 // Is the door locked (1 = true, 0 = false)
var pickable = 1 // Can the door be lockpicked (1 = true, 0 = false)
var jammed = 0 // Is the lock jammed (1 = true, 0 = false, -1 for un-jammable)
var diff = "Normal" // Dificulty (1 = VeryEasy, 3 = Easy, 5 = Normal, 7 = Hard, 10 = VeryHard)
var doorType = "wooden_door" // The type of door (wooden_door, iron_door, spruce_door, birch_door, jungle_door, acacia_door, dark_oak_door)

// Only edit the following if you want a key
// You should use scoreboard if you want to simulate a "keychain" that doesn't take up space in a players inventory.
var keyID = 0 // (0 for no key, 1 for item NBT tag and 2 for a scoreboard objective)
var keyName = "" // Item NBT tag or scoreboard objective, must be a string. ("isSpecificDoorKey" or "scoreboard_obj")

// Only edit this if you want custom lockpicks
var lockpickID = 1 // (1 for item with NBT and 2 for a scoreboard objective)
var lockpickName = "isLockpick" // Item NBT tag or scoreboard objective, must be a string. (same as keyName)

var scoreboardLockpick = "skillLockpick" // The name of the scoreboard objective that holds the player's lockpick skill
var scoreboardLuck = "skillLuck" // The name of the scoreboard objective that holds the player's luck skill/stat
```
![Load Scripts](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_5.png)
![Load Scripts](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_6.png)
Done!

When you close the gui with esc, the door will broadcast it's keytype to confirm it worked.
![Load Scripts](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Locked%20Doors/Step%203_8.png)
## Configuration
### isLocked
Should this door be locked when it is made?

Options:
```
Yes = 1
No = 0
```
### pickable
Can the player attempt to lockpick this door?

Options:
```
Yes = 1
No = 0
```

### jammed
Should this door be jammed when it is made?

Options:
```
Yes = 1
No = 0
```

### diff
The Difficulty level of this door. Must be a string.

Options:
```
VeryEasy
Easy
Normal
Hard
VeryHard
```

### doorType
The kind of door this door should look like. Does not support doors from mods, obeys resource pack. Must be a string.

Options:
```
wooden_door
iron_door
spruce_door
birch_door
jungle_door
acacia_door
dark_oak_door
```

### keyID
Only edit if you want this door to have a key to unlock it.

Options:
```
0 = No key
1 = Item with NBT
2 = Scoreboard objective
```

### keyName
This is the name for the key, both item or scoreboard objective. It will represent the Nbt key or the scoreboard objective name. Must be a string.

Options:
```
Any string is acceptable, so long as there are no spaces.
Example Item Nbt: isSpecificDoorKey
Example Scoreboard Objective: door_keyObjective
```

### scoreboardLockpick
The scoreboard objective name that holds the lockpick skill. Must be an existing scoreboard objective. Must be a string.

Options:
```
Any string is acceptable, so long as there are no spaces.
Examples:
skillLockpick
lockpickLevel
```

### scoreboardLuck
The scoreboard objective name that holds the luck skill. Must be an existing scoreboard objective. Must be a string.

Options:
```
Any string is acceptable, so long as there are no spaces.
Examples:
skillLuck
luckLevel
```