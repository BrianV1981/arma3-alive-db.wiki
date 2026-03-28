From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

|  |  |
| --- | --- |
|  | **[ALiVE Systems](ALiVE_Systems "ALiVE Systems")** |

## Contents

* [1 How It Works](#How_It_Works)
  + [1.1 Usage](#Usage)
  + [1.2 Parameters](#Parameters)
* [2 Editor Notes](#Editor_Notes)

## How It Works

ALiVE Virtual AI System Module

:   **Note:** This module is required for ALiVE to function properly and must be placed!

The revolutionary Virtual AI System processes a complete set of data about every AI unit allowing them to be despawned from the game world yet still interact with other ALiVE modules. This allows the ‘virtual battle’ to continue in the background without taking up valuable server resources. Units will reappear in the game world as soon as a player comes within visual range.

### Usage

Press F5 in Eden and look for the module titled **ALiVE Virtual AI System**. Place it onto the map and double click for options.

### Parameters

1. ***Enable [Debug](ALiVE_Debug_Settings "ALiVE Debug Settings (page does not exist)")** (yes || default no)*: Enabling [debug](ALiVE_Debug_Settings "ALiVE Debug Settings (page does not exist)") on this module will show you all profiled groups on the map in game. Groups that are spawned in will be completely colored in, while groups that are currently profiled will retain some transparency.
2. ***Persistent** (yes || default no):* enables Virtual AI [Persistence](Persistence "Persistence") for multi session operations with [ALiVE Data](ALiVE_Data "ALiVE Data").
3. ***Synchronisation Options** (dropdown):*
   1. *Only Virtualise Synced Units* (default): This option will instruct ALiVE to profile any unit synced to this module. To learn more about how to sync things in Eden, [go here](https://community.bistudio.com/wiki/Eden_Editor:_Connecting)
   2. *Virtualise All Editor Placed Units* except *synced units:* This option will instruct ALiVE to profile all editor placed units apart from those synced to the module.
4. ***Spawn Radius** (number, default 1500):* Sets the distance at which units will spawn around a player and UAVs
5. ***Spawn Heli Radius** (number, default 1500):* Sets the distance at which units will spawn around a helicopter.
6. ***Spawn Planes Radius** (number, default 0):* Sets the distance at which units will spawn around a plane.
7. ***Active Limiter** (number, default 144):* Caps the number of Virtual Profiles that can be spawned into the game world at any one time. Note that a Virtual Profile can be a Group of AI or a vehicle or a single Player. The Active Limit is NOT the max number of individual units that will ever spawn. Groups are spawned on a first-come, first-served basis, so whichever happens to be closest to a player at the time will spawn first. Any remaining virtual groups above the limit will be moved outside of spawn range.
8. ***Profile Speed Modifier** (dropdown, default none):* Alters the movement speed at which virtual units move across the map. None equates to 100% normal unit speed.
9. ***Virtual Combat Speed Modifier** (number, default 1):* Sets the rate at which virtual battles are resolved. 1 equates to 100% normal combat speed.
10. ***Infantry sea transport** (dropdown, default No):* Enables infantry groups to deploy boats when crossing water features.
11. ***Smooth Spawn** (number, default 0.3):* Sets the rate at which virtual units spawn when a player is nearby. Faster rates can cause stuttering.

## Editor Notes

* Making a mission with a lot of Virtual AI then artificially spawn-limiting them is inefficient and may get weird results, such as units spawning in behind players and moving into areas already cleared. Best practice is to reduce the density or number of Virtual Profiles in the [Placement Modules](ALiVE_Military "ALiVE Military") to improve performance.
* The profile system currently only supports Move and Cycle waypoints.
* Triggers and other complex editor tools do not function in the virtual battle space, though it is possible to detect the presence of Profiles via scripts. See [Script Snippets](Script_Snippets "Script Snippets") for details.
* Do not sync players to the Virtual AI Module - they are handled separately by ALiVE.

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=Virtual_AI_System&oldid=2417](Virtual_AI_System)’

[Categories](Special_Categories "Special:Categories"):

* [ALiVE Modules](Category_ALiVE_Modules "Category:ALiVE Modules")
* [War Room](Category_War_Room "Category:War Room")