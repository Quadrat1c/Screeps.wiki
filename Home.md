# Screeps Warden Bot AI
## The goal of this bot is to have all features of the game coded in and fully autonomous. Code must be simple as possible and room for optimization and improvement. Serious military code will not be available to the public.

### [Autonomous Features]
These are fully autonomous features that currently work
* **RCL 1-8** (Economy, Buildings, Creep Scaling, Mineral Mining, Link Upgrading)
* **Automated Building** (Wall/Ramparts on entrances, Structures RCL 1-8, Extensions are randomly placed left and right of main spawn)
* **Remote Mining** (Mines any room adjacent to main room that is not hostile owned or source keeper room)
    * Dynamic Creep Defense (Defense Creeps will scale to threat in remote rooms)
    * Defense (Worker creeps will flee remote rooms if hostiles detected)
* **Market Orders** (Sell resource native to the main room, Buy power if enabled and needed)

### [Manual Features]
* Room expansion
* PowerBank Farming
* Power Creep Spawning

### [Creep Roles]
* Main Room Roles:
    * miner
    * harvester
    * hauler
    * supplier
    * upgrader
    * builder
    * repairer
    * mineralMiner
    * labTech
* Remote Room Roles:
    * claimer
    * longDistanceHarvester
    * longDistanceHauler
    * longDistanceBuilder
* Combat Roles:
    * bouncer
    * ranger
    * healer
    * dismantler
    * drainer
* PowerBank Roles:
    * powerHarvester
    * powerHauler
* PowerCreep Roles:
    * PowerRoamer
* SourceKeerper Roles:
* Misc Roles:
    * scout

### [Room Layout]
