# Troubleshooting and diagnostics

Use these checks to collect useful evidence without changing plugin builds or repository history.

> Documentation for [VoxelCore v1.0.0](https://github.com/VoxelHorizons/VoxelCore/releases/tag/v1.0.0). [Home](Home) · [Installation](Installation) · [Compatibility](Compatibility)

## Plugin will not enable

1. Check the exact Minecraft/Paper version against [Compatibility](Compatibility).
2. Confirm that **only one** matching VoxelCore distribution JAR is installed.
3. Inspect the earliest VoxelCore startup error, including its cause, rather than just the final stack trace.
4. Check content validation errors before attempting a reload.

## Items, blocks or resource packs are missing

1. Verify the active pack location and YAML structure in [Content Packs](Content-Packs).
2. Run `/voxelcore admin content info` and `/voxelcore admin pack info`.
3. Validate the correct target with `/voxelcore admin pack validate [target]`.
4. Build the appropriate target using [Resource Packs](Resource-Packs) and confirm the client received the current pack.
5. For Bedrock, see [Bedrock and Geyser](Bedrock-and-Geyser); an exported pack is not proof that Geyser loaded it.

## Reporting a problem

Include the Minecraft version, server software/build, VoxelCore release JAR filename, relevant log excerpt, client edition, pack target and reproduction steps. File a normal bug in the [issue tracker](https://github.com/VoxelHorizons/VoxelCore/issues). For a security vulnerability, use [SECURITY.md](https://github.com/VoxelHorizons/VoxelCore/blob/main/SECURITY.md).
