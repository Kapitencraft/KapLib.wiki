## Overview

the cooldown module adds cooldowns that are applied to entities and can be queried 
in order to create cooldowns for item abilities or other actions.

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-cooldown:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Cooldown module uses the **Core** module as its only dependency

## Capabilities

you can activate cooldowns via `Cooldown#applyCooldown` and check if the cooldown 
is active via `Cooldown#isActive`.

cooldowns live in the `CooldownRegistries#COOLDOWNS` where custom cooldowns can be 
registered to.