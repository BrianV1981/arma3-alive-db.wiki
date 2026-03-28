From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

## Contents

* [1 Copy an entire faction, including all units and groups, to use as a template for my new faction.](#Copy_an_entire_faction.2C_including_all_units_and_groups.2C_to_use_as_a_template_for_my_new_faction.)
* [2 Create a new loadout for a unit that spawns in my mission (e.g. ALiVE CQB Spawns).](#Create_a_new_loadout_for_a_unit_that_spawns_in_my_mission_.28e.g._ALiVE_CQB_Spawns.29.)
* [3 Create a new group configuration for a group spawned into my mission (e.g. by ALiVE Mil_Placement).](#Create_a_new_group_configuration_for_a_group_spawned_into_my_mission_.28e.g._by_ALiVE_Mil_Placement.29.)
* [4 Remove all the Anti Air units from all CSAT groups and units in my mission.](#Remove_all_the_Anti_Air_units_from_all_CSAT_groups_and_units_in_my_mission.)
* [5 Create a mixed group with units from CSAT, NATO and FIA just for shits and giggles.](#Create_a_mixed_group_with_units_from_CSAT.2C_NATO_and_FIA_just_for_shits_and_giggles.)
* [6 Create a whole new faction with my own selection of unit loadouts and groups.](#Create_a_whole_new_faction_with_my_own_selection_of_unit_loadouts_and_groups.)
* [7 Replace all the units in CSAT groups with hedgehogs.](#Replace_all_the_units_in_CSAT_groups_with_hedgehogs.)
* [8 Replace all helicopters in NATO Air groups with my favourite addon helicopter.](#Replace_all_helicopters_in_NATO_Air_groups_with_my_favourite_addon_helicopter.)

### Copy an entire faction, including all units and groups, to use as a template for my new faction.

1. First, open the Group Editor, select the faction to be copied and Import Units from Config.
2. Next, open the Faction Editor, select the faction to be copied and edit details.
3. Change the name/classname/side/flag and save.
4. Now edit your new faction as desired.

:   [![Onebit note.png](assets/Onebit_note.png)](File:Onebit_note.png) **Note:**  You will lose access to original faction for the duration of the session. Restart the mission to gain access to the original faction again.

### Create a new loadout for a unit that spawns in my mission (e.g. ALiVE CQB Spawns).

1. Open the Unit Editor and select the desired faction (e.g. CSAT - OPF_F).
2. If this is an existing addon, you may need to Import Units from Config.
3. Edit the loadout of units as desired.
4. Select the edited units and click Generate Config.
5. Paste the output into the addon autogen tool and pack as an addon pbo.

:   [![Onebit bad.png](assets/Onebit_bad.png)](File:Onebit_bad.png) **Note:** unit level overrides are not recommended. It is safer to make a copy of the whole faction and change the loadouts in the new custom faction.

### Create a new group configuration for a group spawned into my mission (e.g. by ALiVE Mil_Placement).

1. Open the Group Editor and select the desired faction (e.g. CSAT - OPF_F).
2. Create a new group and give it a name, category type and clasname.
3. Drag and drop units from the list on the left into the central group box.
4. Select the new group on the right and click Generate Config.
5. Paste the results into description.ext in your mission folder.

### Remove all the Anti Air units from all CSAT groups and units in my mission.

1. Open the Group Editor and select CSAT - OPF_F faction.
2. Go through each group and remove any AA units and vehicles.
3. Select all groups on the right and click Generate Config.
4. Paste the results into description.ext in your mission folder.

### Create a mixed group with units from CSAT, NATO and FIA just for shits and giggles.

1. Using the unit editor, select the faction you wish to change, click new and select a unit type from a different faction.
2. Open the group editor and pick the faction and group you want to mess with.
3. From the list on the left, select any unit and vehicle from the list and drag them to the group box in the centre. The Side is determined by the Faction, not the Unit.
4. Generate the config and paste the results into description.ext
5. How very cosmopolitan.

### Create a whole new faction with my own selection of unit loadouts and groups.

1. Follow the guide above!
2. For added fun times, try using the random loadout button in the armoury.

### Replace all the units in CSAT groups with hedgehogs.

1. Wildlife units are not supported by ALiVE ORBAT Creator.
2. Hedgehogs are an endangered species in Britain.
3. Please give generously to the Save the Hedgehog foundation.

### Replace all helicopters in NATO Air groups with my favourite addon helicopter.

1. Open the unit editor amd add a new vehicle with your favourite addon helicopter.
2. Open the NATO Air groups in the Group Editor.
3. Remove the vanilla units from the Group.
4. Add your favourite addon helicopter from the list of units.
5. Export the config and paste in description.ext (or pack as an addon if you wish).

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=Use_Cases&oldid=2254](Use_Cases)’

[Category](Special_Categories "Special:Categories"):

* [Factions](Category_Factions "Category:Factions")