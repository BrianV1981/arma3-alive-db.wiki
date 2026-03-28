From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

|  |  |
| --- | --- |
| [Icon sys rwg.png](File:Icon_sys_rwg.png) | **[ALiVE Player](ALiVE_Player "ALiVE Player")** |

## Contents

* [1 How It Works](#How_It_Works)
* [2 Commander Actions](#Commander_Actions)
  + [2.1 Personnel](#Personnel)
  + [2.2 Intel](#Intel)
  + [2.3 Logistics](#Logistics)
  + [2.4 Tasks](#Tasks)
  + [2.5 Operations](#Operations)
  + [2.6 Combat Support](#Combat_Support)
  + [2.7 Military Reports](#Military_Reports)

## How It Works

C2ISTAR provides a set of tools for the player to use for Command & Control as well as Intelligence, Surveillance, Target Acquisition and Reconnaissance functions.

[![](assets/200px-ComdActions.PNG)](File:ComdActions.PNG)

[![](/wiki/skins/common/images/magnify-clip.png)](File:ComdActions.PNG "Enlarge")

Access C2ISTAR via *Commander Actions* in the ALiVE Interaction menu

*Usage:* Place the C2ISTAR module in the editor. Do not sync it to anything. Players require a laser designator (by default) in their inventory to access the functions from the ALiVE Action Menu. The required item can be changed in the module settings, for example the *alive_tablet*, which can be found in a standard support crate.

**Note**: C2ISTAR Task generation depends on at least one opposing OPCOM and one placement module. Civilian assault tasks work best when a civ placement module exists.

## Commander Actions

### Personnel

[![](assets/200px-GrpMgr.PNG)](File:GrpMgr.PNG)

[![](/wiki/skins/common/images/magnify-clip.png)](File:GrpMgr.PNG "Enlarge")

Group Manager

The Personnel branch displays a Group Manager allowing players to join, leave and promote leaders of any AI Groups within spawn range (as defined in the Military Placement modules).

The Group Manager is arranged in two duplicate columns showing all friendly groups within spawn range of the player. Selecting a Group Name in the first column and an individual unit in the second column will present contextual options at the bottom. You can also show details of weapons and ammo equipped or display the group's location on the map.

### Intel

[![](assets/200px-AIComdObj.PNG)](File:AIComdObj.PNG)

[![](/wiki/skins/common/images/magnify-clip.png)](File:AIComdObj.PNG "Enlarge")

Command Tablet displaying AI Commander's current battle plan

There are two types of intel available to player commanders in conventional (non-asymmetric) operations. Operational intel shows the current situation for commanders only and global intel is displayed on the main map for all players. In asymmetric environments, players can also gather Human Intel (HUMINT) by talking to civilians.

* *Operations Tablet:* Operational Intel can be accessed via the Command Tablet and will display the current objectives of AI Commanders or the location of units on the map. The Intel can be restricted to Side or Faction only in the module options.

* *IMINT:* Image Intelligence can be gathered from any airborne asset equipped with suitable optics, including Combat Support units. Accessed via the Intel menu on the Command Tablet, select Imagery and choose the asset and a location to view.

* *Map Intel* is global intel generated from enemy sightings and contacts from other friendly units. This intel decays rapidly and markers will fade out over time. *Coverage* can be used to simulate the accuracy and frequency that intel is received. *Friendly Coverage* is effectively a BLUFOR tracker that shows locations of all friendly units.

* *Military Map Sectors* will highlight sectors of the map where there has been recent military activity. *Player Map Sectors* does the same but for player activity only.

*TRACE* - Threat Risk And Control Enhancement (TRACE) overlays a 50x50 marker layer on built up areas that indicates areas of potential (not actual) enemy presence. These will be cleared (turn green) as players check them and turn red if enemy subsequently visit the area. Note that is is not a **military intelligence** overlay as it does not indicate known or suspected enemy activity.

**Objective-State Color Key**

Unassigned - white

Idle - yellow

Reserve - green

Defend - blue

Attack - red

Captured means your forces have taken control of that objective.

Occupied means your forces have garrisoned that objective.

Green box with a question mark - enemy forces sighted in the area

### Logistics

[![](assets/200px-Player_resupply.png)](File:Player_resupply.png)

[![](/wiki/skins/common/images/magnify-clip.png)](File:Player_resupply.png "Enlarge")

Player Combat Logistics Dialogue

The Logistics branch provides player access to the AI Commander's [Military Logistics](Military_Logistics "Military Logistics") supply chain, allowing player commanders to demand replacement vehicles and personnel from the global force pool. It is distinct from [Player Logistics Support](Logistics_Support "Logistics Support"), which is a simple lift & shift utility for moving and persisting objects.

The Player Combat Logistics module provides a dialogue for players to request new vehicles, weapons, defence stores and AI teams from the same [Military Logistics](Military_Logistics "Military Logistics") force pool as AI Commanders. It therefore requires some military forces with a suitable objective (i.e. one of the Placement modules), with an AI Commander and log support (the [Military Logistics](Military_Logistics "Military Logistics") module synced to AI Commander). Players must be in the same *faction* as the Virtual AI Commander and his Military Logistics to be able to call for supplies in the first place. However, it is possible to set the Player Combat Logistics options to call supplies from any factions on the same *side*. If players hog all the limited resources for your side, the AI Commander will not be able to resupply, severely impacting his ability to win the war!

*Usage:* Place the Player Resupply module in the editor. Do not sync it to anything. Players require a Laser Designator in their inventory to access Logistics from the Commander Actions in the ALiVE Action Menu (the required item can be changed in the module settings). Open the dialogue and choose the desired replen demand and select the Drop Off point on the map display.

*Blacklist/Whitelist:* Editors can choose to create a blacklist or whitelist of objects to display in the Logistics dialogue.

The resupply options are context sensitive pick lists, so for example you will not be able to air drop a tank!

* Air Drop: simulates a parachute drop of stores or troops. Air drops have a limited capacity but are tactically the safest means for delivering equipment. Be aware that para drops are subject to wind!

* Heli/VTOL Insertion: transport helicopters will move from the current [Military Logistics](Military_Logistics "Military Logistics") Insertion Point to the requested drop off point. Helicopters have very limited capacity but are a fast and accurate means of insertion. They have the capacity to carry troops or sling load light vehicles. This is also the only method of delivering new rotary wing aircraft. Supplies that fit inside the helicopter will need to be unloaded using [Player Logistics](Logistics_Support "Logistics Support"). Turn on the actions in the ALiVE Player Options menu. Anything bigger will be placed in a crate and sling loaded. Items will need to be unloaded from the crate.

* Convoy: road convoys have a huge capacity to move equipment and are the only way to deliver the heaviest vehicles. However, they are vulnerable to interdiction and supply lines must kept clear.

Reinforcements: select an AI reinforcement group or individual in the current payload to set the behaviour on arrival. Options are:

1. Join Player Group - the units will move to the group leader.
2. Static Defence - units will take up positions in buildings or nearby static defences.
3. Reinforce - units will be assigned to OPCOM and await tasking.

### Tasks

The Task Manager enables player commanders to create missions and tasks or choose to have the system autogenerate missions and tasks for one or more sides. The task manager can optionally be set to persist tasks between sessions on the **[ALiVE Database](Database "Database")** (requires a War Room account). Access the Task Manager via the Commander Actions menu. Tasks markers will appear on the map and in the player tasks section in the map briefing area.There are three task types:

1. **Create Task:** manually created tasks can be assigned to a side, group or individual players. This will simply place a task marker on the map and will need to be manually updated when completed or failed. Parent tasks can be selected to build a mission with a number of associated sub tasks.
2. **Generate Task:** will automatically find a suitable task and location based on the chosen criteria and the current tactical situation. This is useful if players want to carry out a specific task in support of OPCOM.
3. **Autogenerate Task for my side:** will continuously generate missions and sub tasks for players in support of OPCOM as the tactical situation changes. These tasks may still be manually edited if required.

**Note**: Tasks must be assigned and active for them to be completed.

### Operations

[![](assets/200px-OpsTab_WP.PNG)](File:OpsTab_WP.PNG)

[![](/wiki/skins/common/images/magnify-clip.png)](File:OpsTab_WP.PNG "Enlarge")

Take control of AI Groups via the Operations Tablet

The Operations branch gives player commanders the ability to directly influence the battle at the operational level by taking over control of AI groups within spawn range from the AI Commander and manually issuing waypoints and orders. Players can spectate from the group leader's helmet cam or opt to instantly teleport to the location and join the group.

Once a group runs out of waypoints it will go static and after a short period of inactivity will be reassigned to the AI Commander for further tasking. There is an option to lock a unit out of AI Command & Control completely.

### Combat Support

[Combat Support](Combat_Support "Combat Support") provides access to Combat Support and Combat Service Support elements including Close Air Support, Offensive Support and battlefield transport. Details of how to set this up are on the [Combat Support](Combat_Support "Combat Support") page.

### Military Reports

[![](assets/200px-SPOTREP.PNG)](File:SPOTREP.PNG)

[![](/wiki/skins/common/images/magnify-clip.png)](File:SPOTREP.PNG "Enlarge")

Advanced Markers & SPOTREP

ALiVE's Tactical Reporting suite includes support for Spot Reports (such as SALTA and SALUTE reports), Situation Reports and Patrol Reports. The more military minded will note that these reports have been customised from the NATO standard to increase accessibility. Reports are recorded in the Map Notes section with a reference marker on the map.

**Advanced Markers & SPOTREPs:** APP6a military markers can be placed by Ctrl-Left Clicking on the map screen. Checking the SPOTREP box will open a sub menu to add a hasty SALTA report (Situation, Activity, Location, Time, Friendly Action). Ctrl-Right Click the marker to delete it.

[![](assets/200px-SITREP.PNG)](File:SITREP.PNG)

[![](/wiki/skins/common/images/magnify-clip.png)](File:SITREP.PNG "Enlarge")

Situation Report

**Send SITREP** from the ALiVE Interaction menu. These should be posted periodically throughout the course of an operation. Unit SOP's vary but typically SITREPs are sent to HQ every 15 mins when in contact or every hour when out of contact. A SITREP covering recent activity should always be sent after a task has been completed.

**Send PATROLREP** from the ALiVE Interaction menu. Patrol Reports are typically sent on returning to base after the completion of a patrol and may summarise information from a number of SITREPs and SPOTREPs (these can be cross referenced in the PATROLREP).

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=Command_%26_Control&oldid=2639](Command_&_Control)’

[Category](Special_Categories "Special:Categories"):

* [ALiVE Modules](Category_ALiVE_Modules "Category:ALiVE Modules")