# Bedrock..-Unite-
This Project Attempts To Bridge The Gap Between Bedrock And Java By Making A Mod Equivalent To Geysers' Hydraulic But Client Side!
# Bedrock.. Unite!

Bedrock.. Unite! (org.geysermc.bridge) is a Fabric server mod that bridges Java mod content to Bedrock players via GeyserMC + Floodgate + Hydraulic.

- Registers server mods as content in a catalog via FabricLoader discovery, filtering out infra/fabric-api/geyser ids.
- Runs as a Hydraulic PackModule: stamps each mod's Bedrock resource pack with a `bridge/catalog.json` (id/name/version/icon) and a per-mod "mod crystal" item icon.
- Captures raw PNG textures (entity, gui, particle, misc, and item/block) straight from mod assets as a fallback - Hydraulic's converted files always win, anything it missed ships raw so weapons/blocks appear.
- Registers a throwable custom Bedrock item per mod (`minecraft:paper` + unique `custom_model_data`), so every player can see others' mods and grab crystals via `/mod give`.
- Tracks per-player enabled mods and settings in concurrent maps, broadcast server-wide via `/mods`, `/mod list/enable/disable/who/settings`.
- Deterministic, collision-free bedrock identifiers and custom-model-data derived from the catalog (order-independent).
- Keeps scanning/stamping/selection logic pure and standalone, covered by a 100+ test stress suite.

## Credits

This mod is built on top of, and could not exist without, the following projects:

- **GeyserMC** - lets Bedrock Edition clients join Java Edition servers. https://geysermc.org - https://github.com/GeyserMC/Geyser
- **Floodgate** - hybrid-mode authentication so Bedrock players connect without a Java account. https://github.com/GeyserMC/Floodgate
- **Hydraulic** - translates Java mod content (items, blocks, textures) to Bedrock resource packs. https://github.com/GeyserMC/Hydraulic

All three are projects of the GeyserMC team. https://github.com/GeyserMC
