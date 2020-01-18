* **sound**: Plays a custom sound
  * `"fileName":"(the file name)"` The file name cannot have any spaces and needs to include the file extension which must be .wav Sound files go in the ModData folder under a sub folder called TwitchIntegration
* **message**: Puts a message in the players chat 
  * `"message":"(the message)"`  
* **item**: Spawns an item where the user is at
  * `"item":"(item name)"` See the items dump in the Game Dumps folder for a list of all items in game.
  * `"amount":number` The amount of the item to spawn in.
* **inventory_bomb**: Inventory Bomb!
* **stat_edit**: Edits a stat value of the player/ game
  * `"action":"(the action)"` What action to preform with the stat. Currently supported:
    * `set`
    * `add`
    * `subtract`.   
  * `"stat":"(the stat)"` The specific stat to edit. Currently supported are 
    * `gravity (default 20)`
    * `swim_speed (default 2)`
    * `walk_speed (default 3)`
    * `jump_speed (default 8)`
    * `thirst`
    * `hunger`
    * `oxygen`
    * `health`
  * `"amount":number` The amount to use when applied with the given action. ex: action of set with a amount of 5 will set the stats value to 5, but an action of add with the amount of 5 will add 5 to the current value of the stat. Currently though, this cannot stack.
  * `"duration":number` How long this change should last in seconds util it gets reverted to its original value. Set to -1 to be permanent (until world reload).
* **move**: moves the player around
* **spawn_entity**: 
  * `"entity":"(entity name)"` See the entities dump in the Game Dumps folder for a list of all entities that can currently be spawned in.   
  * `"scale":float number` The scale (size) of the entity when it is spawned it. Default (Pretty sure for all) is 1. 10 is excessive btw https://clips.twitch.tv/ThirstyRefinedAmazonFrankerZ.   
  * `"count":int number` The number of the entity to spawn in.   
  * `"spawnDuration":int number` The number of seconds to keep the entity alive for.         
* **set_weather**: 
  * `"weather":"( the weather)"` See the weather dump in the Game Dumps folder for a list of all weather types that can be set.  
  * `"instant":boolean` If the weather switch should be instant
* **set_time**
  * `"hours": number` Sets the hour of day that it is. Values are 0-23.
  * `"minutes": number` Sets the minute of day day that it is. Values are 0-59. 
* **pickup_trash   **
  * `"radius": number` The radius from the player which to pickup all the trash of. 
* **command**
  * `"command":"(The command)"` Executes a command on behalf of the player.
* **meteor_shower**
  * `"amount": number` The number of meteors (rocks) to spawn.
  * `"radius": number` The radius around the player that the meteors can hit.
  * `"damage": int number` The amount of damage the rocks deal to the player. (Default 100)
* **push_raft **: Pushes the raft in a direction
  * `"force": float number` The amount of force to push the raft with. I'd recommend starting at like 2000
* **rotate_raft **: Pushes the raft in a rotational manor
  * `"force": float number` The amount of force to push the raft with rotationally. I'd recommend starting at like 50