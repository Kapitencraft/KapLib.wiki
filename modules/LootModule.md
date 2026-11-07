## Overview

the loot module adds a few loot conditions and loot functions that were considered 
missing. it also provides a few global loot modifier types that allow adding items to
vanilla / foreign mod loot tables. 

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-loot:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Loot module uses the **Core** module as its only dependency