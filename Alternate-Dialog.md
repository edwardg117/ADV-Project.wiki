Page last updated for version 0.02, I'll fill in what's new in 0.03 when I get the chance
Related Files:

1. [NPCDialog.js](https://github.com/edwardg117/ADV-Project/blob/master/EMCA_Scripts/NPCDialog.js) <- Main File
2. [example companion dialog.js](https://github.com/edwardg117/ADV-Project/blob/master/Dialogs/example%20companion%20dialog.js)
3. [example standard dialog.js](https://github.com/edwardg117/ADV-Project/blob/master/Dialogs/example%20standard%20dialog.js)

Required Dependencies

1. Run Delay by Ronan [https://pastebin.com/YVqHYiAi](https://pastebin.com/YVqHYiAi)

Optional Dependencies:

1. [Inventory.js](https://github.com/edwardg117/ADV-Project/blob/master/EMCA_Scripts/Inventory.js)

## About
Main features:
- Uses chat window for conversation rather than the dialog feature by Noppes
- Runs around the responses to dialogs rather than the dialogs themselves
    - i.e Response lists that can be as long as you like, move to multiple lists
    - No need to create a new dialog if you want to have more than 6 responses to what the NPC says
    - No need to create duplicate dialogs if you want the same options to be present after a selection
- Allows the use of a script to check dialog options and run a script when option is chosen
- More control over what happens in a conversation
- Simply call startDialog and pass it the dialog you want to start on
- Play sound from resourcepack to accompany dialog
- Dialog stops if player walks away

New in version 0.02
- startDialog must now be passed event, startDialog(event, npc, player, startingList)
- functions in dialog scripts are now passed event first. function(event, npc)
- availability functions now passed event first, function(event, npc)

Planned features:
- A Fallout style "Ask me about"
- Pre-made animations / poses to play when option is chosen or halfway through the NPC dialog
- Build in NPC dialog in sentences rather than all at once
- Custom hover text on reponses
- End dialog if player walks away but continue from where the left off

## Installation
### Step 1
Open the scripting window with the Scripter tool.

Ensure the language is ECMAScript and enabled is set to Yes.
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Step%201_1.png)
Click the + button to load a new tab.

### Step 2
Click the load scripts button from the menu on the right
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Step%202_1.png)
Select npcdialog.js and press the > to load it
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Step%202_2.png)
Do this for rundelay.js and the dialog of your choice. In this case I have chosen the example dialog.
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Step%202_3.png)
Done!

## Usage
To start dialog with the NPC, call `startDialog(event, npc, player, startingList)`

Example:
```js
function interact(event)
{
    // Always start dialog if clicked
    startDialog(event, event.npc, event.player, "Start");
}
```

startingList is the key to the dialog response list stored in the dialog file loaded into the NPC. **(Images haven't been updated to show the inclusion of `event` as the first parameter)**
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Usage%201.png)
![Screenshot from my editor](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Usage%202.png)

# Creating A Custom Dialog
## Structure
The structure of a response list is as follows:
```js
var dialog = {
    "ListNamne":
    {
        "Text":"Hello @p!", 
        "Sound":"minecraft:ui.toast.challenge_complete",
        "diagOptions":
        [
            ["Option", "Response.", "Colour", "Sound", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""]
        ]
    }
}
```
Response Option Structure:
`["Player response option", "Npc response if chosen", "colour", "sound", function(){/*Availability options, default:*/ return true;}, function(){/*Run if option is selected, default:*/ return false;}, "List to go to or End, leave empty for same list"]`

## Where to start
A good starting point is to download `example standard dialog.js`, it includes the default dialog included with Custom Npcs and an example of how to move between lists. Also included is a few useful function examples that can be used as a starting point.

For a Companion, download `example companion dialog.js`, it includes all the functions required for a companion to function and other useful functions.

## Adding a new Response list
To add a new response list, simply create a new dictionary entry inside the `dialog` variable. Give it the name of your choice.

`"YourListName":{}`

Inside the curly brackets add the following keys: `Text`, `Sound` and `diagOptions`
```js
"YourListName":
{
    "Text":"", 
    "Sound":"",
    "diagOptions":[]
}
```
1. Text: The line the npc will say when dialog is started with this list. If dialog will never be started with this list, it is not needed.
2. Sound: The sound that will be played alongside the text. Uses [playSoundAt()](http://www.kodevelopment.nl/customnpcs/api/1.12.2/noppes/npcs/api/IWorld.html#playSoundAt-noppes.npcs.api.IPos-java.lang.String-float-float-) method. If the string is left empty, no sound will be played with the text.
3. diagOptions: This stores all the responses in this list. It is always required.

Now we can start adding options.
## Adding an Option to the Response List
All dialog options will be stored in `diagOptions`. There is no set limit for the number of options. However, the Minecraft chat window is only so big and will only store roughly 101 lines. So exercise some restraint on how many options will be shown at any one time.

To add a new Option, add a new list with the following format:

`["Option", "Response if chosen", "colour", "sound", function(){/*Availability options, default:*/ return true;}, function(){/*Run if option is selected, default:*/ return false;}, "List to go to or End, leave empty for same list"]`
1. Option: The option for the player to choose.
2. Response: What the NPC will say in reply to the player.
3. Colour: The colour the Option should be. All colours that are supported by tellraw: "black", "dark_blue", "dark_green", "dark_aqua", "dark_red", "dark_purple", "gold", "gray", "dark_gray", "blue", "green", "aqua", "red", "light_purple", "yellow", "white". (I personally use gold as a default)
4. Sound: The sound that will play alongside Response. Uses [playSoundAt()](http://www.kodevelopment.nl/customnpcs/api/1.12.2/noppes/npcs/api/IWorld.html#playSoundAt-noppes.npcs.api.IPos-java.lang.String-float-float-) method. 
5. Availability Options: This is a function so that you can write your own code to determine if the option should be available to the player. The default just returns true and displays the option.
6. Run if option is selected: Code to run if the option is chosen by the player. Default just returns false, return is not necessary as the return value is never read but I wanted to be obvious nothing is happening.
7. List to go to: If left blank, the options from the same list will be displayed again (availability options will be checked again). If another list name is entered, it will go to that list and display the options there. If you put "End", dialog will end if that option is chosen. If you enter an invalid list name it will crash if chosen (I forgot to write a check).

You can paste the following line into your `diagOptions` as many times as you want. Remember to add a comma to the end of all options except the last one. Remember to include an option that goes to "End", else dialog will not cease until the player walks away. (Unless you want to do that anyway)

`["Option", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""]`
```js
"YourListName":
{
    "Text":"", 
    "Sound":"",
    "diagOptions":
    [
        ["Option 1", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""],
        ["Option 2", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""],
        ["Option 3", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""],
        ["Goodbye", "Bye.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, "End"]
    ]
}
```

## How to use functions and add your own
Functions are always passed the NPC the player is in dialog with as npc and event (so the API can be accessed).
```js
Excerpt from printChoices() with line number:
145 if(diagOptions[i][4](event, npc))

Excerpt from continueDialog() with line number:
100 diagOptions[chosenDiagOption][5](event, npc); // Run scripts for dialog if any
```
This means that functions always have the NPC for use and access to the API. To get the player:
```js
var player = npc.world.getEntity(npc.getStoreddata().get("inDialogWith"));
```
### Functions in both `example standard dialog.js` and `example companion dialog.js`
### scoreboardGreaterThanOrEqual(npc, objective, score)
Checks to see if the player has a score greater than or equal to the desired value. Returns true or false.
1. npc - Passed by the dialog script
2. objective - The scoreboard objective name (eg. "thisObjective")
3. score - The value to check against (entering 5 will check to see if the value is 5 or greater)
### scoreboardLessThanOrEqual(npc, objective, score)
The same as scoreboardGreaterThanOrEqual but checks to see if the score is lower than the desired value. Returns true or false.
1. npc - Passed by the dialog script
2. objective - The scoreboard objective name (eg. "thisObjective")
3. score - The value to check against (entering 5 will check to see if the value is 5 or lower)
### getPlayerStoreddata(npc, key)
This function demonstrates how to get stored data off a player, it returns the value stored by the key. Could be used in another function in order to record when a player picks an option and change availability of certain options based on it.
1. npc - Passed by the dialog script
2. key - The key to retrieve the value from

### Functions in `example companion dialog.js` only
### recruitCompanion(npc)
Takes no arguments and makes the NPC a companion
### fireCompanio(npc)
Takes no arguments and removes the NPC as a companion
### startWaiting(npc)
Makes the companion wait in place
### stopWaiting(npc)
Makes the companion stop waiting and follow the player again
### backUp(npc)
Translates the direction the player is facing into a cardinal direction (N, S, E, W) and makes the companion walk 3 blocks that way.

## Adding your own function
Adding your own function is easy, find an empty spot in your dialog script and declare it. `function yourSuperCoolFunction(event, npc) {}`. Write your function between the curly braces and add any parameters your new function needs. You can write functions that check certain values and return true or false (Availability Options) or perform actions related to the choice (Run if selected). You only have to include event in your function if you want to use it.

## Using functions
For every dialog option, there are two functions it stores:
1. Availability Options (Must return true or false)
2. Run if selected (Doesn't need to return anything)

If we look back to the custom list we made earlier,
```js
"YourListName":
{
    "Text":"Some sort of greeting", 
    "Sound":"",
    "diagOptions":
    [
        ["Option 1", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""],
        ["Option 2", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""],
        ["Option 3", "Response.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, ""],
        ["Goodbye", "Bye.", "gold", "", function(){/*Availability options*/return true;}, function(){/*Run if option is selected*/return false;}, "End"]
    ]
}
```
Each option has no functions. I'm going to add an availability option function to Option 1. The function I'm going to use is `scoreboardGreaterThanOrEqual(npc, objective, score)` from the example script.

The availability options for Option 1 are currently: `function(){/*Availability options*/return true;}` Always available.
To change this I must first add `event, npc` in-between the braces of `function()`. so: 
```js
function(event, npc){/*Availability options*/return true;}
```
Now the function can accept npc from the `NPCdialog.js` script. Now `return true` should be replaced with `scoreboardGreaterThanOrEqual(npc, objective, score)`. I'm leaving the Availability options comment in for clarity.
```js
function(event, npc){/*Availability options*/scoreboardGreaterThanOrEqual(npc, objective, score);}
```
Now, `npc` is defined and passed to the function but `objective` and `score` are not. We must manually declare what they are ourselves. Objective is the scoreboard objective I want to test against, we'll call it `health`: An already existing objective tied to the player's health.

I want to see if the player has over half health (20 is default Minecraft max health and 0 is dead), so I will test to see if it is `11` or greater. So the function becomes:
```js
function(event, npc){/*Availability options*/scoreboardGreaterThanOrEqual(npc, "health", 11);}
```
Done! Option 1 will now only appear if the player has more than half health (more than 5 full hearts).

## Using Inventory.js with dialog
This is the reason dialogs now accept event an a parameter. The API is needed to parse NBT data for items. This may change in the future as the Inventory.js script evolves.
To display an NPC's dialog, write a function that calls `showinventory(event, player)` or copy paste the one below.
Dialog Option:
```js
["I think we should trade items", "I agree!", "gold", "dialog.companion.kaoz.iagree", function(){/*Availability options*/return true;}, function(event, npc){/*Run if option is selected*/openInventory(event, npc);}, ""],
```
Function:
```js
function openInventory(event, npc)
{
    var player = npc.world.getEntity(npc.getStoreddata().get("inDialogWith"));
    showInventory(event, player);
}
```