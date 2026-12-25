## Overview

allows items to be disabled unless certain conditions are met. 

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-requirement:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Requirement module uses the **Core** module as its only dependency

### Requirement Type

defines different types of objects requirements are applied to. 

```java
RegistryReqType<Item> ITEM = RegistryReqType.registry("item", BuiltInRegistries.ITEM, Registries.ITEM);
```
custom requirement types need to be registered to the `RegisterRequirementTypesEvent` 
you can check requirements by calling 
```java
RequirementManager.instance.meetsRequirements(RequirementType.ITEM, Items.NETHERITE_SWORD, living);
```

### Requirement File

requirements are put as a list of different conditions per object in a unified file for each requirement type:
```json
{
  "minecraft:diamond_sword": [
    {
      "type": "kap_lib:dimension",
      "dimensions": [
        "minecraft:overworld"
      ]
    }
  ]
}
```

item requirements, such as the one defined above, will also show in the tooltip of the affected items:

![requirement_example](assets/requirement_example.png)