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
    4. City Entry/Exit  (Marks arrivial/departure from a city)
    5. Decision Node    (Also could be called "itersection node", directs the NPC down the correct road and corrects the path if the NPC went the wrong way)
- More intuative method for learning neighbours (who is next in line and previous if backtracking enabled)
- Where it is, ie. in a City or between two Cities
- Ensure that the block can only be destroyed by a player in creative mode and no other means
# Installation
## Pre-Installation tasks
1. In the minecraft game directory, find the config folder. Inside that folder, create a new folder called `CNPCsRoads`
2. Put Mod Informed Search.py into this folder
## In a Scripted Block

## In an NPC

# Usage
## Creating a Node

## Mapping paths