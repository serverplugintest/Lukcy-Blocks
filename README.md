# Lucky Blocks (Fabric 1.21.1)

## Build
1. Install JDK 25 (the version the official Fabric template builds with).
2. In this folder run `./gradlew build` (Windows: `gradlew.bat build`).
3. Copy `build/libs/luckyblocks-1.0.0.jar` (not the -sources jar) into `.minecraft/mods`.
4. Also put Fabric API for 1.21.1 in `mods`, and use Fabric Loader.

## Recipes (8 items around a center item)
- Lucky: gold ingots around a dispenser
- Unlucky: rotten flesh around a dispenser
- Very Lucky: diamonds around a Lucky Block

Break a block in Survival to trigger it. Silk Touch picks it up instead.
Events are in `LuckEvents.java`.
