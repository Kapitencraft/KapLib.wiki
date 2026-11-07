## Overview

this module adds custom data providers.

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-datagen:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Datagen module uses the **Core** module as its only dependency

this small module provides 2 classes:
1. **EnglishLanguageProvider**

    an extended language provider that provides methods to 
    automatically transfer registry keys to readable names
2. **TextureProvider**

    provider to generate textures by compiling the texture files and converting the
    original colors by using a secondary color source. there's different methods for different textures (including overloads for all
    tools, armor and ores). And no, this is not generated
    with AI. if you don't believe me, take a look at the `TextureProvider` class.