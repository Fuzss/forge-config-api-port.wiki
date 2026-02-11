# Set up your Gradle build script
The recommended way of adding Forge Config Api Port to your project is via Gradle in your `build.gradle` file.

## Selecting a version
In the Kotlin snippets make sure to replace `<modVersion>` with the version of Forge Config Api Port you intend to use. Version numbers have a pretty simple form such as `8.0.0` (for Minecraft 1.20.1) or `21.11.0` (for Minecraft 1.21.11).

All available versions can be viewed on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/forge-config-api-port) & [Modrinth](https://modrinth.com/mod/forge-config-api-port).

## Choosing a distribution
Forge Config Api Port is available as multiple distributions depending on the mod loader / type of project you want to use it on. You will not need to depend on Forge Config Api Port on the mod loader the config system is ported from. The table below shows what config system (either NeoForge's or Minecraft Forge's) is available in which distribution.

| Project Type | Distribution Name | NeoForge Api | Minecraft Forge Api | Namespace |
|-|-|-|-|-|
| Common |`forgeconfigapiport-common-neoforgeapi` | ✅ | ❌ | Named |
| Common |`forgeconfigapiport-common-forgeapi` | ❌ | ✅ | Named |
| Fabric |`forgeconfigapiport-fabric` | ✅ | ✅ | Intermediary |
| NeoForge |`forgeconfigapiport-neoforge` | ❌ | ✅ | Named |
| Forge |`forgeconfigapiport-forge` | ✅ | ❌ | Srg |

So, i.e. if you want to use the NeoForge api for your project, you will need to:
- depend on `forgeconfigapiport-common-neoforgeapi` for your `Common` module (if available)
- depend on `forgeconfigapiport-fabric` for your `Fabric` module (if available)
- depend on `forgeconfigapiport-forge` for your `Forge` module (if available)
- NOT depend on the NeoForge distribution as the api is already available as part of the mod loader itself

## Configuring `repositories`
```groovy
repositories {
    maven {
        name = "Fuzs Mod Resources"
        url = "https://raw.githubusercontent.com/Fuzss/modresources/main/maven/"
    }
}
```

## Configuring `dependencies` for VanillaGradle
```kotlin
dependencies {
    // NeoForge's config system
    api("fuzs.forgeconfigapiport:forgeconfigapiport-common-neoforgeapi:<modVersion>")
    // Minecraft Forge's config system
    api("fuzs.forgeconfigapiport:forgeconfigapiport-common-forgeapi:<modVersion>")
}
```

## Configuring `dependencies` for Fabric Loom / Architectury Loom
```kotlin
dependencies {
    modApi("fuzs.forgeconfigapiport:forgeconfigapiport-fabric:<modVersion>")
}
```

## Configuring `dependencies` for NeoGradle
```kotlin
dependencies {
    api("fuzs.forgeconfigapiport:forgeconfigapiport-neoforge:<modVersion>")
}
```

## Configuring `dependencies` for ForgeGradle
```kotlin
dependencies {
    api("fuzs.forgeconfigapiport:forgeconfigapiport-forge:<modVersion>")
}
```