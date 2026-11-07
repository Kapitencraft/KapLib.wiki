## Overview

this module attempts to add Tracking shot style camera animations.

> [!NOTE]
> this module is currently not actively maintained as the necessary resources (mostly time) aren't available

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-camera:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Camera module uses the **Core** module as its only dependency