
-- creatura: ""Pokey"" Thornmantle
-- id: 43720
-- cantidad: 1
-- estatus: agregado
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=43720/pokey-thornmantle
-- 1. Limpieza de "Pokey" Thornmantle
DELETE FROM `world`.`creature` WHERE `id` = 43720 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de "Pokey" Thornmantle
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (43720, 1, 215, 220, 1, 1, 0, 33493, 0, -3423.611572, -135.211838, 103.687721, 6.165388, 1800, 0, 0, 0);


-- creatura: Adana Thunderhorn
-- id: 36694
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=36694/adana-thunderhorn

-- creatura: Adult Plainstrider
-- id: 2956
-- cantidad: 109
-- estatus: ya estaba, se agrega movimiento
-- nota: dos creaturas estan fuera de la zona 215 investigar
-- referencia: https://www.wowhead.com/cata/npc=2956/adult-plainstrider
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2956 AND zoneId = 215;

-- creatura: Agitated Earth Spirit
-- id: 36845
-- cantidad: 38
-- estatus: ya estaba, se agrega movimiento
-- nota: esposible que la cantidad de creaturas sea incorecta, puede que falten mas abajo
-- referencia: https://www.wowhead.com/cata/npc=36845/agitated-earth-spirit
UPDATE world.creature SET `wander_distance` = 3, `MovementType` = 1 WHERE id = 36845 AND zoneId = 215;

-- creatura: Ahab Wheathoof <The Old Rancher>
-- id: 23618
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=23618/ahab-wheathoof

-- creatura: Ahmo Thunderhorn
-- id: 36644
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=36644/ahmo-thunderhorn

-- creatura: Ancestral Spirit
-- id: 2994
-- cantidad: 1
-- estatus: agregado
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=2994/ancestral-spirit
-- 1. Limpieza de Ancestral Spirit
DELETE FROM `world`.`creature` WHERE `id` = 2994 AND `map` = 1 AND zoneId = 215;
-- 2. Inserción de Ancestral Spirit
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (2994, 1, 215, 225, 1, 1, 0, 3824, 0, -989.883, -1109.43, 44.4135, 2.98388, 300, 0, 0, 0);

-- creatura: Arch Druid Hamuul Runetotem
-- id: 52729
-- cantidad: 1
-- estatus: agregado
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=52729/arch-druid-hamuul-runetotem
-- 1. Limpieza de Arch Druid Hamuul Runetotem
DELETE FROM `world`.`creature` WHERE `id` = 52729 AND `map` = 1 AND zoneId = 215;
-- 2. Inserción de Arch Druid Hamuul Runetotem
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (52729, 1, 215, 225, 1, 1, 0, 4519, 0, -1011.307495, -1103.396118, 44.415699, 2.98388, 300, 0, 0, 0);

-- creatura: Armored Battleboar
-- id: 36696
-- cantidad: 29
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=36696/armored-battleboar

-- creatura: Arra'chea
-- id: 3058
-- cantidad: 1
-- estatus: ya estaba
-- nota: falta agregar movimiento, esposible que sea con el la tabla `world`.`waypoints`
-- referencia: https://www.wowhead.com/cata/npc=3058/arrachea

-- creatura: Baine Bloodhoof
-- id: 37058
-- cantidad: 1
-- estatus: agregado
-- nota: este es el de la mission war dance
-- referencia: https://www.wowhead.com/cata/npc=37058/baine-bloodhoof
-- 1. Limpieza de Baine Bloodhoof <High Chieftain>
DELETE FROM `world`.`creature` WHERE `id` = 37058 AND `map` = 1 AND zoneId = 215;
-- 2. Inserción de Baine Bloodhoof <High Chieftain>
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (37058, 1, 215, 4836, 1, 1, 0, 30272, 0, -596.546387, 199.872253, 53.135975, 4.636961, 300, 0, 0, 0);



























-- creatura: Baine Bloodhoof
-- id: 52700
-- cantidad: 1
-- estatus: agregado
-- nota: este no es el de la mision war dance
-- referencia: https://www.wowhead.com/cata/npc=52700/baine-bloodhoof
-- 1. Limpieza de Baine Bloodhoof <High Chieftain>
DELETE FROM `world`.`creature` WHERE `id` = 52700 AND `map` = 1 AND zoneId = 215;
-- 2. Inserción de Baine Bloodhoof <High Chieftain>
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (52700, 1, 215, 225, 1, 1, 0, 30272, 0, -1008.055969, -1116.675781, 44.413502, 3.301965, 300, 0, 0, 0);

-- creatura: Brave Cloudmane
-- id: 3224
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3224/brave-cloudmane

-- creatura: Brave Darksky
-- id: 3220
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3220/brave-darksky

-- creatura: Brave Greathoof
-- id: 3214
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3214/brave-greathoof

-- creatura: Brave Ironhorn
-- id: 3212
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3212/brave-ironhorn

-- creatura: Brave Lightninghorn
-- id: 3211
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3211/brave-lightninghorn

-- creatura: Brave Proudsnout
-- id: 3210
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3210/brave-proudsnout

-- creatura: Brave Rockhorn
-- id: 3221
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3221/brave-rockhorn

-- creatura: Brave Running Wolf
-- id: 3213
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3213/brave-running-wolf

-- creatura: Brave Strongbash
-- id: 3215
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3215/brave-strongbash

-- creatura: Brave Swiftwind
-- id: 3218
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3218/brave-swiftwind

-- creatura: Brave Wildrunner
-- id: 3222
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3222/brave-wildrunner

-- creatura: Brave Windfeather
-- id: 3209
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3209/brave-windfeather

-- creatura: Bristleback Gun Thief
-- id: 36708
-- cantidad: 65
-- estatus: ya estaba, se agrega movimiento
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=36708/bristleback-gun-thief
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 36708 AND zoneId = 215;

-- creatura: Bristleback Interloper
-- id: 3232
-- cantidad: 18
-- estatus: agregado
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=3232/bristleback-interloper
-- 1. Limpieza de Bristleback Interloper
DELETE FROM `world`.`creature` WHERE `id` = 3232 AND `map` = 1 AND zoneId = 215;
-- 2. Inserción masiva de los Bristleback Interloper
INSERT INTO `world`.`creature` 
    (id, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    -- Fila 1 a 6: Dispersión sector Norte-Oeste
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -969.85, -1058.65, 30.99, 2.14, 120, 5, 1, 0),
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -974.20, -1052.10, 27.21, 0.50, 120, 5, 1, 0),
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -962.50, -1064.30, 34.52, 4.12, 120, 5, 1, 0), -- ok
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -955.10, -1050.40, 30.41, 1.25, 120, 5, 1, 0), -- ok
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -979.60, -1061.90, 30.33, 5.30, 120, 5, 1, 0), -- ok
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -966.30, -1044.80, 25.48, 3.14, 120, 5, 1, 0),
    
    -- Fila 7 a 12: Dispersión sector Sur-Este
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -983.40, -1072.10, 35.47, 2.70, 120, 5, 1, 0),
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -948.90, -1069.50, 38.67, 0.95, 120, 5, 1, 0), 
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -961.20, -1078.20, 39.93, 4.80, 120, 5, 1, 0), -- ok
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -971.80, -1083.60, 44.13, 1.90, 120, 5, 1, 0),
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -942.50, -1055.20, 36.83, 3.60, 120, 5, 1, 0), -- ok
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -950.70, -1041.10, 28.56, 5.95, 120, 5, 1, 0), -- ok

    -- Fila 13 a 18: Ampliando el radio exterior del campamento
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -988.10, -1053.40, 25.53, 0.15, 120, 5, 1, 0),
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -935.40, -1063.80, 43.06, 2.45, 120, 5, 1, 0),
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -958.00, -1091.20, 45.43, 3.85, 120, 5, 1, 0),
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -977.30, -1035.60, 19.61, 1.10, 120, 5, 1, 0), -- ok
    -- (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -993.50, -1067.90, 46.17, 4.40, 120, 5, 1, 0),
    (3232, 1, 215, 225, 1, 1, 0, 1274, 0, -945.60, -1077.40, 42.40, 2.20, 120, 5, 1, 0); -- ok

-- creatura: Bristleback Invader
-- id: 36943
-- cantidad: 127
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=36943/bristleback-invader

-- creatura: Bristleback Invaders
-- id: 2952
-- cantidad: 132
-- estatus: ya estaba, se agrego movimiento
-- nota: no se pelea con Bledgling Brave
-- referencia: https://www.wowhead.com/cata/npc=2952/bristleback-invaders
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 2952 AND zoneId = 215;

-- creatura: Bristleback Thorncaller
-- id: 36697
-- cantidad: 54
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=36697/bristleback-thorncaller

-- creatura: Bronk Steelrage <Armorer & Shieldcrafter>
-- id: 3075
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3075/bronk-steelrage

-- creatura: Camp Narache Brave
-- id: 7975
-- cantidad: 6
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=7975/camp-narache-brave

-- creatura: Captured Brave
-- id: 38345
-- cantidad: 10
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=38345/captured-brave

-- creatura: Chaw Stronghide <Leatherworking Trainer>
-- id: 3069
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=3069/chaw-stronghide

-- creatura: Chief Hawkwind
-- id: 2981
-- cantidad: 1
-- estatus: ya estaba
-- nota: 0
-- referencia: https://www.wowhead.com/cata/npc=2981/chief-hawkwind

-- creatura: Chief Officer Ograh <The Zephyr>
-- id: 34721
-- cantidad: 0
-- estatus: ya estaba
-- nota: no va en el mapa, esta abordo del zepeling
-- referencia: https://www.wowhead.com/cata/npc=34721/chief-officer-ograh

-- creatura: Chief Squealer Thornmantle
-- id: 36712
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=36712/chief-squealer-thornmantle

-- creatura: Clink Coppernozzle <Armor Vendor>
-- id: 219976
-- cantidad: 0
-- estatus: ya estaba
-- nota: no va en el mapa, no existe
-- referencia: https://www.wowhead.com/cata/npc=219976/clink-coppernozzle
-- 1. Limpieza de seguridad por si acaso

-- creatura: Crewman Deadbolt <The Zephyr>
-- id: 34718
-- cantidad: 0
-- estatus: ya estaba
-- nota: no va en el mapa, esta abordo del zepeling
-- referencia: https://www.wowhead.com/cata/npc=34718/crewman-deadbolt

-- creatura: Crewman Grit <The Zephyr>
-- id: 34719
-- cantidad: 0
-- estatus: ya estaba
-- nota: no va en el mapa, esta abordo del zepeling
-- referencia: https://www.wowhead.com/cata/npc=34719/crewman-grit

-- creatura: Crewman Pipewrench <The Zephyr>
-- id: 34717
-- cantidad: 0
-- estatus: ya estaba
-- nota: no va en el mapa, esta abordo del zepeling
-- referencia: https://www.wowhead.com/cata/npc=34717/crewman-pipewrench

-- creatura: Darkmoon Faire Greeter
-- id: 55396
-- cantidad: 1
-- estatus: ya estaba
-- nota: esta invisible, creo que aparece en el lunar event
-- referencia: https://www.wowhead.com/cata/npc=55396/darkmoon-faire-greeter

-- creatura: Doomsayer Wiserunner
-- id: 43613
-- cantidad: 1
-- estatus: agregado
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=43613/doomsayer-wiserunner
-- 1. Limpieza de Doomsayer Wiserunner <Twilight's Hammer>
DELETE FROM `world`.`creature` WHERE `id` = 43613 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Doomsayer Wiserunner <Twilight's Hammer>
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (43613, 1, 215, 215, 1, 1, 0, 0, 0, -1509.762573, 362.847961, 62.451782, 4.198784, 300, 0, 0, 0);

-- creatura: Dyami Windsoar
-- id: 36803
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=36803/dyami-windsoar

-- creatura: Elder Bloodhoof
-- id: 15575
-- cantidad: 1
-- estatus: agregado
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=15575/elder-bloodhoof
-- 1. Limpieza de Elder Bloodhoof
DELETE FROM `world`.`creature` WHERE `id` = 15575 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Elder Bloodhoof
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    (15575, 1, 215, 223, 1, 1, 0, 0, 0, -2103.06, -438.984, -7.22764, 1.44862, 300, 0, 0, 0);

-- creatura: Elder Plainstrider
-- id: 2957
-- cantidad: 111
-- estatus: agregado
-- nota: se agregaron 78 creaturas mas y se les dio movimiento, falta agregarles el areaId
-- referencia: https://www.wowhead.com/cata/npc=2957/elder-plainstrider
-- 1. Limpieza de Elder Plainstrider
DELETE FROM `world`.`creature` WHERE `id` = 2957 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Elder Plainstrider
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES   
    (2957, 1, 215, 215, 1, 1, 0, 1221, 0, -2311.10, -1379.14, 20.297000, 1.620990, 120, 5, 1, 0),
    (2957, 1, 215, 215, 1, 1, 0, 1221, 0, -2313.75, -1117.40, -7.389320, 5.272810, 120, 5, 1, 0),
    (2957, 1, 215, 225, 1, 1, 0, 1221, 0, -1151.36, -1084.34, 17.548800, 4.197420, 120, 5, 1, 0),
    (2957, 1, 215, 215, 1, 1, 0, 1221, 0, -2086.86, -1053.77, 22.051200, 4.170970, 120, 5, 1, 0),
    (2957, 1, 215, 225, 1, 1, 0, 1221, 0, -1123.21, -1049.14, 9.9083700, 4.504160, 120, 5, 1, 0),
    (2957, 1, 215, 215, 1, 1, 0, 1221, 0, -2127.54, -1029.10, 17.758800, 0.149770, 120, 5, 1, 0),
    (2957, 1, 215, 215, 1, 1, 0, 1221, 0, -2211.41, -1026.25, 0.6264560, 5.095130, 120, 5, 1, 0),
    (2957, 1, 215, 225, 1, 1, 0, 1221, 0, -1198.84, -1014.26, -1.186260, 5.758450, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -997.000, -1005.91, 13.196100, 3.631430, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1051.91, -989.092, 9.6355000, 4.492030, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1870.10, -958.542, 37.291400, 6.004080, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -2232.70, -943.716, -2.438250, 2.767970, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -2118.80, -921.978, 10.570100, 0.156977, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1320.74, -920.041, -0.780752, 4.143500, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1149.76, -915.609, -3.215300, 5.657260, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1238.31, -891.341, -3.471630, 3.481510, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -893.070, -890.663, 13.226400, 5.651800, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -973.446, -889.365, 5.8143300, 3.014380, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1748.13, -885.682, 64.400600, 5.287950, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1369.09, -859.175, -8.437130, 4.268810, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1281.32, -826.772, -16.45420, 5.021790, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -2217.80, -821.109, -7.471150, 4.336530, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1419.09, -812.286, -19.50970, 3.398420, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -958.623, -811.200, -2.524510, 3.372350, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1889.74, -810.359, -2.800920, 5.486740, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -2012.00, -806.931, -8.445530, 1.595240, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1067.97, -788.073, -28.40070, 2.621960, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1642.94, -760.083, -10.80550, 4.919710, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1257.29, -753.279, -47.54180, 2.276030, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -978.586, -750.617, -21.86760, 2.976760, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1156.55, -746.050, -53.33540, 2.711270, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -880.249, -727.836, -24.41680, 1.441600, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1063.71, -716.319, -45.78780, 2.290220, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -717.986, -715.709, 5.5989700, 5.609970, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1447.64, -711.730, -54.55260, 1.647930, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1318.88, -710.327, -45.42490, 2.032360, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1762.15, -695.686, -9.538730, 0.765248, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1111.31, -695.248, -56.65380, 1.531750, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -744.775, -684.926, -15.46920, 5.590450, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -879.669, -660.086, -39.63110, 5.272230, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1550.77, -653.385, -51.00920, 5.094710, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1403.63, -647.057, -54.53770, 6.210910, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -667.278, -644.998, -7.775610, 3.502880, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -918.180, -619.807, -53.99660, 5.437620, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1216.82, -616.707, -57.86210, 0.994449, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1624.68, -616.352, -39.50850, 1.892550, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1450.51, -615.362, -56.31260, 3.800510, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1050.09, -614.891, -58.67930, 0.350612, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -783.956, -585.010, -32.57310, 1.270800, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1688.92, -584.297, -23.75590, 1.984660, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1196.15, -575.08, -56.293600, 2.980620, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -609.342, -573.627, -1.117380, 6.024470, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1085.47, -549.332, -55.19500, 3.274780, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -548.513, -544.292, 21.739900, 4.342410, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -852.825, -539.016, -29.93860, 3.332100, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1394.95, -531.347, -58.90630, 5.950080, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1254.39, -528.523, -59.51700, 4.479730, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1819.52, -518.352, -1.579390, 2.723370, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -727.348, -517.456, -23.39600, 5.763560, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1312.98, -484.126, -59.59350, 4.141310, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1150.99, -478.546, -46.05240, 3.044140, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1044.70, -477.194, -45.23540, 0.722401, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1576.92, -476.786, -40.87210, 3.712810, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1653.61, -469.269, -18.94040, 4.635440, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -847.769, -450.077, -33.60820, 5.739080, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1841.39, -442.212, -7.265960, 5.862010, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1218.37, -434.491, -44.73980, 1.222230, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -765.452, -417.339, -26.05000, 2.952260, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -619.035, -411.762, 2.4710200, 1.894580, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1172.44, -389.075, -21.42290, 5.310150, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -920.570, -377.857, -30.57420, 3.183710, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -648.111, -365.485, -5.859140, 1.138360, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -544.492, -363.354, 36.781600, 2.345140, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -744.025, -355.722, -25.84820, 5.123920, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1250.60, -352.435, -30.40540, 2.273280, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -2010.46, -349.763, -4.067790, 3.730000, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1459.17, -343.661, -35.97850, 3.431010, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1748.42, -317.142, -9.333140, 3.153260, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -631.000, -316.139, 2.0603700, 3.024260, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -923.114, -313.316, -19.18170, 4.612530, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1161.98, -276.257, 16.105700, 0.413864, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1543.62, -274.386, -23.45380, 4.315190, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -820.668, -256.881, -15.44770, 1.646970, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1523.92, -245.437, -6.763900, 1.990800, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1249.18, -240.969, 9.4418200, 5.457700, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -618.810, -218.618, 2.9439800, 4.465290, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1888.38, -216.515, -9.171690, 3.296470, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1355.21, -213.401, 10.998900, 5.078020, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -551.568, -208.422, 35.582000, 0.115399, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1139.09, -193.976, 45.602900, 1.825610, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1577.89, -178.071, 6.5294400, 0.182750, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -617.865, -152.469, 0.4444280, 5.036050, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -890.613, -150.612, 1.2723600, 0.483189, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1091.87, -150.035, 55.928400, 5.493650, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -758.841, -54.2638, -22.46710, 1.664640, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -681.900, -12.8496, -11.90150, 2.946880, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -894.096, 5.295960, 3.8715700, 6.232350, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -731.184, 51.00160, -20.42700, 2.964740, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -661.706, 69.58830, -2.692720, 1.118490, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1751.20, 75.57760, 0.9446540, 0.052813, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -859.511, 84.01770, -11.97190, 4.951200, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -961.081, 92.93670, 20.515900, 3.609610, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1634.38, 93.24260, -17.82320, 0.312885, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -764.125, 109.8200, -8.140030, 6.175550, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1091.87, 180.4720, 63.648100, 0.137228, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1403.96, 183.2960, 5.1895200, 5.651800, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1449.66, 273.2760, 10.918100, 3.604690, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1510.60, 284.6350, 23.663000, 4.445620, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -1279.82, 307.6620, 2.3504300, 5.084190, 120, 5, 1, 0),
    (2957, 1, 215, 0, 1, 1, 0, 1221, 0, -870.230, 324.4240, 21.727400, 3.304490, 120, 5, 1, 0),
    (2957, 1, 215, 215, 1, 1, 0, 1221, 0, -1322.04, 350.8130, 13.962400, 5.317190, 120, 5, 1, 0);

-- creatura: Enforcer Emilgund
-- id: 5787
-- cantidad: 1
-- estatus: agregado
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=5787/enforcer-emilgund
-- 1. Limpieza de Enforcer Emilgund
DELETE FROM `world`.`creature` WHERE `id` = 5787 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Enforcer Emilgund
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (5787, 1, 215, 360, 1, 1, 0, 610, 0, -1940.743286, -1042.876465, 43.312153, 2.829826, 120, 5, 1, 0);

-- creatura: Eyahn Eagletalon
-- id: 2987
-- cantidad: 1
-- estatus: agregado
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=2987/eyahn-eagletalon
-- 1. Limpieza de Eyahn Eagletalon
DELETE FROM `world`.`creature` WHERE `id` = 2987 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Eyahn Eagletalon
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2987, 1, 215, 360, 1, 1, 0, 4516, 0, -807.877, -498.523, -32.1909, 0, 120, 0, 0, 0);

-- creatura: Fire Eater
-- id: 55399
-- cantidad: 1
-- estatus: ya estaba
-- nota: esta invisible
-- referencia: https://www.wowhead.com/cata/npc=55399/fire-eater

-- creatura: Fire Juggler
-- id: 55397
-- cantidad: 1
-- estatus: ya estaba
-- nota: esta invisible
-- referencia: https://www.wowhead.com/cata/npc=55397/fire-juggler

-- creatura: Fire Juggler
-- id: 55398
-- cantidad: 1
-- estatus: ya estaba
-- nota: esta invisible
-- referencia: https://www.wowhead.com/cata/npc=55398/fire-juggler

-- creatura: Flatland Cougar
-- id: 3035
-- cantidad: 101
-- estatus: ya estaba
-- nota: se agregaron 28 y se agrego movimiento, falta agregar areaId
-- referencia: https://www.wowhead.com/cata/npc=3035/flatland-cougar
-- 1. Limpieza de Flatland Cougar
DELETE FROM `world`.`creature` WHERE `id` = 3035 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Flatland Cougar
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1887.43, -147.084, -4.4056, 6.07831, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1348, 232.71, 8.07845, 4.8891, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1612.64, -281.883, -23.4185, 5.33014, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1846.67, -845.11, 11.1079, 3.79681, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1915.48, -515.991, -9.38041, 1.5107, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2263.65, -851.373, -7.84901, 3.07189, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2151.97, -951.6, 14.8037, 3.51956, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1813.74, -950.461, 47.0925, 4.13143, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1757.01, -686.425, -9.7502, 4.35886, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1882.24, -485.316, -7.77505, 2.65631, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1649.48, -250.094, -21.3231, 2.52702, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1722.56, -725.778, -9.35625, 2.00403, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1615.61, -816.785, -0.99097, 0.428727, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2179.34, -1085.02, 6.5167, 5.24246, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1315.25, -317.056, -32.7882, 2.39753, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1575.93, 222.822, -0.685603, 3.4112, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1882.21, -749.486, -8.42485, 3.24296, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2078.21, -815.442, -6.95955, 2.84415, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2273.95, -1278.18, 18.9936, 0.901184, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1155.89, 241.634, 45.5869, 3.99663, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1930.88, -371.145, -3.23573, 5.5759, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1446.02, -577.072, -58.4184, 1.63953, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1685.77, -615.098, -25.2587, 2.6776, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2161.88, -801.496, -3.07026, 4.91707, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2246.46, -981.032, -2.88031, 3.43923, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1719.7, -851.921, 42.1153, 2.26079, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1780.86, -912.86, 62.8381, 0.710745, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1646.9, -518.085, -24.2456, 2.3203, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1879.06, -621.469, 0.594072, 4.8052, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1719.69, -116.958, -8.00552, 0.448621, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1555.67, -808.746, -7.62857, 1.60399, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1411.37, -615.677, -54.0309, 1.62193, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1579.69, -314.437, -29.2978, 5.29098, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2250.61, -1049.34, -3.45249, 0.944365, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1749.11, -281.177, -9.29984, 2.02063, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1483.64, -815.726, -11.7911, 3.25513, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2184.94, -1048.56, 5.38432, 2.30782, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1589.79, 33.3759, -0.081083, 1.23858, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1776.91, -581.464, -4.20781, 0.0096, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1507.36, -716.061, -50.4791, 5.79973, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1942.29, -209.63, -6.9069, 1.63817, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1718.47, 22.8528, -5.29195, 5.76982, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1855.92, -184.263, -9.32628, 1.4412, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2223.32, -1205.74, 18.051, 5.62194, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1752.55, -810.043, 15.6538, 1.84549, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2317.85, -1054.2, -6.90202, 3.89036, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1820.26, 180.958, 32.435, 3.84766, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2013.07, -221.337, -9.30744, 4.16219, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2363.99, -1175.61, -4.61805, 5.58744, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1448.4, -244.227, -1.63189, 0.969473, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2220.54, -1077.1, -0.39026, 2.61229, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1626.63, 70.8984, -17.8232, 3.67755, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1850.36, -790.191, -5.42102, 2.06328, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1584.65, -391.87, -41.5933, 3.99191, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1711.73, -320.596, -10.697, 0.416344, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1518.37, -454.089, -47.8894, 5.37583, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1444.22, -319.992, -29.0276, 1.114, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2220.14, -947.979, -0.063254, 4.75184, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2381.57, -1049.71, -7.35193, 4.52743, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1415.24, 189.206, 1.06452, 6.17555, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1380.94, -452.064, -54.6691, 3.45934, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1946.58, -880.238, 1.07108, 1.0276, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1879.46, -323.364, -7.58033, 3.05528, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1482.94, -418.076, -44.8751, 5.1447, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1943.18, -310.655, -1.98465, 0.212099, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2357.19, -1084.84, -6.46476, 3.48304, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1520.22, -383.197, -42.3949, 2.81119, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1681, -550.787, -20.1941, 4.945, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1778.52, -389.717, -12.232, 5.88218, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1823.7, -550.544, -4.92378, 2.4934, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2086.33, -1173.57, 41.9561, 0.160253, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1618.71, -489.523, -29.6664, 5.12985, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2036.23, -842.819, -7.3891, 5.89906, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1951.85, -283.593, -4.88124, 2.83405, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1687.73, -753.9, -3.45379, 1.18412, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1872.67, -658.736, -2.54039, 1.18778, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2241.56, -1388.68, 37.2156, 5.05082, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1681.18, 47.0784, -6.77336, 0.762156, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1652.65, -179.26, -11.6937, 1.89502, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1560.21, -110.738, 25.0463, 3.29454, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1320.29, 283.888, 4.24754, 1.60414, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1572.59, -591.118, -51.1484, 0.380255, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1615.76, -215.905, -14.626, 0.385329, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1721.5, -453, -10.8754, 3.49999, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1629, 154.205, -12.4899, 0.714189, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1823.12, -83.8065, -9.17485, 3.57749, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1414.81, 247.287, -5.78496, 4.35366, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1650.93, -658.287, -31.2262, 4.12583, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2055.45, -983.103, 11.5878, 0.182826, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1647.25, -315.804, -26.6533, 5.98467, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1751.24, -217.941, -9.29984, 1.51631, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1577.27, -46.5302, 8.19492, 1.3014, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1778.38, -453.003, -3.89164, 1.89602, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -2180.91, -913.444, 3.24398, 1.18772, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1621.75, -543.324, -39.0927, 2.09915, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1985.14, -311.95, -4.89974, 2.14472, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1750.7, -82.1528, -6.21103, 1.63622, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1539.63, -168.744, 25.1911, 0.38232, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1465.71, 224.014, -7.66781, 2.31793, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1110.92, 220.43, 49.6709, 5.25381, 120, 5, 1, 0),
    (3035, 1, 215, 0, 1, 1, 0, 1059, 0, -1418.67, -345.057, -37.7913, 3.67759, 120, 5, 1, 0);

-- creatura: Flatland Prowler
-- id: 3566
-- cantidad: 78
-- estatus: ya estaba
-- nota: se agregaron 68 y se agrego movimiento, falta agregar areaId
-- referencia: https://www.wowhead.com/cata/npc=3566/flatland-prowler
-- 1. Limpieza de Flatland Prowler
DELETE FROM `world`.`creature` WHERE `id` = 3566 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Flatland Prowler
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -651.892, -458.459, -7.79463, 4.51404, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1347.97, -484.263, -58.1857, 1.4938, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1183.54, -786.422, -40.326, 2.87294, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -613.251, 47.9565, 12.8623, 0.56088, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1210.26, -815.241, -29.277, 5.03727, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -821.484, -215.522, -9.62813, 1.81783, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1344.8, -611.316, -59.1945, 0.346621, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -979.767, -720.386, -34.2227, 5.95874, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1228.95, -406.489, -37.7437, 5.02611, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -549.748, -413.802, 34.9868, 2.29533, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -555.322, -92.8166, 25.853, 4.28236, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -918.57, -42.8815, -9.48712, 0.730227, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1051.8, -656.413, -52.9883, 0.744714, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -892.552, 262.379, 27.0462, 3.83433, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -864.495, 165.493, -11.6437, 4.32018, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1250.97, -914.819, -2.04095, 5.72775, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1443.93, -849.754, 7.83513, 6.2595, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -630.806, -258.759, 1.50454, 6.26366, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -773.902, -20.7907, -18.2792, 6.2578, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1118, -580.794, -54.2585, 2.22328, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1421.21, -878.897, 9.63836, 1.60458, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1047.11, -580.823, -58.0543, 4.85954, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1120.79, -509.288, -50.5193, 2.40687, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1006.99, 58.8037, 55.1943, 0.723614, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -843.105, -118.606, -9.99527, 4.18403, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1246.06, -318.471, -22.3879, 4.78467, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -684.999, -281.911, -20.1943, 6.05668, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1117.61, -985.531, 4.61679, 2.09915, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -826.637, 37.3248, -8.06944, 4.45569, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -753.525, -612.597, -26.0557, 0.193335, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1251.08, -442.88, -49.1359, 4.53953, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -947.592, -349.547, -18.0886, 5.54064, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1181.28, -647.484, -58.0434, 0.872719, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1281.55, -551.236, -60.1814, 0.142728, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1351.88, -879.655, -7.11631, 4.00354, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -680.679, -49.6208, -16.5673, 1.20861, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -886.144, -485.593, -34.9748, 6.11451, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1082.17, -817.249, -23.7314, 2.04407, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1316.41, -248.297, -5.55676, 4.95926, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1108.44, -1062.17, 15.1584, 4.92993, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -546.168, -480.703, 33.2715, 3.28073, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -960.331, -540.913, -55.8175, 2.27173, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -849.108, -708.312, -23.0618, 0.897194, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -680.709, -146.664, -13.8458, 0.098594, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -913.765, -846.851, 5.64546, 4.13847, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1152.45, -885.177, -9.57098, 3.71117, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -942.961, -889.776, 5.68907, 2.73711, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1215.86, -547.483, -57.1887, 5.06133, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -921.097, 379.978, 16.5808, 1.4935, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1083.17, -751.594, -43.1659, 2.73388, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1386.09, -252.963, 0.898288, 5.87368, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1286.72, -688.927, -57.9635, 0.639988, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1246.37, -583.345, -56.6433, 3.69709, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -850.28, -185.276, -11.2428, 6.04184, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1080.52, -417.504, -19.5246, 2.26749, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -586.156, -319.231, 20.0865, 0.412075, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1052.27, -915.384, 0.215095, 2.61155, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1311.03, -780.93, -26.2706, 0.100419, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -608.57, -479.212, 8.45794, 0.365631, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1127.91, -1112.9, 29.2169, 2.01958, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -949.634, -413.591, -34.782, 1.77547, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1047.08, -856.342, -7.26531, 4.90518, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -715.801, -579.887, -18.1825, 1.37499, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -882.78, -616.216, -48.6569, 5.20051, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1248.53, -985.693, -2.34793, 3.6542, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1212.64, -277.24, 0.698752, 0.966311, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -717.167, -379.787, -25.6077, 2.1037, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -581.218, -180.757, 17.3452, 4.78615, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -919.842, 142.066, 2.20444, 2.50863, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1352.67, -682.72, -51.3822, 2.06064, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1068.75, -173.35, 54.9219, 0.513216, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -685.041, -217.955, -19.0659, 5.69247, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -716.127, 18.8539, -21.185, 1.63529, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -917.291, -648.071, -49.4251, 1.44741, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -812.547, -683.315, -25.3536, 4.15543, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -1160.45, -209.824, 39.3301, 2.30153, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -760.155, -324.899, -28.6368, 1.17985, 120, 5, 1, 0),
    (3566, 1, 215, 0, 1, 1, 0, 1056, 0, -715.069, -453.351, -21.7663, 2.05191, 120, 5, 1, 0);

-- creatura: Fledgling Brave
-- id: 36942
-- cantidad: 113
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=36942/fledgling-brave

-- creatura: Gart Mistrunner <Druid Trainer>
-- id: 3060
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=3060/gart-mistrunner

-- creatura: Gazelle
-- id: 4166
-- cantidad: 134
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=4166/gazelle

-- creatura: Gennia Runetotem <Druid Trainer>
-- id: 3064
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=3064/gennia-runetotem

-- creatura: Ghost Howl
-- id: 3056
-- cantidad: 15
-- estatus: agregado
-- nota: falta acomodar 
-- referencia: https://www.wowhead.com/cata/npc=3056/ghost-howl
-- 1. Limpieza de Ghost Howl
DELETE FROM `world`.`creature` WHERE `id` = 3056 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Ghost Howl
INSERT INTO `world`.`creature` 
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES 
    -- Manada Sector Norte (Con ruido de distancia y desviación angular)
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -753.12, -121.84, -27.45, 1.62, 300, 6, 1, 0), -- Distancia: 30.8m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -741.45, -125.10, -27.45, 1.20, 300, 6, 1, 0), -- Distancia: 30.6m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -731.90, -131.05, -27.45, 0.84, 300, 6, 1, 0), -- Distancia: 31.2m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -768.04, -126.33, -27.45, 2.05, 300, 6, 1, 0), -- Distancia: 29.5m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -777.30, -134.12, -27.45, 2.40, 300, 6, 1, 0), -- Distancia: 29.7m

    -- Manada Sector Este y Oeste (Flancos estirados de forma asimétrica)
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -722.10, -151.05, -27.45, 0.05, 300, 6, 1, 0), -- Distancia: 32.7m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -726.40, -139.60, -27.45, 0.45, 300, 6, 1, 0), -- Distancia: 31.2m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -725.95, -164.20, -27.45, 5.92, 300, 6, 1, 0), -- Distancia: 31.0m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -786.15, -154.30, -27.45, 3.19, 300, 6, 1, 0), -- Distancia: 31.4m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -782.90, -141.25, -27.45, 2.78, 300, 6, 1, 0), -- Distancia: 29.1m

    -- Manada Sector Sur (Dispersión profunda en el valle)
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -756.24, -185.35, -27.45, 4.76, 300, 6, 1, 0), -- Distancia: 32.8m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -743.80, -181.10, -27.45, 5.18, 300, 6, 1, 0), -- Distancia: 30.6m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -733.45, -175.60, -27.45, 5.55, 300, 6, 1, 0), -- Distancia: 31.3m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -765.90, -180.40, -27.45, 4.35, 300, 6, 1, 0), -- Distancia: 29.9m
    (3056, 1, 215, 398, 1, 1, 0, 0, 0, -774.85, -172.90, -27.45, 3.98, 300, 6, 1, 0); -- Distancia: 28.7m

-- creatura: Great Gray Kodo
-- id: 14550
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=14550/great-gray-kodo

-- creatura: Great White Kodo
-- id: 14542
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=14542/great-white-kodo

-- creatura: Grim Totem
-- id: 43680
-- cantidad: 2
-- estatus: agregado
-- nota: los ponen los 35825 
-- referencia: https://www.wowhead.com/cata/npc=43680/grim-totem
-- 1. Limpieza de Grim Totem
-- DELETE FROM `world`.`creature` WHERE `id` = 43680 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Grim Totem
-- INSERT INTO `world`.`creature`
--    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
-- VALUES
--    (43680, 1, 215, 398, 1, 1, 0, 2030, 0, -726.191711, -142.731079, -23.777704 , 3.224929, 120, 0, 0, 0),
--    (43680, 1, 215, 396, 1, 1, 0, 2030, 0, -2514.754883, -735.282532, -9.415927 , 2.419881, 120, 0, 0, 0);

-- creatura: Grimtotem Ambusher
-- id: 37062
-- cantidad: 2
-- estatus: agregado
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=37062/grimtotem-ambusher
-- 1. Limpieza de Grimtotem Ambusher
DELETE FROM `world`.`creature` WHERE `id` = 37062 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Grimtotem Ambusher
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (37062, 1, 215, 4836, 1, 1, 0, 30393, 0, -678.141663, 184.407608, 45.794178 , 1.033658, 120, 0, 0, 0),
    (37062, 1, 215, 4836, 1, 1, 0, 30393, 0, -674.460876, 193.331848, 46.704887 , 3.937603, 120, 0, 0, 0);

-- creatura: Grimtotem Defender
-- id: 37178
-- cantidad: 9
-- estatus: agregado
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=37178/grimtotem-defender
-- 1. Limpieza de Grimtotem Ambusher
DELETE FROM `world`.`creature` WHERE `id` = 37178 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Grimtotem Defender
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -537.849, 131.021, 82.3108, 2.28042, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -624.55, 210.667, 53.219, 5.28275, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -653.368, 150.773, 31.125, 5.39541, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -604.007, 149.925, 53.9151, 2.28042, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -686.068, 162.186, 32.8767, 0.733038, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -682.542, 141.877, 24.1111, 2.84891, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -644.255, 184.962, 44.2839, 4.34587, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -666.264, 192.497, 46.1554, 0.770396, 300, 0, 0, 0),
(37178, 1, 215, 4836, 1, 1, 0, 30876, 0, -668.262, 150.53, 27.3236, 4.31096, 300, 0, 0, 0);

-- creatura: Grimtotem Defiler
-- id: 36828
-- cantidad: 7
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=36828/grimtotem-defiler

-- creatura: Grimtotem Pack Kodo
-- id: 37185
-- cantidad: 1
-- estatus: agregado
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=37185/grimtotem-pack-kodo
-- 1. Limpieza de Grimtotem Pack Kodo
DELETE FROM `world`.`creature` WHERE `id` = 37185 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Grimtotem Pack Kodo
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (37185, 1, 215, 4836, 1, 1, 0, 30562, 0, -661.53, 202.095, 46.9793, 0, 300, 0, 0, 0);

-- creatura: Grimtotem Straggler
-- id: 36825
-- cantidad: 13
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=36825/grimtotem-straggler

-- creatura: Grimtotem Vagabond
-- id: 36827
-- cantidad: 10
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=36827/grimtotem-vagabond

-- creatura: Grimtotem Vandal
-- id: 36832
-- cantidad: 10
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=36832/grimtotem-vandal
-- 1. Limpieza de Grimtotem Vandal
DELETE FROM `world`.`creature` WHERE `id` = 36832 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Grimtotem Vandal
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -745.896, -161.759, -27.3501, 6.261820, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -753.102, -214.980, -25.2436, 2.574400, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -747.542, -179.786, -25.3186, 0.597927, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -784.310, -179.271, -17.4768, 2.676120, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -748.086, -115.649, -26.8670, 4.336790, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -797.355, -151.271, -20.8830, 3.067890, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -784.394, -122.460, -23.7570, 6.161520, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -716.734, -182.235, -24.3001, 3.832040, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -713.871, -211.304, -24.4935, 0.896052, 120, 0, 0, 0),
(36832, 1, 215, 398, 1, 1, 0, 30875, 0, -723.193, -148.592, -23.2708, 5.988750, 120, 0, 0, 0);

-- creatura: Grull Hawkwind
-- id: 2980
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=2980/grull-hawkwind

-- creatura: Harant Ironbrace <Armorer & Shieldcrafter>
-- id: 3080
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=3080/harant-ironbrace

-- creatura: Harb Clawhoof <Kodo Mounts>
-- id: 3685
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3685/harb-clawhoof

-- creatura: Harn Longcast <Fishing Supplies>
-- id: 5940
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=5940/harn-longcast

-- creatura: Harutt Thunderhorn <Warrior Trainer>
-- id: 3059
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3059/harutt-thunderhorn

-- creatura: Hazzranache
-- id: 43973
-- cantidad: 1
-- estatus: ya estaba
-- nota: investigar, no se mueve hay que ver como hacerle para que las hijitas la sigan
-- referencia: https://www.wowhead.com/cata/npc=43973/hazzranache

-- creatura: Innkeeper Kauth <Innkeeper>
-- id: 6747
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=6747/innkeeper-kauth

-- creatura: Jazzranache
-- id: 43975
-- cantidad: 1
-- estatus: ya estaba
-- nota: investigar junto con -- creatura: Hazzranache -- id: 43973
-- referencia: https://www.wowhead.com/cata/npc=43975/jazzranache

-- creatura: Kawnie Softbreeze <General Goods>
-- id: 3072
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3072/kawnie-softbreeze

-- creatura: Kazz Fizzledink <Arcane Reforger>
-- id: 219985
-- cantidad: 1
-- estatus: no va en el mapa, no existe
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=219985/kazz-fizzledink

-- creatura: Kodo Beast
-- id: 106
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=106/kodo-beast

-- creatura: Kodo Bull
-- id: 2973
-- cantidad: 7
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2973/kodo-bull

-- creatura: Kodo Calf
-- id: 2972
-- cantidad: 8
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2972/kodo-calf

-- creatura: Kodo Matriarch
-- id: 2974
-- cantidad: 5
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2974/kodo-matriarch

-- creatura: Kyle the Frenzied
-- id: 23616
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=23616/kyle-the-frenzied

-- creatura: Lalum Darkmane <Profession Trainer>
-- id: 47419
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=47419/lalum-darkmane

-- creatura: Lanka Farshot <Hunter Trainer>
-- id: 3061
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3061/lanka-farshot

-- creatura: Lorekeeper Raintotem
-- id: 3233
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=3233/lorekeeper-raintotem   
-- 1. Limpieza de Lorekeeper Raintotem
DELETE FROM `world`.`creature` WHERE `id` = 3233 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Lorekeeper Raintotem
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
(3233 , 1, 215, 398, 1, 1, 0, 3817, 0, -789.854, -494.505, -32.1923, 3.33358, 300, 0, 0, 0);

-- creatura: Marjak Keenblade <Weaponsmith>
-- id: 3073
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3073/marjak-keenblade

-- creatura: Maur Raincaller
-- id: 3055
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3055/maur-raincaller

-- creatura: Mazzranache
-- id: 3068
-- cantidad: 1
-- estatus: ya estaba
-- nota: investigar
-- referencia: https://www.wowhead.com/cata/npc=3068/mazzranache

-- creatura: Meela Dawnstrider <Shaman Trainer>
-- id: 3062
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3062/meela-dawnstrider

-- creatura: Moodan Sungrain <Baker>
-- id: 3883
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3883/moodan-sungrain

-- creatura: Moorat Longstride <General Goods>
-- id: 3076
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3076/moorat-longstride

-- creatura: Morin Cloudstalker
-- id: 2988
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2988/morin-cloudstalker

-- creatura: Mouse
-- id: 6271
-- cantidad: 96
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=6271/mouse

-- creatura: Moxie Woolpuller <Trade Goods>
-- id: 219981
-- cantidad: 0
-- estatus: no va en el mapa, no existe
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=219981/moxie-woolpuller  

-- creatura: Mulgore Flame Keeper
-- id: 25936
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=25936/mulgore-flame-keeper

-- creatura: Mull Thunderhorn
-- id: 2948
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2948/mull-thunderhorn

-- creatura: Navigator Zippik <Trade Goods>
-- id: 34730
-- cantidad: 0
-- estatus: ya estaba
-- nota: no va en el mapa, esta en el zepeling
-- referencia: https://www.wowhead.com/cata/npc=34730/navigator-zippik

-- creatura: Noblegarden Rabbit
-- id: 32781
-- cantidad: 0
-- estatus: no mames
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=32781/noblegarden-rabbit

-- creatura: Novice Warrior
-- id: 10721
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=10721/novice-warrior

-- creatura: OrnGrimtotemo 
-- id: 36931
-- cantidad: 1
-- referencia: https://www.wowhead.com/cata/npc=36931/orno-grimtotem 
-- 1. Limpieza de Orno Grimtotem
DELETE FROM `world`.`creature` WHERE `id` = 36931 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Orno Grimtotem
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (36931 , 1, 215, 4836, 1, 1, 0, 30411, 0, -600.932, 189.823, 53.1532, 3.22886, 300, 0, 0, 0);


-- ====================================================================
-- TRINITYCORE / CPP - QUEST 24540 "WAR DANCE" EVENT SCRIPT (V4)
-- ====================================================================

-- 1. Clean previous event rows (id >= 1) to avoid duplicate primary key constraints
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 36931;
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 37058;
DELETE FROM `world`.`creature_text` WHERE `CreatureID` IN (36931, 37058);

-- 2. Inject Event Dialogues matching your exact table columns:
-- (CreatureID, GroupID, ID, Text, Type, Language, Probability, Emote, Duration, Sound, SoundType, BroadcastTextId, TextRange, comment)
INSERT INTO `world`.`creature_text` VALUES
(36931, 0, 0, "I've had enough of this!", 12, 0, 100, 0, 0, 16824, 0, 38166, 0, 'Orno Grimtotem - Text 0');
(37058, 0, 0, 'So have I, Grimtotem.', 12, 0, 100, 0, 0, 16733, 0, 38167, 0, 'Baine Bloodhoof - Text 0'),
(36931, 1, 0, "Baine! You\'ve shown yourself! GET HIM!", 12, 0, 100, 0, 0, 16825, 0, 38168, 0, 'Orno Grimtotem - Text 1'),
(36931, 2, 0, 'You will die in shame like your pathetic father.', 12, 0, 100, 0, 0, 0, 0, 38169, 0, 'Orno Grimtotem - Text 2'),
(37058, 1, 0, "It took a coward's poison and the fury of Hellscream to bring my father down.", 12, 0, 100, 0, 0, 16734, 0, 38170, 0, 'Baine Bloodhoof - Text 1'),
(37058, 1, 1, 'WHAT CHANCE HAVE YOU?', 12, 0, 100, 0, 0, 16735, 0, 38171, 0, 'Baine Bloodhoof - Text 2'),
(36931, 3, 0, "This isn't over, Baine...", 12, 0, 100, 0, 0, 0, 0, 38173, 0, 'Orno Grimtotem - Text 3'),
(37058, 2, 0, 'It is for you.', 12, 0, 100, 0, 0, 0, 0, 38174, 0, 'Baine Bloodhoof - Text 3'),
(37058, 3, 0, "We're done here. Mulgore will no longer suffer the hatred of the Grimtotem.", 12, 0, 100, 0, 0, 0, 0, 38175, 0, 'Baine Bloodhoof - Text 4'),
(37058, 3, 1, 'I will meet you again in Thunder Bluff.', 12, 0, 100, 0, 0, 0, 0, 38176, 0, 'Baine Bloodhoof - Text 5');

-- 3. Cinematic Additions for ORNO GRIMTOTEM (36931) -> Starts at id = 1
INSERT INTO `world`.`smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES
(36931, 0, 1, 2, 2, 0, 100, 1, 0, 80, 0, 0, 0, 22, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - At 80% HP - Say Text 0 (Links to id 2)'),
(36931, 0, 2, 3, 61, 0, 100, 0, 0, 0, 0, 0, 0, 18, 4, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Action Link - Set Unit Flag Passive'),
(36931, 0, 3, 4, 61, 0, 100, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Action Link - Talk Group 0'),
(36931, 0, 4, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 12, 37058, 1, 60000, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Action Link - Summon Baine Bloodhoof close'),

-- 4. Cinematic Sequence for EVENT BAINE BLOODHOOF (37058) -> Starts at id = 1
(37058, 0, 1, 2, 54, 0, 100, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On Spawn - Talk Group 0 (Links to id 2)'),
(37058, 0, 2, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 45, 3, 3, 0, 0, 0, 0, 19, 36931, 10, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Action Link - Force Orno to trigger Action 10'),

-- Sequence forced on Orno from Baine\'s Action Link:
(36931, 0, 10, 11, 40, 0, 100, 0, 3, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Forced Event 3 - Talk Group 1 (Links to id 11)'),
(36931, 0, 11, 12, 61, 0, 100, 0, 0, 0, 0, 0, 0, 1, 2, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Action Link - Talk Group 2'),
(36931, 0, 12, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 45, 1, 4, 0, 0, 0, 0, 19, 37058, 10, 0, 0, 0, 0, 0, 'Orno Grimtotem - Action Link - Force Baine to trigger Action 10'),

-- Continuation on Baine:
(37058, 0, 10, 11, 40, 0, 100, 0, 1, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Forced Event 1 - Talk Group 1 (Links to id 11)'),
(37058, 0, 11, 12, 61, 0, 100, 0, 0, 0, 0, 0, 0, 11, 46252, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Action Link - Cast War Stomp'),
(37058, 0, 12, 13, 61, 0, 100, 0, 0, 0, 0, 0, 0, 33, 36931, 0, 0, 0, 0, 0, 7, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Action Link - Give Quest Kill Credit for Orno to Player'),
(37058, 0, 13, 14, 61, 0, 100, 0, 0, 0, 0, 0, 0, 1, 3, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Action Link - Talk Group 3'),
(37058, 0, 14, 15, 61, 0, 100, 0, 0, 0, 0, 0, 0, 41, 2000, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Action Link - Despawn Baine after 2s'),
(37058, 0, 15, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 41, 1000, 0, 0, 0, 0, 0, 19, 36931, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Action Link - Despawn Orno completely');


lo que llevo%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 0, 0, 0, 0, 100, 0, 2000, 4500, 19000, 25000, 0, 11, 77558, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - In Combat - Cast \'Bloody Strike\'');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 1, 2, 2, 0, 100, 1, 0, 80, 0, 0, 0, 33, 36931, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - At 80% HP - give kill credit');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 2, 3, 61, 0, 100, 1, 0, 0, 0, 0, 0, 11, 81146, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Cast war stomp');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 3, 4, 61, 0, 100, 1, 0, 0, 0, 0, 0, 8, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop Combat');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 4, 5, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, '\'Orno Grimtotem - Text 0\'');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 5, 6, 61, 0, 100, 1, 0, 0, 0, 0, 0, 53, 1, 36931, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'mo to wp');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 6, 7, 58, 0, 100, 1, 1, 36931, 0, 0, 0, 66, 0, 0, 0, 0, 0, 0, 8, 0, 0, 0, 0, 0, 0, 2.427, 'rotate');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 7, 8, 61, 0, 100, 1, 0, 0, 0, 0, 0, 12, 37058, 1, 20000, 0, 0, 0, 8, 0, 0, 0, -626.729, 207.846, 53.1006, 5.673, '\'Orno Grimtotem - Link - Summon Baine\'');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 8, 9, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'omar text 1');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 9, 10, 61, 0, 100, 1, 0, 0, 0, 0, 0, 67, 1, 2000, 2000, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'omar temp 1');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 10, 11, 59, 0, 100, 1, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'fin de temp1 text 2');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 11, 12, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 3, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'on spell hit');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 12, 0, 61, 0, 100, 1, 0, 0, 0, 0, 0, 41, 10000, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Despawn after 5 seconds');

INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (36931, 0, 0, 'Ive had enough of this!', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Orno Grimtotem - Text 0');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (36931, 1, 0, 'Baine! You ve shown yourself! GET HIM!', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Orno Grimtotem - Text 1');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (36931, 2, 0, 'You will die in shame like your pathetic father.', 12, 0, 100, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Text 2');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (36931, 3, 0, 'This isnt over, Baine...', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Orno Grimtotem - Text 3');

INSERT INTO `waypoints` (`entry`, `pointid`, `position_x`, `position_y`, `position_z`, `orientation`, `velocity`, `delay`, `smoothTransition`, `point_comment`) VALUES (36931, 1, -600.932, 189.822, 53.069, 2.427, 0, 0, 0, 'OrnGrimtotem WP0');


INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 0, 0, 4, 0, 100, 1, 0, 0, 0, 0, 0, 11, 69879, 0, 0, 0, 0, 0, 7, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On Aggro - Cast \'Charge\' (No Repeat)');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 1, 2, 54, 0, 100, 1, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - Tex 1');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 2, 3, 61, 0, 100, 1, 0, 0, 0, 0, 0, 53, 1, 37058, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'move to wp');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 3, 4, 61, 0, 100, 1, 0, 0, 0, 0, 0, 67, 1, 3000, 3000, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - link  - crear temporizador ');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 4, 5, 59, 0, 100, 1, 1, 0, 0, 0, 0, 1, 2, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - Tex 2');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 5, 6, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 3, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - Tex 3');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 6, 7, 58, 0, 100, 1, 0, 0, 0, 0, 0, 2, 85, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - cast war stomp');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 7, 8, 61, 0, 100, 0, 0, 0, 0, 0, 0, 67, 2, 2000, 2000, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'timer2');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 8, 9, 59, 0, 100, 1, 2, 0, 0, 0, 0, 8, 2, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'timer 2 end');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 9, 10, 61, 0, 100, 1, 0, 0, 0, 0, 0, 8, 2, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - faction 85');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 10, 11, 61, 0, 100, 1, 0, 0, 0, 0, 0, 11, 81146, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - cast war stom');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 11, 12, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 4, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - text 4');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 12, 13, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 5, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - text 5');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 13, 14, 61, 0, 100, 1, 0, 0, 0, 0, 0, 1, 6, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On creature just spawned - text 6');

INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (37058, 1, 0, 'So have I, Grimtotem.', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Baine Bloodhoof - Text 0');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (37058, 2, 0, 'It took a coward s poison and the fury of Hellscream to bring my father down.', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Baine Bloodhoof - Text 1');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (37058, 3, 0, 'WHAT CHANCE HAVE YOU?', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Baine Bloodhoof - Text 2');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (37058, 4, 0, 'It is for you.', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Baine Bloodhoof - Text 3');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (37058, 5, 0, 'Were done here. Mulgore will no longer suffer the hatred of the Grimtotem.', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Baine Bloodhoof - Text 4');
INSERT INTO `creature_text` (`CreatureID`, `GroupID`, `ID`, `Text`, `Type`, `Language`, `Probability`, `Emote`, `Duration`, `Sound`, `SoundType`, `BroadcastTextId`, `TextRange`, `comment`) VALUES (37058, 6, 0, 'I will meet you again in Thunder Bluff.', 12, 0, 100, 0, 0, 0, 0, 0, 1, 'Baine Bloodhoof - Text 5');

INSERT INTO `waypoints` (`entry`, `pointid`, `position_x`, `position_y`, `position_z`, `orientation`, `velocity`, `delay`, `smoothTransition`, `point_comment`) VALUES (37058, 1, -604.492, 191.51, 53.06, 5.89284, 0, 0, 0, 'Baine Bloodhoof WP0');
INSERT INTO `waypoints` (`entry`, `pointid`, `position_x`, `position_y`, `position_z`, `orientation`, `velocity`, `delay`, `smoothTransition`, `point_comment`) VALUES (37058, 2, -616.784, 198.091, 53.1037, 2.79359, 0, 0, 0, 'Baine Bloodhoof WP1');


///////////////////////////////////////////

-- SELECT * FROM world.quest_template WHERE id = 24540;
-- SELECT * FROM world.creature_template WHERE entry = 36931;
SELECT * FROM world.smart_scripts WHERE entryorguid = 36931;
SELECT * FROM world.creature_text  WHERE creatureID = 36931;
SELECT * FROM world.waypoints WHERE entry = 36931;
-- SELECT * FROM world.creature_template WHERE entry = 37058;
SELECT * FROM world.smart_scripts WHERE entryorguid = 37058;
SELECT * FROM world.creature_text  WHERE creatureID = 37058;
SELECT * FROM world.waypoints WHERE entry = 37058;

///////////////////////////////////////////

faction 1935
[23:50:13] X: -597.075745 Y: 201.603882 Z: 53.135723 Orientation: 4.779130 // pososion de ore
[03:45:47] X: -616.784424 Y: 198.090546 Z: 53.103741 Orientation: 2.793591


( 2041, 0, 1, 0, 9, 0, 100, 0,     0,     5, 12000, 18000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Ancient Protector - Within 0-5 Range - Cast War Stomp');
( 7139, 0, 0, 0, 9, 0, 100, 0,     0,     5,  9000, 16000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Irontree Stomper - Within 0-5 Range - Cast War Stomp');
(11914, 0, 0, 0, 0, 0, 100, 0,  5000,  5000, 15000, 19000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Gorehoof the Black - In Combat - Cast War Stomp');
(12836, 0, 1, 0, 0, 0, 100, 0,  5000,  9000, 27000, 35000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Wandering Protector - In Combat - Cast War Stomp');
(14426, 0, 1, 0, 0, 0, 100, 0,  6000,  8000, 16000, 18000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Harb Foulmountain - In Combat - Cast War Stomp');
(16951, 0, 1, 0, 0, 0,  75, 0,  4000,  4000,  8000,  8000, 0, 11,    45, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Terrorfiend - In Combat - Cast War Stomp (Phase 1) (No Repeat)');
(33688, 0, 1, 0, 0, 0, 100, 0,  5000,  8000, 17000, 25000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Raging Ancient - In Combat - Cast War Stomp');
(39339, 0, 1, 0, 0, 0, 100, 0,  5000,  9000, 17000, 24000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Cliff Giant - In Combat - Cast War Stomp');
(39724, 0, 1, 0, 0, 0, 100, 0,  5000,  5000, 12000, 24000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Horrorguard - In Combat - Cast War Stomp');
(40026, 0, 1, 0, 0, 0, 100, 0,  5000,  9000, 17000, 24000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Mountain Giant - In Combat - Cast War Stomp');
(40972, 0, 1, 0, 0, 0, 100, 0,  5000,  9000, 17000, 24000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Corrupted Cliff Giant - In Combat - Cast War Stomp');
(48725, 0, 1, 0, 0, 0, 100, 0,  5000,  5000, 12000, 24000, 0, 11,    45, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Horrorguard - In Combat - Cast War Stomp');

( 5709, 0, 7, 0, 0, 0, 100, 2, 17000, 20000, 18000, 22000, 0, 11, 11876, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Shade of Eranikus - In Combat - Cast War Stomp (Normal Dungeon)');
( 9200, 0, 0, 0, 0, 0, 100, 2, 15000, 20000, 20000, 25000, 0, 11, 11876, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Spirestone Reaver - In Combat - Cast War Stomp (Normal Dungeon)');
( 8215, 0, 1, 0, 9, 0, 100, 0,     0,     5, 14000, 15000, 0, 11, 11876, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Grimungous - Within 0-5 Range - Cast War Stomp');
(23594, 0, 0, 0, 0, 0, 100, 0,  5000,  5000, 17000, 19000, 0, 11, 11876, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Grimtotem Destroyer - In Combat - Cast War Stomp');
(24469, 0, 1, 0, 0, 0, 100, 0,  9000, 12000,  1500, 19000, 0, 11, 11876, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Magnataur Huntress - In Combat - Cast War Stomp');
(25002, 0, 0, 0, 0, 0, 100, 0,  4000,  5000, 18000, 35000, 0, 11, 11876, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Unleashed Hellion - In Combat - Cast War Stomp');
(29626, 0, 3, 0, 0, 0, 100, 0,  7000,  9000, 15000, 18000, 0, 11, 11876, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Tormar Frostgut - In Combat - Cast War Stomp');
(47795, 0, 1, 0, 0, 0, 100, 0,  5000,  9000, 17000, 25000, 0, 11, 11876, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Doomguard - In Combat - Cast War Stomp');

(12237, 0, 0, 0, 0, 0, 100, 2, 11000, 11000,  9000,  9000, 0, 11, 15593, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Meshlok the Harvester - In Combat - Cast War Stomp');
(28018, 0, 1, 0, 0, 0, 100, 512, 9000, 9000, 15000, 19000, 0, 11, 15593, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Thiassi the Lightning Bringer - IC - Cast War Stomp');

(11622, 0, 2, 0, 0, 0, 100, 2, 15800, 21400, 13100, 26400, 0, 11, 16727, 1, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Rattlegore - In Combat - Cast War Stomp (No Repeat) (Normal Dungeon)');
(12396, 0, 1, 0, 0, 0, 100, 0, 12000, 15000, 20000, 25000, 0, 11, 16727, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Doomguard Commander - In Combat - Cast War Stomp');
(11501, 0, 3, 0, 0, 0, 100, 2, 12000, 15000, 17000, 24000, 0, 11, 16727, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'King Gordok - In Combat - Cast War Stomp (No Repeat) (Normal Dungeon)');
(13959, 0, 1, 0, 0, 0, 100, 2,  7000,  9000, 16000, 20000, 0, 11, 16727, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Alterac Yeti - In Combat - Cast War Stomp');
(18400, 0, 1, 0, 0, 0, 100, 0,  1000,  1000,  9000, 11000, 0, 11, 16727, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Rokdar the Sundered Lord - In Combat - Cast War Stomp (No Repeat)');
(35454, 0, 1, 0, 0, 0, 100, 0,  4000,  5000, 20000, 33000, 0, 11, 16727, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Doomguard Invader - In Combat - Cast War Stomp');
(36412, 0, 1, 0, 0, 0, 100, 0,  4000,  5000, 20000, 33000, 0, 11, 16727, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Doomguard Invader - In Combat - Cast War Stomp');
(36441, 0, 1, 0, 0, 0, 100, 0,  4000,  5000, 20000, 33000, 0, 11, 16727, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Doomguard Defender - In Combat - Cast War Stomp');
(36442, 0, 1, 0, 0, 0, 100, 0,  4000,  5000, 20000, 33000, 0, 11, 16727, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Agogridon - In Combat - Cast War Stomp');

(10599, 0, 0, 0, 0, 0, 100, 0,  5500,  8000, 18000, 27000, 0, 11, 16740, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Hulfnar Stonetotem - In Combat - Cast War Stomp');
(10600, 0, 0, 0, 0, 0, 100, 0,  5500,  8000, 18000, 27000, 0, 11, 16740, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Thontek Rumblehoof - In Combat - Cast War Stomp');
(14322, 0, 2, 0, 0, 0, 100, 2, 12000, 15000, 12000, 16000, 0, 11, 16740, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Stomper Kreeg - In Combat - Cast War Stomp (Normal Dungeon)');

(12460, 0, 0, 0, 0, 0,  75, 2,  8000,  8000,  8000, 14000, 0, 11, 24375, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Death Talon Wyrmguard - In Combat - Cast War Stomp');

(16017, 0, 2, 0, 0, 0, 100, 2,  4800, 10700, 14000, 19000, 0, 11, 27758, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Patchwork Golem - In Combat - Cast War Stomp (Dungeon)');

(17933, 0, 0, 0, 0, 0, 100, 2, 10000, 10000, 10000, 30000, 0, 11, 31755, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Tauren Warrior - In Combat - Cast War Stomp (Phase 8) (No Repeat) (Dungeon)');

(29350, 0, 0, 0, 0, 0, 100, 0,  4000,  7000, 12000, 16000, 0, 11, 33707, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Torseg the Exiled - In Combat - Cast War Stomp');

(19402, 0, 1, 0, 0, 0,  75, 0,  3000,  3000, 10000, 10000, 0, 11, 35238, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Withered Bog Lord - In Combat - Cast War Stomp');
(19519, 0, 1, 0, 0, 0,  75, 0,  3000,  3000, 10000, 10000, 0, 11, 35238, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Starving Bog Lord - In Combat - Cast War Stomp (No Repeat) (Dungeon)');
(19853, 0, 1, 0, 0, 0, 100, 0,  7000, 12000, 15000, 18000, 0, 11, 35238, 1, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Felblade Doomguard - In Combat - Cast War Stomp (Phase 1) (No Repeat)');
(30063, 0, 1, 0, 0, 0, 100, 0,  9000, 12000, 18000, 22000, 0, 11, 35238, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Stormforged Decimator - In Combat - Cast War Stomp (Phase 1) (No Repeat)');

(20900, 0, 2, 0, 0, 0, 100, 2,  7000, 10000, 25000, 30000, 0, 11, 36835, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Unchained Doombringer - In Combat - Cast War Stomp (Phase 1) (No Repeat)');

(26799, 0, 1, 0, 0, 0, 100, 518, 6000, 8000, 15000, 19000, 0, 11, 38682, 7, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Horde Berserker - In Combat - Cast War Stomp (No Repeat) (Dungeon)');
(26800, 0, 1, 0, 0, 0, 100, 518, 6000, 8000, 15000, 19000, 0, 11, 38682, 7, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Alliance Berserker - In Combat - Cast War Stomp (No Repeat) (Dungeon)');

(21500, 0, 2, 0, 0, 0, 100,   0, 5000, 7000, 10000, 13000, 0, 11, 38750, 0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Morgroron - IC - War Stomp');
(22281, 0, 2, 0, 9, 0, 100,   0,    0,   10, 13000, 23000, 0, 11, 38750, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Galvanoth - On Range - Cast War Stomp');

(20900, 0, 3, 0, 0, 0, 100,  0, 7000, 10000, 25000, 30000, 0, 11, 38911, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Unchained Doombringer - In Combat - Cast War Stomp (Phase 1) (No Repeat)');

(22954, 0, 0, 0, 0, 0,  85, 2, 17000, 17000, 45000, 45000, 0, 11, 40936, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Illidari Fearbringer - In Combat - Cast War Stomp');

(18733, 0, 0, 0, 0, 0, 100, 0,  9000, 12000, 18000, 25000, 0, 11, 41534, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Fel Reaver - In Combat - Cast War Stomp');
(32487, 0, 1, 0, 0, 0, 100, 0,  6000,  7000, 12000, 12000, 0, 11, 41534, 1, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 'Putridus the Ancient - In Combat - Cast War Stomp');
(16017, 0, 3, 0, 0, 0, 100, 4,  4800, 10700, 14000, 19000, 0, 11, 56427, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Patchwork Golem - In Combat - Cast War Stomp (Dungeon)');

(45681, 0, 0, 0, 9, 0, 100, 0,     0,    15, 15000, 25000, 0, 11, 60960, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Cast War Stomp on Close');

(31271, 0, 1, 0, 0, 0, 80,  0, 10000, 30000, 20000, 40000, 0, 11, 61065, 0, 0, 0, 0, 0, 5, 0, 0, 0, 0, 0, 0, 0, 'Carnage - In Combat - Cast War Stomp (No Repeat)');

(39949, 0, 0, 0, 0, 0, 100, 0,  4000,  6000, 17000, 22000, 0, 11, 74606, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Grimtotem Marauder - In Combat - Cast War Stomp');
(39951, 0, 2, 0, 9, 0, 100, 0,     0,   8, 120000, 125000, 0, 11, 74606, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Summit Defender - Within 0-8 Range - Cast War Stomp');

(14231, 0, 0, 0, 0, 0, 100, 0, 5000, 8000, 19000, 25000, 0, 11, 81146, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Drogoth the Roamer - In Combat - Cast War Stomp');

(35161, 0, 1, 0, 0, 0, 100, 0, 4000, 6000, 15000, 22000, 0, 11, 81500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Kromgar Warrior - In Combat - Cast War Stomp');
(36942, 0, 2, 0, 9, 0, 100, 512,  0,    5, 17000, 22000, 0, 11, 81500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Fledgling Brave - Within 0-5 Range - Cast War Stomp');
(37175, 0, 0, 0, 0, 0, 100, 0, 5000, 8000, 17000, 25000, 0, 11, 81500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Thunder Bluff Brave - In Combat - Cast War Stomp');
(41431, 0, 2, 0, 9, 0, 100, 0,    0,    8, 18000, 22000, 0, 11, 81500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Grimtotem Invader - Within 0-8 Range - Cast War Stomp');
(41439, 0, 0, 0, 0, 0, 100, 0, 5000, 8000, 15000, 19000, 0, 11, 81500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Freewind Warrior - In Combat - Cast War Stomp');
(45383, 0, 2, 0, 9, 0, 100, 0,    0,    8, 18000, 22000, 0, 11, 81500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Grimtotem Stomper - Within 0-8 Range - Cast War Stomp');

(36931, 0, 3, 4, 61, 0, 100, 0, 0, 0, 0, 0, 0, 11, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'cast war stomp');












INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 0, 1, 83, 0, 100, 1, 0, 0, 0, 0, 0, 228, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - At 75% HP - Stop Combat');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 1, 2, 61, 0, 100, 0, 0, 0, 0, 0, 0, 11, 69830, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Cast War Stomp');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 2, 3, 61, 0, 100, 0, 0, 0, 0, 0, 0, 18, 256, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Immune to PC');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 3, 4, 61, 0, 100, 0, 0, 0, 0, 0, 0, 1, 0, 500, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Say Line 0');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 4, 5, 61, 0, 100, 0, 0, 0, 0, 0, 0, 20, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Quest Credit');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 5, 6, 61, 0, 100, 0, 0, 0, 0, 0, 0, 28, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Remove Auras');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 6, 17, 61, 0, 100, 0, 0, 0, 0, 0, 0, 209, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Root');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 7, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 12, 37058, 8, 0, 25, 0, 0, 8, 0, 0, 0, -626.729, 207.846, 53.1006, 5.673, 'Orno Grimtotem - Link - Summon Baine');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 8, 0, 17, 0, 100, 1, 37058, 0, 0, 0, 0, 69, 1, 0, 0, 0, 0, 0, 8, 0, 0, 0, -600.932, 189.822, 53.069, 2.427, 'Orno Grimtotem - On Summoned Unit - Move to Pos');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 9, 19, 34, 0, 100, 0, 8, 1, 0, 0, 0, 17, 375, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Movement Inform - Set Emote State 375');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 10, 11, 8, 0, 100, 0, 69879, 0, 0, 0, 0, 17, 93, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Spellhit - Set Emote State 93');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 11, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 17, 375, 0, 0, 0, 0, 0, 19, 37058, 50, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Emote State 375 (Baine)');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 12, 0, 11, 0, 100, 0, 0, 0, 0, 0, 0, 19, 256, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Respawn - Set Invincibility');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 13, 14, 11, 0, 100, 0, 0, 0, 0, 0, 0, 42, 70, 1, 88, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Respawn - Set Invincibility');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 14, 15, 61, 0, 100, 0, 0, 0, 0, 0, 0, 17, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Emote State 0');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 15, 16, 61, 0, 100, 0, 0, 0, 0, 0, 0, 28, 42716, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Root');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 16, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 20, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 17, 18, 61, 0, 100, 0, 0, 0, 0, 0, 0, 150, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 18, 7, 61, 0, 100, 0, 0, 0, 0, 0, 0, 228, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 19, 20, 61, 0, 100, 0, 0, 0, 0, 0, 0, 187, 100, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 20, 21, 61, 0, 100, 0, 0, 0, 0, 0, 0, 143, 0, 0, 0, 0, 0, 0, 12, 25, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 21, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 45, 6, 6, 0, 0, 0, 0, 12, 25, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');























select `entryorguid`, `script_source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`
from `smart_scripts` where entryorguid = 36931;




INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 0, 1, 83, 0, 100, 1, 0, 0, 0, 0, 0, 0, 0, 228, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - At 75% HP - Stop Combat');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 1, 2, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 11, 69830, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Cast War Stomp');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 2, 3, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 18, 256, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Immune to PC');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 3, 4, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 500, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Say Line 0');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 4, 5, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 20, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Quest Credit');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 5, 6, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 28, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Remove Auras');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 6, 17, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 209, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Root');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 7, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 12, 37058, 8, 0, 25, 0, 0, 0, 1, 0, 0, 0, 0, 0, 8, 0, 0, 0, 0, 0, -626.729, 207.846, 53.1006, 5.673, 'Orno Grimtotem - Link - Summon Baine');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 8, 0, 17, 0, 100, 1, 37058, 0, 0, 0, 0, 0, 0, 69, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 8, 0, 0, 0, 0, 0, -600.932, 189.822, 53.069, 2.427, 'Orno Grimtotem - On Summoned Unit - Move to Pos');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 9, 19, 34, 0, 100, 0, 8, 1, 0, 0, 0, 0, 0, 17, 375, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Movement Inform - Set Emote State 375');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 10, 11, 8, 0, 100, 0, 69879, 0, 0, 0, 0, 0, 0, 17, 93, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Spellhit - Set Emote State 93');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 11, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 17, 375, 0, 0, 0, 0, 0, 0, 19, 37058, 50, 0, 0, 0, 19, 37058, 50, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Emote State 375 (Baine)');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 12, 0, 11, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 19, 256, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Respawn - Set Invincibility');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 13, 14, 11, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 42, 70, 1, 88, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - On Respawn - Set Invincibility');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 14, 15, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 17, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Emote State 0');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 15, 16, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 28, 42716, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Set Root');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 16, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 20, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 17, 18, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 150, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 18, 7, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 228, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 19, 20, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 187, 100, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 20, 21, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 143, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 12, 25, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (36931, 0, 21, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 45, 6, 6, 0, 0, 0, 0, 0, 12, 25, 0, 0, 0, 0, 12, 25, 0, 0, 0, 0, 0, 0, 0, 0, 'Orno Grimtotem - Link - Stop AutoAttack');

INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 0, 0, 60, 0, 100, 257, 2000, 2000, 0, 0, 0, 0, 0, 69, 1, 0, 1, 3000, 0, 0, 0, 1, 0, 0, 0, 0, 0, 23, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Update - Move to Pos');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 1, 2, 34, 0, 100, 0, 8, 1, 0, 0, 0, 0, 0, 80, 3705800, 2, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - On Movement Inform - Start Script');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 2, 3, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 17, 375, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Link - Set Emote State 375');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 3, 4, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 150, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Link - Disable Evade');
INSERT INTO `smart_scripts` (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`,  `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`) VALUES (37058, 0, 4, 0, 61, 0, 100, 0, 0, 0, 0, 0, 0, 0, 0, 209, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 'Baine Bloodhoof - Link - Set Home Pos');

[00:34:15] X: -604.492126 Y: 191.509888 Z: 53.060001 Orientation: 5.892841























-- creatura: Pack Kodo
-- id: 10636
-- cantidad: 2
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=10636/pack-kodo

-- creatura: Palemane Poacher
-- id: 2951
-- cantidad: 22
-- estatus: ya estaba
-- nota: se agregaron 10, se agregaron unos en la cueva y se les dio movimiento
-- referencia: https://www.wowhead.com/cata/npc=2951/palemane-poacher
-- 1. Limpieza de Palemane Poacher
DELETE FROM `world`.`creature` WHERE `id` = 2951 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Palemane Poacher
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2366.53, 490.54, 45.4414, 3.97895, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2418.64, 475.121, 64.4463, 3.80978, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2395.55, 476.336, 54.3343, 5.66347, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2382.62, 498.199, 49.5861, 1.08854, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2368.56, 446.682, 62.4316, 1.8675, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2399.59, 297.89, 66.146, 3.29704, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2709.68, -626.84, 6.10719, 4.34176, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2381.15, 456.707, 76.7157, 0.419654, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2343.89, 464.466, 75.4563, 2.21883, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2402.57, 442.333, 60.769, 1.23854, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2403.94, 442.6, 60.6333, 5.22913, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2344.81, 465.672, 46.5383, 6.21614, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2346.39, 494.741, 44.2539, 6.20777, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2749.52, -680.346, 4.09661, 3.9726, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2760.73, -783.469, 0.125841, 4.29621, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2784.14, -728.889, 6.40972, 5.20051, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2714.19, -736.531, -5.65379, 4.80844, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2388.15, 183.627, 48.0861, 2.48533, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2430.42, 194.242, 49.6864, 2.41939, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2750.07, -747.953, -1.45774, 5.91667, 120, 5, 1, 0),
    (2951, 1, 215, 0, 1, 1, 0, 1217, 0, -2368.56, 446.682, 62.4316, 1.8675, 120, 5, 1, 0);

-- creatura: Palemane Skinner
-- id: 2950
-- cantidad 17
-- estatus: ya estaba
-- nota: falta agregar 1 en la cueva, seles dio movimiento
-- referencia: https://www.wowhead.com/cata/npc=2950/palemane-skinner
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2950 AND zoneId = 215;

-- creatura: Palemane Tanner
-- id: 2949
-- cantidad 16 
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2949/palemane-tanner
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2949 AND zoneId = 215;


-- creatura: Plainstrider
-- id: 2955
-- cantidad: 62
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2955/plainstrider
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2955 AND zoneId = 215;

-- creatura: Prairie Dog
-- id: 2620
-- cantidad: 81
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2620/prairie-dog

-- creatura: Prairie Stalker
-- id: 2959
-- cantidad: 87
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2959/prairie-stalker
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2959 AND zoneId = 215;

-- creatura: Prairie Wolf
-- id: 2958
-- cantidad: 135
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2958/prairie-wolf
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2958 AND zoneId = 215;

-- creatura: Prairie Wolf Alpha
-- id: 2960
-- cantidad: 77
-- estatus: ya estaba
-- nota: se agrgaron 69, se les dio movimiento
-- referencia: https://www.wowhead.com/cata/npc=2960/prairie-wolf-alpha
-- 1. Limpieza de Prairie Wolf Alpha
DELETE FROM `world`.`creature` WHERE `id` = 2960 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Prairie Wolf Alpha
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -725.676, -259.538, -29.9875, 0.811891, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -784.757, -274.631, -27.3896, 0.949184, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -634.094, -89.0837, -2.25259, 5.53976, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -877.763, -406.908, -30.2379, 4.25486, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -914.96, -925.965, 10.2475, 3.98088, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1018.22, -819.673, -7.35516, 0.171049, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1143.53, -394.558, -20.7718, 3.62123, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -920.986, -800.406, -5.34434, 4.85346, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1406.26, -557.361, -54.5169, 5.69313, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -886.837, -748.195, -17.1899, 1.73892, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -584.889, -381.123, 20.2408, 2.13603, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1214.95, -684.581, -55.3656, 5.9766, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1313.27, -651.8, -55.784, 4.00789, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1340.68, -816.989, -12.9898, 5.86744, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -686.843, -480.698, -13.0455, 1.33837, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1213.14, -1076.25, 13.633, 2.81984, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1193.56, -354.749, -11.8116, 6.05243, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -809.8, -56.8741, -13.5987, 2.34947, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1346.49, -548.986, -60.1877, 3.65759, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1153.11, -552.448, -59.8238, 4.37632, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -807.183, 196.636, -11.4965, 0.604836, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1383.3, -789.58, -27.0157, 4.49679, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1082.56, -680.633, -54.8582, 0.169092, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -915.855, -110.955, 7.13146, 0.31942, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1283.18, -217.666, 21.6721, 0.34847, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1017.87, -681.774, -50.1343, 2.55349, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -587.046, -517.075, 12.3138, 5.77761, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1288.88, -345.367, -36.8275, 2.51294, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1115.82, -170.705, 52.1828, 3.09271, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1346.02, -759.248, -34.1524, 0.207369, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -950.986, -485.173, -49.8286, 2.60017, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -776.535, -377.611, -23.7985, 5.55313, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -557.127, -286.729, 40.6934, 0.250663, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1286.05, -889.827, -2.51593, 1.52632, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -785.959, 72.0221, -12.9969, 0.592022, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1417.76, -743.417, -46.9996, 2.04225, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -580.801, -255.801, 25.6301, 5.20659, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1186.81, -720.941, -55.3686, 4.23738, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1150.92, -949.132, 0.978801, 6.27415, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1110.39, -916.403, -2.2966, 0.62791, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -877.905, -45.0466, -12.8439, 2.06683, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -877.496, 224.698, 5.07393, 4.86999, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -588.128, -455.865, 11.8466, 4.75737, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -676.39, -357.243, -10.786, 3.21193, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -912.626, -445.705, -40.1423, 3.88205, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1187.11, -228.319, 26.899, 1.58025, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -864.583, -340.747, -21.0089, 4.36222, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1147.75, -622.423, -56.57, 4.84471, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1310.98, -448.266, -54.8294, 0.691164, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -685.974, -414.693, -17.6427, 1.85231, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1009.39, -750.083, -25.4983, 5.98181, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -953.733, -291.382, -5.21975, 1.51313, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1049.25, -456.445, -35.9905, 0.206907, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -910.242, -257.235, -12.574, 5.13526, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1184.1, -515.411, -55.4335, 5.33452, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -580.788, -54.7041, 7.09871, 5.15703, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1216.94, -483.668, -51.4773, 5.30299, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1222.18, -948.211, -3.7286, 1.87539, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -979.113, -588.321, -57.0171, 0.302572, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1085.86, -1152.39, 52.4509, 3.98639, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -914.228, 52.6227, 10.4285, 1.6726, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -541.471, -158.336, 31.2436, 5.07802, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1310.25, -188.707, 26.0177, 5.48704, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1083.93, -888.381, -6.12216, 2.11758, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -913.732, -517.433, -42.1447, 0.363111, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1219.47, -1020.27, 1.81374, 3.14718, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -710.179, -646.549, -20.6805, 6.01104, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1053.94, -516.208, -51.9693, 3.37952, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1039.32, -793.255, -18.0539, 2.46563, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -691.431, -552.57, -16.649, 5.54171, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1007.66, 115.237, 30.4759, 5.06937, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -656.837, 22.5618, -7.80375, 1.99186, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1415.69, -681.44, -56.9582, 0.440917, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1250.08, -855.416, -9.00276, 5.71175, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1022.89, -153.288, 44.8298, 5.84775, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -1182.63, -851.848, -12.9757, 0.319898, 120, 5, 1, 0),
    (2960, 1, 215, 0, 1, 1, 0, 161, 0, -821.408, -587.783, -38.3635, 3.17673, 120, 5, 1, 0);

-- creatura: Pyall Silentstride <Cooking Trainer>
-- id: 3067
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3067/pyall-silentstride

-- creatura: Razzranache
-- id: 43974
-- cantidad: 1
-- estatus: ya estaba
-- nota: investigar
-- referencia: https://www.wowhead.com/cata/npc=43974/razzranache

-- creatura: Reban Freerunner <Pet Trainer>
-- id: 3688
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3688/reban-freerunner

-- creatura: Rohaku Stonehoof
-- id: 44927
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=44927/rohaku-stonehoof

-- creatura: Ruul Eagletalon
-- id: 2985
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2985/ruul-eagletalon

-- creatura: Seer Alsoomse <Priest Trainer>
-- id: 43015
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=43015/seer-alsoomse

-- creatura: Seer Ravenfeather <Priest Trainer>
-- id: 37724
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=37724/seer-ravenfeather

-- creatura: Seikwa <Stable Master>
-- id: 10050
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=10050/seikwa

-- creatura: Sister Hatelash
-- id: 5785
-- cantidad: 2
-- estatus: agregado
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=5785/sister-hatelash
-- 1. Limpieza de Sister Hatelash
DELETE FROM `world`.`creature` WHERE `id` = 5785 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Sister Hatelash
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (5785 , 1, 215, 215, 1, 1, 0, 2163, 0, -1056.39, 460.847, 21.9768, 0.79936, 1800, 5, 1, 0),
    (5785 , 1, 215, 819, 1, 1, 0, 2163, 0, -602.62, -704.323, 29.0282, 2.14632, 1800, 5, 1, 0);

-- creatura: Skorn Whitecloud
-- id: 3052
-- cantidad: 1
-- estatus: agregado
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3052/skorn-whitecloud
-- 1. Limpieza de Skorn Whitecloud
DELETE FROM `world`.`creature` WHERE `id` = 3052 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Skorn Whitecloud
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (3052 , 1, 215, 4835, 1, 1, 0, 3823, 0, -794.766, -503.547, -32.1923, 1.65806, 300, 0, 0, 0);

-- creatura: Sky-Captain ""Dusty"" Blastnut <The Zephyr>
-- id: 34715
-- cantidad: 1
-- estatus: no mames
-- nota:no va en el mapa, esta abordo del zepeling
-- referencia: https://www.wowhead.com/cata/npc=34715/sky-captain-dusty-blastnut

-- creatura: Snagglespear
-- id: 5786
-- cantidad: 1 
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=5786/snagglespear

-- creatura: Spazzranache
-- id: 43976
-- cantidad: 1
-- estatus: ya estaba
-- nota: investigar
-- referencia: https://www.wowhead.com/cata/npc=43976/spazzranache

-- creatura: Spirit Healer
-- id: 6491
-- cantidad: 4
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=6491/spirit-healer

-- creatura: Stonebull Crayfish
-- id: 53561
-- cantidad: 27
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=53561/stonebull-crayfish

-- creatura: Sunwalker Helaku <Paladin Trainer>
-- id: 37737
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=37737/sunwalker-helaku

-- creatura: Sunwalker Iopi <Paladin Trainer>
-- id: 43013
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=43013/sunwalker-iopi

-- creatura: Supervisor Fizsprocket
-- id: 3051
-- cantidad: 2
-- estatus: ya estaba
-- nota: revisar es posible que solo sea 1
-- referencia: https://www.wowhead.com/cata/npc=3051/supervisor-fizsprocket

-- creatura: Swoop
-- id: 2970
-- cantidad: 70
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2970/swoop
UPDATE world.creature SET `wander_distance` = 5, `MovementType` = 1 WHERE id = 2970 AND zoneId = 215;

-- creatura: Tak <Wind Rider Master>
-- id: 40809
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=40809/tak

-- creatura: Taloned Swoop
-- id: 2971
-- cantidad: 1
-- estatus: ya estaba
-- nota: se agregaron 31, se les dio movimiento
-- referencia: https://www.wowhead.com/cata/npc=2971/taloned-swoop
-- 1. Limpieza de Taloned Swoop
DELETE FROM `world`.`creature` WHERE `id` = 2971 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Taloned Swoop
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1087.34, -122.483, 67.8228, 1.48668, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1119.01, -649.429, -54.8567, 3.94145, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1010.91, -626.395, -59.115, 0.806782, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -907.239, -562.144, -45.8853, 2.29787, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -682.942, -95.4453, -11.7206, 5.15681, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1110.58, -460.112, -27.4613, 3.2066, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -869.933, 109.315, -13.3518, 2.71881, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -710.416, -324.919, -17.0924, 1.5708, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -962.343, -678.817, -47.2314, 4.94695, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -840.386, -752.901, -8.20004, 3.09076, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -971.346, -170.082, 26.4051, 6.1874, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -760.624, 135.286, 3.24714, 1.17435, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -650.685, -578.336, -8.41897, 1.93678, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1155.19, -821.989, -25.0258, 3.87838, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1373.39, -907.81, 14.081, 2.02794, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1216.31, -748.464, -52.8506, 0.612425, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -643.993, -191.661, -6.59784, 3.51845, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1388.92, -514.656, -62.4063, 2.11089, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -988.291, -457.386, -44.7815, 2.79454, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -618.135, -391.45, 3.70572, 0.68724, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1235.23, -636.956, -58.9715, 0.185425, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1293.07, -394.118, -38.5645, 3.41878, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -890.162, -879.622, 14.0588, 4.33601, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -513.004, -454.151, 48.834, 6.01954, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -920.844, -970.931, 14.9896, 0.81025, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -997.709, -366.253, 3.50397, 1.10715, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1376.85, -644.903, -55.956, 0.994175, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1320.27, -854.228, -5.57985, 4.89565, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -943.75, -193.75, 13.4517, 1.59461, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -947.646, -241.22, -0.719105, 5.66816, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1029.56, -416.781, -16.7411, 5.02179, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -946.055, -1008.91, 17.8769, 2.66048, 120, 5, 1, 0),
(2971, 1, 215, 0, 1, 1, 0, 10824, 0, -1325.43, -942.65, 11.5957, 3.81576, 120, 5, 1, 0);

-- creatura: Tarl Cloudsong <Shaman Trainer>
-- id: 51637
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=51637/tarl-cloudsong

-- creatura: The Rake
-- id: 5807
-- estatus: agregado
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=5807/the-rake
-- 1. Limpieza de The Rake
DELETE FROM `world`.`creature` WHERE `id` = 5807 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de The Rake
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (5807 , 1, 215, 820, 1, 1, 0, 1973, 0, -901.02, -753.472, -16.8508, 1.03795, 1800, 5, 1, 0);

-- creatura: Thontek Rumblehoof
-- id: 10600
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=10600/thontek-rumblehoof

-- creatura: Thornguard
-- id: 43599
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=43599/thornguard

-- creatura: Thunder Bluff Brave
-- id: 37175
-- cantidad: 1
-- estatus: agregado
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=37175/thunder-bluff-brave
-- 1. Limpieza de Thunder Bluff Brave
DELETE FROM `world`.`creature` WHERE `id` = 37175 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Thunder Bluff Brave
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -661.212, 197.399, 46.2204, 3.91199, 300, 0, 0, 0),
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -542.149, 136.028, 82.5139, 5.34071, 300, 0, 0, 0),
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -678.085, 148.247, 24.7442, -2.18131, 300, 0, 0, 0),
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -621.816, 206.405, 53.2175, 2.14116, 300, 0, 0, 0),
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -648.925, 145.312, 29.7591, 2.25382, 300, 0, 0, 0),
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -689.283, 143.908, 24.7442, 5.99052, 300, 0, 0, 0),
    (37175, 1, 4836, 0, 1, 1, 0, 2141, 0, -608.307, 154.932, 52.7553, 5.42202, 300, 0, 0, 0);


-- creatura: Training Dummy
-- id: 44848
-- cantidad: 8
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=44848/training-dummy

-- creatura: Twizwick Sprocketgrind <Engineering Trainer>
-- id: 10993
-- cantidad: 1
-- estatus: pendiente
-- nota: investigar
-- referencia: https://www.wowhead.com/cata/npc=10993/twizwick-sprocketgrind

-- creatura: Una Wildmane
-- id: 37024
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=37024/una-wildmane

-- creatura: Uthan Stillwater <Fishing Trainer>
-- id: 5938
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=5938/uthan-stillwater

-- creatura: Var'jun
-- id: 11407
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=11407/varjun

-- creatura: Varg Windwhisper <Leather Armor Merchant>
-- id: 3079
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3079/varg-windwhisper

-- creatura: Varia Hardhide <Leather Armor Merchant>
-- id: 3074
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3074/varia-hardhide

-- creatura: Venture Co. Laborer
-- id: 2976
-- cantidad: 8
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2976/venture-co-laborer
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 2976 AND zoneId = 215;

-- creatura: Venture Co. Supervisor
-- id: 2979
-- cantidad: 6
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=2979/venture-co-supervisor

-- creatura: Venture Co. Taskmaster
-- id: 2977
-- cantidad: 4
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2977/venture-co-taskmaster
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 2977 AND zoneId = 215;

-- creatura: Venture Co. Worker
-- id: 2978
-- cantidad: 131
-- estatus: ya estaba
-- nota: se agregaron 102
-- referencia: https://www.wowhead.com/cata/npc=2978/venture-co-worker
-- 1. Limpieza de Venture Co. Worker
DELETE FROM `world`.`creature` WHERE `id` = 2978 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Venture Co. Worker
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1492.28, -1121.42, 153.241, 1.46608, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1752.6, -1135.69, 117.12, 0.139626, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1560.09, -1177.8, 105.28, 5.49779, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1654.5, -1326.59, 132.974, 5.8294, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1605.31, -1253.39, 134.487, 5.51524, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1551.74, -1174.79, 105.024, 5.0091, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1684.82, -1196.91, 108.863, 5.23599, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1638.6, -1269.1, 130.896, 3.07178, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1963.98, -1129.83, 80.1529, 1.16964, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1710.11, -1067.67, 117.505, 0.541052, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1538.38, -1107.29, 107.641, 0.785398, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1603.72, -1278.04, 133.718, 1.11701, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1483.85, -1097.72, 145.52, 1.43117, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 355, 0, -1752.66, -1331.58, 113.372, 5.20108, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1734.88, -1251.82, 113.2, 1.81514, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1605.96, -1327.09, 133.423, 5.58505, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1903.78, -1106.95, 86.372, 0.78683, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1801.66, -1284.17, 113.716, 3.7001, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1962.49, -1059.04, 45.391, 0.794774, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -2042.64, -1056.5, 34.2905, 2.63072, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1573.07, -1186.36, 152.191, 5.95157, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1672.12, -1186.04, 117.656, 5.28835, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -2002.72, -1060.29, 44.4412, 0.318126, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1915.67, -961.907, 34.6512, 3.37011, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1644.11, -1184.01, 135.116, 3.15905, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1924.01, -1142.32, 85.9958, 2.37202, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1721.74, -1203.38, 107.274, 3.61283, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1745.17, -1290.65, 113.374, 0.10472, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1697.02, -1116.83, 121.918, 4.01426, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1794.66, -1164.13, 114.605, 2.02458, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1517.88, -1047.61, 153.5, 1.81514, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1557.76, -1086.23, 106.291, 1.69297, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1657.46, -1156.39, 133.287, 1.3439, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1639.57, -1167.58, 111.213, 4.4855, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 355, 0, -1602.21, -1284.36, 133.576, 0.453786, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1554.33, -1302.38, 133.274, 5.37561, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1972.46, -1095.28, 61.1397, 3.40219, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1562.74, -1298.89, 133.064, 1.3439, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1742.74, -1034.11, 118.792, 1.62316, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1722.58, -1130.72, 116.518, 1.78024, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1494.68, -1141.7, 158.182, 3.03687, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1781.81, -1153.14, 117.023, 1.69297, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1558.71, -1306.94, 133.35, 5.96903, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1680.92, -1321.15, 132.894, 3.80482, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1833.74, -1140.18, 99.1581, 0.523599, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1760.62, -1297.14, 112.905, 3.90954, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1721.47, -1251.94, 113.359, 0.645772, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1772.72, -1173.68, 117.151, 5.91667, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 355, 0, -1843.86, -1175.33, 100.842, 3.76991, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1718.89, -1187.37, 107.309, 2.6529, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1636.04, -1089.55, 103.655, 4.18879, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1629.39, -1363.92, 132.363, 2.67035, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1665.33, -1324.97, 132.888, 4.32842, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1737.59, -1269.84, 113.486, 5.49779, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1886.46, -970.54, 41.9225, 0.554081, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1549.94, -1096.66, 106.039, 1.25664, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1733.28, -1091.96, 118.776, 3.22886, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1684.08, -1314.23, 132.584, 2.28638, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1666.89, -1309.35, 132.7, 1.6057, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1530.1, -1098.13, 148.682, 5.5676, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1579.31, -1175.02, 152.069, 2.82743, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1479.96, -1143.31, 155.037, 5.89921, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1595.09, -1181.17, 153.804, 2.46091, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1534.44, -1135.41, 105.775, 0.366519, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1749.22, -1114.7, 117.434, 2.14675, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1629.69, -1356.99, 132.706, 3.94444, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1733.91, -1193.42, 124.099, 4.88692, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1578.24, -1314.67, 133.21, 4.97419, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1710.15, -1130.52, 116.679, 0.418879, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 355, 0, -1656.58, -1241.39, 130.762, 5.20108, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 355, 0, -1615.61, -1348.57, 132.891, 5.98648, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1687.51, -1208.69, 127.251, 2.47837, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1647.19, -1206.39, 144.339, 2.05949, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1646.24, -1248.88, 130.151, 4.04916, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1829.94, -1194.87, 105.035, 3.735, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1597.02, -1157.17, 104.567, 4.15388, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1974.11, -1003.76, 22.3623, 0.972095, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1571.83, -1311.98, 133.246, 4.85202, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1721.02, -1168.35, 111.928, 3.05433, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1639.66, -1298.81, 132.288, 2.93215, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1692.22, -1159.73, 112.812, 2.1293, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1601.61, -1388.84, 132.825, 6.10865, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -2007.49, -1031.59, 29.216, 3.73825, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1613.05, -1343.28, 132.959, 0.680678, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1780.88, -1185.54, 115.772, 5.72468, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1734.01, -1114.4, 116.216, 5.23599, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1757.99, -1316.66, 113.043, 3.21141, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 1122, 0, -1585.86, -1303.96, 133.028, 0.942478, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1706.33, -1157.51, 112.457, 0.558505, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1764.34, -1186.03, 120.131, 1.88496, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1723.69, -1153.15, 114.774, 4.27606, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1751.46, -1042.49, 122.521, 3.56047, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1605.17, -1395.11, 132.688, 5.14872, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1809.49, -1214.34, 109.222, 4.20624, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 355, 0, -1943.31, -1030.08, 39.652, 5.44892, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1663.27, -1087.27, 125.052, 1.50098, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1611.34, -1369.44, 132.721, 0.191986, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1701.59, -1203.47, 106.679, 5.72468, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1672.33, -1152.49, 113.333, 3.57792, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 7247, 0, -1618.74, -1383.61, 132.817, 4.5204, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1757.86, -1201.14, 120.716, 5.70723, 300, 0, 0, 0),
    (2978, 1, 215, 0, 1, 1, 0, 3909, 0, -1851.52, -1146.02, 98.51, 3.49066, 300, 0, 0, 0);

-- creatura: Vira Younghoof <First Aid Trainer>
-- id: 5939
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=5939/vira-younghoof

-- creatura: Vorn Skyseer
-- id: 11944
-- cantidad: 1
-- estatus: ya estaba
-- nota: 
-- referencia: https://www.wowhead.com/cata/npc=11944/vorn-skyseer

-- creatura: Watcher Tolwe
-- id: 34723
-- cantidad: 0
-- estatus: no mames
-- nota: no va en el mapa, esta en el zepeling
-- referencia: https://www.wowhead.com/cata/npc=34723/watcher-tolwe

-- creatura: White Kodo
-- id: 34155
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=34155/white-kodo

-- creatura: Windfury Harpy
-- id: 2962
-- cantidad: 29
-- estatus: ya estaba
-- nota: se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2962/windfury-harpy
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 2962 AND zoneId = 215;

-- creatura: Windfury Matriarch
-- id: 2965
-- cantidad: 13
-- estatus: ya estaba
-- nota: se agregaron 42, se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2965/windfury-matriarch
-- 1. Limpieza de Windfury Matriarch
DELETE FROM `world`.`creature` WHERE `id` = 2965 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Windfury Matriarch
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -989.861, 517.006, 51.6442, 1.1512, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -488.627, -19.9266, 39.654, 3.47321, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -657.145, -786.445, 41.0997, 2.62729, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -651.03, -704.487, 8.64796, 1.14649, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1218.65, 309.366, 16.1607, 4.52203, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -559.718, -20.1891, 13.6128, 0.848453, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -523.786, 1.55127, 14.8962, 4.19069, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -845.716, -815.742, -3.26352, 5.49233, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1179.75, 390.904, 2.5035, 1.61382, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -953.468, 522.88, 64.9128, 1.96398, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -468.293, -659.43, 47.1599, 3.87473, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -528.891, -705.626, 46.8468, 4.71172, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1212.13, 435.593, 4.19987, 4.94222, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -611.484, 99.8283, 22.5183, 4.69942, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -483.727, -588.372, 37.0291, 4.63515, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1226.04, 473.122, 16.758, 5.20521, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -942.336, 494.049, 48.9093, 2.20188, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1081.9, 421.515, 13.1066, 0.550496, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1016.41, 486.779, 33.1007, 5.73204, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1251.31, 424.676, 13.7519, 0.379445, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1023.96, 357.291, 35.4449, 3.85889, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -521.284, 95.6535, 46.8468, 6.22134, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1248.07, 342.48, 0.32337, 0.21009, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -585.273, -621.636, 4.65635, 3.36361, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -453.236, -49.3519, 63.3099, 1.88637, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1090.96, 376.311, 20.0625, 0.539749, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1015.19, 549.518, 61.3738, 5.76752, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1140.23, 493.374, 21.7988, 2.33875, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -986.008, 423.23, 16.2111, 4.69484, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -493.295, -622.073, 23.589, 1.74844, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1154.14, 445.882, 6.57132, 1.2948, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -619.196, -792.593, 50.8164, 0.302482, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1145.77, 353.849, 16.0388, 0.880808, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -453.163, 2.13171, 48.1018, 4.90871, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1159.82, 295.153, 24.1615, 5.68561, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -588.099, -780.305, 59.813, 0.375449, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1073.96, 523.659, 40.617, 4.46241, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1019.25, 456.975, 21.5454, 2.8782, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1079.14, 344.351, 37.7289, 1.84833, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -615.801, -650.315, 12.2272, 6.0462, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -559.308, -703.073, 40.1651, 6.20701, 120, 5, 1, 0),
    (2965, 1, 215, 0, 1, 1, 0, 10869, 0, -1222.54, 383.45, -1.54008, 0.688253, 120, 5, 1, 0);

-- creatura: Windfury Sorceress
-- id: 2964
-- cantidad 9
-- estatus: ya estaba
-- nota: se agregaron 41, se dio movimiento
-- referencia: https://www.wowhead.com/cata/npc=2964/windfury-sorceress
-- 1. Limpieza de Windfury Sorceress
DELETE FROM `world`.`creature` WHERE `id` = 2964 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Windfury Sorceress
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1064.01, 559.451, 61.4107, 2.90158, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -688.945, -789.692, 51.8795, 1.11591, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -978.227, 478.182, 37.4708, 4.04812, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -945.913, 452.639, 34.6821, 5.58203, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -523.758, -622.089, 12.7712, 0.893741, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -621.862, -719.753, 24.4993, 2.40925, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -493.391, -692.049, 46.9264, 1.69127, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1125.69, 410.528, 8.09896, 2.18968, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -653.821, -750.861, 24.9351, 1.94054, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1026.97, 517.11, 44.3383, 3.64286, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -695.279, -728.331, 14.2019, 0.561838, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -958.727, 407.363, 14.8229, 3.21391, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -487.736, 26.7681, 26.5892, 2.10954, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -555.233, 18.4616, 6.43674, 6.09654, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1115.11, 522.682, 35.5919, 1.00483, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -795.47, -840.357, 15.4714, 0.934676, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1088.97, 495.331, 27.1591, 4.36281, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1012.01, 587.975, 77.1564, 3.43469, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -487.051, 95.3406, 47.2219, 5.48571, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -761.545, -841.834, 30.1501, 0.443485, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -838.871, -837.095, 2.87058, 1.92395, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1111.5, 465.292, 15.849, 4.29926, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -560.874, 107.637, 40.7901, 1.17672, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -590.047, 58.808, 21.3631, 3.93592, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -979.035, 541.367, 67.6555, 4.16125, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -583.467, -658.632, 22.7048, 3.25831, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -518.124, -577.532, 27.5895, 1.29742, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -887.795, -816.506, 2.72307, 1.60399, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1053.69, 381.987, 27.8242, 5.49076, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1188.39, 471.97, 8.28096, 4.77892, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1273.49, 372.738, 5.07194, 5.56371, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1124.3, 311.858, 30.1955, 4.35247, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -454.012, -620.795, 49.3518, 4.98532, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1176.34, 505.209, 18.416, 4.98671, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1192.47, 345.848, 8.84356, 3.01527, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1054.53, 478.748, 27.2242, 4.28722, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -535.741, -40.3028, 28.6149, 3.29431, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1217.92, 522.126, 35.6976, 1.21143, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1022.69, 421.249, 14.8779, 1.01815, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -818.975, -781.238, -0.707102, 1.73191, 120, 5, 1, 0),
    (2964, 1, 215, 0, 1, 1, 0, 1255, 0, -1154.62, 547.7, 37.6417, 1.32509, 120, 5, 1, 0);

-- creatura: Windfury Wind Witch
-- id: 2963
-- cantidad 23
-- estatus: ya estaba
-- nota: puede que sen muchos, se agrego movimiento
-- referencia: https://www.wowhead.com/cata/npc=2963/windfury-wind-witch
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 2963 AND zoneId = 215;

-- creatura: Wiry Swoop
-- id: 2969
-- cantidad: 17
-- estatus: ya estaba
-- nota:se agregaron 33, se dio movimiento
-- referencia: https://www.wowhead.com/cata/npc=2969/wiry-swoop
-- 1. Limpieza de Wiry Swoop
DELETE FROM `world`.`creature` WHERE `id` = 2969 AND `map` = 1 AND `zoneId` = 215;
-- 2. Inserción de Wiry Swoop
INSERT INTO `world`.`creature`
    (`id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `PhaseId`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `MovementType`, `VerifiedBuild`) 
VALUES
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1386.16, -313.177, -27.1641, 1.99443, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2145.14, -913.951, 4.71708, 3.31517, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1920.69, -918.422, 20.0985, 1.20334, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1547.68, -415.842, -42.8324, 5.88913, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2316.63, -1390.96, 23.297, 2.54844, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1848.45, -145.098, -8.71325, 0.58822, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1677.34, -491.011, -15.079, 1.20769, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2076.25, -954.827, 14.2506, 1.83568, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1587.38, -511.098, -43.8909, 2.11758, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1512.41, -656.367, -56.3222, 5.86913, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1985.87, -420.875, -5.42283, 1.59306, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2148.82, -1049.18, 13.33, 5.67336, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2259.4, -1236.46, 18.8491, 4.78856, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1449.44, -517.341, -58.3497, 0.837184, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2243.38, -810.674, -4.48616, 2.63867, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1825.78, 148.17, 25.2295, 2.90514, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1674.74, -814.724, 17.8968, 4.97538, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2312.25, -1025.54, -8.50025, 6.22988, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1720.67, 112.891, -6.12633, 4.92703, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1459.87, -646.957, -58.1785, 2.40159, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1409.91, -421.454, -47.4934, 5.64871, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2396.53, -1119.44, -5.07319, 1.58293, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2315.55, -1146.26, -6.39353, 4.11909, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1852.71, -518.313, 0.996552, 3.55307, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1719, -382.914, -18.8929, 0.006837, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1714.67, -583.002, -20.11, 1.0875, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1793.6, -710.482, -9.41139, 5.80102, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1491.58, -221.131, 14.356, 0.311862, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2373.4, -1278.89, -3.51683, 0.741097, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1612.42, -748.734, -29.6788, 0.826811, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1818.09, -884.799, 40.359, 2.53087, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -2275.65, -1344.74, 18.8691, 6.03973, 120, 5, 1, 0),
    (2969, 1, 215, 0, 1, 1, 0, 1228, 0, -1815.4, -620.276, -9.69298, 5.66132, 120, 5, 1, 0);

-- creatura: Wounded Brave
-- id: 45199
-- cantidad: 6
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=45199/wounded-brave

-- creatura: Wunna Darkmane <Trade Goods>
-- id: 3081
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3081/wunna-darkmane

-- creatura: Yaw Sharpmane <Hunter Trainer>
-- id: 3065
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia:  https://www.wowhead.com/cata/npc=3065/yaw-sharpmane

-- creatura: Yonn Deepcut <Skinning Trainer>
-- id: 6290
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=6290/yonn-deepcut

-- creatura: Young Battleboar
-- id: 2966
-- cantidad: 31
-- estatus: ya estaba
-- nota:se agrego mivimiento
-- referencia: https://www.wowhead.com/cata/npc=2966/young-battleboar
UPDATE world.creature SET `wander_distance` = 2, `MovementType` = 1 WHERE id = 2966 AND zoneId = 215;

-- creatura: Zarlman Two-Moons
-- id: 3054
-- cantidad: 1
-- estatus: ya estaba
-- nota:
-- referencia: https://www.wowhead.com/cata/npc=3054/zarlman-two-moons

-- creatura: Eagle Spirit
-- id: 36790
-- cantidad: 0
-- estatus: ya estaba
-- nota: aparece al usar el item 49652 de la quest 24215, se modifico la velocidad estaba muy lenta
-- referencia: 
UPDATE `world`.`creature_template` SET `speed_run`=3 WHERE `entry` = 36790;

-- creatura: Wolf Spirit
-- id: 36834
-- cantidad: 0
-- estatus: ya estaba
-- nota: aparece al usar el item 49651 de la quest 20441.
--       se agregaron smart_scripts y waypoints para la creatura camine hacia donde se entrega la quest 20441,
--       se actualizo la creatura para que fuera una montura y sele agrego SmartAI
-- referencia: 
-- 1. Limpieza de smart_scripts para Wolf Spirit
DELETE FROM `world`.`smart_scripts` WHERE `entryorguid` = 36834;
-- 2. Inserción de smart_scripts para Wolf Spirit
INSERT INTO `world`.`smart_scripts`
    (`entryorguid`, `source_type`, `id`, `link`, `event_type`, `event_phase_mask`, `event_chance`, `event_flags`, `event_param1`, `event_param2`, `event_param3`, `event_param4`, `event_param5`, `action_type`, `action_param1`, `action_param2`, `action_param3`, `action_param4`, `action_param5`, `action_param6`, `target_type`, `target_param1`, `target_param2`, `target_param3`, `target_x`, `target_y`, `target_z`, `target_o`, `comment`)
VALUES
    (36834, 0, 0, 0, 54, 0, 100, 1, 0, 0, 0, 0, 0, 53, 1, 36834, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Wolf Spirit - On creature just spawned - Creature starts Waypoint Movement'),
    (36834, 0, 1, 2, 58, 0, 100, 1, 1, 36834, 0, 0, 0, 97, 40, 25, 0, 0, 0, 0, 1, 0, 0, 0, -1974.44, -460.366, -8.1413, 0, 'Wolf Spirit - On creature waypoint path ended - Target creatures jump to World Position'),
    (36834, 0, 2, 0, 61, 0, 100, 1, 0, 0, 0, 0, 0, 53, 1, 36835, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Wolf Spirit - On Link ID 1 - Creature starts Waypoint Movement'),
    (36834, 0, 3, 0, 58, 0, 100, 1, 26, 0, 0, 0, 0, 28, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 'Wolf Spirit - On creature waypoint path ended - Removes any or all auras from targets');
-- 3.1 Limpieza de waypoints 36834 para Wolf Spirit
DELETE FROM `world`.`waypoints` WHERE `entry` = 36834;
-- 3.2 Limpieza de waypoints 36835 para Wolf Spirit
DELETE FROM `world`.`waypoints` WHERE `entry` = 36835;
-- 4.1. Inserción de waypoints 36834 para Wolf Spirit
INSERT INTO `world`.`waypoints` 
    (`entry`, `pointid`, `position_x`, `position_y`, `position_z`, `orientation`, `velocity`, `delay`, `smoothTransition`, `point_comment`)
VALUES 
    (36834, 1, -2097.17, -478.96, -9.50364, NULL, 0, 2000, 0, 'Wolf Spirit');
-- 4.2. Inserción de waypoints 36835 para Wolf Spirit
INSERT INTO `world`.`waypoints` 
    (`entry`, `pointid`, `position_x`, `position_y`, `position_z`, `orientation`, `velocity`, `delay`, `smoothTransition`, `point_comment`)
VALUES 
    (36835, 1, -1889.83, -471.209, -7.26306, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 2, -1840.21, -484.242, -1.32081, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 3, -1814.82, -499.699, -0.006123, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 4, -1762.81, -529.582, -10.6251, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 5, -1710.82, -543.269, -16.7896, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 6, -1678.1, -545.861, -20.3201, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 7, -1617.3, -548.893, -41.2073, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 8, -1571.56, -551.989, -50.0906, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 9, -1533.29, -555.381, -55.6211, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 10, -1448.36, -590.804, -58.88, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 11, -1417.64, -616.219, -54.543, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 12, -1370.74, -628.085, -57.8456, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 13, -1289.62, -631.872, -59.45, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 14, -1202.1, -641.494, -56.7776, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 15, -1116.84, -646.227, -54.4365, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 16, -1043.63, -661.822, -52.8443, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 17, -1016.26, -642.606, -57.9383, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 18, -986.881, -589.945, -57.06, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 19, -953.098, -541.757, -55.2113, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 20, -937.888, -531.25, -51.6772, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 21, -916.936, -521.567, -44.1356, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 22, -897.777, -513.884, -36.2982, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 23, -880.636, -505.934, -32.4107, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 24, -856.22, -493.793, -30.8236, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 25, -832.478, -486.685, -29.2466, NULL, 0, 0, 0, 'Wolf Spirit'),
    (36835, 26, -805.103, -485.402, -32.2749, NULL, 0, 2000, 0, 'Wolf Spirit');
-- 2.2. actualizacion de creature_template para Wolf Spirit
UPDATE `world`.`creature_template` SET `speed_walk`=3, `speed_run`=3, `AIName` = 'SmartAI', `VehicleId`=550 WHERE `entry`=36834;

