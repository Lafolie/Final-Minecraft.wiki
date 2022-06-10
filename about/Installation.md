Final Minecraft is a [Fabric mod](https://fabricmc.net/) for [Minecraft Java Edition](https://minecraft.net).

# Manual Installation
For manual installation you will need to know where Minecraft is installed on your system. Default locations for each OS are:

| OS	| Install Location							|
|---:	|:---	   									|
|Linux	|`~/.minecraft/ `							|
|Windows|`C:\Users\Username\AppData\.minecraft\`	|
|macOS	|`~/Library/Application Support/minecraft/`	|

Do not attempt to extract any `.jar` files.

## Instructions
1. Download and install the [Fabric Loader](https://fabricmc.net/use/installer/)
2. Locate the `mods` folder in your Minecraft install location. If it doesn't exist, create it.
3. Download the Final Minecraft jar (link: [Latest Release]()) and place it in the `mods` folder
4. Download the [dependencies (see below)](#dependencies) and place them in the `mods` folder

# Custom Mod Loaders
Final Minecraft is availble for download on CurseForge and GitHub.
Ensure that you install all of the [Dependencies](#dependenciesdependencies).

# Dependencies
Dependencies are other mods that are required by Final Minecraft to run. They do not add any content or features of their own.

|                    Name | Version | CurseForge Page   | GitHub Repository | Client/Server |
|------------------------:|:-------:|:-----------------:|:-----------------:|:-------------:|
|              Fabric API | 0.55.3+ | [link][fabric_CF] | [link][fabric_GH] | **Both**      |
| Cardinal Components API | 5.0.0   | [link][cca_CF]    | [link][cca_GH]    | **Both**      |

# Optional Integrations
Final Minecraft features built-in integration for these mods, but they are not required:

|                    Name | Version | CurseForge Page   | GitHub Repository | Client/Server |
|------------------------:|:-------:|:-----------------:|:-----------------:|:-------------:|
|                Mod Menu | 4.0.0   | [link][mm_CF]     | [link][mm_GH]     | **Client**    |
|        Cloth Config API | 7.0.72  | [link][ccfg_CF]   | [link][ccfg_GH]   | **Client**    |

[fabric_CF]: https://www.curseforge.com/minecraft/mc-mods/fabric-api
[fabric_GH]: https://github.com/FabricMC/fabric
[cca_CF]: https://www.curseforge.com/minecraft/mc-mods/cardinal-components
[cca_GH]: https://github.com/OnyxStudios/Cardinal-Components-API
[ccfg_CF]: https://www.curseforge.com/minecraft/mc-mods/cloth-config
[ccfg_GH]: https://github.com/shedaniel/cloth-config
[mm_CF]: https://www.curseforge.com/minecraft/mc-mods/modmenu
[mm_GH]: https://github.com/TerraformersMC/ModMenu