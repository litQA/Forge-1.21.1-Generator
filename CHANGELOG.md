# Changelog

Version format: `{mcreator_version}-MAJOR.MINOR.PATCH.REVISION[-TYPE]`. The patch number is incremented once per dialogue round and the revision is incremented for every changed source file.

## 2026.3-1.0.1.50-beta

### New Content
- Support for the official MCreator 2026.3.48716 release.

### Changes
- Supported MCreator versions include 2026.3.48716 and later 2026.3.x patch releases.
- Generated workspaces use ForgeGradle 7.0.40 and Gradle 9.9.2.
- The plugin and generated workspaces use the 2026.3 stable metadata and the CC BY 4.0 license.

### Fixes
Fixed 6 bug(s).
- Advancement descriptions containing quotes or control characters produce invalid data-pack JSON.
- Enchantment descriptions containing quotes or control characters produce invalid data-pack JSON.
- Non-boss entity checks reference the pre-release dimension-change method.
- Multiple emitted strong redstone power procedures in one generated method declare the same local variable.
- Custom item renderers access the client level while no level is loaded.
- Descriptions and credits containing line breaks produce invalid `mods.toml` or `pack.mcmeta` metadata.

## 2026.3-1.0.1.38-beta

### Fixes
Fixed 2 bug(s).
- Opening a GUI reset slider values to zero because the screen echoed its initial state.
- Custom armor models did not copy player head and limb pose rotations.

## 2026.3-1.0.1.37-beta

### Changes
- The workspace base no longer ships a prebuilt Gradle cache, so MCreator workspace setup runs before the Java model and compile step.

### Fixes
Fixed 1 bug(s).
- GUI slider values oscillated between the default and stored value because menu-state updates sent network packets.

## 2026.3-1.0.1.36-beta

### Fixes
Fixed 1 bug(s).
- Large regenerated workspaces failed to compile when import formatting removed screen, init, item, block, effect, and mod-root references.

## 2026.3-1.0.1.35-beta

### Fixes
Fixed 1 bug(s).
- Generated GUI and menu classes lost required local symbols when import formatting removed block-entity, logger, and bound-menu references.

## 2026.3-1.0.1.34-beta

### Fixes
Fixed 1 bug(s).
- Converted GUI workspaces failed to compile because local block, block-entity, and inventory imports were missing and GUI slider payload types were unqualified.

## 2026.3-1.0.1.33-beta

### Fixes
Fixed 1 bug(s).
- Custom armor models rendered at the entity feet instead of the helmet position.

## 2026.3-1.0.1.32-beta

### Fixes
Fixed 2 bug(s).
- Generated armor client initialization compared registry-object identity during item construction.
- Custom armor material holders were not materialized before item registration.

## 2026.3-1.0.1.31-beta

### Changes
- The workspace base embeds a Forge 52.1.21 import cache.

### Fixes
Fixed 3 bug(s).
- Custom potion-effect procedure expressions passed `RegistryObject` effects directly instead of holders.
- Generated procedure calls and cross-package references failed to compile after conversion because required imports were missing.
- Converted workspaces missed block, block-entity, plant, init, and brewing imports.

## 2026.3-1.0.1.30-beta

### Fixes
Fixed 2 bug(s).
- Custom payloads were dispatched twice because decoded messages were not marked handled.
- Global loot modifiers were not loaded in the development client when Forge's reload event did not initialize `LootModifierManager`.

## 2026.3-1.0.1.29-beta

### Fixes
Fixed 2 bug(s).
- Custom fluid types were registered through an uninitialized registry holder.
- Generated event subscribers were registered on the mod event bus even when their handlers belonged to the game event bus.

## 2026.3-1.0.1.28-beta

### Fixes
Fixed 1 bug(s).
- Generated run configurations did not load mod classes and resources from the same mod file because ForgeGradle 7 source-set outputs were not merged.

## 2026.3-1.0.1.27-beta

### Fixes
Fixed 1 bug(s).
- Generated client run configurations ignored the MCreator JVM options and failed to configure with the ForgeGradle 7 launcher API.

## 2026.3-1.0.1.26-beta

### Changes
- The Forge 1.21.1 compile baseline covers fluids, item and armor client extensions, boats, tools, overlays, and biome source presets.

## 2026.3-1.0.1.25-beta

### Fixes
Fixed 2 bug(s).
- Custom attribute holder conversion in entity modifier procedures passed registry objects where holders were required.
- The authlib profile name accessor required by Minecraft 1.21.1 was missing.

## 2026.3-1.0.1.24-beta

### New Content

#### Generator
- Forge 1.21.1 generator target for MCreator 2026.3 with Forge 52.1.21 metadata and Java 21 projects.
- Private 1.21.1 data pack import for recipes, loot tables, tags, dimensions, features, structures, advancements, damage types, enchantments, and functions.
- Forge registry layer using `DeferredRegister`, `RegistryObject`, `ForgeRegistries`, `ForgeCapabilities`, and `ForgeFlowingFluid`.

#### Runtime
- Forge network layer with a `SimpleChannel` envelope, payload context adapter, client registry access helper, and the standard message registration path.
- Forge event integration for mod and game buses across generated element and trigger classes.
- SavedData-backed world and player variables with UUID lookup and client synchronization.
- Forge biome modifiers, global loot modifiers, compostables, dungeon spawn hooks, and villager trade listings.
- Forge client extensions for items, armor, fluid types, and mob effects.

#### Workspace
- Forge 1.21.1 build workspace with the ForgeGradle 7 toolchain.
- The generator name is `Minecraft Forge for @minecraft (@buildfileversion)` and the build file version is `52.1.21`.
- The generator imports the private `forge-datapack-1.21.1` resource tree and does not register a second generator.
- Generated projects use `mods.toml`, `META-INF`, the Forge 1.21.1 dependency ranges, and the `runClient` / `runServer` tasks.
- Generated projects request Java 21 and write UTF-8 sources.
- Mixin configurations use the isolated `net.mcreator.<modid>.mixin` package, `required=false`, `defaultRequire=0`, and no mandatory refmap.
- The custom biome preset bridge uses reflection instead of a package-private Mixin accessor.

### Fixes
Fixed 11 bug(s).
- Forge registry and capability replacements still referenced NeoForge types.
- Fluid blocks, buckets, and fluid types used NeoForge APIs instead of Forge 1.21.1 APIs.
- Item, armor, and potion client extensions used the NeoForge client-extension event.
- Tool, block, and plant experience and durability overrides used NeoForge signatures.
- Block entity and entity capabilities were not exposed through `getCapability` overrides.
- Block entity persistent data was not stored in a per-level `SavedData` store.
- Player variables depended on NeoForge attachment types.
- Generated network message records did not implement the generated payload contract or register through the generated channel.
- Sign blocks were not added to the vanilla sign block entity type.
- Global loot modifiers and biome modifiers used NeoForge serializer registries.
- Offline generated workspaces failed to load mixins because the configuration required a refmap.
