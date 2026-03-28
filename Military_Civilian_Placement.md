From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

| Part of: | |
| --- | --- |
| |  |  | | --- | --- | |  | **[ALiVE Military](ALiVE_Military "ALiVE Military")** | | |
| Requirements: | Synced |
| |  |  | | --- | --- | |  | **[ALiVE OPCOM](OPCOM "OPCOM")** | |  |

## How It Works

The Military Civilian Placement module works almost identically to the Military Placement module but instead of purely military objectives it creates a list of civilian infrastructure targets such as Power Stations and Ports.

*Usage*: place the Military Civilian Placement module in the editor, select the desired Size, Weighting and Faction from the drop down.

Custom factions can be entered in the text box (separated by a comma). These will overwrite the default factions in the drop down. Custom units need to have groups properly configured for them to work with ALiVE. See [here](Supported_Factions "Supported Factions") for a list of factions that are known to work with ALiVE.

Objective Filters provide options to restrict objective clusters by size or relative importance, so for example it is possible to identify only large military bases and airfields as objectives, excluding smaller bunkers and watchtowers.

The Place Units drop down defines whether MCP will spawn units or only provide empty objectives for OPCOM to attack.

## TAOR & Blacklists

*Tactical Areas Of Responsibility* are a fundamental feature of Mil Civ Placement. They represent a zone or boundary area for which the commander is responsible. This does not mean the commander will never leave that zone to attack nearby opposition but his primary objectives will be inside the defined TAOR.

To restrict objectives to a user-defined TAOR, place a named area marker covering the chosen area and add it to the appropriate TAOR box in the module params. A good convention is to use the format TAOR_Faction_xx (e.g. TAOR_BLUE_1). Multiple areas can be listed separated by commas e.g. TAOR1, TAOR 2, TAORxx. Ensure the marker area covers at least one military establishment, otherwise Mil Placement will throw up an error.

*Blacklisted* areas will be ignored and can be defined using area markers with the name specified in the module params, for example BL_Faction_xx (e.g. BL_R_1). If TAOR and BL area markers overlap, Blacklist always takes precedence.

## Editor Notes

It is NOT possible to define custom start locations for MCP to spawn AI. Units always require some kind of building within their TAOR. If you want to populate an empty area of the map a good work around is to place high priority custom objectives so OPCOM immediately sends units to those locations after game start.

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=Military_Civilian_Placement&oldid=1318](Military_Civilian_Placement)’