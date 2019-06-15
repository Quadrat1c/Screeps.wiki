## Version History

### 0.0.1
* Creation/Original Code Base

### 0.0.2
* Base Economy [WORKING]
* Base Automated Building [WORKING]

### 0.0.3
* Tombstone support / creeps will move to spawn if close to end of life
    * longDistance and Attack creeps will come home before death
* Primative form of CPU Usage
* If all extensions and spawns are filled & haulers are not at capacity they will get capped energy

### 0.0.4
* Primative visual buildPlanner
* Automated Building Changes
* Automated longrange harvesting
* Basic Attackers
* Fixed spawnLink bug

### 0.0.5
* longDistance creeps will run home if hostile is in remote room
* automated orders (simple version)

### 0.0.6
* Dynamic defense (creeps will scale to threats)
* Fixed ranger kiting
* Fill nukes with energy
* Claimers max 5 claim parts
* Body parts mod sorter

### 0.0.7
* Improved defense for Invaders (use melee)
* Labs are working (semi automatic)
* Fill nukes with Ghodium
* Placement for end game buildings
* labTech role working

### 0.0.8
* Improved RCL 1-3 building. (Tower before safe mode ends)
    * Spawned more upgraders
* Improved showBuildPlan
    * shows labs and other structures
    * added icons
* Extension roads will not build on top of walls
* Only spawn mineralMiner if Extractor exists

### 0.0.9
* Terminal now uses sell prices from config for each resource
    * Will not spawn mineral miner if terminal has 150k+ Of room resource
* PowerSpawns - Now Fill and processPower
* Tower code drastically improved, Attack by range
    * if tower far away it will attack the healer, or heal friendly creeps
* Automatically purchase power when low
* Primitive PowerCreep role
    * Manual spawn
    * Automated skills
        * GENERATE_OPS
        * OPERATE_SPAWN
        * OPERATE_EXTENSIONS
        * OPERATE_TOWER
        * REGEN_SOURCE
* Manual powerbank farm by placing Purple flag