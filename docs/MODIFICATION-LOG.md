# Modification Log

Build numbers are cumulative modification counts. The current value is stored in
`docs/BUILD-NUMBER.txt` and mirrored in `src/main/resources/plugin.json`.

| Build | Modification |
| --- | --- |
| 24 | Initialized the cumulative counter at the current development state and applied the Forge 1.21.1 compile fixes for fluids, item and armor client extensions, boats, tools, overlays, and biome source presets. |
| 25 | Corrected custom attribute holder conversion in entity modifier procedures and restored the authlib profile name accessor required by Minecraft 1.21.1. |
| 26 | Added the delivery changelog, migration report, final version metadata, and completed the Forge 1.21.1 compile-fix verification pass. |
| 27 | Switched generated client run JVM options to the ForgeGradle 7 `jvmArgs` launcher API so workspaces configure and build correctly. |
| 28 | Enabled ForgeGradle 7 source-set output merging so generated run configurations load the mod classes and resources from the same mod file. |
| 29 | Initialized custom fluid-type registration from the registry key and assigned generated event subscribers to their matching Forge event bus. |
| 30 | Fixed duplicate custom-payload dispatch by marking decoded messages handled, and added a guarded `LootModifierManager` fallback that loads global loot data when Forge's reload event does not initialize it. |
| 31 | Fixed custom potion-effect holder conversions, fully qualified generated procedure calls, and expanded block, block-entity, plant, init, and brewing imports for converted workspaces; embedded a Forge 52.1.21 import cache in the workspace base. |
| 32 | Fixed generated armor client initialization to use the armor slot instead of registry-object identity during item construction, and materialized the custom armor material holder before item registration. |
| 33 | Rebased custom armor-model parts onto the humanoid head origin so Java armor models render at the helmet position instead of the entity feet. |
| 34 | Added local block/blockentity imports for mod, init, and inventory classes and qualified GUI slider payload types so converted GUI workspaces compile. |
| 35 | Fully qualified generated GUI/menu, block-entity, logger, and bound-menu references so import formatting cannot strip required local symbols. |
| 36 | Fully qualified generated screen, init, item, block, effect, and mod-root references across GUI/block templates to make regenerated large workspaces import-format independent. |
| 37 | Fixed GUI slider feedback by suppressing network sends while applying menu-state updates, and removed the workspacebase prebuilt Gradle cache so workspace setup precedes Java model/compile work. |
| 38 | Removed the GUI-open slider state echo that reset values to zero and copied player head/limb pose rotations onto custom armor models. |
| 50 | Ported the stable 2026.3 release generator template fixes for data-pack JSON escaping, non-boss checks, redstone local names, item renderer null-level handling, and newline-safe metadata; aligned ForgeGradle 7.0.40, Gradle 9.9.2, MCreator 2026.3.48716, the supported version list, and the CC BY 4.0 license. Revision advanced from 38 to 50 for the 12 plugin source/config files changed in this round; documentation and version bookkeeping are not counted as source changes. |
