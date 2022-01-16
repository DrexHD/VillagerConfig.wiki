This page will guide you through the process of creating your own custom Villager Trades data pack.

# Generate Default Datapack
To get started it will be useful, to generate a data pack that recreates the current trades. Start a server / open a world, with all the mods you want to play with. Run `/villagerfix generate` to generate all neccessary files in `/config/VillagerFix/generated`.

# Create a Datapack
Copy the `data` folder, you generated above into a folder, with the name of your datapack. Add a [pack.mcmeta](https://minecraft.fandom.com/wiki/Data_pack#pack.mcmeta) into your datapack folder. Congratulations, you have created a working datapack.

# Customizing the datapack
To customize your datapack navigate through the files and look for the file of the profession you want to change.
## General Structure
 Trade data files are json files, structured like this:
```json
[
  [
    {
      // Level 1 - Trade 1
    },
    {
      // Level 1 - Trade 2
    },
    {
      // Level 1 - Trade 3
    }
  ],
  [
    {
      // Level 2 - Trade 1
    },
    {
      // Level 2 - Trade 2
    }
  ],
  [
    ...
  ]
]
```
Each villager profession has 5 Levels. When a villager levels up, it will randomly choose two available trades of that level.
## Trade Structure
Trades use [Trade Factories](https://github.com/DrexHD/VillagerFix/wiki/Trade-Factories) to generate the appropriate trades. Their general structure is:
```json
{
  // Factory specifiec data
  "type": "<type>"
}
```
For examples and further details on the usage of Factories, read [Trade Factories](https://github.com/DrexHD/VillagerFix/wiki/Trade-Factories)!

_Note: Villager trades that have already been generated wont change after applying the datapack. Only new villagers will have the new trades!_