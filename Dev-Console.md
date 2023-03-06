Press the ` or ~ key when the game is running to open the developer console.

## Dev Console Features
- Commands
- Variables (static & instance)
- Tab completion
- Command history saved in playerprefs (access w/ up & down arrows)
- Mousewheel scroll back
- Available via Telnet or RCON protocols (for servers and console dev kits)
- Binding keys to console commands
- Exposing content of the unity debug console
- Logging to disk (Disabled for perf)
- Navigating game objects in a JS console fashion (WIP)

## Console Commands

Run **Help** to list available commands.

Each command is a static C# method with a ConsoleCommand attribute attached. Optional parameters are supported. If the first argument is of type GameObject then a string game object name can be used as the parameter value (this is often used for NPCs).

        [ConsoleCommand(Description = "Exit the game.")]
        public static void Exit()
        {
            Console.Write("Thank you for playing.");
            Application.Quit();
        }

We should try to start each console command with the subject followed by a verb. So "ArenaGoto" instead of "GotoArena". This enables grouping and easy tab-completion.

## Console Variables

Type **vars** to list all console variables.

Console variables can either be static variables or registered singleton variables. Console variables can be viewed and set at runtime via the console. If a console variable is not static it needs to be registered using the ConsoleVariable.Scan method.

        [ConsoleVariable]
        public static bool Logging = false;

        [ConsoleVariable]
        public CameraMode CameraMode = CameraMode.Player;

        void Start()
        {
            Instance = this;
            ConsoleVariable.Scan(this);
        }


## Bindings

Bindings can be used to add a hotkey to any console command. Run **BindList** to list key bindings bindings.

Use **bind** and **unbind** commands to control them. Bindings are saved in binding.cfg in the main game directory.

## Available Console Commands
 - Achievement id - Awards an achievement.
 - AddPlayer - Adds another player.
 - AnimResetTrigger movement, trigger - Resets an animation trigger.
 - ArenaDataClear - Clears all arena modes (trials, versus, co-op) data.
 - ArenaGoto number
 - ArenaNextRoom
 - ArenaRestart
 - Bind arguments - Binds a key to a console command. Usage: bind f1 clear
 - BindList - Lists console bindings.
 - CameraDistance distance, snap
 - CameraDistanceReset snap
 - CameraDrawDistance distance - Sets camera draw distance.
 - ChangeDirectory name (Aliases: cd) - Changes the current working directory/gameObject.
 - Clear - Clear the chat text.
 - Connect arguments - Connect to a server. Default address: 127.0.0.1, Default port: 1701. Usage: connect [address] [port]
 - Craft itemList - Shows a craft menu for a set of items.
 - Deactivate nameContains - Deactivates all game objects whose name contains a string. Useful for performance testing.
 - Delete pattern (Aliases: del, rm, rmdir) - Deletes all game objects in the current directory that match a pattern.
 - DialogData - Dumps all stored variables in the dialog Variable Storage.
 - DialogStart node - Starts a dialog node.
 - Die - Kills the player.
 - DoorLock target
 - DoorOpen target
 - DoorUnlock target
 - Energy amount - Gives or takes the players' energy.
 - Equip itemId - Equips an item to a slot on the player.
 - EquipRemove slotName - Unequips an item to a slot on the player.
 - Exec arguments - Executes commands from file.
 - Exit - Exit the game.
 - FPS - Toggle FPS Counter
 - GameCreate mode - Starts a new game server in a specific game mode.
 - Give arguments - Gives an item to the player. Usage: give itemName [amount]
 - GiveAll - Gives all items & skills to the player
 - GodMode - Toggles player invulnerability.
 - Heal amount - Heals the player.
 - HealAll - Heals the player to full health.
 - HealUpgrade amount - Heals the player.
 - Help - Show available commands.
 - ImageFromWeb address - Downloads an image from a URL and creates a GUI image of it.
 - InventoryLimit amount - Gets/Sets InventoryLimit. Usage: InventoryLimit [amount]
 - InventoryList - List player inventory.
 - InventoryReset - Resets all inventory & skills
 - ItemTypes - Lists all item types in the game.
 - ItemTypesDump filename - Dumps all item types to a json file.
 - ItemTypesLoad filename - Loads all item types from a json file.
 - KillAll - Kills all enemies.
 - List (Aliases: ls, dir) - Lists the children of the current directory/gameObject.
 - LODCheck - Checks & fixes all objects for LOD aggressiveness.
 - LogWarning message - Logs a warning
 - MacroPlay - Plays a macro on the player.
 - MacroRecordToggle - Starts/Ends recording of the players movement to a macro.
 - MapDataClear
 - MapDataLoad
 - MapDataSave
 - MapOpen url - Opens a new map.
 - MapOpenDialog - Shows an open file dialog that to select a new map.
 - MapReveal - Sets all hidden rooms in the current map to revealed.
 - Memory - Prints the current memory status.
 - MenuHideAll - Hides all open menus.
 - MenuList - Lists available menus.
 - MenuLogStack - Displays stack of currently shown menus.
 - MenuShow menuName - Shows a specific menu.
 - Move source, target - Moves an AI game object to a damageable
 - Multiplayer - Toggle multiplayer.
 - MusicPlay audioClip - Plays temporary music.
 - MusicStop - Stops any temporary music.
 - NetGraphToggle - Toggles showing of the network stats graph.
 - NetworkList - Lists network objects.
 - New name (Aliases: mkdir) - Makes an empty game object in the current directory.
 - NoClip - Toggles player no clip movement through walls.
 - NPCHide name - Hides an NPC.
 - NPCVisibileScan - Update visibility of all NPCs.
 - OpenURL url - Opens a url in a browser window.
 - ParticleStop - Stops all particle systems. Useful for performance tuning.
 - Play2D audioClipName - Plays a sound in 2D from the Database.AudioClips by name
 - PlayerInvite - Invites a player to join this game.
 - PlayerMovementUpdate
 - Pose movement, animationState - Forces a movement animator to a specific state.
 - PoseList movement - Lists possible animation states for a movement.
 - PromptForNumber message, min, max, initial, outputVariableName
 - QuitGame - Quits the game and return to Main Menu.
 - Remove arguments - Removes an item from the player. Usage: remove itemName [amount]
 - ResetAchievements arguments - Resets your achievements. Used for testing. Usage: /ResetAchievements Sure
 - RigidListActive - List active rigid bodies. Useful for performance tuning.
 - RigidSleepAll - Sleep all rigid bodies. Useful for performance tuning.
 - SaveRespawnLocation - Sets the players respawn location to it's current position.
 - SceneAdd name - Merges a scene into the active scene.
 - SceneList - Lists available scenes in build.
 - SceneLoad name - Unloads all scenes except "Main" and loads a specific scene.
 - SceneUnload name - Unloads a scene.
 - Screenshot - Save a screenshot.
 - Shop itemList - Shows a shop menu for a set of items.
 - ShowConsole - Toggles the console.
 - Shutdown arguments - Shutdown the game and exit. Usage: Shutdown [now]
 - Snapshot name - Creates an icon of a database game object.
 - SnapshotAll - Creates icons for all database game objects and generates a Tiled tileset file.
 - Souls amount - Gives or takes the players' souls.
 - Spawn prefabName - Spawns a prefab next to the player
 - SpawnAt prefabName, position - Spawns a prefab
 - Stuck - Sends you back to the start.
 - TerrainDetails - Toggles terrain grass rendering
 - TerrainPixelError amount - Sets the heightmapPixelError on all terrain objects. (usage: TerrainPixelError [value])
 - TestException - Throws an exception to test exception handling.
 - Throw itemId - Throws an item type
 - TradeItems sellType, paymentType, paymentAmount - Shows a dialog window that trades one item type for another.
 - Unbind keyCode - Removes a key binding.
 - Vars - Show available variables.
 - VSync vSyncCount - Sets vertical sync (a delay to wait for screen refresh to avoid tearing) Usage: vsync 0-2
 - Wait arguments - Wait for next frame or level.
 - Who - List connected players.

