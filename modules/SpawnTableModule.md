## Overview

this module aims to allow modders to create spawn table, which are essentially
loot tables for entities instead of items.

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-spawn_table:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Spawn Table module uses the **Core** module as its only dependency

### Data

spawn tables are, just like loot tables, data driven. to spawn a zombie with 
speed 3, the spawn table would look like this:
```json
{
  "pools": {
    "entries": {
      "type": "kap_lib:entity",
      "entityType": "minecraft:zombie",
      "functions": [
        {
          "function": "add_effects",
          "effects": [
            {
              "id": "speed",
              "amplifier": 2
            }
          ]
        }
      ]
    },
    "rolls": 1
  }
}
```
spawn tables can also be generated with datagen using the `SpawnTableProvider` 
provider.