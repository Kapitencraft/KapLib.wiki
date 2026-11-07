Welcome to the KapLib wiki!

# Overview

KapLib is a multipurpose library for minecraft mod developers to aid in common modding tasks, including:

- Attributes
- Components
- Cooldowns
- Requirements
- Particle Animations

and much more.

KapLib is split into multiple (mostly) independent modules, so you can depend only on the functionality your mod requires.

There is an aggregate version of the library available which uses no suffix in the dependency path, and contains all modules combined into one

# Feedback (Issues & Feature Requests)

for reporting issues or suggesting ideas, please use the 
[issue tracker](https://github.com/Kapitencraft/KapLib/issues/) or join the [discord server](https://discord.gg/stBqVrkZMd). 

> [!TIP]
> Please try to be constructive in your feedback. Provide the mod list, log and, 
> if possible, a video showcasing the issue you are facing. 
> This helps to resolve issues quicker and reduces frustration. 

# Implementing

in order to use these libraries, you need to add them via a gradle maven dependency

### 1. Setup Repository
Add the following line to your `build.gradle`:
```diff
~ repositories {
+   mavenCentral()
~ }
```

### 2. Define version gradle property

Then add the following property to your `gradle.properties`:
```diff
+ kap_lib_version = 1.33.0
```

> [!NOTE]
> you might also be required to update the `minecraft_version` property to be named 
> `mc_version` or rename the property in the snippet of section 3. 
> otherwise the gradle import may not complete successfully

### 3. Implement Dependency

Single module implementation:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-<module_name>:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

> [!WARNING]
> make sure to replace `<module_name>` with the maven object-id of the module, which can be found in the dedicated documentation pages

Aggregate  implementation:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-<module_name>:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

> [!NOTE]
> while the jarJar might not be required to get the dependency working, there is no easy way to get the dependencies manually. 
> Therefore when using this library you are expected to bundle the dependencies into your mod jar in order to provide the dependencies even outside the development environment

# References

I've used this library in basically all of my mods. Those include [Mysticcraft](https://github.com/Kapitencraft/Mysticcraft/tree/1.21.1)
and [Enchantments+](https://github.com/kapitencraft/enchantmentsplus).