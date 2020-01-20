Related Files:
```
1. example companion dialog.js
2. Companion.js
```
Required Dependencies:
1. Run Delay by Ronan https://pastebin.com/YVqHYiAi
2. NPCDialog.js

## About
Companion Hiring/Firing is done through dialog and requires a companion dialog. An example companion dialog is included in the dialogs folder.
![Picture of Dogmeat](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/About%201_1.png)
**!!Companion NPCs must have the role Follower!!**

It is used to make the NPC follow the player around once recruited. You may also want to set the NPC's job to Guard so it will attack hostile mobs that aren't set as enemies to their faction.
![Shows Role and Job set](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/About%201_2.png)
![Shows what to press to make it attack hostile mobs](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/About%201_3.png)
## Installation
### Step 1
Set up your NPC how you want them (appearance, sounds, faction, removed interact lines etc). Once happy, open the scripting GUI with the scripter tool. Ensure that the language is ECMAScript and Enabled is set to Yes. Once done, click the + button to add a new tab. Create a two tabs.
![Shows 2 open tabs, ECMAScript and Enabled being Yes](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Step%201_1.png)

### Step 2
In tab 1, use the Load Scripts button in the right menu to select scripts to load.
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Step%202_1.png)
Select npcdialog.js and press the > to load it. Do the same for your companion's dialog and rundelay.js (I am going to use the example companion script here)
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Step%202_2.png)
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Step%202_3.png)
Copy the following into the tab. If you have made your own dialog where IsCompanion and NotCompanion are not the entry points for dialog, replace them appropriately.
```js
function interact(event)
{
    // Initiate dialog with scripts
    if(event.npc.getRole().getInfinite())
    {
        if(event.npc.getStoreddata().get("isWaiting"))
        {
            startDialog(event.npc, event.player, "IsCompanion");
        }
        else
        {
            startDialog(event.npc, event.player, "IsCompanion");
        }
    }
    else
    {
        startDialog(event.npc, event.player, "NotCompanion");
    }
    event.setCanceled(true);
}
```
### Step 3
_The companion leveling up script hasn't been finished and only works for melee. There is also no configuration just yet._

In tab 2, load the following script `companion.js`

Once loaded, paste the following into the tab:
`//function init(event){event.npc.getStoreddata().put("init", 0)}`
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Step%203_1.png)
Because the script hasn't been finished, this is just a "reset". To reset:
1. Remove `//`
2. Close the gui
3. Open it again
4. Add `//` back to the beginning of the line

Done!

## Usage
Right click on a companion to start dialog with them.
To hire and fire a companion, select the relevant dialog option and they will follow you.

![Gif didn't work](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Companion_Recruit.gif)

A companion can be made to wait in place by selecting the relevant dialog option.

![Gif ded](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Companion_Wait.gif)

A companion can also be made to walk the direction the player is facing.

![Dogmeat walks forwards](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Companions/Companion_Back_Up.gif)

To level up a companion, they must attack enemies. The formula for leveling up is: 5*(Companion Level) >= Number of attacks. Or ![](https://latex.codecogs.com/gif.latex?%5Chuge%20%5Csum_%7Bx%3D1%7D%5E%7BAttacks%7D%20%285%20*%20Companion%20Level%29)

So the number of attacks for each level will be:
1. 5 (Starts at level 1 though)
2. 15
3. 30
4. 50
5. 75

...

30. 2325

At each level:
* Melee Strength increased by 1
* Aggro Range increased by 1
* Max Health increased by 1

Every 5th level (5,10,15,20...):
* Attack Delay decreased by 1
* Max attack range increased by 1
* Health Regen increased by 1 (Combat regen is not affected)

## Configuration
Currently the only thing that can be configured is the dialog options with the NPC. To change those see: [Creating a Custom Dialog](https://github.com/edwardg117/ADV-Project/wiki/Alternate-Dialog#creating-a-custom-dialog)and [Using inventory.js with dialog](https://github.com/edwardg117/ADV-Project/wiki/Alternate-Dialog#using-inventoryjs-with-dialog)
