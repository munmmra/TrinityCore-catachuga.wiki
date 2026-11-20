Data base
# auth
# characters
# hotfixes
# world
<details>
<summary>Click to view</summary>

## access_requirement
<details>
<summary>Click to view</summary>
Description<br>
This table contains the access requirements to enter an instance.<br>

nota: esta tabla esta tiene la estructura de [Master](https://trinitycore.info/database/master/world/access_requirement)

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `mapId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `difficulty` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `level_min` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `level_max` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `item` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `item2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `quest_done_A` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `quest_done_H` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `completed_achievement` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `heroic_exclusive` | tinyint(1) |  |  | YES | 0 |  |  |
| `comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `mapId`
MapID of the map which should have access requirements<br>
References to: [Map.db2](https://wago.tools/db2/Map) 

#### `difficulty`
Difficulty id of the access requirement<br>
References to: [Difficulty.db2](https://wago.tools/db2/Difficulty)

#### `level_min`
The minimum level that you must be in order to enter the instance.

#### `level_max`
The maximum level that you can be in order to enter the instance.

#### `item`
An [item](https://wago.tools/db2/itemsparse) that you must have in your inventory to enter the instance. This item can not be in the bank.

#### `item2`
A second [item](https://wago.tools/db2/itemsparse) that you must have in your inventory to enter the instance. This item can not be in the bank.

#### `quest_done_A`
A [quest](#quest_template) that you must have completed. This field is only for alliance.

#### `quest_done_H`
A [quest](#quest_template) that you must have completed. This field is only for horde.

#### `completed_achievement`
An [achievement](https://wago.tools/db2/achievement) that must be completed by the player to enter an instance.

#### `heroic_exclusive`
todo: poner descripcion<br>
este campo no esta en la wiki de [Master](https://trinitycore.info/database/master/world/access_requirement)
 ni de [3.3.5 ](https://trinitycore.info/database/335/world/access_requirement)

#### `comment`
This field is for any comment you want to make about the requirements. It is arbitrary text.

</details>

</details>

## achievement_criteria_data
<details>
<summary>Click to view</summary>
Description<br>
This table contains the data that a player needs to obtain / complete in order to receive a given achievement.<br>
nota: esta tabla tiene la estructura de [3.3.5 ](https://trinitycore.info/database/335/world/access_requirement)

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `criteria_id` | int(11) |  | PRI | NO | NULL |  |  |
| `type` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `value1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `value2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `criteria_id`
This is the [AchievementCriteria ID.](https://trinitycore.info/files/DBC/335/achievement_criteria#id-alt)<br>
nota: usa infromacion del archivo Achievement_Criteria.dbc, por lo que es posible que no loutilice el cor tcpp<br>
todo: investigar

#### `type`
Depending on this value, it will determine how value1 and value2 are used.
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_NONE (0)</summary>

|value1|value2|
| :-- | :-- |
| 0 | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_CREATURE (1)</summary>

|value1|value2|
| :-- | :-- |
| [creature_template.entry](#creature_template) | 0|

</details>

<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_PLAYER_CLASS_RACE (2)</summary>

|value1|value2|
| :-- | :-- |
| [ChrClass ID](https://trinitycore.info/files/DBC/335/chrclasses#id-alt) | [ChrRace ID](https://trinitycore.info/files/DBC/335/chrraces#id-alt) |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_PLAYER_LESS_HEALTH (3)</summary>

|value1|value2|
| :-- | :-- |
| The percentage of health that the target must reach | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_PLAYER_DEAD (4) </summary>

|value1|value2|
| :-- | :-- |
| own_team (0, 1) | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_AURA (5) </summary>

|value1|value2|
| :-- | :-- |
| The [Spell ID](https://trinitycore.info/files/DBC/335/spell#id-alt) | Effect Index of the aura |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_AREA (6) </summary>

|value1|value2|
| :-- | :-- |
| [AreaTable ID](https://trinitycore.info/files/DBC/335/areatable#id-alt) | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_AURA (7) </summary>

|value1|value2|
| :-- | :-- |
| The [Spell ID](https://trinitycore.info/files/DBC/335/spell#id-alt) of the aura that must be on the target | Effect Index of the aura |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_VALUE (8) </summary>

|value1|value2|
| :-- | :-- |
| Value to compare needed to attain achievement | [enum ComparisonType](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/common/Utilities/Util.h#L505-L513) |

value2: options
| ID | Form | Name | Comment|
| :--- | :--- | :--- | :--- |
| 0 | == | COMP_TYPE_EQ	| amount must be equal to value1 |
| 1	| > | COMP_TYPE_HIGH | amount must be higher than value1 |
| 2	| < | COMP_TYPE_LOW | amount must be lower than value1 |
| 3	| >= | COMP_TYPE_HIGH_EQ | amount must be higher or equal to value1 |
| 4	| <= | COMP_TYPE_LOW_EQ | amount must be lower or equal to value1 |


</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_LEVEL (9) </summary>

|value1|value2|
| :-- | :-- |
| The minimum level of the target. | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_GENDER (10) </summary>

|value1|value2|
| :-- | :-- |
| [enum Gender] | 0 |

value1: options
| ID | Name |
| :-- | :-- |
| 0 | GENDER_MALE |
| 1 | GENDER_FEMALE |
| 2 | GENDER_NONE |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_SCRIPT (11) </summary>

|value1|value2|
| :-- | :-- |
| 0 | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_MAP_DIFFICULTY (12) </summary>

|value1|value2|
| :-- | :-- |
| [enum Difficulty] | 0 |

value1: options
| Value | Name |
| :-- | :-- |
| 0 | RAID_DIFFICULTY_10MAN_NORMAL / DUNGEON_DIFFICULTY_NORMAL / REGULAR_DIFFICULTY |
| 1 | RAID_DIFFICULTY_25MAN_NORMAL / DUNGEON_DIFFICULTY_HEROIC |
| 2 | RAID_DIFFICULTY_10MAN_HEROIC |
| 3 | RAID_DIFFICULTY_25MAN_HEROIC |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_MAP_PLAYER_COUNT (13) </summary>

|value1|value2|
| :-- | :-- |
| count | 0 |

"with less than %u people in the zone"

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_T_TEAM (14) </summary>

|value1|value2|
| :-- | :-- |
| The target must be on this team: [enum Team ](https://github.com/TrinityCore/TrinityCore/blob/e490cad2b0cb538c554006a7a8842b39f7ca143e/src/server/shared/SharedDefines.h#L851-L861) (a [Faction ID](https://trinitycore.info/files/DBC/335/faction#id)) | 0 |

value1: options
| ID | Name |
| :-- | :-- |
| 67 | HORDE |
| 469 | ALLIANCE |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_DRUNK (15) </summary>

|value1|value2|
| :-- | :-- |
| How drunk the player must be: [enum DrunkenState](https://github.com/TrinityCore/TrinityCore/blob/d7329e3d3a713404d8ecbd91ae5f988fd143b793/src/server/game/Entities/Player/Player.h#L334-L340) | 0 |

value1: options 
| ID | Name |
| :-- | :-- |
| 0 | DRUNKEN_SOBER|
| 1	| DRUNKEN_TIPSY|
| 2	| DRUNKEN_DRUNK|
| 3 | DRUNKEN_SMASHED|

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_HOLIDAY (16) </summary>

|value1|value2|
| :-- | :-- |
| [Holiday ID.](https://trinitycore.info/files/DBC/335/holidays#id-alt) Must be an active holiday | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_BG_LOSS_TEAM_SCORE (17) </summary>

|value1|value2|
| :-- | :-- |
| min. score | max. score |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_INSTANCE_SCRIPT (18) </summary>

|value1|value2|
| :-- | :-- |
| 0 |0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_EQUIPPED_ITEM (19) </summary>

|value1|value2|
| :-- | :-- |
| [item_template.ItemLevel](https://trinitycore.info/database/335/world/item_template#itemlevel) | [item_template.Quality](https://trinitycore.info/database/335/world/item_template#quality) |

for equipped item in slot to check item level and quality<br>
nota: la tabla item_template no esta en tcpp

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_MAP_ID (20) </summary>

|value1|value2|
| :-- | :-- |
| Player must be on [Map ID](https://trinitycore.info/files/DBC/335/map#id-alt) | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_PLAYER_CLASS_RACE (21) </summary>

|value1|value2|
| :-- | :-- |
| [ChrClass ID](https://trinitycore.info/files/DBC/335/chrclasses#id-alt) | [ChrRace ID](https://trinitycore.info/files/DBC/335/chrraces#id-alt) |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_NTH_BIRTHDAY (22) </summary>

|value1|value2|
| :-- | :-- |
| N | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_KNOWN_TITLE (23) </summary>

|value1|value2|
| :-- | :-- |
| [CharTitle ID](https://trinitycore.info/files/DBC/335/chartitles#id-alt) | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_GAME_EVENT (24) </summary>

|value1|value2|
| :-- | :-- |
| [game_event.eventEntry](#game_event) | 0 |

</details>
<details><summary>ACHIEVEMENT_CRITERIA_DATA_TYPE_S_ITEM_QUALITY (25) </summary>

|value1|value2|
| :-- | :-- |
| [item_template.Quality](https://trinitycore.info/database/335/world/item_template#quality) | 0 |

nota: la tabla item_template no esta en tcpp
</details>

#### `ScriptName`
Aquí va la descripción...

</details>


</details>

## achievement_dbc
<details>
<summary>Click to view</summary>
Description<br>
Stores achievement data that is missing in [Achievement.dbc](https://trinitycore.info/files/DBC/335/achievement) file.<br>
todo: investigar utilidad

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `requiredFaction` | int(11) |  |  | NO | -1 |  |  |
| `mapID` | int(11) |  |  | NO | -1 |  |  |
| `points` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `count` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `refAchievement` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
[AchievementCriteria AchievementID](https://trinitycore.info/files/DBC/335/achievement_criteria#achievementid)
#### `requiredFaction`
* Both: -1
* Horde: 0
* Alliance: 1

#### `mapID`
Player must be on that map to be allowed criteria updates. (-1 if not set)

#### `points`
Achievement points awarded for completing the achievement, has no use serverside.

#### `flags`
[enum AchievementFlags](https://github.com/TrinityCore/TrinityCore/blob/38354c43a69b1241cba122208fc548b509b85126/src/server/shared/DataStores/DBCEnums.h#L80-L92)

| Value | Flag | Name | Comment |
| :-- | :-- | :-- | :-- |
| 1 | 0x0001 | ACHIEVEMENT_FLAG_COUNTER | Just count statistic (never stop and complete) |
| 2	| 0x0002 | ACHIEVEMENT_FLAG_HIDDEN | Not sent to client - internal use only |
| 4	| 0x0004 | ACHIEVEMENT_FLAG_STORE_MAX_VALUE | Store only max value? used only in "Reach level xx" |
| 8	| 0x0008 | ACHIEVEMENT_FLAG_SUMM | Use summ criteria value from all requirements (and calculate max value) |
| 16 | 0x0010 |	ACHIEVEMENT_FLAG_MAX_USED | Show max criteria (and calculate max value ??) |
| 32 | 0x0020 |	ACHIEVEMENT_FLAG_REQ_COUNT | Use not zero req count (and calculate max value) |
| 64 | 0x0040 |	ACHIEVEMENT_FLAG_AVERAGE | Show as average value (value / time_in_days) depend from other flag (by def use last criteria value) |
| 128 |	0x0080 | ACHIEVEMENT_FLAG_BAR | Show as progress bar (value / max vale) depend from other flag (by def use last criteria value) |
| 256 |	0x0100 | ACHIEVEMENT_FLAG_REALM_FIRST_REACH | |	
| 512 |	0x0200 | ACHIEVEMENT_FLAG_REALM_FIRST_KILL | |

#### `count`
Should always be 1.

#### `refAchievement`
Should always be 0.

</details>


</details>

## achievement_reward
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `TitleA` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `TitleH` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Sender` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Subject` | varchar(255) |  |  | YES | NULL |  |  |
| `Text` | text |  |  | YES | NULL |  |  |
| `MailTemplateID` | int(10) unsigned | unsigned |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
ID from [Achievement.db2.](https://wago.tools/db2/achievement)

#### `TitleA`
This is the ID of the title for Aliance from [CharTitles.db2](https://wago.tools/db2/chartitles) if the achievement rewards a title.

#### `TitleH`
This is the ID of the title for Horde from [CharTitles.db2](https://wago.tools/db2/chartitles) if the achievement rewards a title.

#### `ItemID`
This is the [item](https://wago.tools/db2/itemsparse) that you get if the achievement rewards an item. You will get this item in the mail.

#### `Sender`
This is the sender of the mail that you receive.

#### `Subject`
This is the subject of the mail that you receive.

#### `Text`
This is the text of the body of that mail that you receive.<br>
nota: en [master](https://trinitycore.info/database/master/world/achievement_reward) y en [3.3.5a](https://trinitycore.info/database/335/world/achievement_reward) este campo se llama "Body"

#### `MailTemplateID`
This is Id of MailTemplate from {MailTemplate.db2](https://wago.tools/db2/mailtemplate) of that mail that you receive. Subject and Text must be empty. They are read from db2 file.

</details>


</details>

## achievement_reward_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Subject` | text |  |  | YES | NULL |  |  |
| `Text` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
ID from [Achievement.db2](https://wago.tools/db2/achievement)

#### `Locale`
[Localization:](https://trinitycore.info/how-to/localization)

| Locale | Name |
| :-- | :-- |
| koKR | Korean |
| frFR | French |
| deDE | German |
| zhCN | Chinese (Simplified) |
| zhTW | Chinese (Traditional) |
| esES | Spanish (EU) |
| esMX | Spanish (Latin American) |
| ruRU | Russian |
| ptBR | Portuguese |
| itIT | Italian |

#### `Subject`
This is the subject of the mail that you receive.

#### `Text`
This is the text of the body of that mail that you receive.<br>
nota: en [master](https://trinitycore.info/database/master/world/achievement_reward) y en [3.3.5a](https://trinitycore.info/database/335/world/achievement_reward) este campo se llama "Body"

</details>


</details>

## archaeology_projects
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | smallint(5) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Branch` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `Rarity` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `ReqSkill` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `Fragments` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `Keystone` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `Spell` | int(10) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Branch`
Aquí va la descripción...

#### `Rarity`
Aquí va la descripción...

#### `ReqSkill`
Aquí va la descripción...

#### `Fragments`
Aquí va la descripción...

#### `Keystone`
Aquí va la descripción...

#### `Spell`
Aquí va la descripción...

</details>


</details>

## archaeology_sites
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `MapId` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `QuestPOI` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `ReqSkill` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `MinLevel` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `GameobjectEntry` | int(10) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `MapId`
Aquí va la descripción...

#### `QuestPOI`
Aquí va la descripción...

#### `ReqSkill`
Aquí va la descripción...

#### `MinLevel`
Aquí va la descripción...

#### `GameobjectEntry`
Aquí va la descripción...

</details>


</details>

## areatrigger_involvedrelation
<details>
<summary>Click to view</summary>
Description<br>
Enable a trigger to finish one condition of a quest (explore)<br>

[If there is a record in the table for a quest, then the quest will not be completed until the player activates this areatriger. The quest is not necessarily finished after that, but that one condition of the quest is satisfied. If the only condition of the quest is to explore an area, then the quest will be complete.]

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Identifier |
| `quest` | int(10) unsigned | unsigned |  | NO | 0 |  | Quest Identifier |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
This is the trigger ID from [AreaTrigger.db2](https://wago.tools/db2/areatrigger)

#### `quest`
This is the [QuestId](#quest_template) that the trigger is tied to.

</details>


</details>

## areatrigger_scripts
<details>
<summary>Click to view</summary>
Description<br>
Allows for an area trigger to be scripted with Trinity Script.

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(11) |  | PRI | NO | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
This is the trigger identifier from [AreaTrigger.db2.](https://wago.tools/db2/areatrigger)<br>
todo: investigar como funciona

#### `ScriptName`
The ScriptName for when scripting it in the core.
This might also be 'SmartTrigger'. It will than use [SmartAI.](#smart_scripts)

</details>


</details>

## areatrigger_tavern
<details>
<summary>Click to view</summary>
Description<br>
Enable a trigger when player enters a city or tavern. This causes the player to enter a resting state.

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Identifier |
| `name` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
This is the trigger identifier from [AreaTrigger.db2.](https://wago.tools/db2/areatrigger)

#### `name`
Name of the city or tavern. This is purely for descriptive purposes.

</details>


</details>

## areatrigger_teleport
<details>
<summary>Click to view</summary>
Description<br>
Contains all the teleport triggers definition. This table is used to complete .dbc file information.

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Name` | text |  |  | YES | NULL |  |  |
| `target_map` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `target_position_x` | float |  |  | NO | 0 |  |  |
| `target_position_y` | float |  |  | NO | 0 |  |  |
| `target_position_z` | float |  |  | NO | 0 |  |  |
| `target_orientation` | float |  |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
This is the [AreaTrigger ID.](https://trinitycore.info/files/DBC/335/areatrigger#id-alt)<br>
todo: investigar si usa archivo dbc o dbc2

#### `Name`
Name of the trigger. This can be an arbitrary name, and is for descriptive purposes only.

#### `target_map`
Target [Map ID](https://trinitycore.info/files/DBC/335/map#id-alt) of the trigger.

#### `target_position_x`
X coordinate for the target destination of the trigger.

#### `target_position_y`
Y coordinate for the target destination of the trigger.

#### `target_position_z`
Z coordinate for the target destination of the trigger.

#### `target_orientation`
Orientation the player will get when appearing at this location.

#### `VerifiedBuild`
[This field is used by the TrinityDB Team to determine whether a template has been verified from WDB files.

If value is 0 then it has not been parsed yet.

If value is above 0 then it has been parsed with WDB files from that specific [client build.](https://trinitycore.info/database/335/auth/realmlist#gamebuild)

If value is -1 then it is just a place holder until proper data are found on WDBs.

If value is -[client build.](https://trinitycore.info/database/335/auth/realmlist#gamebuild) then it was parsed with WDB files from that specific client build and manually edited later for some special necessity.]

</details>


</details>

## battlefield_template
<details>
<summary>Click to view</summary>
Description<br>
nota: usa ña estructura de [Master](https://trinitycore.info/database/master/world/battlefield_template)

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TypeId` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |
| `comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `TypeId`
"- no description -"

#### `ScriptName`
"- no description -"

#### `comment`
"- no description -"

</details>


</details>

## battleground_template
<details>
<summary>Click to view</summary>
Description<br>
[Contains information about the different battlegrounds, like how many players are needed to start, how many can be inside the same one, and the locations where each side starts.]<br>
nota: tiene la estructura de [3.3.5a](https://trinitycore.info/database/master/world/battleground_template)

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `MinPlayersPerTeam` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `MaxPlayersPerTeam` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `MinLvl` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MaxLvl` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `AllianceStartLoc` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `AllianceStartO` | float |  |  | NO | NULL |  |  |
| `HordeStartLoc` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `HordeStartO` | float |  |  | NO | NULL |  |  |
| `StartMaxDist` | float |  |  | NO | 0 |  |  |
| `Weight` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |
| `Comment` | varchar(32) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
[BattlemasterList ID](https://trinitycore.info/files/DBC/335/battlemasterlist#id)

|ID | Name | ID | Name |
| :-- | :-- | :-- | :-- |
| 1 | Alterac Valley | 8 | Ruins of Lordaeron |
| 2 | Warsong Gulch | 9 | Strand of the Ancients |
| 3 | Arathi Basin | 10 | Dalaran Sewers |
| 4 | Nagrand Arena	| 11 | Ring of Valor |
| 5 | Blade's Edge Arena | 30 | Isle of Conquest |
| 6 | All Arenas | 32 | Random Battleground |
| 7 | Eye of the Storm | | |		

#### `MinPlayersPerTeam`
Controls the minimum number of players that need to join the battleground on each faction side for the battleground to start. For the battleground to start, all characters (between min and max player values) must be in the same tier. Tiers are set up in ranges of 10 levels except for level 80. So the first tier is 10-19, the next are 20-29, 30-39, 40-49, 50-59, 60-69, 70-79 and finally 80. If characters of different tiers all join the queue, they will join their respective tier's queue and wait for more players of their tier to join the queue.
Characters in different tiers can never join the same battleground.

#### `MaxPlayersPerTeam`
Controls how many players from each team can join the battleground.
0 = default DBC value

#### `MinLvl`
The minimum level that players need to be in order to join the battleground.
0 = default DBC value

#### `MaxLvl`
The maximum level that players can be to enter the battleground.
0 = default DBC value

#### `AllianceStartLoc`
The [WorldSafeLoc ID](https://trinitycore.info/files/DBC/335/worldsafelocs#id-alt) where the alliance players get teleported to when the battleground first starts.

#### `AllianceStartO`
The orientation of the alliance players upon teleport into the battleground.

| Position | Radian | Decimal |
| :-- | :-- | :-- | :-- |
| North | 0 / 2π | 6.28319 |
| West | 0.5π |	1.57080 |
| South | π | 3.14159 |
| East | 1.5π |	4.71239 |

#### `HordeStartLoc`
The [WorldSafeLoc ID](https://trinitycore.info/files/DBC/335/worldsafelocs#id-alt) where the horde players get teleported to when the battleground first starts.

#### `HordeStartO`
The orientation of the alliance players upon teleport into the battleground.

| Position | Radian | Decimal |
| :-- | :-- | :-- | :-- |
| North | 0 / 2π | 6.28319 |
| West | 0.5π |	1.57080 |
| South | π | 3.14159 |
| East | 1.5π |	4.71239 |

#### `StartMaxDist`
Maximum distance a player can have to the StartLoc point before the battle starts.
A value of 0 is ignored.

#### `Weight`
Determines what battleground(s) will be more frequently chosen when using Random Battleground.
For example: If you want AV to be less often chosen, give 2 and for all other give 3.

#### `ScriptName`
"- no description -"

#### `Comment`
This field is for any comment you want to make. It is arbitrary text.

</details>


</details>

## battlemaster_entry
<details>
<summary>Click to view</summary>
Description<br>
Holds information on which NPC can start what battleground or arena.

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Entry of a creature |
| `bg_template` | int(10) unsigned | unsigned |  | NO | 0 |  | Battleground template id |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
The ID of the creature. See [creature_template.entry](#creature_template)

#### `bg_template`
The [battleground_template.ID.](#battleground_template)

</details>


</details>

## broadcast_text
<details>
<summary>Click to view</summary>
Description<br>
This table ([ref](https://github.com/TrinityCore/TrinityCore/commit/60e87db)) will have everything you need for your scripts' texts, such as: [gossips](#gossip_menu_option), [creature texts](#creature_text) and [npc_texts](#npc_text).<br>

Its purpose is (will be) used as a globalized table containing the texts as mentionned above, and things like their sounds, their emotes and the languages in which the texts should be said.<br>

All the values are from sniffs (ADBVerified) so, don't add things in it - Kinzcool.<br>
nota: usa la estructura de [3.3.5a](https://trinitycore.info/database/335/world/broadcast_text)

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `LanguageID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Text` | text |  |  | NO | NULL |  |  |
| `Text1` | text |  |  | NO | NULL |  |  |
| `EmoteID1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteID2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteID3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SoundEntriesID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmotesID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Self description.

#### `LanguageID`
The [Language ID ](https://trinitycore.info/files/DBC/335/languages#id-alt) in which the text will be broadcasted.

| ID| Language | ID | Language |
| :-- | :-- | :-- | :-- |
| 1 | Orcish | 12 | Kalimag |
| 2 | Darnassian | 13 | Gnomish |
| 3 | Taurahe | 14 | Troll |
| 6 | Dwarvish | 33 | Gutterspeak |
| 7 | Common | 35 | Draenei | 
| 8 |Demonic | 36 | Zombie |
| 9 |Titan | 37 | Gnomish Binary |
| 10 | Thalassian | 38 | Goblin Binary |
| 11 | Draconic	| | |

#### `Text`
The text that the creature will broadcast.

#### `Text1`
The alternative text that the creature will broadcast.

#### `EmoteID1`
The [Emote ID](https://trinitycore.info/files/DBC/335/emotes#id-alt) played when the texts are broadcasted.

#### `EmoteID2`
The [Emote ID](https://trinitycore.info/files/DBC/335/emotes#id-alt) played when the texts are broadcasted.

#### `EmoteID3`
The [Emote ID](https://trinitycore.info/files/DBC/335/emotes#id-alt) played when the texts are broadcasted.

#### `EmoteDelay1`
The delays of the broadcasted emotes.

#### `EmoteDelay2`
The delays of the broadcasted emotes.

#### `EmoteDelay3`
The delays of the broadcasted emotes.

#### `SoundEntriesID`
The [SoundEntry ID](https://trinitycore.info/files/DBC/335/soundentries#id-alt) played when the texts are broadcasted.

#### `EmotesID`
"- no description -"

#### `Flags`
"- no description -"

#### `VerifiedBuild`
This field is used by the TrinityDB Team to determine whether a template has been verified from WDB files.<br>

If value is 0 then it has not been parsed yet.<be>

If value is above 0 then it has been parsed with WDB files from that specific [client build.](https://trinitycore.info/database/335/auth/realmlist#gamebuild)<br>

If value is -1 then it is just a place holder until proper data are found on WDBs.<br>

If value is -[Client Build](https://trinitycore.info/database/335/auth/realmlist#gamebuild) then it was parsed with WDB files from that specific client build and manually edited later for some special necessity.

</details>


</details>

## broadcast_text_locale
<details>
<summary>Click to view</summary>
Description<br>
nota: usa la estructura de [3.3.5a](https://trinitycore.info/database/335/world/broadcast_text_locale)

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Text` | text |  |  | YES | NULL |  |  |
| `Text1` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
"- no description -"

#### `locale`
[Localization:](https://trinitycore.info/how-to/localization)

| Locale| Name |
| :-- | :-- |
| koKR | Korean |
| frFR | French |
| deDE | German |  
| zhCN | Chinese (Simplified) |
| zhTW | Chinese (Traditional) |
| esES | Spanish (EU) |
| esMX | Spanish (Latin American) |
| ruRU | Russian |

#### `Text`
"- no description -"

#### `Text1`
"- no description -"

#### `VerifiedBuild`
"- no description -"

</details>


</details>

## command
<details>
<summary>Click to view</summary>
Description<br>
Holds help information for commands. This table does NOT create new commands. It only provides a help text.

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `name` | varchar(50) |  | PRI | NO | NULL |  |  |
| `permission` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `help` | mediumtext |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `name`
The name of the command.

#### `permission`
"- no description -"<br>
nota: este campo no es usado en Master ni 3.3.5a


#### `help`
The help text displayed by the .help command.

</details>


</details>

## conditions
<details>
<summary>Click to view</summary>
Description<br>
nota: en el codigo tcpp estan fereenciados los de 3.3.5a

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SourceTypeOrReferenceId` | int(11) |  | PRI | NO | 0 |  |  |
| `SourceGroup` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `SourceEntry` | int(11) |  | PRI | NO | 0 |  |  |
| `SourceId` | int(11) |  | PRI | NO | 0 |  |  |
| `ElseGroup` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ConditionTypeOrReference` | int(11) |  | PRI | NO | 0 |  |  |
| `ConditionTarget` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ConditionValue1` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ConditionValue2` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ConditionValue3` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `NegativeCondition` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `ErrorType` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ErrorTextId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ScriptName` | varchar(64) |  |  | NO | '' |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `SourceTypeOrReferenceId`
* if a negative value, id of a reference (referenced directly in the ConditionTypeOrReference of another condition).
* If a positive value, source type of the condition to be applied:

<details>
<summary>CONDITION_SOURCE_TYPE_NONE (0)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_NONE (0)
* SourceGroup: (Never used)
* SourceEntry: (Never used)
* SourceId: (Never used)
* ConditionTarget: (Never used)

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_CREATURE_LOOT_TEMPLATE (1)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_CREATURE_LOOT_TEMPLATE (1)
* SourceGroup: ([creature](#creature_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([creature](#creature_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_DISENCHANT_LOOT_TEMPLATE (2)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_DISENCHANT_LOOT_TEMPLATE (2)
* SourceGroup: ([disenchant](#disenchant_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([disenchant](#disenchant_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_FISHING_LOOT_TEMPLATE (3)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_FISHING_LOOT_TEMPLATE (3)
* SourceGroup: ([fishing](#fishing_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([fishing](#fishing_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_GAMEOBJECT_LOOT_TEMPLATE (4)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_GAMEOBJECT_LOOT_TEMPLATE (4)
* SourceGroup: ([gameobject](#gameobject_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([gameobject](#gameobject_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_ITEM_LOOT_TEMPLATE (5)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_ITEM_LOOT_TEMPLATE (5)
* SourceGroup: ([item](#item_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([item](#item_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_MAIL_LOOT_TEMPLATE (6)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_MAIL_LOOT_TEMPLATE (6)
* SourceGroup: ([mail](#mail_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([mail](#mail_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_MILLING_LOOT_TEMPLATE (7)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_MILLING_LOOT_TEMPLATE (7)
* SourceGroup: ([milling](#mail_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([milling](#mail_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_PICKPOCKETING_LOOT_TEMPLATE (8)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_PICKPOCKETING_LOOT_TEMPLATE (8)
* SourceGroup: ([pickpocketing](#pickpocketing_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([pickpocketing](#pickpocketing_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_PROSPECTING_LOOT_TEMPLATE (9)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_PROSPECTING_LOOT_TEMPLATE (9)
* SourceGroup: ([prospecting](#prospecting_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([prospecting](#prospecting_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_REFERENCE_LOOT_TEMPLATE (10)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_REFERENCE_LOOT_TEMPLATE (10)
* SourceGroup: ([reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SKINNING_LOOT_TEMPLATE (11)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SKINNING_LOOT_TEMPLATE (11)
* SourceGroup: ([skinning](#skinning_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([skinning](#skinning_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SPELL_LOOT_TEMPLATE (12)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SPELL_LOOT_TEMPLATE (12)
* SourceGroup: ([spell](#spell_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceEntry: ([spell](#spell_loot_template)/[reference](#reference_loot_template))_loot_template Entry
* SourceId: 0
* ConditionTarget: 0

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SPELL_IMPLICIT_TARGET (13)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SPELL_IMPLICIT_TARGET (13)
* SourceGroup: Mask of effects to be affected by condition: [enum SpellEffIndex](https://github.com/TrinityCore/TrinityCore/blob/e490cad2b0cb538c554006a7a8842b39f7ca143e/src/server/shared/SharedDefines.h#L29-L34)

| Value| Flag | Name |
| :-- | :-- | :-- |
| 1 | 0x1 | EFFECT_0 |
| 2 | 0x2 | EFFECT_1 |
| 4 | 0x4 | EFFECT_2 |

* SourceEntry: [Spell ID](https://trinitycore.info/files/DBC/335/spell#id-alt)
* SourceId: 0
* ConditionTarget: 0: Potential spell Target, 1: Spell caster

Don't use wowhead to get number of effects, data from wowhead sometimes doesn't match real effect number.

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_GOSSIP_MENU (14)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_GOSSIP_MENU (14)
* SourceGroup: [GossipMenu MenuID](#gossip_menu)
* SourceEntry: [GossipMenu TextID](#gossip_menu)
* SourceId: 0
* ConditionTarget: 0: Player, 1: WorldObject

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_GOSSIP_MENU_OPTION (15)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_GOSSIP_MENU_OPTION (15)
* SourceGroup: [GossipMenuOption MenuID](#gossip_menu_option)
* SourceEntry: [GossipMenuOption OptionID](#gossip_menu_option)
* SourceId: 0
* ConditionTarget: 0: Player, 1: WorldObject

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_CREATURE_TEMPLATE_VEHICLE (16)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_CREATURE_TEMPLATE_VEHICLE (16)
* SourceGroup: 0
* SourceEntry: [creature entry](#creature_template)
* SourceId: 0
* ConditionTarget: 0: Player riding vehicle, 1: Vehicle creature

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SPELL (17)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SPELL (17)
* SourceGroup: 0
* SourceEntry: [Spell ID](https://trinitycore.info/files/DBC/335/spell#id-alt)
* SourceId: 0
* ConditionTarget: 0: spell Caster, 1: Explicit Target of the spell (only for spells which take the object selected by caster into account)

[This source type allows you to define caster/explicit target requirements for spell to be cast.

Explicit target of the spell is the target which is selected by player during cast, not all spells take that target into account. Non-explicit targets of the spell (the ones which are selected by spell like area or nearby targets for example) are not affected by this condition source type, if you want to affect those use CONDITION_SOURCE_TYPE_SPELL_IMPLICIT_TARGET (13) instead.

If you are looking for old CONDITION_SOURCE_TYPE_ITEM_REQUIRED_TARGET, use this condition source type instead (ConditionTarget = 1 allows you to set requirements for a given spell, so to use this condition type you need spellid of the spell cast on item use).

Remember that conditions with the same ElseGroup value will be used to make logical AND check, so to allow different targets for the same spell effect you have to set ElseGroup respectively.]

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SPELL_CLICK_EVENT (18)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SPELL_CLICK_EVENT (18)
* SourceGroup: [spellclick creature](#npc_spellclick_spells)
* SourceEntry: [spellclick Spell](#npc_spellclick_spells)
* SourceId: 0
* ConditionTarget: 0: Clicker, 1: Spellclick target

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_QUEST_AVAILABLE (19)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_QUEST_AVAILABLE (19)
* SourceGroup: 0
* SourceEntry: [quest ID](#quest_template)
* SourceId: 0
* ConditionTarget: 0

Condition must be met for quest to be available to player.

</details>

<details>
<summary>UNUSED (20)</summary>

* SourceTypeOrReferenceId: UNUSED (20)
* SourceGroup: (Never used)
* SourceEntry: (Never used)
* SourceId: (Never used)
* ConditionTarget: (Never used)

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_VEHICLE_SPELL (21)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_VEHICLE_SPELL (21)
* SourceGroup: [creature entry](#creature_template)
* SourceEntry: [Spell ID](https://trinitycore.info/database/335/world/conditions#source:~:text=SourceEntry%3A-,Spell%20ID,-SourceId%3A%0A0)
* SourceId: 0
* ConditionTarget: 0: Player for whom spell bar is shown, 1: Vehicle creature

This will show or hide spells in vehicle spell bar.

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SMART_EVENT (22)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SMART_EVENT (22)
* SourceGroup: [smart_script id](#smart_scripts) + 1
* SourceEntry: [smart_script SourceType](#smart_scripts)
* SourceId: 0
* ConditionTarget: 0: Invoker, 1: Object

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_NPC_VENDOR (23)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_NPC_VENDOR (23)
* SourceGroup: [vendor entry](#npc_vendor)
* SourceEntry: [vendor item](#npc_vendor)
* SourceId: 0
* ConditionTarget: 0: Invoker, 1: Object

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SPELL_PROC (24)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SPELL_PROC (24)
* SourceGroup: 0
* SourceEntry: [Spell ID ](https://trinitycore.info/database/335/world/conditions#source:~:text=SourceEntry%3A-,Spell%20ID,-of%20aura%20which) of aura which triggers the proc
* SourceId: 0
* ConditionTarget: 0: Actor, 1: ActionTarget

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_TERRAIN_SWAP (25)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_TERRAIN_SWAP (25)
* SourceGroup: 0
* SourceEntry: terrainSwap - object in terrainswap
* SourceId: 0
* ConditionTarget: ( never used )

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_PHASE (26)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_PHASE (26)
* SourceGroup: PhaseID
* SourceEntry: [AreaTable ID](https://trinitycore.info/files/DBC/335/areatable#id-alt) (or 0 for any area)
* SourceId: 0
* ConditionTarget: ( never used )

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_GRAVEYARD (27)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_GRAVEYARD (27)
* SourceGroup: 0
* SourceEntry: [world_safe_locs.ID](https://trinitycore.info/database/master/world/world_safe_locs#id-alt)
* SourceId: 0
* ConditionTarget: ( never used )

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_AREATRIGGER (28)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_AREATRIGGER (28)
* SourceGroup: [areatrigger_template.Id](https://trinitycore.info/database/master/world/areatrigger_template#id-alt)
* SourceEntry: 0: Non-ServersideAreatrigger, 1: ServersideAreatrigger
* SourceId: 0
* ConditionTarget: ( never used )

Note: this refers to dynamically spawned areatriggers, not the ones from AreaTrigger.dbc/db2<br>

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_CONVERSATION_LINE (29)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_CONVERSATION_LINE (29)
* SourceGroup: 0
* SourceEntry: ConversationLineID
* SourceId: 0
* ConditionTarget: ( never used )

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_AREATRIGGER_CLIENT_TRIGGERED (30)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_AREATRIGGER_CLIENT_TRIGGERED (30)
* SourceGroup: 0
* SourceEntry: [Areatrigger ID](https://trinitycore.info/files/DBC/335/areatrigger#id-alt)
* SourceId: 0
* ConditionTarget: ( never used )

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_TRAINER_SPELL (31)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_TRAINER_SPELL (31)
* SourceGroup: TrainerID
* SourceEntry: [Spell ID](https://trinitycore.info/files/DBC/335/spell#id-alt)
* SourceId: 0
* ConditionTarget: ( never used )

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_OBJECT_ID_VISIBILITY (32)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_OBJECT_ID_VISIBILITY (32)
* SourceGroup: CreatureID / GameObjectID
* SourceEntry: ObjectType: 5: Unit, 8: GameObject
* SourceId: 0
* ConditionTarget: ( never used )

RESERVED master branch

</details>

<details>
<summary>CONDITION_SOURCE_TYPE_SPAWN_GROUP (33)</summary>

* SourceTypeOrReferenceId: CONDITION_SOURCE_TYPE_SPAWN_GROUP (33)
* SourceGroup: ( never used )
* SourceEntry: ( never used )
* SourceId: ( never used )
* ConditionTarget: ( never used )

RESERVED master branch

</details>

#### `SourceGroup`
Aquí va la descripción...

#### `SourceEntry`
Aquí va la descripción...

#### `SourceId`
Aquí va la descripción...

#### `ElseGroup`
Aquí va la descripción...

#### `ConditionTypeOrReference`
Aquí va la descripción...

#### `ConditionTarget`
Aquí va la descripción...

#### `ConditionValue1`
Aquí va la descripción...

#### `ConditionValue2`
Aquí va la descripción...

#### `ConditionValue3`
Aquí va la descripción...

#### `NegativeCondition`
Aquí va la descripción...

#### `ErrorType`
Aquí va la descripción...

#### `ErrorTextId`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## creature
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | NULL | auto_increment | Global Unique Identifier |
| `id` | int(10) unsigned | unsigned |  | NO | 0 |  | Creature Identifier |
| `map` | smallint(5) unsigned | unsigned |  | NO | 0 |  | Map Identifier |
| `zoneId` | smallint(5) unsigned | unsigned |  | NO | 0 |  | Zone Identifier |
| `areaId` | smallint(5) unsigned | unsigned |  | NO | 0 |  | Area Identifier |
| `spawnMask` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `phaseUseFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `phaseMask` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `PhaseId` | int(11) |  |  | YES | 0 |  |  |
| `PhaseGroup` | int(11) |  |  | YES | 0 |  |  |
| `terrainSwapMap` | int(11) |  |  | NO | -1 |  |  |
| `modelid` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `equipment_id` | tinyint(4) |  |  | NO | 0 |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | NO | 0 |  |  |
| `spawntimesecs` | int(10) unsigned | unsigned |  | NO | 120 |  |  |
| `wander_distance` | float |  |  | NO | 0 |  |  |
| `currentwaypoint` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `curhealth` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `curmana` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `MovementType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `npcflag` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `unit_flags` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `unit_flags2` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `id`
Aquí va la descripción...

#### `map`
Aquí va la descripción...

#### `zoneId`
Aquí va la descripción...

#### `areaId`
Aquí va la descripción...

#### `spawnMask`
Aquí va la descripción...

#### `phaseUseFlags`
Aquí va la descripción...

#### `phaseMask`
Aquí va la descripción...

#### `PhaseId`
Aquí va la descripción...

#### `PhaseGroup`
Aquí va la descripción...

#### `terrainSwapMap`
Aquí va la descripción...

#### `modelid`
Aquí va la descripción...

#### `equipment_id`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `spawntimesecs`
Aquí va la descripción...

#### `wander_distance`
Aquí va la descripción...

#### `currentwaypoint`
Aquí va la descripción...

#### `curhealth`
Aquí va la descripción...

#### `curmana`
Aquí va la descripción...

#### `MovementType`
Aquí va la descripción...

#### `npcflag`
Aquí va la descripción...

#### `unit_flags`
Aquí va la descripción...

#### `unit_flags2`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `waypointPathId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `cyclicSplinePathId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `mount` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StandState` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `AnimTier` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `VisFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `SheathState` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `PvPFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `emote` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `aiAnimKit` | smallint(6) |  |  | NO | 0 |  |  |
| `movementAnimKit` | smallint(6) |  |  | NO | 0 |  |  |
| `meleeAnimKit` | smallint(6) |  |  | NO | 0 |  |  |
| `visibilityDistanceType` | tinyint(3) unsigned | unsigned |  | YES | 0 |  |  |
| `auras` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `waypointPathId`
Aquí va la descripción...

#### `cyclicSplinePathId`
Aquí va la descripción...

#### `mount`
Aquí va la descripción...

#### `StandState`
Aquí va la descripción...

#### `AnimTier`
Aquí va la descripción...

#### `VisFlags`
Aquí va la descripción...

#### `SheathState`
Aquí va la descripción...

#### `PvPFlags`
Aquí va la descripción...

#### `emote`
Aquí va la descripción...

#### `aiAnimKit`
Aquí va la descripción...

#### `movementAnimKit`
Aquí va la descripción...

#### `meleeAnimKit`
Aquí va la descripción...

#### `visibilityDistanceType`
Aquí va la descripción...

#### `auras`
Aquí va la descripción...

</details>


</details>

## creature_classlevelstats
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `level` | tinyint(4) |  | PRI | NO | NULL |  |  |
| `class` | tinyint(4) |  | PRI | NO | NULL |  |  |
| `basemana` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `basearmor` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `attackpower` | smallint(6) |  |  | NO | 0 |  |  |
| `rangedattackpower` | smallint(6) |  |  | NO | 0 |  |  |
| `comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `level`
Aquí va la descripción...

#### `class`
Aquí va la descripción...

#### `basemana`
Aquí va la descripción...

#### `basearmor`
Aquí va la descripción...

#### `attackpower`
Aquí va la descripción...

#### `rangedattackpower`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## creature_equip_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ID` | tinyint(3) unsigned | unsigned | PRI | NO | 1 |  |  |
| `ItemID1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemID2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemID3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `ID`
Aquí va la descripción...

#### `ItemID1`
Aquí va la descripción...

#### `ItemID2`
Aquí va la descripción...

#### `ItemID3`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_formations
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `LeaderGUID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `MemberGUID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `FollowDistance` | float |  |  | NO | NULL |  |  |
| `FollowAngle` | float |  |  | NO | NULL |  |  |
| `GroupAI` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `InversionPoint1` | int(11) |  |  | YES | -1 |  |  |
| `InversionPoint2` | int(11) |  |  | YES | -1 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `LeaderGUID`
Aquí va la descripción...

#### `MemberGUID`
Aquí va la descripción...

#### `FollowDistance`
Aquí va la descripción...

#### `FollowAngle`
Aquí va la descripción...

#### `GroupAI`
Aquí va la descripción...

#### `InversionPoint1`
Aquí va la descripción...

#### `InversionPoint2`
Aquí va la descripción...

</details>


</details>

## creature_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## creature_model_info
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `DisplayID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `BoundingRadius` | float |  |  | NO | 0 |  |  |
| `CombatReach` | float |  |  | NO | 0 |  |  |
| `Gender` | tinyint(3) unsigned | unsigned |  | NO | 2 |  |  |
| `DisplayID_Other_Gender` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `DisplayID`
Aquí va la descripción...

#### `BoundingRadius`
Aquí va la descripción...

#### `CombatReach`
Aquí va la descripción...

#### `Gender`
Aquí va la descripción...

#### `DisplayID_Other_Gender`
Aquí va la descripción...

</details>


</details>

## creature_movement_info
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `MovementID` | int(10) unsigned | unsigned | PRI | NO | 0 |  | creature_template.movementId value |
| `WalkSpeed` | float |  |  | YES | NULL |  |  |
| `RunSpeed` | float |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `MovementID`
Aquí va la descripción...

#### `WalkSpeed`
Aquí va la descripción...

#### `RunSpeed`
Aquí va la descripción...

</details>


</details>

## creature_movement_override
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SpawnId` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `HoverInitiallyEnabled` | tinyint(3) unsigned | unsigned |  | YES | NULL |  |  |
| `GravityInitiallyDisabled` | tinyint(1) |  |  | YES | NULL |  |  |
| `Random` | tinyint(3) unsigned | unsigned |  | YES | NULL |  |  |
| `InteractionPauseTimer` | int(10) unsigned | unsigned |  | YES | NULL |  | Time (in milliseconds) during which creature will not move after interaction with player |

### Description of fields

<details>
<summary>Click to view</summary>

#### `SpawnId`
Aquí va la descripción...

#### `HoverInitiallyEnabled`
Aquí va la descripción...

#### `GravityInitiallyDisabled`
Aquí va la descripción...

#### `Random`
Aquí va la descripción...

#### `InteractionPauseTimer`
Aquí va la descripción...

</details>


</details>

## creature_onkill_reward
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `creature_id` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Creature Identifier |
| `RewOnKillRepFaction1` | smallint(6) |  |  | NO | 0 |  |  |
| `RewOnKillRepFaction2` | smallint(6) |  |  | NO | 0 |  |  |
| `MaxStanding1` | tinyint(4) |  |  | NO | 0 |  |  |
| `IsTeamAward1` | tinyint(4) |  |  | NO | 0 |  |  |
| `RewOnKillRepValue1` | int(11) |  |  | NO | 0 |  |  |
| `MaxStanding2` | tinyint(4) |  |  | NO | 0 |  |  |
| `IsTeamAward2` | tinyint(4) |  |  | NO | 0 |  |  |
| `RewOnKillRepValue2` | int(11) |  |  | NO | 0 |  |  |
| `TeamDependent` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `CurrencyId1` | int(11) |  |  | YES | 0 |  |  |
| `CurrencyId2` | int(11) |  |  | YES | 0 |  |  |
| `CurrencyId3` | int(11) |  |  | YES | 0 |  |  |
| `CurrencyCount1` | int(11) |  |  | YES | 0 |  |  |
| `CurrencyCount2` | int(11) |  |  | YES | 0 |  |  |
| `CurrencyCount3` | int(11) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `creature_id`
Aquí va la descripción...

#### `RewOnKillRepFaction1`
Aquí va la descripción...

#### `RewOnKillRepFaction2`
Aquí va la descripción...

#### `MaxStanding1`
Aquí va la descripción...

#### `IsTeamAward1`
Aquí va la descripción...

#### `RewOnKillRepValue1`
Aquí va la descripción...

#### `MaxStanding2`
Aquí va la descripción...

#### `IsTeamAward2`
Aquí va la descripción...

#### `RewOnKillRepValue2`
Aquí va la descripción...

#### `TeamDependent`
Aquí va la descripción...

#### `CurrencyId1`
Aquí va la descripción...

#### `CurrencyId2`
Aquí va la descripción...

#### `CurrencyId3`
Aquí va la descripción...

#### `CurrencyCount1`
Aquí va la descripción...

#### `CurrencyCount2`
Aquí va la descripción...

#### `CurrencyCount3`
Aquí va la descripción...

</details>


</details>

## creature_questender
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Identifier |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Quest Identifier |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

</details>


</details>

## creature_questitem
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureEntry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Idx` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ItemId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureEntry`
Aquí va la descripción...

#### `Idx`
Aquí va la descripción...

#### `ItemId`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_queststarter
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Identifier |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Quest Identifier |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

</details>


</details>

## creature_sparring_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `HealthLimitPct` | float |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `HealthLimitPct`
Aquí va la descripción...

</details>


</details>

## creature_static_flags_override
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SpawnId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `DifficultyId` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `StaticFlags1` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `StaticFlags2` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `StaticFlags3` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `StaticFlags4` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `StaticFlags5` | int(10) unsigned | unsigned |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `SpawnId`
Aquí va la descripción...

#### `DifficultyId`
Aquí va la descripción...

#### `StaticFlags1`
Aquí va la descripción...

#### `StaticFlags2`
Aquí va la descripción...

#### `StaticFlags3`
Aquí va la descripción...

#### `StaticFlags4`
Aquí va la descripción...

#### `StaticFlags5`
Aquí va la descripción...

</details>


</details>

## creature_summon_groups
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `summonerId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `summonerType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `groupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `entry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | NO | 0 |  |  |
| `summonType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `summonTime` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `summonerId`
Aquí va la descripción...

#### `summonerType`
Aquí va la descripción...

#### `groupId`
Aquí va la descripción...

#### `entry`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `summonType`
Aquí va la descripción...

#### `summonTime`
Aquí va la descripción...

</details>


</details>

## creature_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `difficulty_entry_1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `difficulty_entry_2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `difficulty_entry_3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `KillCredit1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `KillCredit2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `modelid1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `modelid2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `modelid3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `modelid4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `name` | varchar(100) |  |  | NO | NULL |  |  |
| `femaleName` | varchar(100) |  |  | NO | NULL |  |  |
| `subname` | varchar(100) |  |  | YES | NULL |  |  |
| `IconName` | varchar(100) |  |  | YES | NULL |  |  |
| `minlevel` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `maxlevel` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `HealthScalingExpansion` | int(11) |  |  | NO | 0 |  |  |
| `exp_unk` | smallint(6) |  |  | NO | 0 |  |  |
| `faction` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `npcflag` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `speed_walk` | float |  |  | NO | 1 |  | Result of 2.5/2.5, most common value |
| `speed_run` | float |  |  | NO | 1.14286 |  | Result of 8.0/7.0, most common value |
| `scale` | float |  |  | NO | 1 |  |  |
| `rank` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `dmgschool` | tinyint(4) |  |  | NO | 0 |  |  |
| `BaseAttackTime` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RangeAttackTime` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `BaseVariance` | float |  |  | NO | 1 |  |  |
| `RangeVariance` | float |  |  | NO | 1 |  |  |
| `unit_class` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `unit_flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `unit_flags2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `family` | tinyint(4) |  |  | NO | 0 |  |  |
| `trainer_type` | tinyint(4) |  |  | NO | 0 |  |  |
| `trainer_class` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `trainer_race` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `type` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `type_flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `type_flags2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `lootid` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `pickpocketloot` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `skinloot` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `resistance1` | smallint(6) |  |  | NO | 0 |  |  |
| `resistance2` | smallint(6) |  |  | NO | 0 |  |  |
| `resistance3` | smallint(6) |  |  | NO | 0 |  |  |
| `resistance4` | smallint(6) |  |  | NO | 0 |  |  |
| `resistance5` | smallint(6) |  |  | NO | 0 |  |  |
| `resistance6` | smallint(6) |  |  | NO | 0 |  |  |
| `spell1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell6` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell7` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell8` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `PetSpellDataId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VehicleId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `mingold` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `maxgold` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AIName` | varchar(64) |  |  | NO | NULL |  |  |
| `MovementType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `HoverHeight` | float |  |  | NO | 1 |  |  |
| `HealthModifier` | float |  |  | NO | 1 |  |  |
| `HealthModifierExtra` | float |  |  | NO | 1 |  |  |
| `ManaModifier` | float |  |  | NO | 1 |  |  |
| `ManaModifierExtra` | float |  |  | NO | 1 |  |  |
| `ArmorModifier` | float |  |  | NO | 1 |  |  |
| `DamageModifier` | float |  |  | NO | 1 |  |  |
| `ExperienceModifier` | float |  |  | NO | 1 |  |  |
| `RacialLeader` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `movementId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RegenHealth` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `mechanic_immune_mask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell_school_immune_mask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `flags_extra` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StaticFlags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StaticFlags2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StaticFlags3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StaticFlags4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StaticFlags5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `difficulty_entry_1`
Aquí va la descripción...

#### `difficulty_entry_2`
Aquí va la descripción...

#### `difficulty_entry_3`
Aquí va la descripción...

#### `KillCredit1`
Aquí va la descripción...

#### `KillCredit2`
Aquí va la descripción...

#### `modelid1`
Aquí va la descripción...

#### `modelid2`
Aquí va la descripción...

#### `modelid3`
Aquí va la descripción...

#### `modelid4`
Aquí va la descripción...

#### `name`
Aquí va la descripción...

#### `femaleName`
Aquí va la descripción...

#### `subname`
Aquí va la descripción...

#### `IconName`
Aquí va la descripción...

#### `minlevel`
Aquí va la descripción...

#### `maxlevel`
Aquí va la descripción...

#### `HealthScalingExpansion`
Aquí va la descripción...

#### `exp_unk`
Aquí va la descripción...

#### `faction`
Aquí va la descripción...

#### `npcflag`
Aquí va la descripción...

#### `speed_walk`
Aquí va la descripción...

#### `speed_run`
Aquí va la descripción...

#### `scale`
Aquí va la descripción...

#### `rank`
Aquí va la descripción...

#### `dmgschool`
Aquí va la descripción...

#### `BaseAttackTime`
Aquí va la descripción...

#### `RangeAttackTime`
Aquí va la descripción...

#### `BaseVariance`
Aquí va la descripción...

#### `RangeVariance`
Aquí va la descripción...

#### `unit_class`
Aquí va la descripción...

#### `unit_flags`
Aquí va la descripción...

#### `unit_flags2`
Aquí va la descripción...

#### `family`
Aquí va la descripción...

#### `trainer_type`
Aquí va la descripción...

#### `trainer_class`
Aquí va la descripción...

#### `trainer_race`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

#### `type_flags`
Aquí va la descripción...

#### `type_flags2`
Aquí va la descripción...

#### `lootid`
Aquí va la descripción...

#### `pickpocketloot`
Aquí va la descripción...

#### `skinloot`
Aquí va la descripción...

#### `resistance1`
Aquí va la descripción...

#### `resistance2`
Aquí va la descripción...

#### `resistance3`
Aquí va la descripción...

#### `resistance4`
Aquí va la descripción...

#### `resistance5`
Aquí va la descripción...

#### `resistance6`
Aquí va la descripción...

#### `spell1`
Aquí va la descripción...

#### `spell2`
Aquí va la descripción...

#### `spell3`
Aquí va la descripción...

#### `spell4`
Aquí va la descripción...

#### `spell5`
Aquí va la descripción...

#### `spell6`
Aquí va la descripción...

#### `spell7`
Aquí va la descripción...

#### `spell8`
Aquí va la descripción...

#### `PetSpellDataId`
Aquí va la descripción...

#### `VehicleId`
Aquí va la descripción...

#### `mingold`
Aquí va la descripción...

#### `maxgold`
Aquí va la descripción...

#### `AIName`
Aquí va la descripción...

#### `MovementType`
Aquí va la descripción...

#### `HoverHeight`
Aquí va la descripción...

#### `HealthModifier`
Aquí va la descripción...

#### `HealthModifierExtra`
Aquí va la descripción...

#### `ManaModifier`
Aquí va la descripción...

#### `ManaModifierExtra`
Aquí va la descripción...

#### `ArmorModifier`
Aquí va la descripción...

#### `DamageModifier`
Aquí va la descripción...

#### `ExperienceModifier`
Aquí va la descripción...

#### `RacialLeader`
Aquí va la descripción...

#### `movementId`
Aquí va la descripción...

#### `RegenHealth`
Aquí va la descripción...

#### `mechanic_immune_mask`
Aquí va la descripción...

#### `spell_school_immune_mask`
Aquí va la descripción...

#### `flags_extra`
Aquí va la descripción...

#### `StaticFlags`
Aquí va la descripción...

#### `StaticFlags2`
Aquí va la descripción...

#### `StaticFlags3`
Aquí va la descripción...

#### `StaticFlags4`
Aquí va la descripción...

#### `StaticFlags5`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_template_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `waypointPathId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `cyclicSplinePathId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `mount` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `StandState` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `AnimTier` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `VisFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `SheathState` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `PvPFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `emote` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `aiAnimKit` | smallint(6) |  |  | NO | 0 |  |  |
| `movementAnimKit` | smallint(6) |  |  | NO | 0 |  |  |
| `meleeAnimKit` | smallint(6) |  |  | NO | 0 |  |  |
| `visibilityDistanceType` | tinyint(3) unsigned | unsigned |  | YES | 0 |  |  |
| `auras` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `waypointPathId`
Aquí va la descripción...

#### `cyclicSplinePathId`
Aquí va la descripción...

#### `mount`
Aquí va la descripción...

#### `StandState`
Aquí va la descripción...

#### `AnimTier`
Aquí va la descripción...

#### `VisFlags`
Aquí va la descripción...

#### `SheathState`
Aquí va la descripción...

#### `PvPFlags`
Aquí va la descripción...

#### `emote`
Aquí va la descripción...

#### `aiAnimKit`
Aquí va la descripción...

#### `movementAnimKit`
Aquí va la descripción...

#### `meleeAnimKit`
Aquí va la descripción...

#### `visibilityDistanceType`
Aquí va la descripción...

#### `auras`
Aquí va la descripción...

</details>


</details>

## creature_template_gossip
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `MenuID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `VerifiedBuild` | int(11) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `MenuID`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_template_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Name` | text |  |  | YES | NULL |  |  |
| `FemaleName` | text |  |  | YES | NULL |  |  |
| `Title` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `Name`
Aquí va la descripción...

#### `FemaleName`
Aquí va la descripción...

#### `Title`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_template_model
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Idx` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `CreatureDisplayID` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `Probability` | float |  |  | NO | 0 |  |  |
| `VerifiedBuild` | int(11) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `Idx`
Aquí va la descripción...

#### `CreatureDisplayID`
Aquí va la descripción...

#### `Probability`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## creature_template_movement
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureId` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `HoverInitiallyEnabled` | tinyint(3) unsigned | unsigned |  | YES | NULL |  |  |
| `GravityInitiallyDisabled` | tinyint(1) |  |  | YES | NULL |  |  |
| `Random` | tinyint(3) unsigned | unsigned |  | YES | NULL |  |  |
| `InteractionPauseTimer` | int(10) unsigned | unsigned |  | YES | NULL |  | Time (in milliseconds) during which creature will not move after interaction with player |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureId`
Aquí va la descripción...

#### `HoverInitiallyEnabled`
Aquí va la descripción...

#### `GravityInitiallyDisabled`
Aquí va la descripción...

#### `Random`
Aquí va la descripción...

#### `InteractionPauseTimer`
Aquí va la descripción...

</details>


</details>

## creature_text
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `GroupID` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ID` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Text` | mediumtext |  |  | NO | NULL |  |  |
| `Type` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Language` | tinyint(4) |  |  | NO | 0 |  |  |
| `Probability` | float |  |  | NO | 0 |  |  |
| `Emote` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Duration` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Sound` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SoundType` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `BroadcastTextId` | int(11) |  |  | NO | 0 |  |  |
| `TextRange` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `GroupID`
Aquí va la descripción...

#### `ID`
Aquí va la descripción...

#### `Text`
Aquí va la descripción...

#### `Type`
Aquí va la descripción...

#### `Language`
Aquí va la descripción...

#### `Probability`
Aquí va la descripción...

#### `Emote`
Aquí va la descripción...

#### `Duration`
Aquí va la descripción...

#### `Sound`
Aquí va la descripción...

#### `SoundType`
Aquí va la descripción...

#### `BroadcastTextId`
Aquí va la descripción...

#### `TextRange`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## creature_text_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `GroupID` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ID` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Locale` | varchar(4) |  |  | NO | NULL |  |  |
| `Text` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `GroupID`
Aquí va la descripción...

#### `ID`
Aquí va la descripción...

#### `Locale`
Aquí va la descripción...

#### `Text`
Aquí va la descripción...

</details>


</details>

## creature_trainer
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CreatureID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `TrainerID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `MenuID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `OptionID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `CreatureID`
Aquí va la descripción...

#### `TrainerID`
Aquí va la descripción...

#### `MenuID`
Aquí va la descripción...

#### `OptionID`
Aquí va la descripción...

</details>


</details>

## disables
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `sourceType` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `flags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `params_0` | varchar(255) |  |  | NO | NULL |  |  |
| `params_1` | varchar(255) |  |  | NO | NULL |  |  |
| `comment` | varchar(255) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `sourceType`
Aquí va la descripción...

#### `entry`
Aquí va la descripción...

#### `flags`
Aquí va la descripción...

#### `params_0`
Aquí va la descripción...

#### `params_1`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## disenchant_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## event_scripts
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `delay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `command` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `datalong` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `datalong2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `dataint` | int(11) |  |  | NO | 0 |  |  |
| `x` | float |  |  | NO | 0 |  |  |
| `y` | float |  |  | NO | 0 |  |  |
| `z` | float |  |  | NO | 0 |  |  |
| `o` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `delay`
Aquí va la descripción...

#### `command`
Aquí va la descripción...

#### `datalong`
Aquí va la descripción...

#### `datalong2`
Aquí va la descripción...

#### `dataint`
Aquí va la descripción...

#### `x`
Aquí va la descripción...

#### `y`
Aquí va la descripción...

#### `z`
Aquí va la descripción...

#### `o`
Aquí va la descripción...

</details>


</details>

## exploration_basexp
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `level` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `basexp` | int(11) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `level`
Aquí va la descripción...

#### `basexp`
Aquí va la descripción...

</details>


</details>

## fishing_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## gameobject
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | NULL | auto_increment | Global Unique Identifier |
| `id` | int(10) unsigned | unsigned |  | NO | 0 |  | Gameobject Identifier |
| `map` | smallint(5) unsigned | unsigned |  | NO | 0 |  | Map Identifier |
| `zoneId` | smallint(5) unsigned | unsigned |  | NO | 0 |  | Zone Identifier |
| `areaId` | smallint(5) unsigned | unsigned |  | NO | 0 |  | Area Identifier |
| `spawnMask` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `phaseUseFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `phaseMask` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `PhaseId` | int(11) |  |  | YES | 0 |  |  |
| `PhaseGroup` | int(11) |  |  | YES | 0 |  |  |
| `terrainSwapMap` | int(11) |  |  | NO | -1 |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | NO | 0 |  |  |
| `rotation0` | float |  |  | NO | 0 |  |  |
| `rotation1` | float |  |  | NO | 0 |  |  |
| `rotation2` | float |  |  | NO | 0 |  |  |
| `rotation3` | float |  |  | NO | 0 |  |  |
| `spawntimesecs` | int(11) |  |  | NO | 0 |  |  |
| `animprogress` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `state` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `ScriptName` | varchar(64) |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `id`
Aquí va la descripción...

#### `map`
Aquí va la descripción...

#### `zoneId`
Aquí va la descripción...

#### `areaId`
Aquí va la descripción...

#### `spawnMask`
Aquí va la descripción...

#### `phaseUseFlags`
Aquí va la descripción...

#### `phaseMask`
Aquí va la descripción...

#### `PhaseId`
Aquí va la descripción...

#### `PhaseGroup`
Aquí va la descripción...

#### `terrainSwapMap`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `rotation0`
Aquí va la descripción...

#### `rotation1`
Aquí va la descripción...

#### `rotation2`
Aquí va la descripción...

#### `rotation3`
Aquí va la descripción...

#### `spawntimesecs`
Aquí va la descripción...

#### `animprogress`
Aquí va la descripción...

#### `state`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## gameobject_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `parent_rotation0` | float |  |  | NO | 0 |  |  |
| `parent_rotation1` | float |  |  | NO | 0 |  |  |
| `parent_rotation2` | float |  |  | NO | 0 |  |  |
| `parent_rotation3` | float |  |  | NO | 1 |  |  |
| `invisibilityType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `invisibilityValue` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `parent_rotation0`
Aquí va la descripción...

#### `parent_rotation1`
Aquí va la descripción...

#### `parent_rotation2`
Aquí va la descripción...

#### `parent_rotation3`
Aquí va la descripción...

#### `invisibilityType`
Aquí va la descripción...

#### `invisibilityValue`
Aquí va la descripción...

</details>


</details>

## gameobject_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## gameobject_questender
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Quest Identifier |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

</details>


</details>

## gameobject_questitem
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `GameObjectEntry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Idx` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ItemId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `GameObjectEntry`
Aquí va la descripción...

#### `Idx`
Aquí va la descripción...

#### `ItemId`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## gameobject_queststarter
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Quest Identifier |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

</details>


</details>

## gameobject_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `type` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `displayId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `name` | varchar(100) |  |  | NO | NULL |  |  |
| `IconName` | varchar(100) |  |  | NO | NULL |  |  |
| `castBarCaption` | varchar(100) |  |  | NO | NULL |  |  |
| `unk1` | varchar(100) |  |  | NO | NULL |  |  |
| `size` | float |  |  | NO | 1 |  |  |
| `Data0` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data1` | int(11) |  |  | NO | 0 |  |  |
| `Data2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data6` | int(11) |  |  | NO | 0 |  |  |
| `Data7` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data8` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data9` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data10` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data11` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data12` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data13` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data14` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data15` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data16` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data17` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data18` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data19` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data20` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data21` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data22` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data23` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data24` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data25` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data26` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data27` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data28` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data29` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data30` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Data31` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredLevel` | int(11) |  |  | NO | 0 |  |  |
| `AIName` | varchar(64) |  |  | NO | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

#### `displayId`
Aquí va la descripción...

#### `name`
Aquí va la descripción...

#### `IconName`
Aquí va la descripción...

#### `castBarCaption`
Aquí va la descripción...

#### `unk1`
Aquí va la descripción...

#### `size`
Aquí va la descripción...

#### `Data0`
Aquí va la descripción...

#### `Data1`
Aquí va la descripción...

#### `Data2`
Aquí va la descripción...

#### `Data3`
Aquí va la descripción...

#### `Data4`
Aquí va la descripción...

#### `Data5`
Aquí va la descripción...

#### `Data6`
Aquí va la descripción...

#### `Data7`
Aquí va la descripción...

#### `Data8`
Aquí va la descripción...

#### `Data9`
Aquí va la descripción...

#### `Data10`
Aquí va la descripción...

#### `Data11`
Aquí va la descripción...

#### `Data12`
Aquí va la descripción...

#### `Data13`
Aquí va la descripción...

#### `Data14`
Aquí va la descripción...

#### `Data15`
Aquí va la descripción...

#### `Data16`
Aquí va la descripción...

#### `Data17`
Aquí va la descripción...

#### `Data18`
Aquí va la descripción...

#### `Data19`
Aquí va la descripción...

#### `Data20`
Aquí va la descripción...

#### `Data21`
Aquí va la descripción...

#### `Data22`
Aquí va la descripción...

#### `Data23`
Aquí va la descripción...

#### `Data24`
Aquí va la descripción...

#### `Data25`
Aquí va la descripción...

#### `Data26`
Aquí va la descripción...

#### `Data27`
Aquí va la descripción...

#### `Data28`
Aquí va la descripción...

#### `Data29`
Aquí va la descripción...

#### `Data30`
Aquí va la descripción...

#### `Data31`
Aquí va la descripción...

#### `RequiredLevel`
Aquí va la descripción...

#### `AIName`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## gameobject_template_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `faction` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `mingold` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `maxgold` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `artkit0` | int(11) |  |  | NO | 0 |  |  |
| `artkit1` | int(11) |  |  | NO | 0 |  |  |
| `artkit2` | int(11) |  |  | NO | 0 |  |  |
| `artkit3` | int(11) |  |  | NO | 0 |  |  |
| `artkit4` | int(11) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `faction`
Aquí va la descripción...

#### `flags`
Aquí va la descripción...

#### `mingold`
Aquí va la descripción...

#### `maxgold`
Aquí va la descripción...

#### `artkit0`
Aquí va la descripción...

#### `artkit1`
Aquí va la descripción...

#### `artkit2`
Aquí va la descripción...

#### `artkit3`
Aquí va la descripción...

#### `artkit4`
Aquí va la descripción...

</details>


</details>

## gameobject_template_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `name` | text |  |  | YES | NULL |  |  |
| `castBarCaption` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `name`
Aquí va la descripción...

#### `castBarCaption`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## game_event
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Entry of the game event |
| `start_time` | timestamp |  |  | YES | NULL |  | Absolute start date, the event will never start before |
| `end_time` | timestamp |  |  | YES | NULL |  | Absolute end date, the event will never start after |
| `occurence` | bigint(20) unsigned | unsigned |  | NO | 5184000 |  | Delay in minutes between occurences of the event |
| `length` | bigint(20) unsigned | unsigned |  | NO | 2592000 |  | Length in minutes of the event |
| `holiday` | int(10) unsigned | unsigned |  | NO | 0 |  | Client side holiday id |
| `holidayStage` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `description` | varchar(255) |  |  | YES | NULL |  |  |
| `world_event` | tinyint(3) unsigned | unsigned |  | NO | 0 |  | 0 if normal event, 1 if world event |
| `announce` | tinyint(3) unsigned | unsigned |  | YES | 2 |  | 0 dont announce, 1 announce, 2 value from config |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `start_time`
Aquí va la descripción...

#### `end_time`
Aquí va la descripción...

#### `occurence`
Aquí va la descripción...

#### `length`
Aquí va la descripción...

#### `holiday`
Aquí va la descripción...

#### `holidayStage`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

#### `world_event`
Aquí va la descripción...

#### `announce`
Aquí va la descripción...

</details>


</details>

## game_event_arena_seasons
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Entry of the game event |
| `season` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Arena season number |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `season`
Aquí va la descripción...

</details>


</details>

## game_event_battleground_holiday
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | game_event EventEntry identifier |
| `BattlegroundID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `EventEntry`
Aquí va la descripción...

#### `BattlegroundID`
Aquí va la descripción...

</details>


</details>

## game_event_condition
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Entry of the game event |
| `condition_id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `req_num` | float |  |  | YES | 0 |  |  |
| `max_world_state_field` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `done_world_state_field` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `description` | varchar(25) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `condition_id`
Aquí va la descripción...

#### `req_num`
Aquí va la descripción...

#### `max_world_state_field`
Aquí va la descripción...

#### `done_world_state_field`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

</details>


</details>

## game_event_creature
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(4) |  | PRI | NO | NULL |  | Entry of the game event. Put negative entry to remove during event. |
| `guid` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `guid`
Aquí va la descripción...

</details>


</details>

## game_event_creature_quest
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned |  | NO | NULL |  | Entry of the game event. |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `id`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

</details>


</details>

## game_event_gameobject
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(4) |  | PRI | NO | NULL |  | Entry of the game event. Put negative entry to remove during event. |
| `guid` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `guid`
Aquí va la descripción...

</details>


</details>

## game_event_gameobject_quest
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Entry of the game event |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `id`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

</details>


</details>

## game_event_model_equip
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(4) |  |  | NO | NULL |  | Entry of the game event. |
| `guid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `modelid` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `equipment_id` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `guid`
Aquí va la descripción...

#### `modelid`
Aquí va la descripción...

#### `equipment_id`
Aquí va la descripción...

</details>


</details>

## game_event_npcflag
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Entry of the game event |
| `guid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `npcflag` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `guid`
Aquí va la descripción...

#### `npcflag`
Aquí va la descripción...

</details>


</details>

## game_event_npc_vendor
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(4) |  |  | NO | NULL |  | Entry of the game event. |
| `guid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `slot` | smallint(6) |  |  | NO | 0 |  |  |
| `item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `maxcount` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `incrtime` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ExtendedCost` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `type` | tinyint(3) unsigned | unsigned | PRI | NO | 1 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `guid`
Aquí va la descripción...

#### `slot`
Aquí va la descripción...

#### `item`
Aquí va la descripción...

#### `maxcount`
Aquí va la descripción...

#### `incrtime`
Aquí va la descripción...

#### `ExtendedCost`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

</details>


</details>

## game_event_pool
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(4) |  |  | NO | NULL |  | Entry of the game event. Put negative entry to remove during event. |
| `pool_entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Id of the pool |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `pool_entry`
Aquí va la descripción...

</details>


</details>

## game_event_prerequisite
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  | Entry of the game event |
| `prerequisite_event` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `prerequisite_event`
Aquí va la descripción...

</details>


</details>

## game_event_quest_condition
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `eventEntry` | tinyint(3) unsigned | unsigned |  | NO | NULL |  | Entry of the game event. |
| `quest` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `condition_id` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `num` | float |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `eventEntry`
Aquí va la descripción...

#### `quest`
Aquí va la descripción...

#### `condition_id`
Aquí va la descripción...

#### `num`
Aquí va la descripción...

</details>


</details>

## game_event_seasonal_questrelation
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `questId` | int(10) unsigned | unsigned | PRI | NO | NULL |  | Quest Identifier |
| `eventEntry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Entry of the game event |

### Description of fields

<details>
<summary>Click to view</summary>

#### `questId`
Aquí va la descripción...

#### `eventEntry`
Aquí va la descripción...

</details>


</details>

## game_tele
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | NULL | auto_increment |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | NO | 0 |  |  |
| `map` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `name` | varchar(100) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `map`
Aquí va la descripción...

#### `name`
Aquí va la descripción...

</details>


</details>

## game_weather
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `zone` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `spring_rain_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `spring_snow_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `spring_storm_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `summer_rain_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `summer_snow_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `summer_storm_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `fall_rain_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `fall_snow_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `fall_storm_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `winter_rain_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `winter_snow_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `winter_storm_chance` | tinyint(3) unsigned | unsigned |  | NO | 25 |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `zone`
Aquí va la descripción...

#### `spring_rain_chance`
Aquí va la descripción...

#### `spring_snow_chance`
Aquí va la descripción...

#### `spring_storm_chance`
Aquí va la descripción...

#### `summer_rain_chance`
Aquí va la descripción...

#### `summer_snow_chance`
Aquí va la descripción...

#### `summer_storm_chance`
Aquí va la descripción...

#### `fall_rain_chance`
Aquí va la descripción...

#### `fall_snow_chance`
Aquí va la descripción...

#### `fall_storm_chance`
Aquí va la descripción...

#### `winter_rain_chance`
Aquí va la descripción...

#### `winter_snow_chance`
Aquí va la descripción...

#### `winter_storm_chance`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

</details>


</details>

## gossip_menu
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `MenuID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `TextID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `MenuID`
Aquí va la descripción...

#### `TextID`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## gossip_menu_option
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `MenuID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `OptionID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `OptionIcon` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `OptionText` | text |  |  | YES | NULL |  |  |
| `OptionBroadcastTextID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `OptionType` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `OptionNpcflag` | bigint(20) unsigned | unsigned |  | NO | 0 |  |  |
| `ActionMenuID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ActionPoiID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `BoxCoded` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `BoxMoney` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `BoxText` | mediumtext |  |  | YES | NULL |  |  |
| `BoxBroadcastTextID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `MenuID`
Aquí va la descripción...

#### `OptionID`
Aquí va la descripción...

#### `OptionIcon`
Aquí va la descripción...

#### `OptionText`
Aquí va la descripción...

#### `OptionBroadcastTextID`
Aquí va la descripción...

#### `OptionType`
Aquí va la descripción...

#### `OptionNpcflag`
Aquí va la descripción...

#### `ActionMenuID`
Aquí va la descripción...

#### `ActionPoiID`
Aquí va la descripción...

#### `BoxCoded`
Aquí va la descripción...

#### `BoxMoney`
Aquí va la descripción...

#### `BoxText`
Aquí va la descripción...

#### `BoxBroadcastTextID`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## gossip_menu_option_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `MenuID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `OptionID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `OptionText` | text |  |  | YES | NULL |  |  |
| `BoxText` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `MenuID`
Aquí va la descripción...

#### `OptionID`
Aquí va la descripción...

#### `Locale`
Aquí va la descripción...

#### `OptionText`
Aquí va la descripción...

#### `BoxText`
Aquí va la descripción...

</details>


</details>

## graveyard_orientation
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Orientation` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `Orientation`
Aquí va la descripción...

</details>


</details>

## graveyard_zone
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `GhostZone` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Faction` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `GhostZone`
Aquí va la descripción...

#### `Faction`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## gt_npc_damage_by_class
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_damage_by_class_exp1
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_damage_by_class_exp2
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_damage_by_class_exp3
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_total_hp
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_total_hp_exp1
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_total_hp_exp2
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## gt_npc_total_hp_exp3
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Warrior` | float |  |  | NO | NULL |  |  |
| `Paladin` | float |  |  | NO | NULL |  |  |
| `Hunter` | float |  |  | NO | NULL |  |  |
| `Rogue` | float |  |  | NO | NULL |  |  |
| `Priest` | float |  |  | NO | NULL |  |  |
| `DeathKnight` | float |  |  | NO | NULL |  |  |
| `Shaman` | float |  |  | NO | NULL |  |  |
| `Mage` | float |  |  | NO | NULL |  |  |
| `Warlock` | float |  |  | NO | NULL |  |  |
| `Monk` | float |  |  | NO | NULL |  |  |
| `Druid` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Warrior`
Aquí va la descripción...

#### `Paladin`
Aquí va la descripción...

#### `Hunter`
Aquí va la descripción...

#### `Rogue`
Aquí va la descripción...

#### `Priest`
Aquí va la descripción...

#### `DeathKnight`
Aquí va la descripción...

#### `Shaman`
Aquí va la descripción...

#### `Mage`
Aquí va la descripción...

#### `Warlock`
Aquí va la descripción...

#### `Monk`
Aquí va la descripción...

#### `Druid`
Aquí va la descripción...

</details>


</details>

## guild_challenges
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ChallengeType` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ChallengeCount` | int(10) unsigned | unsigned |  | YES | 1 |  |  |
| `Experience` | int(10) unsigned | unsigned |  | YES | 0 |  |  |
| `Gold` | int(10) unsigned | unsigned |  | YES | 0 |  |  |
| `GoldMaxLevel` | int(10) unsigned | unsigned |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ChallengeType`
Aquí va la descripción...

#### `ChallengeCount`
Aquí va la descripción...

#### `Experience`
Aquí va la descripción...

#### `Gold`
Aquí va la descripción...

#### `GoldMaxLevel`
Aquí va la descripción...

</details>


</details>

## guild_rewards
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `standing` | tinyint(3) unsigned | unsigned |  | YES | 0 |  |  |
| `racemask` | int(11) |  |  | YES | 0 |  |  |
| `price` | bigint(20) unsigned | unsigned |  | YES | 0 |  |  |
| `achievement` | int(10) unsigned | unsigned |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `standing`
Aquí va la descripción...

#### `racemask`
Aquí va la descripción...

#### `price`
Aquí va la descripción...

#### `achievement`
Aquí va la descripción...

</details>


</details>

## guild_xp_for_level
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `lvl` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `xp_for_next_level` | int(10) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `lvl`
Aquí va la descripción...

#### `xp_for_next_level`
Aquí va la descripción...

</details>


</details>

## holiday_dates
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `date_id` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `date_value` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `holiday_duration` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `date_id`
Aquí va la descripción...

#### `date_value`
Aquí va la descripción...

#### `holiday_duration`
Aquí va la descripción...

</details>


</details>

## instance_encounters
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  | Unique entry from DungeonEncounter.dbc |
| `creditType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `creditEntry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `lastEncounterDungeon` | smallint(5) unsigned | unsigned |  | NO | 0 |  | If not 0, LfgDungeon.dbc entry for the instance it is last encounter in |
| `comment` | varchar(255) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `creditType`
Aquí va la descripción...

#### `creditEntry`
Aquí va la descripción...

#### `lastEncounterDungeon`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## instance_spawn_groups
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `instanceMapId` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `bossStateId` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `bossStates` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `spawnGroupId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `flags` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `instanceMapId`
Aquí va la descripción...

#### `bossStateId`
Aquí va la descripción...

#### `bossStates`
Aquí va la descripción...

#### `spawnGroupId`
Aquí va la descripción...

#### `flags`
Aquí va la descripción...

</details>


</details>

## instance_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `map` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `parent` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `script` | varchar(128) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `map`
Aquí va la descripción...

#### `parent`
Aquí va la descripción...

#### `script`
Aquí va la descripción...

</details>


</details>

## item_enchantment_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `type` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `ench` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `chance` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

#### `ench`
Aquí va la descripción...

#### `chance`
Aquí va la descripción...

</details>


</details>

## item_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## item_script_names
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

</details>


</details>

## item_template_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `FlagsCu` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `FoodType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinMoneyLoot` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `MaxMoneyLoot` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellPPMChance` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `FlagsCu`
Aquí va la descripción...

#### `FoodType`
Aquí va la descripción...

#### `MinMoneyLoot`
Aquí va la descripción...

#### `MaxMoneyLoot`
Aquí va la descripción...

#### `SpellPPMChance`
Aquí va la descripción...

</details>


</details>

## lfg_dungeon_rewards
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `dungeonId` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Dungeon entry from dbc |
| `maxLevel` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  | Max level at which this reward is rewarded |
| `firstQuestId` | int(10) unsigned | unsigned |  | NO | 0 |  | Quest id with rewards for first dungeon this day |
| `otherQuestId` | int(10) unsigned | unsigned |  | NO | 0 |  | Quest id with rewards for Nth dungeon this day |
| `shortageQuestId` | int(10) unsigned | unsigned |  | YES | 0 |  | Quest ID with rewards for joining a random dungeon queue while the role is short on supply |
| `completionsPerPeriod` | tinyint(3) unsigned | unsigned |  | YES | 0 |  | Maximum amount that the first quest may be rewarded |
| `dailyReset` | tinyint(3) unsigned | unsigned |  | YES | 0 |  | Indicator for resetting rewards daily or weekly |

### Description of fields

<details>
<summary>Click to view</summary>

#### `dungeonId`
Aquí va la descripción...

#### `maxLevel`
Aquí va la descripción...

#### `firstQuestId`
Aquí va la descripción...

#### `otherQuestId`
Aquí va la descripción...

#### `shortageQuestId`
Aquí va la descripción...

#### `completionsPerPeriod`
Aquí va la descripción...

#### `dailyReset`
Aquí va la descripción...

</details>


</details>

## lfg_dungeon_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `dungeonId` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Unique id from LFGDungeons.dbc |
| `name` | varchar(255) |  |  | YES | NULL |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | NO | 0 |  |  |
| `requiredItemLevel` | smallint(6) |  |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `dungeonId`
Aquí va la descripción...

#### `name`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `requiredItemLevel`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## linked_respawn
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | NULL |  | dependent creature |
| `linkedGuid` | int(10) unsigned | unsigned |  | NO | NULL |  | master creature |
| `linkType` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `linkedGuid`
Aquí va la descripción...

#### `linkType`
Aquí va la descripción...

</details>


</details>

## mail_level_reward
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `level` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `raceMask` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `mailTemplateId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `senderEntry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `level`
Aquí va la descripción...

#### `raceMask`
Aquí va la descripción...

#### `mailTemplateId`
Aquí va la descripción...

#### `senderEntry`
Aquí va la descripción...

</details>


</details>

## mail_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## milling_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## npc_spellclick_spells
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `npc_entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  | reference to creature_template |
| `spell_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  | spell which should be casted  |
| `cast_flags` | tinyint(3) unsigned | unsigned |  | NO | NULL |  | first bit defines caster: 1=player, 0=creature; second bit defines target, same mapping as caster bit |
| `user_type` | smallint(5) unsigned | unsigned |  | NO | 0 |  | relation with summoner: 0-no 1-friendly 2-raid 3-party player can click |

### Description of fields

<details>
<summary>Click to view</summary>

#### `npc_entry`
Aquí va la descripción...

#### `spell_id`
Aquí va la descripción...

#### `cast_flags`
Aquí va la descripción...

#### `user_type`
Aquí va la descripción...

</details>


</details>

## npc_text
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `text0_0` | longtext |  |  | YES | NULL |  |  |
| `text0_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID0` | int(11) |  |  | NO | 0 |  |  |
| `lang0` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability0` | float |  |  | NO | 0 |  |  |
| `EmoteDelay0_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote0_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay0_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote0_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay0_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote0_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text1_0` | longtext |  |  | YES | NULL |  |  |
| `text1_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID1` | int(11) |  |  | NO | 0 |  |  |
| `lang1` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability1` | float |  |  | NO | 0 |  |  |
| `EmoteDelay1_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote1_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay1_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote1_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay1_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote1_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text2_0` | longtext |  |  | YES | NULL |  |  |
| `text2_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID2` | int(11) |  |  | NO | 0 |  |  |
| `lang2` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability2` | float |  |  | NO | 0 |  |  |
| `EmoteDelay2_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote2_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay2_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote2_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay2_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote2_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text3_0` | longtext |  |  | YES | NULL |  |  |
| `text3_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID3` | int(11) |  |  | NO | 0 |  |  |
| `lang3` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability3` | float |  |  | NO | 0 |  |  |
| `EmoteDelay3_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote3_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay3_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote3_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay3_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote3_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text4_0` | longtext |  |  | YES | NULL |  |  |
| `text4_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID4` | int(11) |  |  | NO | 0 |  |  |
| `lang4` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability4` | float |  |  | NO | 0 |  |  |
| `EmoteDelay4_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote4_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay4_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote4_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay4_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote4_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text5_0` | longtext |  |  | YES | NULL |  |  |
| `text5_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID5` | int(11) |  |  | NO | 0 |  |  |
| `lang5` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability5` | float |  |  | NO | 0 |  |  |
| `EmoteDelay5_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote5_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay5_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote5_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay5_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote5_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text6_0` | longtext |  |  | YES | NULL |  |  |
| `text6_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID6` | int(11) |  |  | NO | 0 |  |  |
| `lang6` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability6` | float |  |  | NO | 0 |  |  |
| `EmoteDelay6_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote6_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay6_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote6_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay6_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote6_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `text7_0` | longtext |  |  | YES | NULL |  |  |
| `text7_1` | longtext |  |  | YES | NULL |  |  |
| `BroadcastTextID7` | int(11) |  |  | NO | 0 |  |  |
| `lang7` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `Probability7` | float |  |  | NO | 0 |  |  |
| `EmoteDelay7_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote7_0` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay7_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote7_1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay7_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote7_2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `text0_0`
Aquí va la descripción...

#### `text0_1`
Aquí va la descripción...

#### `BroadcastTextID0`
Aquí va la descripción...

#### `lang0`
Aquí va la descripción...

#### `Probability0`
Aquí va la descripción...

#### `EmoteDelay0_0`
Aquí va la descripción...

#### `Emote0_0`
Aquí va la descripción...

#### `EmoteDelay0_1`
Aquí va la descripción...

#### `Emote0_1`
Aquí va la descripción...

#### `EmoteDelay0_2`
Aquí va la descripción...

#### `Emote0_2`
Aquí va la descripción...

#### `text1_0`
Aquí va la descripción...

#### `text1_1`
Aquí va la descripción...

#### `BroadcastTextID1`
Aquí va la descripción...

#### `lang1`
Aquí va la descripción...

#### `Probability1`
Aquí va la descripción...

#### `EmoteDelay1_0`
Aquí va la descripción...

#### `Emote1_0`
Aquí va la descripción...

#### `EmoteDelay1_1`
Aquí va la descripción...

#### `Emote1_1`
Aquí va la descripción...

#### `EmoteDelay1_2`
Aquí va la descripción...

#### `Emote1_2`
Aquí va la descripción...

#### `text2_0`
Aquí va la descripción...

#### `text2_1`
Aquí va la descripción...

#### `BroadcastTextID2`
Aquí va la descripción...

#### `lang2`
Aquí va la descripción...

#### `Probability2`
Aquí va la descripción...

#### `EmoteDelay2_0`
Aquí va la descripción...

#### `Emote2_0`
Aquí va la descripción...

#### `EmoteDelay2_1`
Aquí va la descripción...

#### `Emote2_1`
Aquí va la descripción...

#### `EmoteDelay2_2`
Aquí va la descripción...

#### `Emote2_2`
Aquí va la descripción...

#### `text3_0`
Aquí va la descripción...

#### `text3_1`
Aquí va la descripción...

#### `BroadcastTextID3`
Aquí va la descripción...

#### `lang3`
Aquí va la descripción...

#### `Probability3`
Aquí va la descripción...

#### `EmoteDelay3_0`
Aquí va la descripción...

#### `Emote3_0`
Aquí va la descripción...

#### `EmoteDelay3_1`
Aquí va la descripción...

#### `Emote3_1`
Aquí va la descripción...

#### `EmoteDelay3_2`
Aquí va la descripción...

#### `Emote3_2`
Aquí va la descripción...

#### `text4_0`
Aquí va la descripción...

#### `text4_1`
Aquí va la descripción...

#### `BroadcastTextID4`
Aquí va la descripción...

#### `lang4`
Aquí va la descripción...

#### `Probability4`
Aquí va la descripción...

#### `EmoteDelay4_0`
Aquí va la descripción...

#### `Emote4_0`
Aquí va la descripción...

#### `EmoteDelay4_1`
Aquí va la descripción...

#### `Emote4_1`
Aquí va la descripción...

#### `EmoteDelay4_2`
Aquí va la descripción...

#### `Emote4_2`
Aquí va la descripción...

#### `text5_0`
Aquí va la descripción...

#### `text5_1`
Aquí va la descripción...

#### `BroadcastTextID5`
Aquí va la descripción...

#### `lang5`
Aquí va la descripción...

#### `Probability5`
Aquí va la descripción...

#### `EmoteDelay5_0`
Aquí va la descripción...

#### `Emote5_0`
Aquí va la descripción...

#### `EmoteDelay5_1`
Aquí va la descripción...

#### `Emote5_1`
Aquí va la descripción...

#### `EmoteDelay5_2`
Aquí va la descripción...

#### `Emote5_2`
Aquí va la descripción...

#### `text6_0`
Aquí va la descripción...

#### `text6_1`
Aquí va la descripción...

#### `BroadcastTextID6`
Aquí va la descripción...

#### `lang6`
Aquí va la descripción...

#### `Probability6`
Aquí va la descripción...

#### `EmoteDelay6_0`
Aquí va la descripción...

#### `Emote6_0`
Aquí va la descripción...

#### `EmoteDelay6_1`
Aquí va la descripción...

#### `Emote6_1`
Aquí va la descripción...

#### `EmoteDelay6_2`
Aquí va la descripción...

#### `Emote6_2`
Aquí va la descripción...

#### `text7_0`
Aquí va la descripción...

#### `text7_1`
Aquí va la descripción...

#### `BroadcastTextID7`
Aquí va la descripción...

#### `lang7`
Aquí va la descripción...

#### `Probability7`
Aquí va la descripción...

#### `EmoteDelay7_0`
Aquí va la descripción...

#### `Emote7_0`
Aquí va la descripción...

#### `EmoteDelay7_1`
Aquí va la descripción...

#### `Emote7_1`
Aquí va la descripción...

#### `EmoteDelay7_2`
Aquí va la descripción...

#### `Emote7_2`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## npc_text_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Text0_0` | longtext |  |  | YES | NULL |  |  |
| `Text0_1` | longtext |  |  | YES | NULL |  |  |
| `Text1_0` | longtext |  |  | YES | NULL |  |  |
| `Text1_1` | longtext |  |  | YES | NULL |  |  |
| `Text2_0` | longtext |  |  | YES | NULL |  |  |
| `Text2_1` | longtext |  |  | YES | NULL |  |  |
| `Text3_0` | longtext |  |  | YES | NULL |  |  |
| `Text3_1` | longtext |  |  | YES | NULL |  |  |
| `Text4_0` | longtext |  |  | YES | NULL |  |  |
| `Text4_1` | longtext |  |  | YES | NULL |  |  |
| `Text5_0` | longtext |  |  | YES | NULL |  |  |
| `Text5_1` | longtext |  |  | YES | NULL |  |  |
| `Text6_0` | longtext |  |  | YES | NULL |  |  |
| `Text6_1` | longtext |  |  | YES | NULL |  |  |
| `Text7_0` | longtext |  |  | YES | NULL |  |  |
| `Text7_1` | longtext |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `Locale`
Aquí va la descripción...

#### `Text0_0`
Aquí va la descripción...

#### `Text0_1`
Aquí va la descripción...

#### `Text1_0`
Aquí va la descripción...

#### `Text1_1`
Aquí va la descripción...

#### `Text2_0`
Aquí va la descripción...

#### `Text2_1`
Aquí va la descripción...

#### `Text3_0`
Aquí va la descripción...

#### `Text3_1`
Aquí va la descripción...

#### `Text4_0`
Aquí va la descripción...

#### `Text4_1`
Aquí va la descripción...

#### `Text5_0`
Aquí va la descripción...

#### `Text5_1`
Aquí va la descripción...

#### `Text6_0`
Aquí va la descripción...

#### `Text6_1`
Aquí va la descripción...

#### `Text7_0`
Aquí va la descripción...

#### `Text7_1`
Aquí va la descripción...

</details>


</details>

## npc_vendor
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `slot` | smallint(6) |  |  | NO | 0 |  |  |
| `item` | int(11) |  | PRI | NO | 0 |  |  |
| `maxcount` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `incrtime` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ExtendedCost` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `type` | tinyint(3) unsigned | unsigned | PRI | NO | 1 |  |  |
| `PlayerConditionID` | int(11) |  |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `slot`
Aquí va la descripción...

#### `item`
Aquí va la descripción...

#### `maxcount`
Aquí va la descripción...

#### `incrtime`
Aquí va la descripción...

#### `ExtendedCost`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

#### `PlayerConditionID`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## outdoorpvp_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TypeId` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |
| `comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `TypeId`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## page_text
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Text` | mediumtext |  |  | NO | NULL |  |  |
| `NextPageID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `Text`
Aquí va la descripción...

#### `NextPageID`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## page_text_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Text` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `Text`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## pet_levelstats
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `creature_entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `hp` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `mana` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `armor` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `str` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `agi` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `sta` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `inte` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |
| `spi` | smallint(5) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `creature_entry`
Aquí va la descripción...

#### `level`
Aquí va la descripción...

#### `hp`
Aquí va la descripción...

#### `mana`
Aquí va la descripción...

#### `armor`
Aquí va la descripción...

#### `str`
Aquí va la descripción...

#### `agi`
Aquí va la descripción...

#### `sta`
Aquí va la descripción...

#### `inte`
Aquí va la descripción...

#### `spi`
Aquí va la descripción...

</details>


</details>

## pet_name_generation
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | NULL | auto_increment |  |
| `word` | tinytext |  |  | NO | NULL |  |  |
| `entry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `half` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `word`
Aquí va la descripción...

#### `entry`
Aquí va la descripción...

#### `half`
Aquí va la descripción...

</details>


</details>

## phase_area
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `AreaId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `PhaseId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `AreaId`
Aquí va la descripción...

#### `PhaseId`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## pickpocketing_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## playercondition_dbc
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `FailureDescription` | varchar(100) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `FailureDescription`
Aquí va la descripción...

</details>


</details>

## playercreateinfo
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `race` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `class` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `map` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `zone` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `race`
Aquí va la descripción...

#### `class`
Aquí va la descripción...

#### `map`
Aquí va la descripción...

#### `zone`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

</details>


</details>

## playercreateinfo_action
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `race` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `class` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `button` | smallint(5) unsigned | unsigned | PRI | NO | 0 |  |  |
| `action` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `type` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `race`
Aquí va la descripción...

#### `class`
Aquí va la descripción...

#### `button`
Aquí va la descripción...

#### `action`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

</details>


</details>

## playercreateinfo_cast_spell
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `raceMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `classMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spell` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `note` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `raceMask`
Aquí va la descripción...

#### `classMask`
Aquí va la descripción...

#### `spell`
Aquí va la descripción...

#### `note`
Aquí va la descripción...

</details>


</details>

## playercreateinfo_item
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `race` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `class` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `itemid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `amount` | tinyint(4) |  |  | NO | 1 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `race`
Aquí va la descripción...

#### `class`
Aquí va la descripción...

#### `itemid`
Aquí va la descripción...

#### `amount`
Aquí va la descripción...

</details>


</details>

## playercreateinfo_spell_custom
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `racemask` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `classmask` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Spell` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Note` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `racemask`
Aquí va la descripción...

#### `classmask`
Aquí va la descripción...

#### `Spell`
Aquí va la descripción...

#### `Note`
Aquí va la descripción...

</details>


</details>

## player_classlevelstats
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `class` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `level` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `str` | smallint(5) unsigned | unsigned |  | NO | NULL |  | strength |
| `agi` | smallint(5) unsigned | unsigned |  | NO | NULL |  | agility |
| `sta` | smallint(5) unsigned | unsigned |  | NO | NULL |  | stamina |
| `inte` | smallint(5) unsigned | unsigned |  | NO | NULL |  | intellect |
| `spi` | smallint(6) |  |  | NO | NULL |  | spirit |
| `VerifiedBuild` | int(11) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `class`
Aquí va la descripción...

#### `level`
Aquí va la descripción...

#### `str`
Aquí va la descripción...

#### `agi`
Aquí va la descripción...

#### `sta`
Aquí va la descripción...

#### `inte`
Aquí va la descripción...

#### `spi`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## player_factionchange_achievement
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alliance_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `horde_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `alliance_id`
Aquí va la descripción...

#### `horde_id`
Aquí va la descripción...

</details>


</details>

## player_factionchange_items
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `race_A` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `alliance_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `commentA` | text |  |  | YES | NULL |  |  |
| `race_H` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `horde_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `commentH` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `race_A`
Aquí va la descripción...

#### `alliance_id`
Aquí va la descripción...

#### `commentA`
Aquí va la descripción...

#### `race_H`
Aquí va la descripción...

#### `horde_id`
Aquí va la descripción...

#### `commentH`
Aquí va la descripción...

</details>


</details>

## player_factionchange_quests
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alliance_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `horde_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `alliance_id`
Aquí va la descripción...

#### `horde_id`
Aquí va la descripción...

</details>


</details>

## player_factionchange_reputations
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alliance_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `horde_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `alliance_id`
Aquí va la descripción...

#### `horde_id`
Aquí va la descripción...

</details>


</details>

## player_factionchange_spells
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alliance_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `horde_id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `alliance_id`
Aquí va la descripción...

#### `horde_id`
Aquí va la descripción...

</details>


</details>

## player_factionchange_titles
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `alliance_id` | int(11) |  | PRI | NO | NULL |  |  |
| `horde_id` | int(11) |  | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `alliance_id`
Aquí va la descripción...

#### `horde_id`
Aquí va la descripción...

</details>


</details>

## player_levelstats
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `race` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `class` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `str` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `agi` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `sta` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `inte` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |
| `spi` | tinyint(3) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `race`
Aquí va la descripción...

#### `class`
Aquí va la descripción...

#### `level`
Aquí va la descripción...

#### `str`
Aquí va la descripción...

#### `agi`
Aquí va la descripción...

#### `sta`
Aquí va la descripción...

#### `inte`
Aquí va la descripción...

#### `spi`
Aquí va la descripción...

</details>


</details>

## player_racestats
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `race` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `str` | smallint(6) |  |  | NO | NULL |  | strength |
| `agi` | smallint(6) |  |  | NO | NULL |  | agility |
| `sta` | smallint(6) |  |  | NO | NULL |  | stamina |
| `inte` | smallint(6) |  |  | NO | NULL |  | intellect |
| `spi` | smallint(6) |  |  | NO | NULL |  | spirit |

### Description of fields

<details>
<summary>Click to view</summary>

#### `race`
Aquí va la descripción...

#### `str`
Aquí va la descripción...

#### `agi`
Aquí va la descripción...

#### `sta`
Aquí va la descripción...

#### `inte`
Aquí va la descripción...

#### `spi`
Aquí va la descripción...

</details>


</details>

## player_xp_for_level
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Level` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Experience` | int(10) unsigned | unsigned |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Level`
Aquí va la descripción...

#### `Experience`
Aquí va la descripción...

</details>


</details>

## points_of_interest
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `PositionX` | float |  |  | NO | 0 |  |  |
| `PositionY` | float |  |  | NO | 0 |  |  |
| `Icon` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Importance` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Name` | text |  |  | NO | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `PositionX`
Aquí va la descripción...

#### `PositionY`
Aquí va la descripción...

#### `Icon`
Aquí va la descripción...

#### `Flags`
Aquí va la descripción...

#### `Importance`
Aquí va la descripción...

#### `Name`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## points_of_interest_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Name` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `Name`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## pool_members
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `type` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `spawnId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `poolSpawnId` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `chance` | float |  |  | NO | NULL |  |  |
| `description` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `type`
Aquí va la descripción...

#### `spawnId`
Aquí va la descripción...

#### `poolSpawnId`
Aquí va la descripción...

#### `chance`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

</details>


</details>

## pool_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Pool entry |
| `max_limit` | int(10) unsigned | unsigned |  | NO | 0 |  | Max number of objects (0) is no limit |
| `description` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `max_limit`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

</details>


</details>

## prospecting_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## quest_details
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Emote1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `Emote1`
Aquí va la descripción...

#### `Emote2`
Aquí va la descripción...

#### `Emote3`
Aquí va la descripción...

#### `Emote4`
Aquí va la descripción...

#### `EmoteDelay1`
Aquí va la descripción...

#### `EmoteDelay2`
Aquí va la descripción...

#### `EmoteDelay3`
Aquí va la descripción...

#### `EmoteDelay4`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_greeting
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Type` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `GreetEmoteType` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `GreetEmoteDelay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Greeting` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `Type`
Aquí va la descripción...

#### `GreetEmoteType`
Aquí va la descripción...

#### `GreetEmoteDelay`
Aquí va la descripción...

#### `Greeting`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_greeting_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Type` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  |  | NO | NULL |  |  |
| `Greeting` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `Type`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `Greeting`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_mail_sender
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `QuestId` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `RewardMailSenderEntry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `QuestId`
Aquí va la descripción...

#### `RewardMailSenderEntry`
Aquí va la descripción...

</details>


</details>

## quest_money_reward
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Difficulty0` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty6` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty7` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty8` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Difficulty9` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `Difficulty0`
Aquí va la descripción...

#### `Difficulty1`
Aquí va la descripción...

#### `Difficulty2`
Aquí va la descripción...

#### `Difficulty3`
Aquí va la descripción...

#### `Difficulty4`
Aquí va la descripción...

#### `Difficulty5`
Aquí va la descripción...

#### `Difficulty6`
Aquí va la descripción...

#### `Difficulty7`
Aquí va la descripción...

#### `Difficulty8`
Aquí va la descripción...

#### `Difficulty9`
Aquí va la descripción...

</details>


</details>

## quest_offer_reward
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Emote1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `Emote4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteDelay4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardText` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `Emote1`
Aquí va la descripción...

#### `Emote2`
Aquí va la descripción...

#### `Emote3`
Aquí va la descripción...

#### `Emote4`
Aquí va la descripción...

#### `EmoteDelay1`
Aquí va la descripción...

#### `EmoteDelay2`
Aquí va la descripción...

#### `EmoteDelay3`
Aquí va la descripción...

#### `EmoteDelay4`
Aquí va la descripción...

#### `RewardText`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_poi
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `QuestID` | int(11) |  | PRI | NO | 0 |  |  |
| `BlobIndex` | int(11) |  | PRI | NO | 0 |  |  |
| `Idx1` | int(11) |  | PRI | NO | NULL |  |  |
| `ObjectiveIndex` | int(11) |  |  | NO | 0 |  |  |
| `MapID` | int(11) |  |  | NO | 0 |  |  |
| `WorldMapAreaID` | int(11) |  |  | NO | 0 |  |  |
| `Floor` | int(11) |  |  | NO | 0 |  |  |
| `Priority` | int(11) |  |  | NO | 0 |  |  |
| `Flags` | int(11) |  |  | NO | 0 |  |  |
| `VerifiedBuild` | int(11) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `QuestID`
Aquí va la descripción...

#### `BlobIndex`
Aquí va la descripción...

#### `Idx1`
Aquí va la descripción...

#### `ObjectiveIndex`
Aquí va la descripción...

#### `MapID`
Aquí va la descripción...

#### `WorldMapAreaID`
Aquí va la descripción...

#### `Floor`
Aquí va la descripción...

#### `Priority`
Aquí va la descripción...

#### `Flags`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_poi_points
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `QuestID` | int(11) |  | PRI | NO | 0 |  |  |
| `Idx1` | int(11) |  | PRI | NO | 0 |  |  |
| `Idx2` | int(11) |  | PRI | NO | 0 |  |  |
| `X` | int(11) |  |  | NO | 0 |  |  |
| `Y` | int(11) |  |  | NO | 0 |  |  |
| `VerifiedBuild` | int(11) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `QuestID`
Aquí va la descripción...

#### `Idx1`
Aquí va la descripción...

#### `Idx2`
Aquí va la descripción...

#### `X`
Aquí va la descripción...

#### `Y`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_pool_members
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `questId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `poolId` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `poolIndex` | tinyint(3) unsigned | unsigned |  | NO | NULL |  | Multiple quests with the same index will always spawn together! |
| `description` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `questId`
Aquí va la descripción...

#### `poolId`
Aquí va la descripción...

#### `poolIndex`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

</details>


</details>

## quest_pool_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `poolId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `numActive` | int(10) unsigned | unsigned |  | NO | NULL |  | Number of indices to have active at any time |
| `description` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `poolId`
Aquí va la descripción...

#### `numActive`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

</details>


</details>

## quest_request_items
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `EmoteOnComplete` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `EmoteOnIncomplete` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `CompletionText` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | int(6) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `EmoteOnComplete`
Aquí va la descripción...

#### `EmoteOnIncomplete`
Aquí va la descripción...

#### `CompletionText`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `QuestType` | tinyint(3) unsigned | unsigned |  | NO | 2 |  |  |
| `QuestLevel` | smallint(6) |  |  | NO | 1 |  |  |
| `MinLevel` | smallint(6) |  |  | NO | 0 |  |  |
| `QuestSortID` | smallint(6) |  |  | NO | 0 |  |  |
| `QuestInfoID` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `SuggestedGroupNum` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredFactionId1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredFactionId2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredFactionValue1` | int(11) |  |  | NO | 0 |  |  |
| `RequiredFactionValue2` | int(11) |  |  | NO | 0 |  |  |
| `RewardNextQuest` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardXPDifficulty` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardMoney` | int(11) |  |  | NO | 0 |  |  |
| `RewardBonusMoney` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardDisplaySpell` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardSpell` | int(11) |  |  | NO | 0 |  |  |
| `RewardHonor` | int(11) |  |  | NO | 0 |  |  |
| `RewardKillHonor` | float |  |  | NO | 0 |  |  |
| `StartItem` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Flags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `MinimapTargetMark` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredPlayerKills` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardSkillId` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardSkillPoints` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardReputationMask` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `QuestGiverPortrait` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `QuestTurnInPortrait` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardItem1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardAmount1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardItem2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardAmount2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardItem3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardAmount3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardItem4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardAmount4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDrop1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDropQuantity1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDrop2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDropQuantity2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDrop3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDropQuantity3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDrop4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ItemDropQuantity4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemID1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemQuantity1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemID2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemQuantity2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemID3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemQuantity3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemID4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemQuantity4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemID5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemQuantity5` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemID6` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardChoiceItemQuantity6` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `POIContinent` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `POIx` | float |  |  | NO | 0 |  |  |
| `POIy` | float |  |  | NO | 0 |  |  |
| `POIPriority` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardTitle` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardTalents` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardArenaPoints` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardFactionID1` | smallint(5) unsigned | unsigned |  | NO | 0 |  | faction id from Faction.dbc in this case |
| `RewardFactionValue1` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionOverride1` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionID2` | smallint(5) unsigned | unsigned |  | NO | 0 |  | faction id from Faction.dbc in this case |
| `RewardFactionValue2` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionOverride2` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionID3` | smallint(5) unsigned | unsigned |  | NO | 0 |  | faction id from Faction.dbc in this case |
| `RewardFactionValue3` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionOverride3` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionID4` | smallint(5) unsigned | unsigned |  | NO | 0 |  | faction id from Faction.dbc in this case |
| `RewardFactionValue4` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionOverride4` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionID5` | smallint(5) unsigned | unsigned |  | NO | 0 |  | faction id from Faction.dbc in this case |
| `RewardFactionValue5` | int(11) |  |  | NO | 0 |  |  |
| `RewardFactionOverride5` | int(11) |  |  | NO | 0 |  |  |
| `LogTitle` | text |  |  | YES | NULL |  |  |
| `LogDescription` | text |  |  | YES | NULL |  |  |
| `QuestDescription` | text |  |  | YES | NULL |  |  |
| `AreaDescription` | text |  |  | YES | NULL |  |  |
| `QuestCompletionLog` | text |  |  | YES | NULL |  |  |
| `RequiredNpcOrGo1` | int(11) |  |  | NO | 0 |  |  |
| `RequiredNpcOrGo2` | int(11) |  |  | NO | 0 |  |  |
| `RequiredNpcOrGo3` | int(11) |  |  | NO | 0 |  |  |
| `RequiredNpcOrGo4` | int(11) |  |  | NO | 0 |  |  |
| `RequiredNpcOrGoCount1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredNpcOrGoCount2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredNpcOrGoCount3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredNpcOrGoCount4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemId1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemId2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemId3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemId4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemId5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemId6` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemCount1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemCount2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemCount3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemCount4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemCount5` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredItemCount6` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredSpell` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ObjectiveText1` | text |  |  | YES | NULL |  |  |
| `ObjectiveText2` | text |  |  | YES | NULL |  |  |
| `ObjectiveText3` | text |  |  | YES | NULL |  |  |
| `ObjectiveText4` | text |  |  | YES | NULL |  |  |
| `RewardCurrencyId1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyId2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyId3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyId4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyCount1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyCount2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyCount3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardCurrencyCount4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyId1` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyId2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyId3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyId4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyCount1` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyCount2` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyCount3` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredCurrencyCount4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `QuestGiverTextWindow` | text |  |  | YES | NULL |  |  |
| `QuestGiverTargetName` | text |  |  | YES | NULL |  |  |
| `QuestTurnTextWindow` | text |  |  | YES | NULL |  |  |
| `QuestTurnTargetName` | text |  |  | YES | NULL |  |  |
| `SoundAccept` | smallint(5) unsigned | unsigned |  | NO | 890 |  |  |
| `SoundTurnIn` | smallint(5) unsigned | unsigned |  | NO | 878 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `QuestType`
Aquí va la descripción...

#### `QuestLevel`
Aquí va la descripción...

#### `MinLevel`
Aquí va la descripción...

#### `QuestSortID`
Aquí va la descripción...

#### `QuestInfoID`
Aquí va la descripción...

#### `SuggestedGroupNum`
Aquí va la descripción...

#### `RequiredFactionId1`
Aquí va la descripción...

#### `RequiredFactionId2`
Aquí va la descripción...

#### `RequiredFactionValue1`
Aquí va la descripción...

#### `RequiredFactionValue2`
Aquí va la descripción...

#### `RewardNextQuest`
Aquí va la descripción...

#### `RewardXPDifficulty`
Aquí va la descripción...

#### `RewardMoney`
Aquí va la descripción...

#### `RewardBonusMoney`
Aquí va la descripción...

#### `RewardDisplaySpell`
Aquí va la descripción...

#### `RewardSpell`
Aquí va la descripción...

#### `RewardHonor`
Aquí va la descripción...

#### `RewardKillHonor`
Aquí va la descripción...

#### `StartItem`
Aquí va la descripción...

#### `Flags`
Aquí va la descripción...

#### `MinimapTargetMark`
Aquí va la descripción...

#### `RequiredPlayerKills`
Aquí va la descripción...

#### `RewardSkillId`
Aquí va la descripción...

#### `RewardSkillPoints`
Aquí va la descripción...

#### `RewardReputationMask`
Aquí va la descripción...

#### `QuestGiverPortrait`
Aquí va la descripción...

#### `QuestTurnInPortrait`
Aquí va la descripción...

#### `RewardItem1`
Aquí va la descripción...

#### `RewardAmount1`
Aquí va la descripción...

#### `RewardItem2`
Aquí va la descripción...

#### `RewardAmount2`
Aquí va la descripción...

#### `RewardItem3`
Aquí va la descripción...

#### `RewardAmount3`
Aquí va la descripción...

#### `RewardItem4`
Aquí va la descripción...

#### `RewardAmount4`
Aquí va la descripción...

#### `ItemDrop1`
Aquí va la descripción...

#### `ItemDropQuantity1`
Aquí va la descripción...

#### `ItemDrop2`
Aquí va la descripción...

#### `ItemDropQuantity2`
Aquí va la descripción...

#### `ItemDrop3`
Aquí va la descripción...

#### `ItemDropQuantity3`
Aquí va la descripción...

#### `ItemDrop4`
Aquí va la descripción...

#### `ItemDropQuantity4`
Aquí va la descripción...

#### `RewardChoiceItemID1`
Aquí va la descripción...

#### `RewardChoiceItemQuantity1`
Aquí va la descripción...

#### `RewardChoiceItemID2`
Aquí va la descripción...

#### `RewardChoiceItemQuantity2`
Aquí va la descripción...

#### `RewardChoiceItemID3`
Aquí va la descripción...

#### `RewardChoiceItemQuantity3`
Aquí va la descripción...

#### `RewardChoiceItemID4`
Aquí va la descripción...

#### `RewardChoiceItemQuantity4`
Aquí va la descripción...

#### `RewardChoiceItemID5`
Aquí va la descripción...

#### `RewardChoiceItemQuantity5`
Aquí va la descripción...

#### `RewardChoiceItemID6`
Aquí va la descripción...

#### `RewardChoiceItemQuantity6`
Aquí va la descripción...

#### `POIContinent`
Aquí va la descripción...

#### `POIx`
Aquí va la descripción...

#### `POIy`
Aquí va la descripción...

#### `POIPriority`
Aquí va la descripción...

#### `RewardTitle`
Aquí va la descripción...

#### `RewardTalents`
Aquí va la descripción...

#### `RewardArenaPoints`
Aquí va la descripción...

#### `RewardFactionID1`
Aquí va la descripción...

#### `RewardFactionValue1`
Aquí va la descripción...

#### `RewardFactionOverride1`
Aquí va la descripción...

#### `RewardFactionID2`
Aquí va la descripción...

#### `RewardFactionValue2`
Aquí va la descripción...

#### `RewardFactionOverride2`
Aquí va la descripción...

#### `RewardFactionID3`
Aquí va la descripción...

#### `RewardFactionValue3`
Aquí va la descripción...

#### `RewardFactionOverride3`
Aquí va la descripción...

#### `RewardFactionID4`
Aquí va la descripción...

#### `RewardFactionValue4`
Aquí va la descripción...

#### `RewardFactionOverride4`
Aquí va la descripción...

#### `RewardFactionID5`
Aquí va la descripción...

#### `RewardFactionValue5`
Aquí va la descripción...

#### `RewardFactionOverride5`
Aquí va la descripción...

#### `LogTitle`
Aquí va la descripción...

#### `LogDescription`
Aquí va la descripción...

#### `QuestDescription`
Aquí va la descripción...

#### `AreaDescription`
Aquí va la descripción...

#### `QuestCompletionLog`
Aquí va la descripción...

#### `RequiredNpcOrGo1`
Aquí va la descripción...

#### `RequiredNpcOrGo2`
Aquí va la descripción...

#### `RequiredNpcOrGo3`
Aquí va la descripción...

#### `RequiredNpcOrGo4`
Aquí va la descripción...

#### `RequiredNpcOrGoCount1`
Aquí va la descripción...

#### `RequiredNpcOrGoCount2`
Aquí va la descripción...

#### `RequiredNpcOrGoCount3`
Aquí va la descripción...

#### `RequiredNpcOrGoCount4`
Aquí va la descripción...

#### `RequiredItemId1`
Aquí va la descripción...

#### `RequiredItemId2`
Aquí va la descripción...

#### `RequiredItemId3`
Aquí va la descripción...

#### `RequiredItemId4`
Aquí va la descripción...

#### `RequiredItemId5`
Aquí va la descripción...

#### `RequiredItemId6`
Aquí va la descripción...

#### `RequiredItemCount1`
Aquí va la descripción...

#### `RequiredItemCount2`
Aquí va la descripción...

#### `RequiredItemCount3`
Aquí va la descripción...

#### `RequiredItemCount4`
Aquí va la descripción...

#### `RequiredItemCount5`
Aquí va la descripción...

#### `RequiredItemCount6`
Aquí va la descripción...

#### `RequiredSpell`
Aquí va la descripción...

#### `ObjectiveText1`
Aquí va la descripción...

#### `ObjectiveText2`
Aquí va la descripción...

#### `ObjectiveText3`
Aquí va la descripción...

#### `ObjectiveText4`
Aquí va la descripción...

#### `RewardCurrencyId1`
Aquí va la descripción...

#### `RewardCurrencyId2`
Aquí va la descripción...

#### `RewardCurrencyId3`
Aquí va la descripción...

#### `RewardCurrencyId4`
Aquí va la descripción...

#### `RewardCurrencyCount1`
Aquí va la descripción...

#### `RewardCurrencyCount2`
Aquí va la descripción...

#### `RewardCurrencyCount3`
Aquí va la descripción...

#### `RewardCurrencyCount4`
Aquí va la descripción...

#### `RequiredCurrencyId1`
Aquí va la descripción...

#### `RequiredCurrencyId2`
Aquí va la descripción...

#### `RequiredCurrencyId3`
Aquí va la descripción...

#### `RequiredCurrencyId4`
Aquí va la descripción...

#### `RequiredCurrencyCount1`
Aquí va la descripción...

#### `RequiredCurrencyCount2`
Aquí va la descripción...

#### `RequiredCurrencyCount3`
Aquí va la descripción...

#### `RequiredCurrencyCount4`
Aquí va la descripción...

#### `QuestGiverTextWindow`
Aquí va la descripción...

#### `QuestGiverTargetName`
Aquí va la descripción...

#### `QuestTurnTextWindow`
Aquí va la descripción...

#### `QuestTurnTargetName`
Aquí va la descripción...

#### `SoundAccept`
Aquí va la descripción...

#### `SoundTurnIn`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## quest_template_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `MaxLevel` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `AllowableClasses` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SourceSpellID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `PrevQuestID` | int(11) |  |  | NO | 0 |  |  |
| `NextQuestID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ExclusiveGroup` | int(11) |  |  | NO | 0 |  |  |
| `BreadcrumbForQuestId` | int(11) |  |  | NO | 0 |  |  |
| `RewardMailTemplateID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardMailDelay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredSkillID` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredSkillPoints` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredMinRepFaction` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredMaxRepFaction` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `RequiredMinRepValue` | int(11) |  |  | NO | 0 |  |  |
| `RequiredMaxRepValue` | int(11) |  |  | NO | 0 |  |  |
| `ProvidedItemCount` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `SpecialFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `AllowableRaces` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `TimeAllowed` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AbandonSpellID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `QuestMaxScalingLevel` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardMoneyDifficulty` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RewardMoneyMultiplier` | float |  |  | NO | 1 |  |  |
| `RequiredMoney` | int(11) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `MaxLevel`
Aquí va la descripción...

#### `AllowableClasses`
Aquí va la descripción...

#### `SourceSpellID`
Aquí va la descripción...

#### `PrevQuestID`
Aquí va la descripción...

#### `NextQuestID`
Aquí va la descripción...

#### `ExclusiveGroup`
Aquí va la descripción...

#### `BreadcrumbForQuestId`
Aquí va la descripción...

#### `RewardMailTemplateID`
Aquí va la descripción...

#### `RewardMailDelay`
Aquí va la descripción...

#### `RequiredSkillID`
Aquí va la descripción...

#### `RequiredSkillPoints`
Aquí va la descripción...

#### `RequiredMinRepFaction`
Aquí va la descripción...

#### `RequiredMaxRepFaction`
Aquí va la descripción...

#### `RequiredMinRepValue`
Aquí va la descripción...

#### `RequiredMaxRepValue`
Aquí va la descripción...

#### `ProvidedItemCount`
Aquí va la descripción...

#### `SpecialFlags`
Aquí va la descripción...

#### `AllowableRaces`
Aquí va la descripción...

#### `TimeAllowed`
Aquí va la descripción...

#### `AbandonSpellID`
Aquí va la descripción...

#### `QuestMaxScalingLevel`
Aquí va la descripción...

#### `RewardMoneyDifficulty`
Aquí va la descripción...

#### `RewardMoneyMultiplier`
Aquí va la descripción...

#### `RequiredMoney`
Aquí va la descripción...

</details>


</details>

## quest_template_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Title` | text |  |  | YES | NULL |  |  |
| `Details` | text |  |  | YES | NULL |  |  |
| `Objectives` | text |  |  | YES | NULL |  |  |
| `OfferRewardText` | text |  |  | YES | NULL |  |  |
| `RequestItemsText` | text |  |  | YES | NULL |  |  |
| `EndText` | text |  |  | YES | NULL |  |  |
| `CompletedText` | text |  |  | YES | NULL |  |  |
| `ObjectiveText1` | text |  |  | YES | NULL |  |  |
| `ObjectiveText2` | text |  |  | YES | NULL |  |  |
| `ObjectiveText3` | text |  |  | YES | NULL |  |  |
| `ObjectiveText4` | text |  |  | YES | NULL |  |  |
| `QuestGiverTextWindow` | text |  |  | YES | NULL |  |  |
| `QuestGiverTargetName` | text |  |  | YES | NULL |  |  |
| `QuestTurnTextWindow` | text |  |  | YES | NULL |  |  |
| `QuestTurnTargetName` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `Title`
Aquí va la descripción...

#### `Details`
Aquí va la descripción...

#### `Objectives`
Aquí va la descripción...

#### `OfferRewardText`
Aquí va la descripción...

#### `RequestItemsText`
Aquí va la descripción...

#### `EndText`
Aquí va la descripción...

#### `CompletedText`
Aquí va la descripción...

#### `ObjectiveText1`
Aquí va la descripción...

#### `ObjectiveText2`
Aquí va la descripción...

#### `ObjectiveText3`
Aquí va la descripción...

#### `ObjectiveText4`
Aquí va la descripción...

#### `QuestGiverTextWindow`
Aquí va la descripción...

#### `QuestGiverTargetName`
Aquí va la descripción...

#### `QuestTurnTextWindow`
Aquí va la descripción...

#### `QuestTurnTargetName`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## reference_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## reputation_reward_rate
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `faction` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest_rate` | float |  |  | NO | 1 |  |  |
| `quest_daily_rate` | float |  |  | NO | 1 |  |  |
| `quest_weekly_rate` | float |  |  | NO | 1 |  |  |
| `quest_monthly_rate` | float |  |  | NO | 1 |  |  |
| `quest_repeatable_rate` | float |  |  | NO | 1 |  |  |
| `creature_rate` | float |  |  | NO | 1 |  |  |
| `spell_rate` | float |  |  | NO | 1 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `faction`
Aquí va la descripción...

#### `quest_rate`
Aquí va la descripción...

#### `quest_daily_rate`
Aquí va la descripción...

#### `quest_weekly_rate`
Aquí va la descripción...

#### `quest_monthly_rate`
Aquí va la descripción...

#### `quest_repeatable_rate`
Aquí va la descripción...

#### `creature_rate`
Aquí va la descripción...

#### `spell_rate`
Aquí va la descripción...

</details>


</details>

## reputation_spillover_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `faction` | smallint(5) unsigned | unsigned | PRI | NO | 0 |  | faction entry |
| `faction1` | smallint(5) unsigned | unsigned |  | NO | 0 |  | faction to give spillover for |
| `rate_1` | float |  |  | NO | 0 |  | the given rep points * rate |
| `rank_1` | tinyint(3) unsigned | unsigned |  | NO | 0 |  | max rank,above this will not give any spillover |
| `faction2` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `rate_2` | float |  |  | NO | 0 |  |  |
| `rank_2` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `faction3` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `rate_3` | float |  |  | NO | 0 |  |  |
| `rank_3` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `faction4` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `rate_4` | float |  |  | NO | 0 |  |  |
| `rank_4` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `faction5` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `rate_5` | float |  |  | NO | 0 |  |  |
| `rank_5` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `faction`
Aquí va la descripción...

#### `faction1`
Aquí va la descripción...

#### `rate_1`
Aquí va la descripción...

#### `rank_1`
Aquí va la descripción...

#### `faction2`
Aquí va la descripción...

#### `rate_2`
Aquí va la descripción...

#### `rank_2`
Aquí va la descripción...

#### `faction3`
Aquí va la descripción...

#### `rate_3`
Aquí va la descripción...

#### `rank_3`
Aquí va la descripción...

#### `faction4`
Aquí va la descripción...

#### `rate_4`
Aquí va la descripción...

#### `rank_4`
Aquí va la descripción...

#### `faction5`
Aquí va la descripción...

#### `rate_5`
Aquí va la descripción...

#### `rank_5`
Aquí va la descripción...

</details>


</details>

## script_spline_chain_meta
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `chainId` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `splineId` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `expectedDuration` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `msUntilNext` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `velocity` | float |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `chainId`
Aquí va la descripción...

#### `splineId`
Aquí va la descripción...

#### `expectedDuration`
Aquí va la descripción...

#### `msUntilNext`
Aquí va la descripción...

#### `velocity`
Aquí va la descripción...

</details>


</details>

## script_spline_chain_waypoints
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `chainId` | smallint(5) unsigned | unsigned | PRI | NO | NULL |  |  |
| `splineId` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `wpId` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `x` | float |  |  | NO | NULL |  |  |
| `y` | float |  |  | NO | NULL |  |  |
| `z` | float |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `chainId`
Aquí va la descripción...

#### `splineId`
Aquí va la descripción...

#### `wpId`
Aquí va la descripción...

#### `x`
Aquí va la descripción...

#### `y`
Aquí va la descripción...

#### `z`
Aquí va la descripción...

</details>


</details>

## script_waypoint
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | creature_template entry |
| `pointid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `location_x` | float |  |  | NO | 0 |  |  |
| `location_y` | float |  |  | NO | 0 |  |  |
| `location_z` | float |  |  | NO | 0 |  |  |
| `waittime` | int(10) unsigned | unsigned |  | NO | 0 |  | waittime in millisecs |
| `point_comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `pointid`
Aquí va la descripción...

#### `location_x`
Aquí va la descripción...

#### `location_y`
Aquí va la descripción...

#### `location_z`
Aquí va la descripción...

#### `waittime`
Aquí va la descripción...

#### `point_comment`
Aquí va la descripción...

</details>


</details>

## skill_discovery_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spellId` | int(10) unsigned | unsigned | PRI | NO | 0 |  | SpellId of the discoverable spell |
| `reqSpell` | int(10) unsigned | unsigned | PRI | NO | 0 |  | spell requirement |
| `reqSkillValue` | smallint(5) unsigned | unsigned |  | NO | 0 |  | skill points requirement |
| `chance` | float |  |  | NO | 0 |  | chance to discover |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spellId`
Aquí va la descripción...

#### `reqSpell`
Aquí va la descripción...

#### `reqSkillValue`
Aquí va la descripción...

#### `chance`
Aquí va la descripción...

</details>


</details>

## skill_extra_item_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spellId` | int(10) unsigned | unsigned | PRI | NO | 0 |  | SpellId of the item creation spell |
| `requiredSpecialization` | int(10) unsigned | unsigned |  | NO | 0 |  | Specialization spell id |
| `additionalCreateChance` | float |  |  | NO | 0 |  | chance to create add |
| `additionalMaxNum` | tinyint(3) unsigned | unsigned |  | NO | 0 |  | max num of adds |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spellId`
Aquí va la descripción...

#### `requiredSpecialization`
Aquí va la descripción...

#### `additionalCreateChance`
Aquí va la descripción...

#### `additionalMaxNum`
Aquí va la descripción...

</details>


</details>

## skill_fishing_base_level
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Area identifier |
| `skill` | smallint(6) |  |  | NO | 0 |  | Base skill level requirement |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `skill`
Aquí va la descripción...

</details>


</details>

## skill_perfect_item_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spellId` | int(10) unsigned | unsigned | PRI | NO | 0 |  | SpellId of the item creation spell |
| `requiredSpecialization` | int(10) unsigned | unsigned |  | NO | 0 |  | Specialization spell id |
| `perfectCreateChance` | float |  |  | NO | 0 |  | chance to create the perfect item instead |
| `perfectItemType` | int(10) unsigned | unsigned |  | NO | 0 |  | perfect item type to create instead |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spellId`
Aquí va la descripción...

#### `requiredSpecialization`
Aquí va la descripción...

#### `perfectCreateChance`
Aquí va la descripción...

#### `perfectItemType`
Aquí va la descripción...

</details>


</details>

## skinning_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## smart_scripts
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entryorguid` | int(11) |  | PRI | NO | NULL |  |  |
| `source_type` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `id` | smallint(5) unsigned | unsigned | PRI | NO | 0 |  |  |
| `link` | smallint(5) unsigned | unsigned | PRI | NO | 0 |  |  |
| `event_type` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `event_phase_mask` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `event_chance` | tinyint(3) unsigned | unsigned |  | NO | 100 |  |  |
| `event_flags` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `event_param1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `event_param2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `event_param3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `event_param4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `event_param5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `action_type` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `action_param1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `action_param2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `action_param3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `action_param4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `action_param5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `action_param6` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `target_type` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `target_param1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `target_param2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `target_param3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `target_x` | float |  |  | NO | 0 |  |  |
| `target_y` | float |  |  | NO | 0 |  |  |
| `target_z` | float |  |  | NO | 0 |  |  |
| `target_o` | float |  |  | NO | 0 |  |  |
| `comment` | text |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entryorguid`
Aquí va la descripción...

#### `source_type`
Aquí va la descripción...

#### `id`
Aquí va la descripción...

#### `link`
Aquí va la descripción...

#### `event_type`
Aquí va la descripción...

#### `event_phase_mask`
Aquí va la descripción...

#### `event_chance`
Aquí va la descripción...

#### `event_flags`
Aquí va la descripción...

#### `event_param1`
Aquí va la descripción...

#### `event_param2`
Aquí va la descripción...

#### `event_param3`
Aquí va la descripción...

#### `event_param4`
Aquí va la descripción...

#### `event_param5`
Aquí va la descripción...

#### `action_type`
Aquí va la descripción...

#### `action_param1`
Aquí va la descripción...

#### `action_param2`
Aquí va la descripción...

#### `action_param3`
Aquí va la descripción...

#### `action_param4`
Aquí va la descripción...

#### `action_param5`
Aquí va la descripción...

#### `action_param6`
Aquí va la descripción...

#### `target_type`
Aquí va la descripción...

#### `target_param1`
Aquí va la descripción...

#### `target_param2`
Aquí va la descripción...

#### `target_param3`
Aquí va la descripción...

#### `target_x`
Aquí va la descripción...

#### `target_y`
Aquí va la descripción...

#### `target_z`
Aquí va la descripción...

#### `target_o`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## spawn_group
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `groupId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `spawnType` | tinyint(3) unsigned | unsigned | PRI | NO | NULL |  |  |
| `spawnId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `groupId`
Aquí va la descripción...

#### `spawnType`
Aquí va la descripción...

#### `spawnId`
Aquí va la descripción...

</details>


</details>

## spawn_group_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `groupId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `groupName` | varchar(100) |  |  | NO | NULL |  |  |
| `groupFlags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `groupId`
Aquí va la descripción...

#### `groupName`
Aquí va la descripción...

#### `groupFlags`
Aquí va la descripción...

</details>


</details>

## spelldifficulty_dbc
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `spellid0` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spellid1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spellid2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `spellid3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `spellid0`
Aquí va la descripción...

#### `spellid1`
Aquí va la descripción...

#### `spellid2`
Aquí va la descripción...

#### `spellid3`
Aquí va la descripción...

</details>


</details>

## spelleffect_dbc
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Effect` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectAmplitude` | float |  |  | NO | 0 |  |  |
| `EffectAura` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectAuraPeriod` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectBasePoints` | int(11) |  |  | NO | 0 |  |  |
| `EffectBonusCoefficient` | float |  |  | NO | 0 |  |  |
| `EffectChainAmplitude` | float |  |  | NO | 0 |  |  |
| `EffectChainTargets` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectDieSides` | int(11) |  |  | NO | 0 |  |  |
| `EffectItemType` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectMechanic` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectMiscValue` | int(11) |  |  | NO | 0 |  |  |
| `EffectMiscValueB` | int(11) |  |  | NO | 0 |  |  |
| `EffectPointsPerResource` | float |  |  | NO | 0 |  |  |
| `EffectRadiusIndex` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectRadiusMaxIndex` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectRealPointsPerLevel` | float |  |  | NO | 0 |  |  |
| `EffectSpellClassMaskA` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectSpellClassMaskB` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectSpellClassMaskC` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectTriggerSpell` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectImplicitTargetA` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `EffectImplicitTargetB` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellID` | int(10) unsigned | unsigned |  | NO | NULL |  |  |
| `EffectIndex` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Comment` | varchar(128) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `Effect`
Aquí va la descripción...

#### `EffectAmplitude`
Aquí va la descripción...

#### `EffectAura`
Aquí va la descripción...

#### `EffectAuraPeriod`
Aquí va la descripción...

#### `EffectBasePoints`
Aquí va la descripción...

#### `EffectBonusCoefficient`
Aquí va la descripción...

#### `EffectChainAmplitude`
Aquí va la descripción...

#### `EffectChainTargets`
Aquí va la descripción...

#### `EffectDieSides`
Aquí va la descripción...

#### `EffectItemType`
Aquí va la descripción...

#### `EffectMechanic`
Aquí va la descripción...

#### `EffectMiscValue`
Aquí va la descripción...

#### `EffectMiscValueB`
Aquí va la descripción...

#### `EffectPointsPerResource`
Aquí va la descripción...

#### `EffectRadiusIndex`
Aquí va la descripción...

#### `EffectRadiusMaxIndex`
Aquí va la descripción...

#### `EffectRealPointsPerLevel`
Aquí va la descripción...

#### `EffectSpellClassMaskA`
Aquí va la descripción...

#### `EffectSpellClassMaskB`
Aquí va la descripción...

#### `EffectSpellClassMaskC`
Aquí va la descripción...

#### `EffectTriggerSpell`
Aquí va la descripción...

#### `EffectImplicitTargetA`
Aquí va la descripción...

#### `EffectImplicitTargetB`
Aquí va la descripción...

#### `SpellID`
Aquí va la descripción...

#### `EffectIndex`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## spell_area
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spell` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `area` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest_start` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `quest_end` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `aura_spell` | int(11) |  | PRI | NO | 0 |  |  |
| `racemask` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `gender` | tinyint(3) unsigned | unsigned | PRI | NO | 2 |  |  |
| `flags` | tinyint(3) unsigned | unsigned |  | NO | 3 |  |  |
| `quest_start_status` | int(11) |  |  | NO | 64 |  |  |
| `quest_end_status` | int(11) |  |  | NO | 11 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spell`
Aquí va la descripción...

#### `area`
Aquí va la descripción...

#### `quest_start`
Aquí va la descripción...

#### `quest_end`
Aquí va la descripción...

#### `aura_spell`
Aquí va la descripción...

#### `racemask`
Aquí va la descripción...

#### `gender`
Aquí va la descripción...

#### `flags`
Aquí va la descripción...

#### `quest_start_status`
Aquí va la descripción...

#### `quest_end_status`
Aquí va la descripción...

</details>


</details>

## spell_custom_attr
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  | spell id |
| `attributes` | int(10) unsigned | unsigned |  | NO | 0 |  | SpellCustomAttributes |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `attributes`
Aquí va la descripción...

</details>


</details>

## spell_dbc
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Attributes` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx4` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx5` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx6` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx7` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx8` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx9` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesEx10` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `CastingTimeIndex` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `DurationIndex` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `RangeIndex` | int(10) unsigned | unsigned |  | NO | 1 |  |  |
| `SchoolMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellAuraOptionsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellCastingRequirementsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellCategoriesId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellClassOptionsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellEquippedItemsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellInterruptsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellLevelsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellTargetRestrictionsId` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellName` | varchar(128) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `Attributes`
Aquí va la descripción...

#### `AttributesEx`
Aquí va la descripción...

#### `AttributesEx2`
Aquí va la descripción...

#### `AttributesEx3`
Aquí va la descripción...

#### `AttributesEx4`
Aquí va la descripción...

#### `AttributesEx5`
Aquí va la descripción...

#### `AttributesEx6`
Aquí va la descripción...

#### `AttributesEx7`
Aquí va la descripción...

#### `AttributesEx8`
Aquí va la descripción...

#### `AttributesEx9`
Aquí va la descripción...

#### `AttributesEx10`
Aquí va la descripción...

#### `CastingTimeIndex`
Aquí va la descripción...

#### `DurationIndex`
Aquí va la descripción...

#### `RangeIndex`
Aquí va la descripción...

#### `SchoolMask`
Aquí va la descripción...

#### `SpellAuraOptionsId`
Aquí va la descripción...

#### `SpellCastingRequirementsId`
Aquí va la descripción...

#### `SpellCategoriesId`
Aquí va la descripción...

#### `SpellClassOptionsId`
Aquí va la descripción...

#### `SpellEquippedItemsId`
Aquí va la descripción...

#### `SpellInterruptsId`
Aquí va la descripción...

#### `SpellLevelsId`
Aquí va la descripción...

#### `SpellTargetRestrictionsId`
Aquí va la descripción...

#### `SpellName`
Aquí va la descripción...

</details>


</details>

## spell_enchant_proc_data
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EnchantID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Chance` | float |  |  | NO | 0 |  |  |
| `ProcsPerMinute` | float |  |  | NO | 0 |  |  |
| `HitMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `EnchantID`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `ProcsPerMinute`
Aquí va la descripción...

#### `HitMask`
Aquí va la descripción...

#### `AttributesMask`
Aquí va la descripción...

</details>


</details>

## spell_group
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `spell_id` | int(11) |  | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `spell_id`
Aquí va la descripción...

</details>


</details>

## spell_group_stack_rules
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `group_id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `stack_rule` | tinyint(4) |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `group_id`
Aquí va la descripción...

#### `stack_rule`
Aquí va la descripción...

</details>


</details>

## spell_learn_spell
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `SpellID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Active` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `SpellID`
Aquí va la descripción...

#### `Active`
Aquí va la descripción...

</details>


</details>

## spell_linked_spell
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spell_trigger` | int(11) |  | PRI | NO | NULL |  |  |
| `spell_effect` | int(11) |  | PRI | NO | 0 |  |  |
| `type` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `comment` | text |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spell_trigger`
Aquí va la descripción...

#### `spell_effect`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## spell_loot_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Item` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Reference` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 100 |  |  |
| `QuestRequired` | tinyint(1) |  |  | NO | 0 |  |  |
| `IsCurrency` | tinyint(1) |  |  | NO | 0 |  |  |
| `LootMode` | smallint(5) unsigned | unsigned |  | NO | 1 |  |  |
| `GroupId` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `MinCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `MaxCount` | tinyint(3) unsigned | unsigned |  | NO | 1 |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Entry`
Aquí va la descripción...

#### `Item`
Aquí va la descripción...

#### `Reference`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `QuestRequired`
Aquí va la descripción...

#### `IsCurrency`
Aquí va la descripción...

#### `LootMode`
Aquí va la descripción...

#### `GroupId`
Aquí va la descripción...

#### `MinCount`
Aquí va la descripción...

#### `MaxCount`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## spell_pet_auras
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spell` | int(10) unsigned | unsigned | PRI | NO | NULL |  | dummy spell id |
| `effectId` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `pet` | int(10) unsigned | unsigned | PRI | NO | 0 |  | pet id; 0 = all |
| `aura` | int(10) unsigned | unsigned |  | NO | NULL |  | pet aura id |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spell`
Aquí va la descripción...

#### `effectId`
Aquí va la descripción...

#### `pet`
Aquí va la descripción...

#### `aura`
Aquí va la descripción...

</details>


</details>

## spell_proc
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SpellId` | int(11) |  | PRI | NO | 0 |  |  |
| `SchoolMask` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellFamilyName` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellFamilyMask0` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellFamilyMask1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellFamilyMask2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ProcFlags` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellTypeMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SpellPhaseMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `HitMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `AttributesMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `DisableEffectsMask` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ProcsPerMinute` | float |  |  | NO | 0 |  |  |
| `Chance` | float |  |  | NO | 0 |  |  |
| `Cooldown` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Charges` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `SpellId`
Aquí va la descripción...

#### `SchoolMask`
Aquí va la descripción...

#### `SpellFamilyName`
Aquí va la descripción...

#### `SpellFamilyMask0`
Aquí va la descripción...

#### `SpellFamilyMask1`
Aquí va la descripción...

#### `SpellFamilyMask2`
Aquí va la descripción...

#### `ProcFlags`
Aquí va la descripción...

#### `SpellTypeMask`
Aquí va la descripción...

#### `SpellPhaseMask`
Aquí va la descripción...

#### `HitMask`
Aquí va la descripción...

#### `AttributesMask`
Aquí va la descripción...

#### `DisableEffectsMask`
Aquí va la descripción...

#### `ProcsPerMinute`
Aquí va la descripción...

#### `Chance`
Aquí va la descripción...

#### `Cooldown`
Aquí va la descripción...

#### `Charges`
Aquí va la descripción...

</details>


</details>

## spell_ranks
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `first_spell_id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `spell_id` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `rank` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `first_spell_id`
Aquí va la descripción...

#### `spell_id`
Aquí va la descripción...

#### `rank`
Aquí va la descripción...

</details>


</details>

## spell_required
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spell_id` | int(11) |  | PRI | NO | 0 |  |  |
| `req_spell` | int(11) |  | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spell_id`
Aquí va la descripción...

#### `req_spell`
Aquí va la descripción...

</details>


</details>

## spell_scripts
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `effIndex` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `delay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `command` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `datalong` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `datalong2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `dataint` | int(11) |  |  | NO | 0 |  |  |
| `x` | float |  |  | NO | 0 |  |  |
| `y` | float |  |  | NO | 0 |  |  |
| `z` | float |  |  | NO | 0 |  |  |
| `o` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `effIndex`
Aquí va la descripción...

#### `delay`
Aquí va la descripción...

#### `command`
Aquí va la descripción...

#### `datalong`
Aquí va la descripción...

#### `datalong2`
Aquí va la descripción...

#### `dataint`
Aquí va la descripción...

#### `x`
Aquí va la descripción...

#### `y`
Aquí va la descripción...

#### `z`
Aquí va la descripción...

#### `o`
Aquí va la descripción...

</details>


</details>

## spell_script_names
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `spell_id` | int(11) |  | PRI | NO | NULL |  |  |
| `ScriptName` | varchar(64) |  | PRI | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `spell_id`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

</details>


</details>

## spell_target_position
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Identifier |
| `EffectIndex` | tinyint(3) unsigned | unsigned | PRI | NO | 0 |  |  |
| `MapID` | smallint(5) unsigned | unsigned |  | NO | 0 |  |  |
| `PositionX` | float |  |  | NO | 0 |  |  |
| `PositionY` | float |  |  | NO | 0 |  |  |
| `PositionZ` | float |  |  | NO | 0 |  |  |
| `Orientation` | float |  |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `EffectIndex`
Aquí va la descripción...

#### `MapID`
Aquí va la descripción...

#### `PositionX`
Aquí va la descripción...

#### `PositionY`
Aquí va la descripción...

#### `PositionZ`
Aquí va la descripción...

#### `Orientation`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## spell_threat
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `flatMod` | int(11) |  |  | YES | NULL |  |  |
| `pctMod` | float |  |  | NO | 1 |  | threat multiplier for damage/healing |
| `apPctMod` | float |  |  | NO | 0 |  | additional threat bonus from attack power |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `flatMod`
Aquí va la descripción...

#### `pctMod`
Aquí va la descripción...

#### `apPctMod`
Aquí va la descripción...

</details>


</details>

## summon_properties_parameters
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `RecID` | int(10) unsigned | unsigned | PRI | NO | NULL |  | SummonProperties.dbc Identifier |
| `ParamType` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `RecID`
Aquí va la descripción...

#### `ParamType`
Aquí va la descripción...

</details>


</details>

## taxi_level_data
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TaxiNodeId` | smallint(6) |  | PRI | NO | NULL |  |  |
| `Level` | tinyint(4) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `TaxiNodeId`
Aquí va la descripción...

#### `Level`
Aquí va la descripción...

</details>


</details>

## terrain_swap_defaults
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `MapId` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `TerrainSwapMap` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `MapId`
Aquí va la descripción...

#### `TerrainSwapMap`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## terrain_worldmap
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TerrainSwapMap` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `WorldMapArea` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `Comment` | varchar(255) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `TerrainSwapMap`
Aquí va la descripción...

#### `WorldMapArea`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

## trainer
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `Type` | tinyint(3) unsigned | unsigned |  | NO | 2 |  |  |
| `Requirement` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `Greeting` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `Type`
Aquí va la descripción...

#### `Requirement`
Aquí va la descripción...

#### `Greeting`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## trainer_locale
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `locale` | varchar(4) |  | PRI | NO | NULL |  |  |
| `Greeting_lang` | text |  |  | YES | NULL |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `Id`
Aquí va la descripción...

#### `locale`
Aquí va la descripción...

#### `Greeting_lang`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## trainer_spell
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TrainerId` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `SpellId` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `MoneyCost` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ReqSkillLine` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ReqSkillRank` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ReqAbility1` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ReqAbility2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ReqAbility3` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `ReqLevel` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `VerifiedBuild` | smallint(6) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `TrainerId`
Aquí va la descripción...

#### `SpellId`
Aquí va la descripción...

#### `MoneyCost`
Aquí va la descripción...

#### `ReqSkillLine`
Aquí va la descripción...

#### `ReqSkillRank`
Aquí va la descripción...

#### `ReqAbility1`
Aquí va la descripción...

#### `ReqAbility2`
Aquí va la descripción...

#### `ReqAbility3`
Aquí va la descripción...

#### `ReqLevel`
Aquí va la descripción...

#### `VerifiedBuild`
Aquí va la descripción...

</details>


</details>

## transports
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | NULL | auto_increment |  |
| `entry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `name` | text |  |  | YES | NULL |  |  |
| `phaseUseFlags` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `phaseid` | int(11) |  |  | NO | 0 |  |  |
| `phasegroup` | int(11) |  |  | NO | 0 |  |  |
| `ScriptName` | varchar(64) |  |  | NO | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `entry`
Aquí va la descripción...

#### `name`
Aquí va la descripción...

#### `phaseUseFlags`
Aquí va la descripción...

#### `phaseid`
Aquí va la descripción...

#### `phasegroup`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

</details>


</details>

## trinity_string
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `content_default` | text |  |  | NO | NULL |  |  |
| `content_loc1` | text |  |  | YES | NULL |  |  |
| `content_loc2` | text |  |  | YES | NULL |  |  |
| `content_loc3` | text |  |  | YES | NULL |  |  |
| `content_loc4` | text |  |  | YES | NULL |  |  |
| `content_loc5` | text |  |  | YES | NULL |  |  |
| `content_loc6` | text |  |  | YES | NULL |  |  |
| `content_loc7` | text |  |  | YES | NULL |  |  |
| `content_loc8` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `content_default`
Aquí va la descripción...

#### `content_loc1`
Aquí va la descripción...

#### `content_loc2`
Aquí va la descripción...

#### `content_loc3`
Aquí va la descripción...

#### `content_loc4`
Aquí va la descripción...

#### `content_loc5`
Aquí va la descripción...

#### `content_loc6`
Aquí va la descripción...

#### `content_loc7`
Aquí va la descripción...

#### `content_loc8`
Aquí va la descripción...

</details>


</details>

## updates
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `name` | varchar(200) |  | PRI | NO | NULL |  |  |
| `hash` | varchar(40) |  |  | YES | NULL |  |  |
| `state` | enum('RELEASED','ARCHIVED') |  |  | NO | 'RELEASED' |  | defines if an update is released or archived. |
| `timestamp` | timestamp |  |  | NO | current_timestamp() |  | timestamp when the query was applied. |
| `speed` | int(10) unsigned | unsigned |  | NO | 0 |  | time the query takes to apply in ms. |

### Description of fields

<details>
<summary>Click to view</summary>

#### `name`
Aquí va la descripción...

#### `hash`
Aquí va la descripción...

#### `state`
Aquí va la descripción...

#### `timestamp`
Aquí va la descripción...

#### `speed`
Aquí va la descripción...

</details>


</details>

## updates_include
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `path` | varchar(200) |  | PRI | NO | NULL |  |  |
| `state` | enum('RELEASED','ARCHIVED') |  |  | NO | 'RELEASED' |  | defines if the directory contains released or archived updates. |

### Description of fields

<details>
<summary>Click to view</summary>

#### `path`
Aquí va la descripción...

#### `state`
Aquí va la descripción...

</details>


</details>

## vehicle_accessory
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `guid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `accessory_entry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `seat_id` | tinyint(4) |  | PRI | NO | 0 |  |  |
| `minion` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `description` | text |  |  | NO | NULL |  |  |
| `summontype` | tinyint(3) unsigned | unsigned |  | NO | 6 |  | see enum TempSummonType |
| `summontimer` | int(10) unsigned | unsigned |  | NO | 30000 |  | timer, only relevant for certain summontypes |

### Description of fields

<details>
<summary>Click to view</summary>

#### `guid`
Aquí va la descripción...

#### `accessory_entry`
Aquí va la descripción...

#### `seat_id`
Aquí va la descripción...

#### `minion`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

#### `summontype`
Aquí va la descripción...

#### `summontimer`
Aquí va la descripción...

</details>


</details>

## vehicle_seat_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SeatEntry` | int(10) unsigned | unsigned | PRI | NO | NULL |  | VehicleSeatEntry.dbc identifier |
| `SeatOffsetX` | float |  |  | YES | 0 |  |  |
| `SeatOffsetY` | float |  |  | YES | 0 |  |  |
| `SeatOffsetZ` | float |  |  | YES | 0 |  |  |
| `SeatOffsetO` | float |  |  | YES | 0 |  | Seat Orientation override value |
| `ExitParamX` | float |  |  | YES | 0 |  |  |
| `ExitParamY` | float |  |  | YES | 0 |  |  |
| `ExitParamZ` | float |  |  | YES | 0 |  |  |
| `ExitParamO` | float |  |  | YES | 0 |  |  |
| `ExitParamValue` | tinyint(1) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `SeatEntry`
Aquí va la descripción...

#### `SeatOffsetX`
Aquí va la descripción...

#### `SeatOffsetY`
Aquí va la descripción...

#### `SeatOffsetZ`
Aquí va la descripción...

#### `SeatOffsetO`
Aquí va la descripción...

#### `ExitParamX`
Aquí va la descripción...

#### `ExitParamY`
Aquí va la descripción...

#### `ExitParamZ`
Aquí va la descripción...

#### `ExitParamO`
Aquí va la descripción...

#### `ExitParamValue`
Aquí va la descripción...

</details>


</details>

## vehicle_template_accessory
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `accessory_entry` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `seat_id` | tinyint(4) |  | PRI | NO | 0 |  |  |
| `minion` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `description` | text |  |  | NO | NULL |  |  |
| `summontype` | tinyint(3) unsigned | unsigned |  | NO | 6 |  | see enum TempSummonType |
| `summontimer` | int(10) unsigned | unsigned |  | NO | 30000 |  | timer, only relevant for certain summontypes |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `accessory_entry`
Aquí va la descripción...

#### `seat_id`
Aquí va la descripción...

#### `minion`
Aquí va la descripción...

#### `description`
Aquí va la descripción...

#### `summontype`
Aquí va la descripción...

#### `summontimer`
Aquí va la descripción...

</details>


</details>

## version
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `core_version` | varchar(255) |  |  | NO | NULL |  |  |
| `core_revision` | varchar(120) |  |  | YES | NULL |  |  |
| `db_version` | varchar(120) |  |  | YES | NULL |  |  |
| `cache_id` | int(11) |  |  | YES | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `core_version`
Aquí va la descripción...

#### `core_revision`
Aquí va la descripción...

#### `db_version`
Aquí va la descripción...

#### `cache_id`
Aquí va la descripción...

</details>


</details>

## warden_checks
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | smallint(5) unsigned | unsigned | PRI | NO | NULL | auto_increment |  |
| `type` | tinyint(3) unsigned | unsigned |  | YES | NULL |  |  |
| `data` | varchar(48) |  |  | YES | NULL |  |  |
| `str` | varchar(20) |  |  | YES | NULL |  |  |
| `address` | int(10) unsigned | unsigned |  | YES | NULL |  |  |
| `length` | tinyint(3) unsigned | unsigned |  | YES | NULL |  |  |
| `result` | varchar(24) |  |  | YES | NULL |  |  |
| `comment` | varchar(50) |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `type`
Aquí va la descripción...

#### `data`
Aquí va la descripción...

#### `str`
Aquí va la descripción...

#### `address`
Aquí va la descripción...

#### `length`
Aquí va la descripción...

#### `result`
Aquí va la descripción...

#### `comment`
Aquí va la descripción...

</details>


</details>

## waypoints
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `entry` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `pointid` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | YES | NULL |  |  |
| `velocity` | float |  |  | NO | 0 |  |  |
| `delay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `smoothTransition` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `point_comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `entry`
Aquí va la descripción...

#### `pointid`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `velocity`
Aquí va la descripción...

#### `delay`
Aquí va la descripción...

#### `smoothTransition`
Aquí va la descripción...

#### `point_comment`
Aquí va la descripción...

</details>


</details>

## waypoint_data
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned | PRI | NO | 0 |  | Creature GUID |
| `point` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `position_x` | float |  |  | NO | 0 |  |  |
| `position_y` | float |  |  | NO | 0 |  |  |
| `position_z` | float |  |  | NO | 0 |  |  |
| `orientation` | float |  |  | YES | NULL |  |  |
| `velocity` | float |  |  | NO | 0 |  |  |
| `delay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `smoothTransition` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `move_type` | int(11) |  |  | NO | 0 |  |  |
| `action` | int(11) |  |  | NO | 0 |  |  |
| `action_chance` | smallint(6) |  |  | NO | 100 |  |  |
| `wpguid` | int(10) unsigned | unsigned |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `point`
Aquí va la descripción...

#### `position_x`
Aquí va la descripción...

#### `position_y`
Aquí va la descripción...

#### `position_z`
Aquí va la descripción...

#### `orientation`
Aquí va la descripción...

#### `velocity`
Aquí va la descripción...

#### `delay`
Aquí va la descripción...

#### `smoothTransition`
Aquí va la descripción...

#### `move_type`
Aquí va la descripción...

#### `action`
Aquí va la descripción...

#### `action_chance`
Aquí va la descripción...

#### `wpguid`
Aquí va la descripción...

</details>

</details>

## waypoint_data_addon
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `PathID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `PointID` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `SplinePointIndex` | tinyint(3) unsigned | unsigned |  | NO | 0 |  |  |
| `PositionX` | float |  |  | NO | 0 |  |  |
| `PositionY` | float |  |  | NO | 0 |  |  |
| `PositionZ` | float |  |  | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `PathID`
Aquí va la descripción...

#### `PointID`
Aquí va la descripción...

#### `SplinePointIndex`
Aquí va la descripción...

#### `PositionX`
Aquí va la descripción...

#### `PositionY`
Aquí va la descripción...

#### `PositionZ`
Aquí va la descripción...

</details>

</details>

## waypoint_scripts
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `delay` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `command` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `datalong` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `datalong2` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `dataint` | int(10) unsigned | unsigned |  | NO | 0 |  |  |
| `x` | float |  |  | NO | 0 |  |  |
| `y` | float |  |  | NO | 0 |  |  |
| `z` | float |  |  | NO | 0 |  |  |
| `o` | float |  |  | NO | 0 |  |  |
| `guid` | int(11) |  | PRI | NO | 0 |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `id`
Aquí va la descripción...

#### `delay`
Aquí va la descripción...

#### `command`
Aquí va la descripción...

#### `datalong`
Aquí va la descripción...

#### `datalong2`
Aquí va la descripción...

#### `dataint`
Aquí va la descripción...

#### `x`
Aquí va la descripción...

#### `y`
Aquí va la descripción...

#### `z`
Aquí va la descripción...

#### `o`
Aquí va la descripción...

#### `guid`
Aquí va la descripción...

</details>

</details>

## world_map_template
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `mapID` | int(10) unsigned | unsigned | PRI | NO | 0 |  |  |
| `ScriptName` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `mapID`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

</details>

</details>

## world_state
<details>
<summary>Click to view</summary>
Description<br>

### Structure
| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ID` | int(10) unsigned | unsigned | PRI | NO | NULL |  |  |
| `DefaultValue` | int(11) |  |  | NO | 0 |  |  |
| `MapIDs` | varchar(128) |  |  | YES | NULL |  |  |
| `AreaIDs` | varchar(255) |  |  | YES | NULL |  |  |
| `ScriptName` | varchar(64) |  |  | NO | '' |  |  |
| `Comment` | text |  |  | YES | NULL |  |  |

### Description of fields

<details>
<summary>Click to view</summary>

#### `ID`
Aquí va la descripción...

#### `DefaultValue`
Aquí va la descripción...

#### `MapIDs`
Aquí va la descripción...

#### `AreaIDs`
Aquí va la descripción...

#### `ScriptName`
Aquí va la descripción...

#### `Comment`
Aquí va la descripción...

</details>


</details>

</details> 