# Welcome to the Forge Config Api Port developer wiki!
This library is a simple utility that allows using Minecraft Forge's & NeoForge's config system on other mod loaders. This is done to aid developers wishing to maintain their projects on multiple loaders, either via manual porting or in a multi-loader architecture. Either way, FCAP works great for both.

All classes from Minecraft Forge / NeoForge are directly ported, meaning package names as well as class and method names are the exact same. This is especially great when your project uses a multi-loader architecture, since FCAP can be applied directly to a common module, so your config only needs to be setup once for all mod loaders.

The main advantage of FCAP over other config libraries lies in the fact that no additional library is required on Forge / NeoForge (since this very exact config api is built-in), only distributions for other mod loaders depend on this one library.