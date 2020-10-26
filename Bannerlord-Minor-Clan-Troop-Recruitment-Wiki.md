# Custom Merc Pool
On first loads of the mod a folder should be created at 
```text
C:\Users\*currentUser\Documents\Mount and Blade II Bannerlord\Configs\ModSettings\MinorClanTroopRecruitment\CustomOptions
```
Inside of this CustomOptions folder are 4 json files that can be customized, deleted or used as an example.\
Any additional json files added to this folder will appear as a selectable option in the options menu's dropdown.\
Addition or removal of json files from this folder will possibly affect the currently selected option, so do verify you have the option you would like selected next time you launch the game.\
These custom files are json format. Here is an example of a input with all possible properties:
```text
[
   {
        "TroopCharacterId" : "ghilman_tier_1",
        "Towns" : ["Diathma"],
        "Cultures" : ["aserai", "vlandia"],
        "Global" : true,
        "CustomCost" : true,
        "Cost" : 50
    },
    ... additional {} inputs
]
```
## TroopCharacterId
This is required for all entries. Ids can be found from in 
```text
﻿C:\Program Files (x86)\Steam\steamapps\common\Mount & Blade II Bannerlord\Modules\SandBoxCore\ModuleData\spnpccharacters.xml
```
In the spnpccharacters.xml NPC are tagged as NPCCharacter and have an id assigned to them. That is the id that is needed for TroopCharacterId property

## Location
Location is divided into three options.

### Global
This can be set to true or false but defaults to false when absent
```text
[
    { 
        "TroopCharacterId": "imperial_recruit",
        "Global": true
    }
]
```
This would result in imperial recruits being spawned in any tavern in Calradia.

### Town
Specifies individual towns capable of having this troop spawn.
```text
[
    { 
        "TroopCharacterId": "imperial_recruit",
        "Towns": ["Tyal", "Diathma]
    }
]
```
Results in imperial recruits being a possible spawn at both Tyal and Diathma taverns.

### Culture
Name of a culture in which all towns of that culture are capable of spawning the troop.
```text
[
    { 
        "TroopCharacterId": "imperial_recruit",
        "Cultures": ["aserai","sturgia"]
    }
]
```
Results in imperial recruits being able to spawn in any aserai or sturgia town.

### Location Priority
Global takes presidence over town or culture, but when culture and town are both present they will combine.
```text
[
    { 
        "TroopCharacterId": "imperial_recruit",
        "Towns": ["Tyal", "Diathma],
        "Cultures": ["aserai","sturgia"]
    }
]
```
This would result in all of the aserai and sturgia towns plus Diathma are capable of spawning imperial recruits.\
Tyal can be removed from towns as it is covered by the culture sturgia being present.
 
## CustomCost & Cost
This is entirely optional.\
CustomCost can be set to true or false but defaults to false when absent.\
Cost is the new price this unit will use if CustomCost is set to true.
```text
[
    {
        "TroopCharacterId" : "ghilman_tier_1",
        "Global": true,
        "CustomCost": true
    },
    {
        "TroopCharacterId" : "ghilman_tier_1",
        "Global": true,
        "CustomCost": true,
        "Cost": 500
    },
    {
        "TroopCharacterId" : "ghilman_tier_1",
        "Towns": ["Tyal"]
    }
]
```
This makes the base ghilman, the Koleman, capable of spawning anywhere and the cost will either be 500 or 0. Except in Tyal where it also has a chance to be their default game price.

# Custom Merc Pool Errors and Warnings
Invalid customData should not cause bannerlord to crash (Unless the json file is invalid, like a brace {} wasn't closed or a missing comma)\
Instead a warning and possibly an interruption should occur.\
Interrupts cause the mod's setup process to stop as is. Meaning if you have 5 troops but the third one interrupts then the first two will still spawn in game. Although the remain three will be missing and you should see a warning in the information window about what went wrong.

## Missing json file
``` text
Warning: Interrupting Custom Mercenary Setup
Reason: CustomB.json was not found in mod's ModuleData
```
Either CustomB.json was moved or had its name changed.

## No TroopCharacterId
``` text
Warning: Interrupting Custom Mercenary Setup
Reason: No TroopCharacterId present.
```
Means the TroopCharacterId is absent from one of the customdata subobjects
``` text
[
	{
		"Global": true,
		"CustomCost": true,
		"Cost": 50
	}
]
```
This json would cause this error

## InvalidId
``` text
Warning: Interrupting Custom Mercenary Setup
Reason: No TroopCharacter with id: invalidID was found.
```
The given Id for TroopCharacterId does not correspond to a npc in the games loaded characterObjects. 
``` text
[
	{
		"TroopCharacterId" : "invalidID",
    		"Global" : true
	}
]
```

## No Town Listed
``` text
Warning: No Towns listed for troop entry with id: "imperial_archer"
```
An entry with TroopCharacterId of "imperial_archer" is missing any town info, either global, culture or towns.\
This does not inturrupt the setup process. That troop has no place to spawn, so never will.
``` text
[
	{
    		"TroopCharacterId" : "imperial_archer"
	}
]
```