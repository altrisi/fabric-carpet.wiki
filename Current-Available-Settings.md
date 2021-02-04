# Carpet Mod Settings
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## antiCheatDisabled
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Prevents players from rubberbanding when moving too fast  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ... or being kicked out for 'flying'  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Puts more trust in clients positioning  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Increases player allowed mining distance to 32 blocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## carpets
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Placing carpets may issue carpet commands for non-op players  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## chainStone
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Chains will stick to each other on the long ends  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: and will stick to other blocks that connect to them directly.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: With stick_to_all: it will stick even if not visually connected  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`, `stick_to_all`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `EXPERIMENTAL`, `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## cleanLogs
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Removes abnoxious messages from the logs  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Doesn't display 'Maximum sound pool size 247 reached'  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Which is normal with decent farms and contraptions  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## combineXPOrbs
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: XP orbs combine with other into bigger orbs  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandDistance
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /distance command to measure in game distance between points  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Also enables brown carpet placement action if 'carpets' rule is turned on as well  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandDraw
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /draw commands  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ... allows for drawing simple shapes or  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: other shapes which are sorta difficult to do normally  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandInfo
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /info command for blocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Also enables gray carpet placement action  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: if 'carpets' rule is turned on as well  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandLog
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /log command to monitor events via chat and overlays  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandPerimeterInfo
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /perimeterinfo command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ... that scans the area around the block for potential spawnable spots  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandPlayer
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /player command to control/spawn players  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandProfile
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /profile command to monitor game performance  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: subset of /tick command capabilities  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandScript
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /script command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: An in-game scripting API for Scarpet programming language  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`, `SCARPET`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandScriptACE
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables restrictions for arbitrary code execution with scarpet  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Users that don't have this permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: won't be able to load apps or /script run  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`, `SCARPET`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Also controls permission level of commands executed via `run()`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandSpawn
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /spawn command for spawn tracking  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandTick
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /tick command to control game clocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## commandTrackAI
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Allows to track mobs AI via /track command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `true`, `false`, `ops`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Can be limited to 'ops' only, or a custom permission level  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## creativeFlyDrag
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Creative air drag  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Increased drag will slow down your flight  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: So need to adjust speed accordingly  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: With 1.0 drag, using speed of 11 seems to matching vanilla speeds.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Purely client side setting, meaning that  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: having it set on the decicated server has no effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: but this also means it will work on vanilla servers as well  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `double`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `0.09`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Must be between 0 and 1  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## creativeFlySpeed
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Creative flying speed multiplier  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Purely client side setting, meaning that  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: having it set on the decicated server has no effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: but this also means it will work on vanilla servers as well  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `double`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `1.0`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Must be a positive number  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## creativeNoClip
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Creative No Clip  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: On servers it needs to be set on both   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: client and server to function properly.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Has no effect when set on the server only  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Can allow to phase through walls  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: if only set on the carpet client side  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: but requires some trapdoor magic to  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: allow the player to enter blocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## ctrlQCraftingFix
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Dropping entire stacks works also from on the crafting UI result slot  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `BUGFIX`, `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## customMOTD
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Sets a different motd message on client trying to connect to the server  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: use '_' to use the startup setting from server.properties  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `_`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `_`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## defaultLoggers
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: sets these loggers in their default configurations for all new players  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: use csv, like 'tps,mobcaps' for multiple loggers, none for nothing  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `none`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `none`, `tps`, `mobcaps,tps`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## desertShrubs
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Saplings turn into dead shrubs in hot climates and no water access  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## explosionNoBlockDamage
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Explosions won't destroy blocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## extremeBehaviours
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Edge cases are as frequent as common cases, for testing only!!  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Velocities of items from dispensers, blaze projectiles, fireworks   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Directions of fireballs, wither skulls, fishing bobbers,   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: items dropped from blocks and inventories, llamas spit, triggered trap horses  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Damage dealt with projectiles  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Blaze aggro sensitivity  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Mobs spawned follow range  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## fillLimit
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable fill/clone volume limit  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `32768`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `32768`, `250000`, `1000000`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 1 to 20M  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## fillUpdates
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: fill/clone/setblock and structure blocks cause block updates  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## flatWorldStructureSpawning
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Allows structure mobs to spawn in flat worlds  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `EXPERIMENTAL`, `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## flippinCactus
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Players can flip and rotate blocks when holding cactus  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Doesn't cause block updates when rotated/flipped  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Applies to pistons, observers, droppers, repeaters, stairs, glazed terracotta etc...  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`, `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## fogOff
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Removes fog from client in the nether and the end  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Improves visibility, but looks weird  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## forceloadLimit
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable forceload chunk limit  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `256`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `256`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 1 to 20M  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## hardcodeTNTangle
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Sets the horizontal random angle on TNT for debugging of TNT contraptions  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Set to -1 for default behavior  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `double`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `-1.0`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `-1`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Must be between 0 and 2pi, or -1  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## hopperCounters
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: hoppers pointing to wool will count items passing through them  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Enables /counter command, and actions while placing red and green carpets on wool blocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Use /counter <color?> reset to reset the counter, and /counter <color?> to query  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: In survival, place green carpet on same color wool to query, red to reset the counters  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Counters are global and shared between players, 16 channels available  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Items counted are destroyed, count up to one stack per tick per hopper  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `COMMAND`, `CREATIVE`, `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * It has an accompanying command  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## huskSpawningInTemples
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Only husks spawn in desert temples  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## interactionUpdates
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: placing blocks cause block updates  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## lagFreeSpawning
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Spawning requires much less CPU and Memory  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `OPTIMIZATION`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## language
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: sets the language for carpet  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `none`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `none`, `zh_cn`, `zh_tw`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## leadFix
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Fixes leads breaking/becoming invisible in unloaded chunks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: You may still get visibly broken leash links on the client side, but server side the link is still there.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `BUGFIX`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## lightEngineMaxBatchSize
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Changes maximum light tasks batch size  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Allows for a higher light suppression tolerance  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: setting it to 5 - Default limit defined by the game  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `5`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `5`, `50`, `100`, `200`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `EXPERIMENTAL`, `OPTIMIZATION`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## maxEntityCollisions
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable maximal entity collision limits, 0 for no limits  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `0`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `0`, `1`, `20`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `OPTIMIZATION`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Must be a positive number  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## mergeTNT
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Merges stationary primed TNT entities  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## missingTools
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Glass can be broken faster with pickaxes  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## movableBlockEntities
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Pistons can push block entities, like hoppers, chests etc.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `EXPERIMENTAL`, `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## onePlayerSleeping
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: One player is required on the server to cause night to pass  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## optimizedTNT
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: TNT causes less lag when exploding in the same spot and in liquids  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## persistentParrots
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Parrots don't get of your shoulders until you receive proper damage  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`, `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## piglinsSpawningInBastions
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Piglins will respawn in bastion remnants  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Includes piglins, brutes, and a few hoglins  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## placementRotationFix
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: fixes block placement rotation issue when player rotates quickly while placing blocks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `BUGFIX`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## portalCreativeDelay
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Amount of delay ticks to use a nether portal in creative  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `1`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `1`, `40`, `80`, `72000`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 1 to 72000  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## portalSurvivalDelay
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Amount of delay ticks to use a nether portal in survival  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `80`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `1`, `40`, `80`, `72000`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 1 to 72000  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## pushLimit
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable piston push limit  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `12`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `10`, `12`, `14`, `100`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 1 to 1024  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## quasiConnectivity
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Pistons, droppers and dispensers react if block above them is powered  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## railPowerLimit
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable powered rail power range  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `9`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `9`, `15`, `30`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 1 to 1024  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## renewableBlackstone
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Nether basalt generator without soul sand below   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   .. will convert into blackstone instead  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## renewableCoral
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Coral structures will grow with bonemeal from coral plants  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## renewableSponges
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Guardians turn into Elder Guardian when struck by lightning  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## rotatorBlock
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Cactus in dispensers rotates blocks.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Rotates block anti-clockwise if possible  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`, `DISPENSER`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## scriptsAutoload
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Scarpet script from world files will autoload on server/world start   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: if /script is enabled  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `true`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SCARPET`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## shulkerSpawningInEndCities
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Shulkers will respawn in end cities  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## silverFishDropGravel
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Silverfish drop a gravel item when breaking out of a block  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## smoothClientAnimations
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: smooth client animations with low tps settings  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: works only in SP, and will slow down players  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `SURVIVAL`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## spawnChunksSize
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Changes size of spawn chunks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Defines new radius  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: setting it to 0 - disables spawn chunks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `11`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `0`, `11`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## stackableShulkerBoxes
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Empty shulker boxes can stack to 64 when dropped on the ground  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: To move them around between inventories, use shift click to move entire stacks  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `SURVIVAL`, `FEATURE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## structureBlockIgnored
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Changes the block ignored by the Structure Block  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `String`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `minecraft:structure_void`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `minecraft:structure_void`, `minecraft:air`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## structureBlockLimit
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable structure block limit of each axis  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: WARNING: Needs to be permanent for correct loading.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Setting 'structureBlockIgnored' to air is recommended  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: when saving massive structures.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Required on client of player editing the Structure Block.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: 'structureBlockOutlineDistance' may be required for  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: correct rendering of long structures.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `48`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `48`, `96`, `192`, `256`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You have to choose a value greater or equal to 48  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## structureBlockOutlineDistance
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Customizable Structure Block outline render distance  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Required on client to work properly  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `double`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `96.0`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `96`, `192`, `2048`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `CLIENT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Must be a positive number  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Its a client command so can be issued and potentially be effective when connecting to non-carpet/vanilla servers. In these situations (on vanilla servers) it will only affect the executing player, so each player needs to type it separately for the desired effect  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## summonNaturalLightning
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: summoning a lightning bolt has all the side effects of natural lightning  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## superSecretSetting
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Gbhs sgnf sadsgras fhskdpri!!!  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `EXPERIMENTAL`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## tntDoNotUpdate
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: TNT doesn't update when placed against a power source  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## tntPrimerMomentumRemoved
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Removes random TNT momentum when primed  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`, `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## tntRandomRange
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Sets the tnt random explosion range to a fixed value  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Set to -1 for default behavior  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `double`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `-1.0`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `-1`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `TNT`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * optimizedTNT must be enabled  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * Cannot be negative, except for -1  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## viewDistance
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Changes the view distance of the server.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Set to 0 to not override the value in server settings.  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `int`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `0`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Suggested options: `0`, `12`, `16`, `32`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Additional notes:  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   * You must choose a value from 0 (use server settings) to 32  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: ## xpNoCooldown
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: Players absorb XP instantly, without delay  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Type: `boolean`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Default value: `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Required options: `true`, `false`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]: * Categories: `CREATIVE`  
[16:09:57] [main/INFO] (Minecraft) [STDOUT]:   


