## Overview

the mana module aims at adding a base library for magic energy used by mods as a
cost for spells. it includes backend storage, a ManaHandler to do computation of
mana on an entity as well as an advancement trigger for when mana is consumed

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-mana:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Mana module uses the **Core** module as its only dependency