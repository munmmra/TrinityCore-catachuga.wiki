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
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Brave Running Wolf | 3213 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3213 | 0 | 0 | 0 | 0 | 0 | 3776 | 0 | 0 | 0 | Brave Running Wolf |  | \N | \N | 90 | 90 | -1 | 0 | 105 | 0 | 1 | 1.14286 | 1 | 1 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 1 | 1 | 15 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 32768 | 4718598 | 16777216 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3213 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296026,3213,1,215,221,1,0,1,169,0,-1,0,1,-2955.97,-288.141,59.5115,6.11419,300,10,0,1,0,1,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3213;
INSERT INTO `world`.`creature_template` VALUES (3213,0,0,0,0,0,3776,0,0,0,'Brave Running Wolf','',NULL,NULL,90,90,-1,0,105,0,1,1.14286,1,1,0,2000,2000,1,1,1,0,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',1,1,15,1,1,1,1,1,1,0,0,1,0,0,32768,4718598,16777216,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3213 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(3213,0,0,0,0,0,100,0,0,0,2300,3900,0,11,95826,64,0,0,0,0,2,0,0,0,0,0,0,0,'Brave Running Wolf - In Combat - Cast \'Shoot\'');
``` 

</details>

#### Bristleback Invader
reference: https://www.wowhead.com/cata/npc=36943/bristleback-invader
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Bristleback Invader | 36943 | 6 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 36943 | 0 | 0 | 0 | 2952 | 0 | 1967 | 0 | 0 | 0 | Bristleback Invader |  |  |  | 1 | 2 | 0 | 0 | 2102 | 0 | 1 | 0.857143 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 36943 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 100 | 1 | 0 | 0 | 0 | 524320 | 0 | 0 | 128 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 36943 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(295999,36943,1,215,221,1,0,1,169,0,-1,0,0,-2845.3,-196.788,63.7373,3.96511,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296001,36943,1,215,221,1,0,1,169,0,-1,0,0,-2848.89,-196,63.6188,5.09943,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296008,36943,1,215,221,1,0,1,169,0,-1,0,0,-2837.74,-294.061,64.0989,1.11763,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296011,36943,1,215,221,1,0,1,169,0,-1,0,0,-2835.95,-270.969,63.6564,3.89372,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296015,36943,1,215,221,1,0,1,169,0,-1,0,0,-2840.4,-271.392,63.2784,5.59112,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296140,36943,1,215,221,1,0,1,169,0,-1,0,0,-2843.35,-199.575,63.4141,3.01942,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 36943;
INSERT INTO `world`.`creature_template` VALUES (36943,0,0,0,2952,0,1967,0,0,0,'Bristleback Invader','','','',1,2,0,0,2102,0,1,0.857143,1,0,0,2000,2000,1,1,1,0,2048,0,0,0,0,7,0,0,36943,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,100,1,0,0,0,524320,0,0,128,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 36943 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(36943,0,0,0,11,0,100,1,0,0,0,0,0,11,81653,0,0,0,0,0,1,0,0,0,0,0,0,0,'Bristleback Invader - On Respawn - Cast \'Bristleback\' (No Repeat)'),
(36943,0,1,0,0,0,100,0,2000,4000,25000,28000,0,11,11977,0,0,0,0,0,2,0,0,0,0,0,0,0,'Bristleback Invader - In Combat - Cast \'Rend\'');
``` 

</details>

#### Bronk Steelrage
reference: https://www.wowhead.com/cata/npc=3075/bronk-steelrage
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Bronk Steelrage | 3075 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3075 | 0 | 0 | 0 | 0 | 0 | 3801 | 0 | 0 | 0 | Bronk Steelrage |  | Armorer & Shieldcrafter | \N | 10 | 10 | 0 | 0 | 104 | 4224 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3075 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296031,3075,1,215,221,1,0,1,169,0,-1,0,1,-2927.32,-223.134,60.9909,6.21337,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3075;
INSERT INTO `world`.`creature_template` VALUES (3075,0,0,0,0,0,3801,0,0,0,'Bronk Steelrage','','Armorer & Shieldcrafter',NULL,10,10,0,0,104,4224,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3075 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Chief Hawkwind
reference: https://www.wowhead.com/cata/npc=2981/chief-hawkwind
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Chief Hawkwind | 2981 | 1 | YES | YES | 14449,23733,24861 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 2981 | 0 | 0 | 0 | 0 | 0 | 3809 | 0 | 0 | 0 | Chief Hawkwind |  | \N | \N | 36 | 36 | 0 | 0 | 104 | 3 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1.15 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 2981 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296047,2981,1,215,221,1,0,1,169,0,-1,0,0,-2909.96,-256.526,59.6879,0.383972,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 2981;
INSERT INTO `world`.`creature_template` VALUES (2981,0,0,0,0,0,3809,0,0,0,'Chief Hawkwind','',NULL,NULL,36,36,0,0,104,3,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1.15,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 2981 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(2981,0,0,0,19,0,100,512,24861,0,0,0,0,80,298100,0,0,0,0,0,1,0,0,0,0,0,0,0,'Chief Hawkwind - On Quest 24861 Accept - Run Script');
``` 

</details>

#### Fledgling Brave
reference: https://www.wowhead.com/cata/npc=36942/fledgling-brave
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Fledgling Brave | 36942 | 3 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 36942 | 0 | 0 | 0 | 0 | 0 | 30575 | 33412 | 30626 | 33413 | Fledgling Brave |  |  |  | 5 | 5 | 0 | 0 | 1935 | 0 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 584 | 0 | 0 | SmartAI | 0 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 4718598 | 16777216 | 0 | 128 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 36942 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296003,36942,1,215,221,1,0,1,169,0,-1,0,0,-2847.57,-199.238,63.2534,6.2035,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296007,36942,1,215,221,1,0,1,169,0,-1,0,0,-2835.93,-290.344,64.177,4.86947,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296013,36942,1,215,221,1,0,1,169,0,-1,0,0,-2838.28,-273.149,63.8125,2.44953,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 36942;
INSERT INTO `world`.`creature_template` VALUES (36942,0,0,0,0,0,30575,33412,30626,33413,'Fledgling Brave','','','',5,5,0,0,1935,0,1,1.14286,1,0,0,2000,2000,1,1,1,0,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,584,0,0,'SmartAI',0,1,2,1,1,1,1,1,1,0,0,1,0,0,0,4718598,16777216,0,128,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 36942 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(36942,0,0,0,0,0,70,512,0,0,4300,6900,0,11,70868,64,0,0,0,0,2,0,0,0,0,0,0,0,'Fledgling Brave - In Combat - Cast \'Spear Throw\''),
(36942,0,1,0,9,0,100,512,0,5,7000,9000,0,11,81502,0,0,0,0,0,2,0,0,0,0,0,0,0,'Fledgling Brave - Within 0-5 Range - Cast \'Cleave\''),
(36942,0,2,0,9,0,100,512,0,5,17000,22000,0,11,81500,0,0,0,0,0,1,0,0,0,0,0,0,0,'Fledgling Brave - Within 0-5 Range - Cast \'War Stomp\'');
``` 

</details>

#### Gart Mistrunner
reference: https://www.wowhead.com/cata/npc=3060/gart-mistrunner
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Gart Mistrunner | 3060 | 1 | YES | YES | 27067 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3060 | 0 | 0 | 0 | 0 | 0 | 3819 | 0 | 0 | 0 | Gart Mistrunner |  | Druid Trainer | \N | 9 | 9 | 0 | 0 | 104 | 51 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 11 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |


<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3060 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296041,3060,1,215,221,1,0,1,169,0,-1,0,1,-2898.49,-260.25,59.6972,2.61799,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3060;
INSERT INTO `world`.`creature_template` VALUES (3060,0,0,0,0,0,3819,0,0,0,'Gart Mistrunner','','Druid Trainer',NULL,9,9,0,0,104,51,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,11,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3060 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(3060,0,0,0,1,0,100,0,100000,150000,100000,150000,0,5,18,0,0,0,0,0,1,0,0,0,0,0,0,0,'Every 100 - 150 seconds - Self: Play emote ONESHOT_CRY (18)');
``` 

</details>

#### Harutt Thunderhorn
reference: https://www.wowhead.com/cata/npc=3059/harutt-thunderhorn
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Harutt Thunderhorn | 3059 | 1 | YES | YES | 27020 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3059 | 0 | 0 | 0 | 0 | 0 | 3793 | 0 | 0 | 0 | Harutt Thunderhorn |  | Warrior Trainer | \N | 10 | 10 | 0 | 0 | 104 | 51 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 1 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3059 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296046,3059,1,215,221,1,0,1,169,0,-1,0,1,-2912.42,-247.734,59.8073,5.75959,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3059;
INSERT INTO `world`.`creature_template` VALUES (3059,0,0,0,0,0,3793,0,0,0,'Harutt Thunderhorn','','Warrior Trainer',NULL,10,10,0,0,104,51,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,1,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3059 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(3059,0,0,0,1,0,100,0,100000,150000,100000,150000,0,5,18,0,0,0,0,0,1,0,0,0,0,0,0,0,'Every 100 - 150 seconds - Self: Play emote ONESHOT_CRY (18)');
``` 

</details>

#### Kawnie Softbreeze
reference: https://www.wowhead.com/cata/npc=3072/kawnie-softbreeze
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Kawnie Softbreeze | 3072 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3072 | 0 | 0 | 0 | 0 | 0 | 3797 | 0 | 0 | 0 | Kawnie Softbreeze |  | General Goods | \N | 8 | 8 | 0 | 0 | 104 | 640 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3072 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296033,3072,1,215,221,1,0,1,169,0,-1,0,1,-2893.72,-279.332,60.0478,1.53589,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3072;
INSERT INTO `world`.`creature_template` VALUES (3072,0,0,0,0,0,3797,0,0,0,'Kawnie Softbreeze','','General Goods',NULL,8,8,0,0,104,640,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3072 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Lanka Farshot
reference: https://www.wowhead.com/cata/npc=3061/lanka-farshot
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Lanka Farshot | 3061 | 1 | YES | YES | 27021 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3061 | 0 | 0 | 0 | 0 | 0 | 3810 | 0 | 0 | 0 | Lanka Farshot |  | Hunter Trainer | \N | 11 | 11 | 0 | 0 | 104 | 51 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 3 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3061 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296044,3061,1,215,221,1,0,1,169,0,-1,0,1,-2904.89,-263.347,59.5975,1.69297,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3061;
INSERT INTO `world`.`creature_template` VALUES (3061,0,0,0,0,0,3810,0,0,0,'Lanka Farshot','','Hunter Trainer',NULL,11,11,0,0,104,51,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,3,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3061 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Marjak Keenblade
reference: https://www.wowhead.com/cata/npc=3073/marjak-keenblade
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Marjak Keenblade | 3073 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3073 | 0 | 0 | 0 | 0 | 0 | 3799 | 0 | 0 | 0 | Marjak Keenblade |  | Weaponsmith | \N | 9 | 9 | 0 | 0 | 104 | 4224 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 134742118 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3073 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296028,3073,1,215,221,1,0,1,169,0,-1,0,1,-2926.32,-215.72,61.1587,5.16617,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3073;
INSERT INTO `world`.`creature_template` VALUES (3073,0,0,0,0,0,3799,0,0,0,'Marjak Keenblade','','Weaponsmith',NULL,9,9,0,0,104,4224,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,134742118,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3073 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Meela Dawnstrider
reference: https://www.wowhead.com/cata/npc=3062/meela-dawnstrider
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Meela Dawnstrider | 3062 | 1 | YES | YES | 27027 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3062 | 0 | 0 | 0 | 0 | 0 | 10180 | 0 | 0 | 0 | Meela Dawnstrider |  | Shaman Trainer | \N | 10 | 10 | 0 | 0 | 104 | 51 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 7 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3062 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296039,3062,1,215,221,1,0,1,169,0,-1,0,1,-2895.84,-253.212,59.8263,3.26377,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3062;
INSERT INTO `world`.`creature_template` VALUES (3062,0,0,0,0,0,10180,0,0,0,'Meela Dawnstrider','','Shaman Trainer',NULL,10,10,0,0,104,51,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,7,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3062 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(3062,0,0,0,1,0,100,0,100000,150000,100000,150000,0,5,18,0,0,0,0,0,1,0,0,0,0,0,0,0,'Every 100 - 150 seconds - Self: Play emote ONESHOT_CRY (18)');
``` 

</details>

#### Moodan Sungrain
reference: https://www.wowhead.com/cata/npc=3883/moodan-sungrain
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Moodan Sungrain | 3883 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3883 | 0 | 0 | 0 | 0 | 0 | 3812 | 0 | 0 | 0 | Moodan Sungrain |  | Baker | \N | 11 | 11 | 0 | 0 | 104 | 640 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3883 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296034,3883,1,215,221,1,0,1,169,0,-1,0,1,-2942.08,-243.377,59.7524,5.74213,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3883;
INSERT INTO `world`.`creature_template` VALUES (3883,0,0,0,0,0,3812,0,0,0,'Moodan Sungrain','','Baker',NULL,11,11,0,0,104,640,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3883 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Mulgore Offering Credit Bunny
reference: https://www.wowhead.com/cata/npc=38438/mulgore-offering-credit-bunny
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Mulgore Offering Credit Bunny | 38438 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 38438 | 0 | 0 | 0 | 0 | 0 | 328 | 11686 | 0 | 0 | Mulgore Offering Credit Bunny |  |  |  | 1 | 1 | 0 | 0 | 190 | 0 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 33555200 | 2048 | 0 | 0 | 0 | 0 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 128 | 614 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 38438 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296045,38438,1,215,221,1,0,1,169,0,-1,0,0,-2904.75,-254.352,59.8172,0,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 38438;
INSERT INTO `world`.`creature_template` VALUES (38438,0,0,0,0,0,328,11686,0,0,'Mulgore Offering Credit Bunny','','','',1,1,0,0,190,0,1,1.14286,1,0,0,2000,2000,1,1,1,33555200,2048,0,0,0,0,10,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,0,1,0,0,128,614,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 38438 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(38438,0,0,0,8,0,100,0,71898,0,0,0,0,33,38438,0,0,0,0,0,7,0,0,0,0,0,0,0,'On spell Funeral Offering (71898) hit - Caster: Give kill credit Mulgore Offering Credit Bunny (38438)');
``` 

</details>

#### Plainstrider
reference: https://www.wowhead.com/cata/npc=2955/plainstrider
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Plainstrider | 2955 | 2 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 2955 | 0 | 0 | 0 | 0 | 0 | 1219 | 0 | 0 | 0 | Plainstrider |  | \N | \N | 1 | 2 | 0 | 0 | 189 | 0 | 0.666668 | 0.857143 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 2048 | 12 | 0 | 0 | 0 | 1 | 1 | 0 | 2955 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 100 | 1 | 0 | 0 | 0 | 524304 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 2955 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296014,2955,1,215,221,1,0,1,169,0,-1,0,0,-2945.84,-184.712,66.1591,3.86656,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296016,2955,1,215,221,1,0,1,169,0,-1,0,0,-2856.33,-216.063,60.8098,4.48969,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 2955;
INSERT INTO `world`.`creature_template` VALUES (2955,0,0,0,0,0,1219,0,0,0,'Plainstrider','',NULL,NULL,1,2,0,0,189,0,0.666668,0.857143,1,0,0,2000,2000,1,1,1,0,2048,12,0,0,0,1,1,0,2955,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',1,1,1,1,1,1,1,1,1,0,100,1,0,0,0,524304,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 2955 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(2955,0,0,0,4,0,100,1,0,0,0,0,0,11,66060,0,0,0,0,0,1,0,0,0,0,0,0,0,'Plainstrider - On Aggro - Cast \'Sprint\' (No Repeat)');
``` 

</details>

#### Prairie Dog
reference: https://www.wowhead.com/cata/npc=2620/prairie-dog
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Prairie Dog | 2620 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 2620 | 0 | 0 | 0 | 0 | 0 | 1072 | 0 | 0 | 0 | Prairie Dog |  |  | \N | 1 | 1 | 0 | 0 | 31 | 0 | 1 | 0.857143 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 2048 | 0 | 0 | 0 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 1 | 1 | 0.2 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 100 | 1 | 0 | 0 | 2 | 6 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 2620 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296000,2620,1,215,221,1,0,1,169,0,-1,0,0,-2876.99,-175.09,67.8565,5.8239,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 2620;
INSERT INTO `world`.`creature_template` VALUES (2620,0,0,0,0,0,1072,0,0,0,'Prairie Dog','','',NULL,1,1,0,0,31,0,1,0.857143,1,0,0,2000,2000,1,1,1,0,2048,0,0,0,0,8,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',1,1,0.2,1,1,1,1,1,1,0,100,1,0,0,2,6,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 2620 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Romo's Standard Bunny
reference: https://www.wowhead.com/cata/npc=37522/romo's-standard-bunny
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Romo's Standard Bunny | 37522 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 37522 | 0 | 0 | 0 | 0 | 0 | 328 | 11686 | 0 | 0 | Romo's Standard Bunny |  |  |  | 1 | 1 | 0 | 0 | 35 | 0 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 33554432 | 2048 | 0 | 0 | 0 | 0 | 10 | 1048576 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 128 | 774 | 0 | 40960 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 37522 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296035,37522,1,215,221,1,0,1,169,0,-1,0,0,-2898.1,-279.22,66.6378,0,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 37522;
INSERT INTO `world`.`creature_template` VALUES (37522,0,0,0,0,0,328,11686,0,0,'Romo\'s Standard Bunny','','','',1,1,0,0,35,0,1,1.14286,1,0,0,2000,2000,1,1,1,33554432,2048,0,0,0,0,10,1048576,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,128,774,0,40960,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 37522 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Seer Ravenfeather
reference: https://www.wowhead.com/cata/npc=37724/seer-ravenfeather
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Seer Ravenfeather | 37724 | 1 | YES | YES | 27066 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 37724 | 0 | 0 | 0 | 0 | 0 | 30729 | 0 | 0 | 0 | Seer Ravenfeather |  | Priest Trainer |  | 10 | 10 | 0 | 0 | 104 | 51 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 5 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |

<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 37724 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296040,37724,1,215,221,1,0,1,169,0,-1,0,0,-2900.1,-247.823,59.8693,3.89208,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 37724;
INSERT INTO `world`.`creature_template` VALUES (37724,0,0,0,0,0,30729,0,0,0,'Seer Ravenfeather','','Priest Trainer','',10,10,0,0,104,51,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,5,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,0,1,0,0,0,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 37724 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(37724,0,0,0,1,0,100,0,100000,150000,100000,150000,0,5,18,0,0,0,0,0,1,0,0,0,0,0,0,0,'Every 100 - 150 seconds - Self: Play emote ONESHOT_CRY (18)');
``` 

</details>

#### Sunwalker Helaku
reference: https://www.wowhead.com/cata/npc=37737/sunwalker-helaku
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Sunwalker Helaku | 37737 | 1 | YES | YES | 27023 |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 37737 | 0 | 0 | 0 | 0 | 0 | 30447 | 0 | 0 | 0 | Sunwalker Helaku |  | Paladin Trainer |  | 5 | 5 | 0 | 0 | 104 | 51 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 2 | 768 | 2048 | 0 | 0 | 2 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | SmartAI | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |


<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 37737 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296043,37737,1,215,221,1,0,1,169,0,-1,0,0,-2905.91,-246.229,59.8849,5.21853,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 37737;
INSERT INTO `world`.`creature_template` VALUES (37737,0,0,0,0,0,30447,0,0,0,'Sunwalker Helaku','','Paladin Trainer','',5,5,0,0,104,51,1,1.14286,1,0,0,2000,2000,1,1,2,768,2048,0,0,2,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'SmartAI',0,1,1,1,1,1,1,1,1,0,0,1,0,0,0,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 37737 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
(37737,0,0,0,1,0,100,0,100000,150000,100000,150000,0,5,18,0,0,0,0,0,1,0,0,0,0,0,0,0,'Every 100 - 150 seconds - Self: Play emote ONESHOT_CRY (18)');
``` 

</details>

#### Training Dummy
reference: https://www.wowhead.com/cata/npc=44848/training-dummy
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Training Dummy | 44848 | 8 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 44848 | 0 | 0 | 0 | 0 | 0 | 3019 | 0 | 0 | 0 | Training Dummy |  |  |  | 3 | 3 | 0 | 0 | 7 | 0 | 1 | 1 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 32 | 0 | 0 | 0 | 0 | 9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 32 | 0 | 270336 | 34606350 | 1073742336 | 8388613 | 0 | 0 | npc_training_dummy | 15595 |


<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 44848 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296018,44848,1,215,221,1,0,1,169,0,-1,0,0,-2853.1,-243.991,60.0753,4.5204,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296019,44848,1,215,221,1,0,1,169,0,-1,0,0,-2854.64,-259.686,59.9695,1.50098,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296023,44848,1,215,221,1,0,1,169,0,-1,0,0,-2860.42,-243.936,60.3202,4.60767,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296025,44848,1,215,221,1,0,1,169,0,-1,0,0,-2861.76,-259.54,60.1392,1.46608,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296032,44848,1,215,221,1,0,1,169,0,-1,0,0,-2909.13,-289.986,59.8504,1.3439,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296037,44848,1,215,221,1,0,1,169,0,-1,0,0,-2912.48,-284.635,59.9055,0.244346,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296038,44848,1,215,221,1,0,1,169,0,-1,0,0,-2912.34,-277.472,59.96,5.98648,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296042,44848,1,215,221,1,0,1,169,0,-1,0,0,-2908.48,-271.679,60.1311,5.3058,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 44848;
INSERT INTO `world`.`creature_template` VALUES (44848,0,0,0,0,0,3019,0,0,0,'Training Dummy','','','',3,3,0,0,7,0,1,1,1,0,0,2000,2000,1,1,1,0,32,0,0,0,0,9,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,2,1,1,1,1,1,1,0,0,1,32,0,270336,34606350,1073742336,8388613,0,0,'npc_training_dummy',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 44848 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Varia Hardhide
reference: https://www.wowhead.com/cata/npc=3074/varia-hardhide
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Varia Hardhide | 3074 | 1 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 3074 | 0 | 0 | 0 | 0 | 0 | 3798 | 0 | 0 | 0 | Varia Hardhide |  | Leather Armor Merchant | \N | 7 | 7 | 0 | 0 | 104 | 4224 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 768 | 2048 | 0 | 0 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 2 | 138936422 | 0 | 0 | 0 | 0 |  | 15595 |


<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 3074 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296030,3074,1,215,221,1,0,1,169,0,-1,0,0,-2918.75,-219.656,61.0741,4.27606,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 3074;
INSERT INTO `world`.`creature_template` VALUES (3074,0,0,0,0,0,3798,0,0,0,'Varia Hardhide','','Leather Armor Merchant',NULL,7,7,0,0,104,4224,1,1.14286,1,0,0,2000,2000,1,1,1,768,2048,0,0,0,0,7,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,1,1,1,1,1,1,1,0,0,1,0,0,2,138936422,0,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 3074 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

#### Wounded Brave
reference: https://www.wowhead.com/cata/npc=45199/wounded-brave
| name | id | amount | quest starter | quest ender | quest |
| ---: |---: |---: |---: |---: |---: |
| Wounded Brave | 45199 | 6 | NO | NO | NA |

creature_template
| entry | difficulty_entry_1 | difficulty_entry_2 | difficulty_entry_3 | KillCredit1 | KillCredit2 | modelid1 | modelid2 | modelid3 | modelid4 | name | femaleName | subname | IconName | minlevel | maxlevel | HealthScalingExpansion | exp_unk | faction | npcflag | speed_walk | speed_run | scale | rank | dmgschool | BaseAttackTime | RangeAttackTime | BaseVariance | RangeVariance | unit_class | unit_flags | unit_flags2 | family | trainer_type | trainer_class | trainer_race | type | type_flags | type_flags2 | lootid | pickpocketloot | skinloot | resistance1 | resistance2 | resistance3 | resistance4 | resistance5 | resistance6 | spell1 | spell2 | spell3 | spell4 | spell5 | spell6 | spell7 | spell8 | PetSpellDataId | VehicleId | mingold | maxgold | AIName | MovementType | HoverHeight | HealthModifier | HealthModifierExtra | ManaModifier | ManaModifierExtra | ArmorModifier | DamageModifier | ExperienceModifier | RacialLeader | movementId | RegenHealth | mechanic_immune_mask | spell_school_immune_mask | flags_extra | StaticFlags | StaticFlags2 | StaticFlags3 | StaticFlags4 | StaticFlags5 | ScriptName | VerifiedBuild |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| 45199 | 0 | 0 | 0 | 0 | 0 | 34145 | 34146 | 34147 | 34148 | Wounded Brave |  |  |  | 30 | 30 | 2 | 0 | 104 | 0 | 1 | 1.14286 | 1 | 0 | 0 | 2000 | 2000 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 7 | 4096 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  | 0 | 1 | 2 | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 6 | 536870912 | 0 | 0 | 0 |  | 15595 |


<details>
<summary>Click to view SQL</summary>

```sql
-- creature (spawns)
DELETE FROM `world`.`creature` WHERE `id` = 45199 AND `map` = 1 AND `zoneId` = 215 AND `areaId` = 221;
INSERT INTO `world`.`creature` (`guid`,`id`,`map`,`zoneId`,`areaId`,`spawnMask`,`phaseUseFlags`,`phaseMask`,`PhaseId`,`PhaseGroup`,`terrainSwapMap`,`modelid`,`equipment_id`,`position_x`,`position_y`,`position_z`,`orientation`,`spawntimesecs`,`wander_distance`,`currentwaypoint`,`curhealth`,`curmana`,`MovementType`,`npcflag`,`unit_flags`,`unit_flags2`,`ScriptName`,`VerifiedBuild`) VALUES
(296020,45199,1,215,221,1,0,1,169,0,-1,0,0,-2862.36,-230.217,61.4283,3.28122,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296021,45199,1,215,221,1,0,1,169,0,-1,0,0,-2869.84,-221.67,61.4283,2.58309,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296022,45199,1,215,221,1,0,1,169,0,-1,0,0,-2887.01,-206.995,61.4283,5.25344,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296027,45199,1,215,221,1,0,1,169,0,-1,0,0,-2873.47,-268.556,60.2747,3.07178,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296029,45199,1,215,221,1,0,1,169,0,-1,0,0,-2873.34,-265.266,60.2337,3.28122,300,0,0,1,0,0,NULL,NULL,NULL,'',0),
(296036,45199,1,215,221,1,0,1,169,0,-1,0,0,-2906.13,-283.375,60.1162,1.67552,300,0,0,1,0,0,NULL,NULL,NULL,'',0);
```
```sql
-- creature_template
DELETE FROM `world`.`creature_template` WHERE `entry` = 45199;
INSERT INTO `world`.`creature_template` VALUES (45199,0,0,0,0,0,34145,34146,34147,34148,'Wounded Brave','','','',30,30,2,0,104,0,1,1.14286,1,0,0,2000,2000,1,1,1,0,0,0,0,0,0,7,4096,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,'',0,1,2,1,1,1,1,1,1,0,0,1,0,0,0,6,536870912,0,0,0,'',15595);
```
```sql
-- smart_scripts
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 45199 AND `source_type` = 0;
INSERT INTO `world`.`smart_scripts` VALUES
-- (sin smart_scripts);
``` 

</details>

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