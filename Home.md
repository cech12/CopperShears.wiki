This is a **Minecraft** mod which adds Copper Shears to the game.

![Copper Shears](https://raw.githubusercontent.com/cech12/CopperShears/master/material/logo.png)

Copper Shears act like vanilla Shears but have only a **durability of 181**. 

![Crafting recipe](https://raw.githubusercontent.com/cech12/CopperShears/master/material/crafting.png)

Craftable with two Copper Ingots.

### Supported Behaviour

* shearing sheeps to get wool
* harvest leaves, cobweb, tall grass, seagrass, ferns (both normal and 2-high), dead bushes and vines
* shearing mooshrooms
* shearing a tripwire connected to a tripwire hook does not trigger it
* shearing pumpkins
* shearing snow golems
* shearing beehives or bee nests at honey level 5
* ... (everything vanilla shears can do)

## Dependencies

The Fabric / Quilt version needs the following mods:

- Fabric API ([Github](https://github.com/FabricMC/fabric), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/fabric-api), [Modrinth](https://modrinth.com/mod/fabric-api)) 
- Cloth Config API ([Github](https://github.com/shedaniel/cloth-config), [Curseforge](https://www.curseforge.com/minecraft/mc-mods/cloth-config), [Modrinth](https://modrinth.com/mod/cloth-config))

## Configuration

There is a server config file, where you can configure preferences of the copper shears. It lies in serverconfig directory of each savegame.

### durability

Defines the maximum durability of Copper Shears.
* 181 - 181 shearing interactions (**default**)
* 0 - deactivates the durability