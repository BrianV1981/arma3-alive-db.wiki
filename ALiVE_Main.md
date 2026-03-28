From ALiVE Wiki

Jump to: [navigation](#mw-navigation), [search](#p-search)

|  |  |
| --- | --- |
|  | **[ALiVE Systems](ALiVE_Systems "ALiVE Systems")** |

## How It Works

The main ALiVE module is required to make ALiVE work. It also includes settings for the built in Garbage Collector and options to enable saving in Single Player missions.

*Usage:* Simply place ALiVE (Required) in the editor and choose the settings as desired. Do not sync it to anything.

## Optional Parameters

* *ALiVE Versioning:* this will output a warning if players attempt to join a server with a different version of ALiVE. Optionally, editors can set it to Kick players as well.

* *Enable SP Save:* Saving in Single Player is disabled by default, as the large amount of data in an ALiVE game can cause the client to crash on saving. Enable at your own risk!

* *Garbage Collector:* the cycle time and lower threshold for when GC kicks in can be set here.

* *GC Exclude:* add classnames of objects to exclude completely from the GC. It is also possible to exclude objects by syncing them to the ALiVE module or placing *this setvariable ["ALiVE_SYS_GC_IGNORE",true]* in the init line.

Retrieved from ‘[http://alivemod.com/wiki/index.php?title=ALiVE_Main&oldid=1433](ALiVE_Main)’