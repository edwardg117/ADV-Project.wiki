Related Files:
1. [Roads.js](https://github.com/edwardg117/ADV-Project/blob/master/EMCA_Scripts/Roads.js)
2. [RoadsNPC.js](https://github.com/edwardg117/ADV-Project/blob/master/EMCA_Scripts/RoadsNPC.js)
3. [Mod Informed Search.py](https://github.com/edwardg117/ADV-Project/blob/master/Roads_Extra/CNPCsRoads/Mod%20Informed%20Search.py)

Required Dependencies:
1. [Jsonified](https://github.com/ratquaza/jsonified) by baito
# About
Makes an NPC navigate from one location to another along a premade network of roads, rather than in a straight line. Straight through something that doesn't make sense, like through the tables at a restaurant.

In this version:
- Block is passable
- Block is invisible
- Can be told neighbouring nodes
- Automatically register node for pathing
- Node names (enforces unique name for each node. Must be told it's name, no auto-incrementing nodes)
- Automatic location getting (records where it is in the world and saves it)
- Can get the distance between it and neighbours
- Method for storing all this
- In separate python file:
    - Read all nodes
    - Discover the shortest path from any node to any other node
        - Method for returning the shortest path
        - Able to tell when a node has no path to it and avoids crash
    - Records all path information in a separate json file so it can be read by another script
- Automatically removes itself from the register if destroyed
- Updates where the NPC is whenever it passes it and updates a second value if it is in the node list
    - If in nav path -> I am the last reached node in the path, update in NPC.
- No longer tells the NPC that it needs to walk to the next node, that will be up to the NPC now


Planned
- 4 Types of node
    1. Start/End        (Location/arrival)
    2. Nav              (Between start and end nodes)
    3. Greater Nav      (Between two cities)
    4. City Entry/Exit  (Marks arrival/departure from a city)
    5. Decision Node    (Also could be called "intersection node", directs the NPC down the correct road and corrects the path if the NPC went the wrong way)
- More intuitive method for learning neighbours (who is next in line and previous if backtracking enabled)
- Where it is, ie. in a City or between two Cities
- Ensure that the block can only be destroyed by a player in creative mode and no other means
# Installation
## Pre-Installation tasks
1. In the minecraft game directory, find the config folder. Inside that folder, create a new folder called `CNPCsRoads`
2. Put Mod Informed Search.py into this folder
## In a Scripted Block
### Step 1
Install Roads.js in **it's own tab**. [How to do that.](https://github.com/edwardg117/ADV-Project/wiki/How-to-use-scripting-GUI)
### Step 2
Paste the following into the tab:
```js
var type = 0 // Type of Node
var name = "TestNode" // Name of Node
var city = "" // Name of City/City ID
var neighbours = [] // String names of neighbouring Nodes (what nodes can you go to from here)
```
1. type: an integer, currently only type 0 exists
2. name: A unique string, no other node can have this name
3. city: The town/city this node resides in, doesn't actually do anything atm so leave it blank. In future it will be used to determine if the NPC needs to leave the city.
4. neighbours: array of strings, should include all nodes that can be traveled to from this one. ie ["Node 1", "Bakery", "Inn"]
## In an NPC
### Step 1
Install RoadsNPC.js into **any tab**.
### Step 2
Paste the following into the tab:
```js
var navSpeed = 2 // How fast the NPC should walk range(1-5)
var home = ""
var city = ""
```
1. navSpeed: How fast you want the npc to walk between nodes, will be removed in a later update as method to start navigation now accepts a speed rather than using this
2. home: Make this a node, ie "Node 1", "bakery" or "Some House".
3. city: Same as with a scripted block, doesn't do anything yet.

# Usage
## Creating a Node
Place a scripted block above ground like so

See installation in a scripted block for what to paste and what they mean.


Closing the GUI will automatically register the node in the Node Registry for that world.
## Mapping paths
In order for the NPCs to use the roads, the paths must be mapped. In Pre-Installation tasks we made `config/CNPCsRoads`, go into that folder and run Mod Informed Search.py. You will be prompted to write the world name, **it is case sensitive**.

Once done, enter `r` to read Node Registry.json for that world (I don't know what causes it and can never replicate it but the terminal window might close. Just open it and try again and it should work)

Now you can map nodes with `m` or list nodes with `l`. If you are happy that nodes were read in correctly, enter `m`. The script will map paths between all nodes and print it's progress. It shouldn't take too long, most I've mapped is 188 at once and it was done in under 1 second.

Mapping paths has to be done every time you add, move or delete a node.
## Deleting a node
To remove a node, simply break the scripted block like you would any other block. It will automatically remove itself from the node registry.

## Making an NPC use the roads
Run `initializeRoadsNPC(event)` at least once, don't leave it in the init function to run every time the NPC is loaded.

To make the NPC travel to a particular node call the following function from RoadsNPC.js
```js
trekTo(npc, destination, speed)
```
1. npc: The NPC itself that you want to navigate.
2. destination: A string name of the node you want the NPC to travel to.
3. speed: An int between 1 and 5, it's how fast you want the NPC to walk, 1 is slow walk, 2 is about the speed of a walking player, 3 is fast and 5 is Mach 10.