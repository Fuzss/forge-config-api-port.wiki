Configs must be registered at an appropriate time to ensure they load correctly.

NeoForge's & Forge's mod loading process is split into multiple stages, all configs are loaded in their own stage, and therefore are not available immediately upon registration.

Fabric has no loading stages though, nothing is deferred. Therefore all registered client & common configs load immediately.

## Api implementation on Fabric
- NeoForge Api Registry: `fuzs.forgeconfigapiport.fabric.api.neoforge.v4.NeoForgeConfigRegistry`
- Forge Api Registry: `fuzs.forgeconfigapiport.fabric.api.forge.v4.ForgeConfigRegistry`
- Registration Point: `net.fabricmc.api.ModInitializer::onInitialize`, `net.fabricmc.api.ClientModInitializer::onInitializeClient`, `net.fabricmc.api.DedicatedServerModInitializer::onInitializeServer`
- Client & Common Configs Load Immediately: ✅

## Api implementation on NeoForge
- NeoForge Api Registry: N/A
- Forge Api Registry: `fuzs.forgeconfigapiport.neoforge.api.forge.v4.ForgeConfigRegistry`
- Registration Point: `net.neoforged.fml.event.lifecycle.FMLConstructModEvent`, Mod Main Class Constructor (Class with `@Mod`)
- Client & Common Configs Load Immediately: ❌

## Api implementation on Forge
- NeoForge Api Registry: `fuzs.forgeconfigapiport.forge.api.neoforge.v4.NeoForgeConfigRegistry`
- Forge Api Registry: N/A
- Registration Point: `net.minecraftforge.fml.event.lifecycle.FMLConstructModEvent`, Mod Main Class Constructor (Class with `@Mod`)
- Client & Common Configs Load Immediately: ❌

## Available registration methods
Opposed to native config registration on NeoForge / Forge an additional valid mod id must be specified.
```java
void register(String modId, ModConfig.Type type, IConfigSpec<?> spec)
```
There also is a version which supports a custom file name. Note that the file name must include the file extension which should probably be `.toml`.
```java
void register(String modId, ModConfig.Type type, IConfigSpec<?> spec, String fileName)
```

Implementations on NeoForge / Forge additional include methods without the need for a mod id. The internally used mod id will be retrieved using `ModLoadingContext.get().getActiveNamespace()`.