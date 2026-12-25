## Overview
the Publish module is used to automate the publishing process to modrinth and 
curseforge with optionally sending a notification to a discord webhook. 

## Installation
Follow the installation instructions on the [Home](Home.md) page and add the following in part 3:
```diff
~ dependencies {
+   jarJar(implementation "io.github.kapitencraft:kap_lib-publish:v${kap_lib_version}-mc${mc_version}") {
+       version {
+           prefer "${kap_lib_version}"
+       }
+   }
~ }
```

## Dependencies
the Publish module has no dependencies.

## Setup
#### Gradle task
to set up the auto publishing automation for your project, create a gradle task in 
your `build.gradle` like this:
```groovy
tasks.register('autoPublish', JavaExec) {
    mainClass = 'net.kapitencraft.kap_lib.publish.AutoPublisher'
    group = 'publishing'

    classpath = sourceSets.main.runtimeClasspath

    //used to authorize the publishing automation against the API systems. follow the instructions from the respective API documentation on how to set it up.
    //the set values here must match the defined values in the publish configuration
    systemProperty('modrinthAuth', getProperty('modrinthAuth'))
    systemProperty('curseforgeAuth', getProperty('curseforgeAuth'))
    
    //optional: defines the webhook copied from discord
    systemProperty('dcWebhook', getProperty('dcWebhook'))
}
```

#### Authentication Properties
furthermore you need to define the gradle properties described above in your **local** `gradle.properties` file (make sure it isn't published to github or other versioning services as it contains authentification data allowing users to publish versions under your name!). 
you can find the local file under `<USER_DIR>/.gradle/gradle.properties`. 

#### Configuration

##### Adding Gradle Extension
apart from the Gradle setup you are also required to provide a configuration under
`src/main/resources/publish_config.json`. it is stored within the resources folder
to allow for Gradle file expansion by extending the processResources configuration:
```diff
tasks.named('processResources', ProcessResources).configure {
+   var publishProperties = [
+           mod_id: mod_id, mod_name: mod_name,
+           mod_version: mod_version, minecraft_version: mc_version,
+           neo_version: neo_version
+   ]

+   inputs.properties publishProperties
+   filesMatching(['publish_config.json']) {
+       expand publishProperties
+   }
}
```

As to what is placed into the configuration, consider following example:
```json
{
  "modrinthId": "IrKTRsiH",
  "curseforgeId": "1068347",
  "author": {
    "name": "Kapitencraft",
    "email": "kapitencraft@gmail.com"
  },
  "mod": {
    "id": "${mod_id}",
    "name": "${mod_name}",
    "version": "${mod_version}",
    "artifact_version": "v${mod_version}-mc${minecraft_version}"
  },
  "mc_version": "${minecraft_version}",
  "loader_version": "${neo_version}",
  "with_sources": true,
  "changelog": {
    "format": "markdown",
    "style": "none"
  }
}
```

the `modrinth_id` and `curseforge_id` tags refer to the internal ID of the projects
of the matching publication site. 

> [!WARNING]
> curseforge requires the internal tag to be the numeric version ID specifically, 
> using the slug may fail with a cryptic HTML-style error

the author information (an alias and the email) are necessary to validate requests 
made to the publication services. you can leave the example values - as I did create 
this workflow - although it is recommended to use your own.

the mod information tells the system the mod version properties. those include the id 
of the mod, (its mod id) the human-readable name, the **mod** version and the artifact 
version (the file extension on the .jar file, should match the `version = "v${mod_version}-mc${mc_version}"` 
in your build.gradle).

furthermore the used minecraft- and loader (neoforge) versions are required in their
respective JSON tags.

the `with_sources` tag defines whether source files (used for jDocs and comments)
should be included in the upload.

##### Changelog
The `changelog` tag provides information about the format & format-style of the 
changelog to publish where the `format` tags defines the text format to use (one of 
`html`, `markdown` or `text`), while the `style` tag defines the style to use (one of
`list` or `none`). The `list` style will rearrange the order of elements in the log, 
in order to sort the content by categories defines in the `categories` file.

##### Dependencies
in order to define dependencies for your mod, you can add entries under the 
`dependencies` list-tag like so:
```json
    {
      "version_name": "v${kap_lib_version}-mc${minecraft_version}",
      "modrinth_id": "IrKTRsiH",
      "dependency_type": "embedded"
    }

```
each dependency must declare the version name, the Id of the project on
modrinth (and curseforge if specified) as well as the dependency type, one of:
```
required: the dependency is required for the mod to load properly
optional: the dependency is compatible with the mod, although not required
incompatible: the dependency is not compatible with the mod
embedded: the dependency is embedded, as in JiJed into the mod
```

moreover you are able to change the file location of different assets required for 
the publication of the artifacts:
```json
{
  "assets": {
    "source": "build/libs",
    "changelog": "publish/changelog.txt",
    "categories": "publish/categories.json"
  }
}
```
where `source` is the path to the jar artifacts of the mod to publish, under normal
circumstances that should always be `build/libs`, which is the fallback if no value
is specified, `changelog` is the path to the changelog file that defines where the 
text content for the changelog is located and `categories` is the location of 
categories used within the `list` changelog style.

##### Discord Webhook
The auto publishing service also allows for the notification of a discord webhook. To set up the webhook, add the webhook URL as a system property as described in the [Gradle Setup](#gradle-task) section and create a layout file under `publish/webhookLayout.json`. The JSON file should contain the layout for the HTTPS REST request body send to the webhook API, just like this:
```json
{
  "content": "<@&1577330232774369448> a new version got published!",
  "embeds": [
    {
      "title": "{modName} version {modVersion} released!",
      "color": 58367,
      "fields": [
        {
          "name": "**Changelog**",
          "value": "{changelog}"
        },
        {
          "name": "Game Version",
          "value": "{mcVersion}",
          "inline": true
        },
        {
          "name": "Loader",
          "value": "<:neoforge:1577082019425550346> Neoforge",
          "inline": true
        },
        {
          "name": "<:modrinth:1577082097649197298> Modrinth",
          "value": "https://www.modrinth.com/mod/{modrinthId}/version/{modrinthVersionId}"
        },
        {
          "name": "<:curseforge:1577082149503508622> Curseforge",
          "value": "https://www.curseforge.com/minecraft/mc_mods/{curseforgeId}/files/{curseforgeVersionId}"
        }
      ]
    }
  ],
  "allowed_mentions": {
    "roles": ["1577330232774369448"]
  }
}
```

> [!WARNING]
> failing to provide a webhookLayout file when the webhook systemProperty is set will result in a crash when attempting to send the webhook information.
    
To allow for dynamic information (such as changelog, version and publication details) the layout is expanded using the `{<key>}` pattern. Those keys include:
- **modName**: the name of the mod
- **modVersion**: the version of the mod
- **changelog**: the changelog
- **mcVersion**: the minecraft version
- **modrinthId**: the ID the project has on modrinth
- **curseforgeId**: the ID the project has on curseforge
- **modrinthVersionId**: the ID of this version on modrinth
- **curseforgeVersionId**: the ID of this version on curseforge

For more information about the possibilities of API-based discord messages, visit the [Discord docs](https://docs.discord.com/developers/resources/message#message-object) on the topic.

The above example results in a publication such as the following:

![webhook_example](assets/webhook_example.png)

#### Executing
finally, after making all these configurations the only thing left is to refresh 
Gradle and execute the gradle task configured in the first step. either via the
terminal with `/gradlew :autoPublish` or the Gradle widget in IntelliJ:

![publish_gradle](assets/publish_gradle.png)