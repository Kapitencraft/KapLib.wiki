## Overview

this module extends Components (Vanilla's system to format chat) by giving mod devs
the possibility of adding custom component types and providing some by itself

## Installation

Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-component:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies

the Component module uses the **Shader** module to allow for rainbow text 
and the **Core** module as a dependency

## Adding custom Component Types

hook to the `./event/custom/RegisterComponentTypesEvent` and register a custom type
this way. each type is combined with a custom `ComponentContents` class which provides 
the actual characters and the style (formatting). each type must declare a MapCodec to 
serialize the component contents to json and a string as the name. 

## Glyph Effects

glyph effects are custom effects that are applied to each character of text to be 
rendered individually. <br>
these effects include:
- **Shake Effect**: offset glyphs in x direction
- **Wave Effect**: offset glyphs in y direction
- **Rainbow Effect**: change color to animated rainbow
- **Glitch Effect**: obfuscate random glyphs

adding custom effects can be done via the `RegisterGlyphEffectsEvent` and its 
`#register` method. Different effects can also be combined to customize text even further:

![glyph_effects.gif](assets/glyph_effects.gif)

## Player Head Component

this module adds PlayerHead ComponentContents that can be used to display player
heads in chat or other messages. by default the heads will show up next to the
players name in chat and over the head. access the Player Head Component via
`./ExtraComponents#playerHead`. the required UUID is the profile UUID of the 
player you wish to create a head component for.