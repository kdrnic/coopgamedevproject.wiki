Welcome to the coopgamedevproject wiki!

The proposal is for a collective game project whose main driving idea is to be developed by anyone, have little to no direction, accept as many contributions as possible (all that are not disruptive) and go with the result in an ever increasing mess of a game, a glorification of chaos.

One of our greatest goals shall be inclusion, that is, the possibility that anyone may contribute to the project. Cooperating in a game project, specially in programming, is a rare opportunity. Therefore, in this we aim to be inclusive, so that a great number of people can contribute, even if small bits. By inclusive, I mean that we must reduce the difficulty of contributing both technically by employing common and understandable tools, and by changing our own expectations of what others contribute.

Now that the [first survey](https://docs.google.com/spreadsheets/d/1c-vEZm3GhQrNZfJ0YbuMevUmarKVNpTl4B_9msXwmhg/edit?usp=sharing) has been answered, here is the status of the project:

### Language
We will be using Lua.
I previously insisted on choosing either Lua or Javascript since I believe that not only those are the two languages that better fit our goals of inclusion, but that their dynamic nature and programming paradigms are well suited to a low in direction development strategy.
From the results of the first survey one fact came to light. The people who prefer Javascript merely have less knowledge of Lua or at a mild dislike. Whereas some of those who preferred Lua really don't like Javascript.

### Library/engine
We will be using Löve.
This was by far the preferred option in the survey. I guess even those who prefer Javascript over Lua would agree that it is a good option.
As Löve is relatively low level we still need a codebase.

### Codebase
I am hoping someone will come forward with something that we can use or we will have to organize writing of our own.
Definitely we should take some ideas (and libs) from rxi.

### License
The code will be GPL licensed.

### Game design
It will be a top-down game, with a possible focus on discovery/exploration, since one of our goals is to feature lots of content (an easily approachable contribution by a new participant would be to code a new enemy or item). I'd like to have local coop, but, this means that we cannot use the mouse for input. Save states, as ReactorScram pointed out, are difficult to keep working since the game will not be terribly stable, therefore we must consider some simpler sort of persistence than a full serialization of the game world. I think procedural generation of areas can be encouraged. RPG elements and crafting are more topical suggestions that were popular.
Overall this must be discussed collectively in greater detail.
With the [results of the second survey](https://docs.google.com/spreadsheets/d/1yA-o72M3bOl35cUgQQAwr2Z1budG0j-2pD59yJCKksE/edit#gid=873458765), it now emerges that our game will be Zeldaish.

### Other tech
Tiled map editor will be employed, and the map format used will be its JSON save format.