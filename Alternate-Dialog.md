Related Files:

```
1. NPCDialog.js <- Main File
2. example companion dialog.js
3. example standard dialog.js
```
Required Dependencies

1. Run Delay by Ronan [https://pastebin.com/YVqHYiAi](https://pastebin.com/YVqHYiAi)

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

Planned features:
- A Fallout style "Ask me about"
- Pre-made animations / poses to play when option is chosen or halfway through the NPC dialog
- Build in NPC dialog in sentances rather than all at once
- Custom hover text on reponses
- Way to stop the NPC from restarting the conversation if you click them again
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
To start dialog with the NPC, call `startDialog(npc, player, startingList)`

Example:
```js
function interact(event)
{
    // Always start dialog if clicked
    startDialog(event.npc, event.player, "Start");
}
```

startingList is the key to the dialog response list stored in the dialog file loaded into the NPC.
![](https://github.com/edwardg117/ADV-Project/blob/master/Wiki%20Photos/Alternate%20Dialog/Usage%201.png)