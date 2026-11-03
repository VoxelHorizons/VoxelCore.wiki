# VoxelCore

**VoxelCore** is the content and resource-pack foundation for Voxel Horizons Minecraft plugins. It provides configuration-driven custom items and blocks, model and texture handling, resource-pack generation, UI fonts and glyphs, and optional Bedrock integration through Geyser.

**Current release:** [VoxelCore v1.0.0](https://github.com/VoxelHorizons/VoxelCore/releases/tag/v1.0.0) · [Source repository](https://github.com/VoxelHorizons/VoxelCore) · [Report a problem](https://github.com/VoxelHorizons/VoxelCore/issues)

## Start here

- **[Installation](Installation)** — Choose the correct JAR for your Minecraft server, install it, and build your first pack.
- **[Compatibility](Compatibility)** — Minecraft version families, verified smoke-test versions, and important limitations.
- **[Backups, Upgrades and Rollback](Upgrading-and-Backups)** — Safe updates, allocation backups and recovery.

## What VoxelCore provides

- **Custom items and blocks:** Content IDs, configurable item properties, resource models, inheritance, carrier-backed custom blocks, and safe content reloads.
- **Resource packs:** A deterministic Java resource-pack compiler with explicit version targets and optional self-hosted pack delivery.
- **UI and fonts:** Bitmap glyphs, font placeholders, spacing, GUI overlays, and configurable titles.
- **Bedrock tools:** Bedrock pack generation, Geyser item/block mappings, and an optional separate Geyser extension for supported display-entity projections. Actual rendering parity varies by feature and client.
- **Administration:** Item/block browser and management commands, validation, pack builds, and diagnostics.

## Add-ons

[VoxelFurniture](https://github.com/VoxelHorizons/VoxelFurniture) adds persistent, interactive placed furniture. VoxelVehicles is a separately distributed, private/commercial vehicle add-on. These are distinct plugins; install only the ones you need.

## More documentation

Browse the sidebar for content authoring, resource packs, Bedrock integration, tooltips and currencies. Optional [PlaceholderAPI / ShopGUI+ integrations](Integrations) are documented separately; they are not required to run VoxelCore.

## Getting help

For reproducible issues, include your Minecraft/server version, VoxelCore JAR name and version, relevant logs, and whether you were using Java or Bedrock. Check existing [issues](https://github.com/VoxelHorizons/VoxelCore/issues) before opening a new report. For security issues, use the repository's security policy rather than a public issue.
