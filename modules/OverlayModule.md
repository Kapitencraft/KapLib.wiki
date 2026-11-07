## Overview

this module adds highly configurable overlays. register custom overlays via the
`RegisterConfigurableOverlaysEvent`. this requires a ResourceLocation to identify
the overlay in json, an instance of the OverlayProperties class which defines
screen location and scale as well as alignment and a Function that constructs an 
Overlay for a given OverlayProperty.

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-overlay:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Overlay module uses the **Core** module as its only dependency