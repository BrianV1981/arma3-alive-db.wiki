From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

## Contents

* [1 Does this comply with addon licences?](#Does_this_comply_with_addon_licences.3F)
* [2 Can I permanently change an existing addon?](#Can_I_permanently_change_an_existing_addon.3F)
* [3 Using ORBAT Creator with ALiVE](#Using_ORBAT_Creator_with_ALiVE)
* [4 Can I use ORBAT Creator without ALiVE?](#Can_I_use_ORBAT_Creator_without_ALiVE.3F)
* [5 I’ve just created a new faction and there are no units for me to select in the create unit menu?](#I.E2.80.99ve_just_created_a_new_faction_and_there_are_no_units_for_me_to_select_in_the_create_unit_menu.3F)
* [6 My favorite faction is incompatible with ALiVE, can I fix this with the Orbat Creator?](#My_favorite_faction_is_incompatible_with_ALiVE.2C_can_I_fix_this_with_the_Orbat_Creator.3F)

#### Does this comply with addon licences?

A custom configuration of unit loadouts and group structures does not constitute a material change to the content of a mod. The original addon pbo is untouched and must be run as a dependency for any custom config. If in doubt, contact the modding team responsible for the addon in question and check their licence terms.
What is Unit Inheritance?
In the Unit Editor, when you create a new unit you must inherit from an existing one. The new unit inherits the Side and Faction, and will start with the same equipment as the original. You can then change the equipment of the new unit and in turn, use that as a template for any further units you want to create. In this way you can quickly build several custom units using similar equipment. Equipment changes to the original parent unit will not carry forward automatically. However, any changes to Side or Faction will automatically update all of that faction’s units and any groups of which they are a member.

#### Can I permanently change an existing addon?

Completely overwriting existing addon units (such as CSAT units) is not possible. The ORBAT Creator does not make any changes to the addon pbo itself. It is simply creating a reference to the addon and overlaying a different configuration.

You can create variations of existing units by loading them in the Unit Editor, changing the loadout and packing the config code into an addon, which you can run every time you start your game. Any groups containing these units will automatically be updated to include the new variation.

This is known as a unit level override and is generally not recommended as it is very unsafe and prone to breaking and bugs. It is better to create a complete copy of the faction, call it something unique and then make changes to your new custom faction.

#### Using ORBAT Creator with ALiVE

New or customised Group Configs for a faction will be used by ALiVE Mil_Placement modules.

CQB and Civ Pop modules use individual units, which will include both your customised units and the ones in the original addon pbo if the faction name is the same. To force CQB and Civ Pop to use a specific set of units, you must create a custom faction, pack it into a pbo and run it as an addon. You can then put the new faction classname in the force faction box in the respective ALiVE modules.

#### Can I use ORBAT Creator without ALiVE?

The ORBAT Creator tool itself requires @ALiVE.
Running Faction and Group configs at the mission level via description.ext requires @ALiVE.
A faction/group/unit config packed into a pbo and run as an addon does not require @ALiVE.

#### I’ve just created a new faction and there are no units for me to select in the create unit menu?

1. New factions do not have any units defined so you need to inherit from an existing addon.
2. Select an existing addon unit (e.g. BLU_F - NATO Rifleman) and edit the details.
3. Change the name/classname and save.
4. You can now use this as the template for all other units in your faction.

#### My favorite faction is incompatible with ALiVE, can I fix this with the Orbat Creator?

1. Yes! You can create a faction override for all or part of the faction, which includes groups compatible with ALiVE.
2. In the Faction Editor, check the group tree to see if the ALiVE Detecteron™ has detected any incompatible groups.
3. Open any incompatible groups in the Group Editor and change their details so they are categorised correctly.
4. If no groups exist in a category, you can build a new group using existing units from the list on the left.
5. When you are satisfied that the group tree in the Faction Editor is looking good, go to the Group Editor and Generate Config code. This code can either be pasted into the description.ext of your mission or packed as a pbo to run as an addon override.

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=Fequently_Asked_Questions&oldid=2255](Fequently_Asked_Questions)’

[Category](Special_Categories "Special:Categories"):

* [Factions](Category_Factions "Category:Factions")