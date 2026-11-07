## Overview 

this module adds independent attack cooldowns for both hands and a 
data component for items to make them two-handed, disabling the offhand slot 
if such an item is equipped

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-two_handed:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Two Handed module uses the **Core** module as its only dependency