
## Overview

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-inventory_page:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Inventory Page module uses the **Core** module as its only dependency

![inventory_tabs.png](assets/inventory_tabs.png)

this module adds a configurable inventory page system. you can register custom pages
to the `InventoryPageRegistries.INVENTORY_PAGES` and attach a renderer via the 
`RegisterInventoryPageRenderersEvent` similar to how MenuScreens function.

this module also supplies a system similar to curious where you can register custom
slots which will show up on the equipment page of the inventory. custom 
`WearableSlot`s can be registered to the `InventoryPageRegistries.WEARABLE_SLOTS`
