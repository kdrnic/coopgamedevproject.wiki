This page is about the writing of the base code.

This will refer to the following code by rxi:
[rxi's "Zömbies" source code](https://drive.google.com/open?id=0B9scOMN0JFaXRzVSVlpJTm5KWVk)

### Who
drnick is currently lacking the to write the base code. He would be happy if someone else would write the base code instead, specially someone who is better with lua.

Whoever writes the base code should read rxi's code above, and consider the points below (they are mostly in the libs already included in the repo and how they will be used). They may ask in the channel at any time or write in the wiki for collaboration/requesting help/deciding on stuff.

# OOP (classic.lua)
classic.lua is already included and is meant to be used for OOP purposes like in rxi's code.

# Collision (bump.lua)
Collision will now be done with bump.lua, it is already in the "lib" folder. This differs from rxi where he uses his own collision methods.

# Entity coroutines & tweening (coil.lua, flux.lua)
Each entity will have its own threads and tweening like in rxi's code:
'''lua
function Entity:update(dt)
  self.threads:update(dt)
  self.tweens:update(dt)
  self:updateMovement(dt)
end
'''
Note the obsolescence of self:updateMovement that is for old collision stuff.

# Tiled file support (STI)
Instead of rxi's custom TMX loading, STI is to be used in this project. Some caveats with the usage of STI.

STI has a thing where you add a custom layer to its map objects, and then you set your own update and draw methods to this custom layer. Some may create a custom layer and put the game's objects there. I find this ungood since STI should only care about map loading and drawing and not have any relationship with the rest of things. So instead of creating a custom layer and putting our objects there, we will instead have our own draw function that will call map:drawLayer on the map's layers, then have our own stuff for drawing the objects.

Some things must be chosen as to the structure of the maps, mostly as to layers and the collision. I am secure of the opinion that there must be a separate collision layer rather than trying to imply which tiles collide from the gfx layers. Tiled has a tile properties thing where each type of tile in the tileset can have custom properties, the type of collision (from bump.lua) and some other properties can/should be there. For the base code it suffices that tiles be solid or not.

Also, the tiles must be transformed to hitboxes and added to the bump.lua world. This must be done smartly with an algorithm that converts many tiles to strips where possible.

# Etc.
You may ask for clarification/other things be included in this page or include them yourself.