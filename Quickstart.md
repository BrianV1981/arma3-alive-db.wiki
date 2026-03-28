From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

## Contents

* [1 Getting Started](#Getting_Started)
  + [1.1 Core Modules](#Core_Modules)
  + [1.2 BLUFOR](#BLUFOR)
  + [1.3 OPFOR](#OPFOR)
  + [1.4 Start the Invasion](#Start_the_Invasion)

## Getting Started

[![](assets/180px-ALiVESchematic.jpg)](File:ALiVESchematic.jpg)

[![](/wiki/skins/common/images/magnify-clip.png)](File:ALiVESchematic.jpg "Enlarge")

Module Schematic, many thanks to Mazza.

Follow these steps to create a simple mission with ALiVE. In this scenario the OPFOR will be occupying the whole island while BLUFOR will start at a small base and move out to seize objectives.

NOTE: If you want to add any friendly AI units or player vehicles you need to make sure they don't get 'Virtualized' by ALiVE. You can do this by syncing them to the Virtual AI System Module and selecting 'Virtualize All Editor Units Except Synced Units' in the module settings.

### Core Modules

To begin with, place the Core modules. These should not be synced to anything.

1. Place an [ALIVE (Required)](ALiVE_(Required) "ALiVE (Required)") module
2. Place an [Virtual AI System](Virtual_AI_System "Virtual AI System") module
3. Place a [Player Options](ALiVE_Player "ALiVE Player") module

### BLUFOR

Next, we'll set up a base for BLUFOR. The AI need a base to start from so make sure there is some type of military building within the marker area, such as a barracks or compound.

1. Place at least one playable unit on the map
2. Place a circular area marker covering a military compound on the map and name it BLUFOR_1
3. Place a [Military Placement (Military Objectives)](Military_Placement_(Military_Objectives) "Military Placement (Military Objectives)") module in your BLUFOR base, choose the desired options (e.g. light infantry, company strength) and faction and add the marker zone name to the TAOR box (type in BLUFOR_1)
4. Place a [Military AI Commander](Military_AI_Commander "Military AI Commander") module for BLUFOR and select Invasion mode in the options
5. Sync(R-CLick > Connect > Sync to) the BLUFOR Mil Placement module to your BLUFOR AI Commander module

### OPFOR

Now add some OPFOR occupying the rest of the map

1. Place a second [Military Placement (Military Objectives)](Military_Placement_(Military_Objectives) "Military Placement (Military Objectives)") module, select desired options (e.g. Light Inf, Battalion Strength) and an OPFOR faction. Type the name of the BLUFOR base marker into the Blacklist box (BLUFOR_1)
2. Place a [Military Placement (Civilian Objectives)](Military_Placement_(Civilian_Objectives) "Military Placement (Civilian Objectives)") module and select desired options. Once again, type the name of the BLUFOR base marker into the Blacklist box (BLUFOR_1)
3. Place an [Military AI Commander](Military_AI_Commander "Military AI Commander") module, set it to OPFOR and select Occupy mode
4. Sync the OPFOR Mil Placement and Civ Placement modules to your OPFOR AI Commander module
5. Place a [Military CQB](CQB "CQB") module, set the OPFOR faction and sync it to the [Military Placement (Civilian Objectives)](Military_Placement_(Civilian_Objectives) "Military Placement (Civilian Objectives)")

### Start the Invasion

1. Finally, sync the BLUFOR AI Commander module to the both OPFOR Mil Placement and Civ Placement modules
2. Save and play!

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=Quickstart&oldid=2094](Quickstart)’

[Category](Special_Categories "Special:Categories"):

* [Tutorials](Category_Tutorials "Category:Tutorials")