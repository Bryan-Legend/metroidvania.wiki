We used Tiled (https://mapeditor.org) as the map editor. Tiled is a tile based map editor. The game generates 3D geometry based on the 2D map data to give the game a traditional feel while using modern graphics. The plan is to use the map editor to define all the game geometry (greyboxing)  and then eventually have an artist replace the blocks with quality environmental art.

Working with Tiled is not hard, but it does take some practice to get used to it. A great way to learn Tiled is to grab an existing map image from another game and add a tile layer to trace over it.

## Saving & Loading

Maps should be stored as .tmx files in the Maps folder. The game engine may support loading .tmx files from the web in the future.

## Realtime Reloading

Editing the map .tmx files should support **realtime reloading**, so you can be playing the game and have the map editor open at the same time. When you save a change to the map it will reload the map when you alt-tab back to the game. This means you can edit the map while you are playtesting, for very rapid iteration. For instance, if there’s an area you can not reach you can change the map and save and then the map will update while your player object is in the exact spot you need to see if your fix worked.

## Layers

The game engine supports all three Tiled layer types: Tiled Layers, Game Object Layers, Image Layers.

### Image Layers

Image layers will load an image. Image layers are great for loading sketches or existing map designs from other games. Unity has a max image resolution of 16k, but Tiled does not have that restriction. The game will try to show any image layers in game as a background sprite.

### Tile Layers

Tile layers will generate 3D geometry or game objects from the tiles. Tiles are defined in tilesets. A tile in a tileset can spawn a game object from the Database (such as a lava or breakable block) or it could just be solid. Enemies, pickups, and placeable objects are also usually placed on tile layers.

### Object Layers

Object layers define game objects. They are used to define room boundaries, cinematic triggers, signposts, hazards, teleporters, spawn points, etc.

Rooms control the camera confiner. The camera will never show anything outside of a room when the player object is within one. Room objects can overlap. If a room is not defined the camera will not be confined.

Object layer linking is supported, so we can set where teleporters go or what doors are affected by switches, etc. from within the Tiled map editor.

NPC and Enemy objects get their scale set to the Tiled object size.

An object can have custom properties set, such as an enemy with extra health (Health.MaxHealth) or an NPC with custom equipment (Equipment.Items).

## Tilesets

The SnapshotAll console command will generate a Maps/Tiles/Database.tsx tileset file that will contain all of the prefabs in the Database.

Tiled will not reload the tileset file automatically so you may need to restart Tiled after the Database.tsx is updated.