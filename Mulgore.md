# Mulgore
|Level|Territory|Zone id|
| ---: | ---: | ---: |
| 1 - 10 | Horde | 215 |
***
## Areas
|Area Name|Area id|
| ---: | ---: |
| Camp Narach | 221 |

### Creatures

#### Brave Running Wolf
reference: https://www.wowhead.com/cata/npc=3213/brave-running-wolf
| name| id | amount | quest starter| quest ender| quest |
| ---: |---: |---: |---: |---: |---: |
| Brave Running Wolf | 3213 | 1 | NO | NO | NA |

worl.creature 
| guid | id | map | zoneId | areaId | spawnMask | phaseUseFlags | phaseMask | PhaseId | PhaseGroup | terrainSwapMap | modelid | equipment_id | position_x | position_y | position_z | orientation | spawntimesecs | wander_distance | currentwaypoint | curhealth | curmana | MovementType | npcflag | unit_flags | unit_flags2 | ScriptName | VerifiedBuild | 
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | 
| 296026 | 3213 | 1 | 215 | 221 | 1 | 0 | 1 | 169 | 0 | -1 | 0 | 1 | -2955.97 | -288.141 | 59.5115 | 6.11419 | 300 | 10 | 0 | 1 | 0 | 1 | \N | \N | \N |  | 0 | 

worl.creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild | 
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | 
| 3213 | 0 | 0 | 0 | 0 | 0 | 3776 | 0 | 0 | 0 | Brave Running Wolf |  | \N | \N | 90 | 90 | -1 | 0 | 105 | 0 | 1 | 1.14286 | 1 | 1 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 1 | 1 | 15 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 32768 | 4718598 | 16777216 | 0 | 0 | 0 |  | 15595 | 

SQL insert
```sql
DELETE FROM `world`.`creature` WHERE `id` = 3213 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `wold`.`creature`
    (`guid`, `id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseUseFlags`, `phaseMask`, `PhaseId`, `PhaseGroup`, `terrainSwapMap`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `currentwaypoint`, `curhealth`, `curmana`, `MovementType`, `npcflag`, `unit_flags`, `unit_flags2`, `ScriptName`, `VerifiedBuild`)
VALUES
    (296026, 3213, 1, 215, 221, 1, 0, 1, 169, 0, -1, 0, 1, -2955.97, -288.141, 59.5115, 6.11419, 300, 10, 0, 1, 0, 1, NULL, NULL, NULL, '', 0);
```
```sql
DELETE FROM `world`.`creature_template` WHERE `entry` = 3213;
INSERT INTO `wold`.`creature_template`
    (`entry`, `difficulty_entry_1`, `difficulty_entry_2`, `difficulty_entry_3`, `KillCredit1`, `KillCredit2`, `modelid1`, `modelid2`, `modelid3`, `modelid4`, `name`, `femaleName`, `subname`, `IconName`, `minlevel`, `maxlevel`, `HealthScalingExpansion`, `exp_unk`, `faction`, `npcflag`, `speed_walk`, `speed_run`, `scale`, `rank`, `dmgschool`, `BaseAttackTime`, `RangeAttackTime`, `BaseVariance`, `RangeVariance`, `unit_class`, `unit_flags`, `unit_flags2`, `family`, `trainer_type`, `trainer_class`, `trainer_race`, `type`, `type_flags`, `type_flags2`, `lootid`, `pickpocketloot`, `skinloot`, `resistance1`, `resistance2`, `resistance3`, `resistance4`, `resistance5`, `resistance6`, `spell1`, `spell2`, `spell3`, `spell4`, `spell5`, `spell6`, `spell7`, `spell8`, `PetSpellDataId`, `VehicleId`, `mingold`, `maxgold`, `AIName`, `MovementType`, `HoverHeight`, `HealthModifier`, `HealthModifierExtra`, `ManaModifier`, `ManaModifierExtra`, `ArmorModifier`, `DamageModifier`, `ExperienceModifier`, `RacialLeader`, `movementId`, `RegenHealth`, `mechanic_immune_mask`, `spell_school_immune_mask`, `flags_extra`, `StaticFlags`, `StaticFlags2`, `StaticFlags3`, `StaticFlags4`, `StaticFlags5`, `ScriptName`, `VerifiedBuild`)
VALUES
    (3213, 0, 0, 0, 0, 0, 3776, 0, 0, 0, 'Brave Running Wolf', '', NULL, NULL, 90, 90, -1, 0, 105, 0, 1, 1.14286, 1, 1, 0, 2000, 2000, 1, 1, 1, 0, 2048, 0, 0, 0, 0, 7, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'SmartAI', 1, 1, 15, 1, 1, 1, 1, 1, 1, 0, 0, 1, 0, 0, 32768, 4718598, 16777216, 0, 0, 0, '', 15595);
```
```sql
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3213;
INSERT INTO `wold`.`smart_scripts`
    (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`)
VALUES
    (3213, 0, 0, 0, 0, 0, 100, 0, 0, 0, 2300, 3900, 0, 11, 95826, 64, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Brave Running Wolf - In Combat - Cast \'Shoot\'');
```

SQL update
***
Area Name: Fargaze Mesa\
Area id: 4839
***
Name: Bristleback Invader \
id: 36943\
cantidad: 127\
estatus: ya estaba\
nota: 0\
referencia: https://www.wowhead.com/cata/npc=36943/bristleback-invader
***
Area Name: Red Cloud Mesa\
Area id: 220
***
Area Name: Thornmantle's Hideout\
Area id: 4880
***
Area Name: The Battleboar Pen\
Area id: 4879
*** 
Area Name: The Thornsnarl\
Area id: 4878
***
Area Name: Mulgore\
Area id:215
***
Area Name: Winterhoof Water Well\
Area id: 396 
*** 
Area Name: The Rolling Plains\
Area id: 821
*** 
Area Name: Bloodhoof Village\
Area id:222
*** 
Area Name:Stonebull Lake\
Area id: 223 
*** 
Area Name:Palemane Rock\
Area id: 818
*** 
Area Name: Bael'dun Digsite\
Area id: 404 
*** 
Area Name:Ravaged Caravan\
Area id: 224
*** 
Area Name: The Venture Co. Mine\
Area id: 360
*** 
Area Name: The Golden Plains\
Area id: 820
*** 
Area Name: Thunderhorn Water Well\
Area id: 397
*** 
Area Name: Red Rocks\
Area id: 225
*** 
Area Name: Windfury Ridge\
Area id: 819
*** 
Area Name: Camp Sungraze\
Area id: 4835
*** 
Area Name: Wildmane Water Well\
Area id: 398
*** 
Area Name: Stonetalon Pass\
Area id: 4836
*** 